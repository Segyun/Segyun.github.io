---
title: "Spring 비동기 AI 일정 생성 파이프라인 설계: Polling, 트랜잭션 경계, 그리고 테스트 전략"
description: "장시간 걸리는 AI 일정 생성 작업을 202 Accepted + Polling 기반 비동기 파이프라인으로 분리하면서 고민한 @TransactionalEventListener(AFTER_COMMIT), TransactionTemplate 분할, Port & Stub 테스트 전략을 정리합니다."
pubDate: 2026-11-25
draft: false
thumbnail: "./thumbnail.png"
---

## 1. 들어가며: 왜 동기 API로는 버틸 수 없을까?

그룹 여행 일정 서비스 **TravelMaker**의 핵심 기능은 참여자 모두의 취향을 모아 AI가 일차별 일정을 짜 주는 것입니다.

처음에는 단순하게 `POST /trips/{tripId}/itineraries/generate` 요청을 받아 LLM을 호출하고, 완성된 일정을 `200 OK`로 바로 돌려주는 동기 방식을 떠올리기 쉽습니다. 하지만 실제 AI 일정 생성 작업의 특성을 따져보면 동기 API는 금세 한계에 부딪힙니다.

- 외부 LLM API 호출과 장소 매칭에 **수 초에서 수십 초**가 걸립니다.
- 요청을 동기로 처리하면 그 시간 내내 **톰캣 서블릿 스레드가 묶이고**, 클라이언트나 프록시에서 타임아웃이 나기 쉽습니다.
- 사용자가 응답을 기다리다 버튼을 다시 누르면 **같은 여행에 AI 호출이 여러 번 실행**될 위험이 있습니다.

그래서 요청 접수와 실제 생성을 분리하는 **`202 Accepted` 비동기 작업 + 상태 조회(Polling)** 구조로 방향을 잡았습니다. 이 글에서는 Spring 환경에서 긴 AI 작업을 안전하게 비동기 파이프라인으로 옮기면서 고민한 네 가지를 정리합니다.

- WebSocket이나 SSE 대신 Polling을 고른 이유
- `@Transactional`과 `@Async` 경계에서 생기는 레이스 컨디션을 막은 방법
- 외부 LLM I/O 동안 DB 커넥션을 점유하지 않도록 트랜잭션을 쪼갠 기준
- 선행 도메인과 실제 AI 연동 없이 파이프라인을 끝까지 검증한 테스트 전략

*(Spring `@Async` 기본 설정이나 LLM 프롬프트 설계는 다루지 않고, 비동기 파이프라인의 트랜잭션 경계와 상태 관리에 집중합니다.)*

## 2. 왜 WebSocket이나 SSE 대신 Polling을 골랐을까?

비동기 작업 결과를 클라이언트에 알리는 방식은 크게 세 가지입니다.

| 방식 | 장점 | 단점 | MVP 적합성 |
| --- | --- | --- | --- |
| **Polling (`GET /generation-jobs/{jobId}`)** | 구현이 단순하고 HTTP 표준(`202`)에 맞음, 재연결·상태 복구 용이 | 주기적 요청 발생 | **높음** |
| **SSE (Server-Sent Events)** | 실시간 단방향 푸시 가능 | 커넥션 유지 비용, 프록시·타임아웃 설정 필요 | 보통 |
| **WebSocket** | 양방향 실시간 통신 가능 | 단발성 일정 생성 작업에는 과설계 | 낮음 |

일정 생성은 10~15초 남짓 걸리는 단발성 작업입니다. 실시간 스트리밍보다 중요한 조건은 사용자가 앱을 잠시 나갔다 돌아와도 작업 상태(`PENDING` / `RUNNING` / `COMPLETED` / `FAILED`)를 그대로 다시 확인할 수 있어야 한다는 점이었습니다. **작업 상태를 DB(`generation_jobs`)에 영속화하고 Polling으로 조회**하면 서버가 재시작되거나 네트워크가 잠깐 끊겨도 상태 복구가 단순해지므로, MVP 단계에 가장 알맞다고 판단했습니다.

## 3. 전체 아키텍처와 흐름

전체 요청-실행 흐름은 **HTTP 요청 스레드**와 **백그라운드 워커 스레드**(`generationJobExecutor`)를 분리하는 구조입니다.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as GenerationJobService (HTTP Thread)
    participant DB as PostgreSQL / H2
    participant W as GenerationJobWorker (Async Thread)
    participant AI as ItineraryGenerator (Stub / LLM)

    C->>S: POST /trips/{tripId}/generation-jobs
    Note over S,DB: TX 1: 중복 작업 확인 + Job(PENDING) 저장
    S->>DB: INSERT generation_jobs (PENDING, 0%)
    S-->>W: GenerationJobCreatedEvent 발행
    S->>DB: COMMIT
    S-->>C: 202 Accepted (job_id, status: PENDING)

    Note over W: AFTER_COMMIT 시점에 비동기 실행 시작
    Note over W,DB: TX 2: PENDING -> RUNNING(10%)
    W->>DB: UPDATE status=RUNNING, progress=10%
    Note over W,DB: TX 3: 진행률 갱신(40%)
    W->>DB: UPDATE progress=40%

    Note over W,AI: 트랜잭션 밖에서 외부 AI 호출 (DB 커넥션 점유 X)
    W->>AI: generate(context)
    AI-->>W: GeneratedItineraryPlan

    Note over W,DB: TX 4: Itinerary/Day/Item 저장 + COMPLETED(100%)
    W->>DB: INSERT itineraries/days/items + UPDATE status=COMPLETED

    C->>S: GET /trips/{tripId}/generation-jobs/{jobId} (Polling)
    S->>DB: SELECT generation_jobs
    S-->>C: 200 OK (status: COMPLETED, itinerary_id)
```

이 흐름을 코드로 옮길 때 가장 신경 쓴 지점은 **트랜잭션 경계 두 곳**이었습니다.

## 4. 핵심 설계 ①: `@Transactional` 안에서 `@Async`를 바로 부르지 않은 이유

처음 비동기 작업을 붙일 때 흔히 하는 실수는 `@Transactional`이 걸린 서비스 메서드 안에서 `@Async` 메서드를 곧장 호출하는 방식입니다.

```java
// 주의: 레이스 컨디션이 발생할 수 있는 패턴
@Transactional
public CreateGenerationJobResponse createJob(...) {
    GenerationJob saved = generationJobRepository.save(...);
    generationJobWorker.executeAsync(saved.getId()); // 아직 커밋 전!
    return ...;
}
```

이렇게 짜면 **호출 스레드가 DB에 `COMMIT`하기도 전에 백그라운드 스레드가 먼저 `findById(jobId)`를 실행**할 수 있습니다. 트랜잭션 격리 수준 때문에 워커 스레드는 방금 저장한 `GenerationJob`을 보지 못하고, 작업이 조용히 누락되거나 예외로 이어집니다.

이 문제를 피하려고 Spring의 **도메인 이벤트 + `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`** 조합을 택했습니다.

```java
// GenerationJobService.java
@Transactional
public CreateGenerationJobResponse createJob(UUID tripId, UUID userId, CreateGenerationJobRequest request) {
    // 1. 여행 참여자 검증 및 진행 중 작업(PENDING/RUNNING) 중복 차단 (409 Conflict)
    if (generationJobRepository.existsByTripIdAndStatusIn(tripId, ACTIVE_STATUSES)) {
        throw new ResponseStatusException(HttpStatus.CONFLICT, "이미 진행 중인 일정 생성 작업이 있습니다.");
    }

    // 2. 작업 레코드 저장
    GenerationJob saved = generationJobRepository.save(GenerationJob.builder()
            .tripId(tripId)
            .requestedBy(userId)
            .inputData(inputData)
            .build());

    // 3. 이벤트 발행 (실제 리스너 실행은 커밋 완료 후)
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

이렇게 나누면 두 가지가 보장됩니다.

1. `createJob()`이 정상 **커밋된 뒤에만** 워커 스레드가 깨어나므로 `findById` 누락 레이스 컨디션이 사라집니다.
2. 반대로 저장 도중 예외가 발생해 롤백되면 이벤트 리스너 자체가 실행되지 않습니다.

여기에 전용 스레드 풀(`generationJobExecutor`)도 따로 두었습니다. Spring의 기본 `SimpleAsyncTaskExecutor`는 요청마다 스레드를 무제한으로 생성하기 때문에 운영 환경에서 위험합니다. 풀 크기를 제한하고, 애플리케이션이 내려갈 때 진행 중인 작업이 안전하게 마무리되도록 종료 대기 옵션까지 함께 설정했습니다.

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

## 5. 핵심 설계 ②: `execute()`에 `@Transactional` 대신 `TransactionTemplate`을 쓴 이유

워커 내부에서도 메서드 전체를 하나의 큰 `@Transactional`로 감싸면 두 가지 치명적인 문제가 생깁니다.

1. **DB 커넥션 풀 고갈 위험**: `itineraryGenerator.generate(context)`(향후 외부 LLM 호출)는 10초 이상 걸리는 네트워크 I/O입니다. 이 구간까지 트랜잭션에 묶이면 **외부 API 응답을 기다리는 동안 HikariCP 커넥션을 계속 점유**하게 됩니다.
2. **Polling에서 중간 상태(`RUNNING`, `progress_percent`)가 보이지 않음**: 트랜잭션이 끝날 때까지 커밋되지 않으므로 클라이언트가 Polling해도 계속 `PENDING`만 보다가 완료 순간에 갑자기 `COMPLETED`로 건너뛰게 됩니다. 실패(`FAILED`) 기록 역시 롤백에 휘말릴 수 있습니다.

그래서 `GenerationJobWorker.execute()`에는 `@Transactional`을 붙이지 않고, **DB 상태 변경이 필요한 짧은 구간만 `TransactionTemplate`으로 쪼갰습니다.**

```java
// GenerationJobWorker.java
public void execute(UUID jobId) {
    // TX 2: PENDING -> RUNNING(10%) 전이 및 컨텍스트 로딩
    GenerationContext context = transactionTemplate.execute(status -> startJobAndBuildContext(jobId));
    if (context == null) {
        return;
    }

    try {
        // TX 3: 진행률 갱신 (40%)
        transactionTemplate.executeWithoutResult(status -> updateJobProgress(jobId, 40));

        // 트랜잭션 밖에서 생성기(LLM) 실행 -> DB 커넥션 점유 없음
        GeneratedItineraryPlan plan = itineraryGenerator.generate(context);

        // TX 4: 일정(Itinerary/Day/Item) 저장 + Job COMPLETED(100%)를 원자적으로 커밋
        transactionTemplate.executeWithoutResult(status -> completeJobWithItinerary(jobId, plan));
    } catch (Exception ex) {
        log.error("일정 생성 작업 실패 (jobId={})", jobId, ex);
        // 예외 시 별도 트랜잭션으로 FAILED 상태와 error_message 저장
        transactionTemplate.executeWithoutResult(status -> markJobFailed(jobId, ex));
    }
}
```

트랜잭션을 이렇게 잘게 나누면서 네 가지 효과를 얻었습니다.

- **커넥션 점유 최소화**: 외부 AI 호출 구간은 트랜잭션 밖에서 돌아가므로 DB 커넥션을 붙잡지 않습니다.
- **실시간 Polling 반영**: `RUNNING` 전환과 `progress_percent` 갱신이 단계별로 커밋되어 Polling 응답에 바로 반영됩니다.
- **결과 저장 원자성**: 일정(`itineraries`, `itinerary_days`, `itinerary_items`) 저장과 `COMPLETED` 전환을 한 트랜잭션으로 묶어, 상태만 `COMPLETED`이고 실제 일정은 비어 있는 불일치를 막았습니다.
- **안전한 실패 기록**: 예외가 나더라도 별도 트랜잭션(`markJobFailed`)으로 `FAILED` 상태와 실패 사유를 확실하게 남깁니다.

## 6. 선행 도메인과 AI 모델 없이 먼저 검증하기: Port & Stub 전략

비동기 일정 생성 파이프라인을 구현할 시점에는 두 가지 의존성이 아직 준비되지 않은 상태였습니다.

1. 참여자 취향 프로파일 도메인이 미구현 상태
2. 실제 Gemini API 연동 전 단계

의존성이 완성될 때까지 마냥 기다리기보다 **인터페이스로 경계를 먼저 고정**하고, 비동기 파이프라인 전체를 끝까지 돌려보는 전략을 택했습니다.

- **`MemberPreferenceSnapshotPort`**: 지금은 `NoOpMemberPreferenceSnapshotAdapter`가 빈 스냅샷 리스트를 돌려주고, 취향 프로파일 도메인이 완성되면 실제 스냅샷 복제 어댑터로 교체합니다.
- **`ItineraryGenerator`**: 지금은 `StubItineraryGenerator`가 여행 기간 일수만큼 `DRAFT` 일정을 생성하고, 이후 실제 LLM 구현체로 교체합니다.

덕분에 `GenerationJobApiTest`에서 운영과 동일한 E2E 흐름을 미리 검증할 수 있었습니다.

- **성공 경로**: `POST .../generation-jobs`(`202 Accepted`) 호출 → 비동기 완료 대기 → `GET .../generation-jobs/{jobId}`(`COMPLETED`, `itinerary_id`) 확인 → 기존 `GET /trips/{tripId}/itineraries/{itineraryId}`로 생성된 3일차·9개 항목이 그대로 조회되는지까지 검증
- **실패 경로**: `@MockitoSpyBean`으로 `ItineraryGenerator`에 예외를 주입해 워커가 `FAILED` 상태와 `error_message`를 정상 기록하는지 확인

```java
// GenerationJobApiTest.java (비동기 완료 대기 헬퍼)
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
    throw new AssertionError("비동기 작업이 제한 시간 내에 완료되지 않았습니다: " + jobId);
}
```

## 7. 마치며

처음에 마주했던 제약과 실제 설계 선택을 한눈에 정리하면 다음과 같습니다.

| 마주한 문제 | 설계 선택 |
| --- | --- |
| 긴 LLM 호출로 인한 스레드 점유·타임아웃 | `202 Accepted` 비동기 분리 + DB 영속화 기반 Polling |
| 커밋 전 `@Async` 실행으로 인한 `findById` 누락 | 도메인 이벤트 + `@TransactionalEventListener(AFTER_COMMIT)` |
| 외부 AI I/O 동안 HikariCP 커넥션 점유·중간 상태 미노출 | 워커 내 `TransactionTemplate`으로 DB 변경 구간만 분할 |
| 선행 도메인·LLM 미연동 상태에서의 검증 공백 | `MemberPreferenceSnapshotPort`·`ItineraryGenerator` Port & Stub 분리 |

이번 작업으로 비동기 처리는 단순히 `@Async`를 붙이는 문제가 아니라, **트랜잭션 커밋 시점과 DB 커넥션 점유 범위를 함께 설계해야 하는 일**이라는 걸 실감했습니다. 이제 실제 AI 구현체를 붙이면서 설계한 경계가 부하 상황에서도 그대로 버텨주는지 검증해 볼 차례입니다.
