---
title: "Designing an Async AI Itinerary Pipeline in Spring: Polling, Transaction Boundaries, and Testing Strategy"
description: "How we decoupled long-running AI itinerary generation into a 202 Accepted + Polling async pipeline in Spring using @TransactionalEventListener(AFTER_COMMIT), TransactionTemplate splitting, and a Port & Stub testing strategy."
pubDate: 2026-11-25
draft: false
thumbnail: "./thumbnail.png"
---

## 1. Introduction: Why a Synchronous API Cannot Hold Up

The core feature of **TravelMaker**, a group travel planning service, is collecting every participant's preferences and having AI generate a day-by-day itinerary.

At first glance, it is tempting to build a simple synchronous endpoint: accept `POST /trips/{tripId}/itineraries/generate`, call the LLM, and return the completed itinerary right away with `200 OK`. However, once you look at the characteristics of AI itinerary generation, a synchronous API quickly hits its limits:

- External LLM API calls and place matching take anywhere from **several seconds to tens of seconds**.
- Handling the request synchronously **ties up a Tomcat servlet thread** for the entire duration, making client or proxy timeouts likely.
- If a user clicks the button again while waiting for a response, **multiple AI calls can run for the same trip**.

To avoid this, we moved to a **`202 Accepted` asynchronous job + status Polling** architecture that separates accepting the request from running the generation. This post covers four design decisions we worked through while building a safe async pipeline for long-running AI tasks in Spring:

- Why we chose Polling over WebSocket or SSE
- How we prevented race conditions at the `@Transactional` and `@Async` boundary
- How we split transactions so DB connections are not held during external LLM I/O
- How we verified the entire pipeline end-to-end before upstream domains or the real AI integration were ready

*(This post focuses on transaction boundaries and state management in the async pipeline rather than basic Spring `@Async` configuration or LLM prompt engineering.)*

## 2. Why Polling Instead of WebSocket or SSE?

There are three common ways to notify a client about the result of an asynchronous job:

| Approach | Pros | Cons | MVP Fit |
| --- | --- | --- | --- |
| **Polling (`GET /generation-jobs/{jobId}`)** | Simple to implement, fits HTTP `202` semantics, easy reconnection and state recovery | Periodic requests | **High** |
| **SSE (Server-Sent Events)** | Real-time unidirectional push | Connection maintenance overhead, proxy and timeout configuration required | Medium |
| **WebSocket** | Full-duplex real-time communication | Over-engineered for one-off itinerary generation jobs | Low |

Itinerary generation is a one-off task that takes around 10 to 15 seconds. What mattered more than real-time streaming was ensuring that a user who briefly leaves the app and comes back can still check the exact job status (`PENDING` / `RUNNING` / `COMPLETED` / `FAILED`). By **persisting job state in the database (`generation_jobs`) and querying it via Polling**, state recovery stays straightforward even if the server restarts or the network drops briefly—making it the best fit for our MVP.

## 3. Overall Architecture and Flow

The end-to-end flow separates the **HTTP request thread** from the **background worker thread (`generationJobExecutor`)**.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as GenerationJobService (HTTP Thread)
    participant DB as PostgreSQL / H2
    participant W as GenerationJobWorker (Async Thread)
    participant AI as ItineraryGenerator (Stub / LLM)

    C->>S: POST /trips/{tripId}/generation-jobs
    Note over S,DB: TX 1: Check duplicate active job + save Job (PENDING)
    S->>DB: INSERT generation_jobs (PENDING, 0%)
    S-->>W: Publish GenerationJobCreatedEvent
    S->>DB: COMMIT
    S-->>C: 202 Accepted (job_id, status: PENDING)

    Note over W: Start async execution at AFTER_COMMIT
    Note over W,DB: TX 2: PENDING -> RUNNING (10%)
    W->>DB: UPDATE status=RUNNING, progress=10%
    Note over W,DB: TX 3: Update progress (40%)
    W->>DB: UPDATE progress=40%

    Note over W,AI: Call external AI outside transaction (no DB connection held)
    W->>AI: generate(context)
    AI-->>W: GeneratedItineraryPlan

    Note over W,DB: TX 4: Save Itinerary/Day/Item + COMPLETED (100%)
    W->>DB: INSERT itineraries/days/items + UPDATE status=COMPLETED

    C->>S: GET /trips/{tripId}/generation-jobs/{jobId} (Polling)
    S->>DB: SELECT generation_jobs
    S-->>C: 200 OK (status: COMPLETED, itinerary_id)
```

When translating this flow into code, the two most critical points were the **transaction boundaries**.

## 4. Key Design ①: Why We Did Not Call `@Async` Directly Inside `@Transactional`

A common mistake when wiring up async jobs is calling an `@Async` method directly from inside a `@Transactional` service method:

```java
// Warning: pattern prone to a race condition
@Transactional
public CreateGenerationJobResponse createJob(...) {
    GenerationJob saved = generationJobRepository.save(...);
    generationJobWorker.executeAsync(saved.getId()); // Before COMMIT!
    return ...;
}
```

With this pattern, **the background thread can execute `findById(jobId)` before the caller thread commits to the database**. Because of transaction isolation, the worker thread will not see the newly saved `GenerationJob`, causing the job to be silently dropped or fail with an exception.

To prevent this, we combined Spring **domain events with `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`**:

```java
// GenerationJobService.java
@Transactional
public CreateGenerationJobResponse createJob(UUID tripId, UUID userId, CreateGenerationJobRequest request) {
    // 1. Validate trip membership and block duplicate active jobs (PENDING/RUNNING) with 409 Conflict
    if (generationJobRepository.existsByTripIdAndStatusIn(tripId, ACTIVE_STATUSES)) {
        throw new ResponseStatusException(HttpStatus.CONFLICT, "An itinerary generation job is already in progress.");
    }

    // 2. Persist the job record
    GenerationJob saved = generationJobRepository.save(GenerationJob.builder()
            .tripId(tripId)
            .requestedBy(userId)
            .inputData(inputData)
            .build());

    // 3. Publish event (listener runs only after commit completes)
    applicationEventPublisher.publishEvent(new GenerationJobCreatedEvent(saved.getId()));
    return CreateGenerationJobResponse.from(saved, ESTIMATED_SECONDS);
}
```

```java
// GenerationJobWorker.java
@Async("generationJobExecutor")
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void handleJobCreated(GenerationJobCreatedEvent event) {
    execute(event.jobId());
}
```

Splitting it this way guarantees two things:

1. The worker thread only wakes up **after `createJob()` successfully commits**, eliminating the `findById` race condition.
2. Conversely, if an exception occurs while saving and the transaction rolls back, the event listener never runs.

We also configured a dedicated thread pool (`generationJobExecutor`). Spring's default `SimpleAsyncTaskExecutor` spawns an unbounded number of threads per request, which is unsafe in production. We bounded the pool size and enabled graceful shutdown waiting so in-flight jobs can finish cleanly when the application stops:

```java
// AsyncConfig.java
@Bean(name = "generationJobExecutor")
public Executor generationJobExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setCorePoolSize(2);
    executor.setMaxPoolSize(4);
    executor.setQueueCapacity(50);
    executor.setThreadNamePrefix("generation-job-");
    executor.setWaitForTasksToCompleteOnShutdown(true);
    executor.setAwaitTerminationSeconds(10);
    executor.initialize();
    return executor;
}
```

## 5. Key Design ②: Why `execute()` Uses `TransactionTemplate` Instead of `@Transactional`

Inside the worker as well, wrapping the entire `execute()` method in a single large `@Transactional` causes two serious problems:

1. **Risk of DB connection pool exhaustion**: `itineraryGenerator.generate(context)` (which calls an external LLM) is a network I/O operation taking 10+ seconds. If that call stays inside a transaction, **a HikariCP connection remains occupied while waiting for the external API response**.
2. **Intermediate states (`RUNNING`, `progress_percent`) are invisible to Polling**: Nothing is committed until the transaction ends, so clients polling the endpoint keep seeing `PENDING` and suddenly jump straight to `COMPLETED`. Recording `FAILED` status can also get rolled back on error.

So we left `@Transactional` off `GenerationJobWorker.execute()` and used **`TransactionTemplate` to split only the short blocks that modify database state**.

```java
// GenerationJobWorker.java
public void execute(UUID jobId) {
    // TX 2: Transition PENDING -> RUNNING (10%) and load context
    GenerationContext context = transactionTemplate.execute(status -> startJobAndBuildContext(jobId));
    if (context == null) {
        return;
    }

    try {
        // TX 3: Update progress (40%)
        transactionTemplate.executeWithoutResult(status -> updateJobProgress(jobId, 40));

        // Run generator (LLM) outside any transaction -> no DB connection held
        GeneratedItineraryPlan plan = itineraryGenerator.generate(context);

        // TX 4: Atomically persist Itinerary/Day/Item and mark Job COMPLETED (100%)
        transactionTemplate.executeWithoutResult(status -> completeJobWithItinerary(jobId, plan));
    } catch (Exception ex) {
        log.error("Itinerary generation job failed (jobId={})", jobId, ex);
        // Record FAILED status and error_message in a separate transaction on exception
        transactionTemplate.executeWithoutResult(status -> markJobFailed(jobId, ex));
    }
}
```

Splitting transactions at this granularity gave us four benefits:

- **Minimal connection hold time**: External AI calls run outside any transaction, so no DB connections are tied up.
- **Real-time Polling visibility**: Transitions to `RUNNING` and updates to `progress_percent` commit at each step and appear immediately in Polling responses.
- **Atomic result persistence**: Saving `itineraries`, `itinerary_days`, and `itinerary_items` together with transitioning to `COMPLETED` in one transaction prevents an inconsistent state where a job is marked `COMPLETED` with an empty itinerary.
- **Reliable failure tracking**: Even when an exception occurs, a dedicated transaction (`markJobFailed`) safely persists the `FAILED` status and failure reason.

## 6. Verifying Early Without Upstream Domains or an AI Model: Port & Stub Strategy

At the time we implemented the async itinerary generation pipeline, two dependencies were not yet ready:

1. The participant preference profile domain was still unimplemented.
2. The actual Gemini API integration had not yet been built.

Rather than waiting idly until those dependencies were finished, we **locked down the boundaries with interfaces first** and verified the entire async pipeline end-to-end:

- **`MemberPreferenceSnapshotPort`**: Currently backed by `NoOpMemberPreferenceSnapshotAdapter`, which returns an empty snapshot list. Once the preference profile domain is complete, we can swap in the real snapshot-copying adapter.
- **`ItineraryGenerator`**: Currently backed by `StubItineraryGenerator`, which generates a `DRAFT` itinerary matching the trip duration in days, and will later be replaced with the real LLM implementation.

This allowed us to verify the full production-like E2E flow ahead of time in `GenerationJobApiTest`:

- **Happy path**: Call `POST .../generation-jobs` (`202 Accepted`) → wait for async completion → verify `GET .../generation-jobs/{jobId}` returns `COMPLETED` with `itinerary_id` → verify `GET /trips/{tripId}/itineraries/{itineraryId}` returns all 3 days and 9 generated items.
- **Failure path**: Inject an exception into `ItineraryGenerator` using `@MockitoSpyBean` and verify the worker records `FAILED` status and `error_message` properly.

```java
// GenerationJobApiTest.java (helper to wait for async completion)
private GenerationJob waitForTerminalStatus(UUID jobId) throws InterruptedException {
    Instant deadline = Instant.now().plus(Duration.ofSeconds(5));
    while (Instant.now().isBefore(deadline)) {
        GenerationJob job = generationJobRepository.findById(jobId).orElseThrow();
        if (job.getStatus() == GenerationJobStatus.COMPLETED
                || job.getStatus() == GenerationJobStatus.FAILED) {
            return job;
        }
        Thread.sleep(20);
    }
    throw new AssertionError("Async job did not complete within the timeout: " + jobId);
}
```

## 7. Closing Thoughts

Here is a summary of the constraints we faced and the design choices we made:

| Problem Encountered | Design Choice |
| --- | --- |
| Thread blocking and timeouts from long LLM calls | Decouple with `202 Accepted` async execution + DB-persisted Polling |
| Missing `findById` caused by `@Async` running before commit | Domain event + `@TransactionalEventListener(AFTER_COMMIT)` |
| HikariCP connection hold and hidden progress during external AI I/O | Split DB updates inside the worker with `TransactionTemplate` |
| Testing gap before upstream domains and LLM integration | Port & Stub separation via `MemberPreferenceSnapshotPort` and `ItineraryGenerator` |

Through this work, it became clear that async processing in Spring is not just about adding `@Async`—it requires **designing transaction commit timing and database connection scope together**. Next, as we plug in the real AI implementation, we will verify that these boundaries hold up under load as well.
