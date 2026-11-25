---
title: "Designing a Hybrid Place Data Architecture for Google Maps API Terms and Billing Constraints"
description: "Designing a hybrid place data architecture to satisfy Google Maps Platform caching restrictions while optimizing Places API (New) billing and latency."
pubDate: 2026-11-18
draft: false
thumbnail: "./thumbnail.png"
---

![[thumbnail.png]]

## 1. Initial Design: A Simple Static Data Ingestion Model

**Travel Maker** is a service that coordinates travel preferences for groups of 2–4 companions to generate personalized itineraries across Japan (Osaka, Kyoto, and Tokyo). Every time a user creates or views a 4-day, 3-night itinerary, the service needs to display data for at least 12 to 20 local places—including coordinates, ratings, opening hours, photos, and review summaries.

When sketching out the initial architecture, my assumption was straightforward:

> "What if we fetch major Osaka attractions and restaurants from the Google Maps API once, store everything in our PostgreSQL database, and serve it directly from there? Queries will be fast and we won't incur recurring API costs."

It is a common approach in many projects. External API calls would only happen during initial data ingestion, and runtime traffic would hit our own database cleanly.

## 2. Four Constraints That Forced an Architectural Shift

Before jumping into implementation, I reviewed the [Google Maps Platform Terms & Policies](https://developers.google.com/maps/documentation/places/web-service/policies) and [Places API (New) Usage and Billing](https://developers.google.com/maps/documentation/places/web-service/usage-and-billing). That review surfaced four constraints that made the original design unviable in production.

### ① Permanent Storage Restrictions in Google Maps Platform Policies (No Caching)

According to [Google Maps Platform Policies (Section 3.2.3)](https://developers.google.com/maps/documentation/places/web-service/policies), data such as place names (`displayName`), addresses, ratings (`rating`), photos (`photos`), and reviews (`reviews`) cannot be permanently stored or indexed in your own database. There are only two explicit exceptions:

- **[Place ID (`place_id`)](https://developers.google.com/maps/documentation/places/web-service/place-id)**: A unique string identifier for a place, which may be stored permanently.
- **Latitude/Longitude Coordinates (`latitude`, `longitude`)**: Temporary caching is permitted for up to **30 days**.

If not even place names can be stored in the database, I needed a new way to handle regional filtering and route calculations during itinerary generation.

### ② SKU Billing Structure Determined by the Highest-Tier Field

[Places API (New)](https://developers.google.com/maps/documentation/places/web-service/usage-and-billing) prices each request based on the **highest SKU tier (Essentials → Pro → Enterprise → Enterprise + Atmosphere)** among the fields specified in the `X-Goog-FieldMask` header. At the first paid tier, pricing per 1,000 requests rises from \$5 for Essentials, to \$17 for Pro, \$20 for Enterprise, and \$25 for Enterprise + Atmosphere ([pricing reference](https://www.anygen.io/showcase/google-places-api-cost/index.html)).

If you create a shared DTO for convenience and fetch `rating` (Enterprise) or `reviews` (Atmosphere) everywhere, even a simple list or map view that only needs to place pins will be billed at the highest tier. Search [Autocomplete](https://developers.google.com/maps/documentation/places/web-service/place-autocomplete) also charges per keystroke by default, making naive integration expensive.

### ③ Sequential Latency from Real-Time Single-Item Lookups

If the database only stores `place_id`, opening a 4-day itinerary requires fetching details for roughly 15 places in real time from Google's servers. A naive sequential implementation incurs $15 \times 200\text{ms} \approx 3\text{ seconds}$ or more of waiting time, while occupying server threads throughout the external network calls.

### ④ `place_id` Expiration and Lifecycle Management

Even though `place_id` is allowed to be stored permanently, a place closing down or map records being merged can turn an existing ID into `NOT_FOUND` or `INVALID_REQUEST`. Because the [Place ID guide](https://developers.google.com/maps/documentation/places/web-service/place-id) also recommends refreshing IDs older than 12 months, we needed a strategy to recover when stored IDs go stale.

## 3. Hybrid Architecture Design Direction

To address each of these four constraints 1:1, I am designing a hybrid approach that stays compliant with the terms while keeping latency and API costs under control.

### ① Ownership-Based Schema Separation: Domain Data vs. External Reference Data

Instead of putting place names or ratings into our database, the table stores only the permanently permitted `place_id` alongside **domain metadata defined by our own service (`region_code`, `theme_tags`, etc.)**. Coordinates needed for route calculations are paired with `coord_cached_at` so a scheduled batch clears them after 30 days.

```sql
CREATE TABLE places (
    place_id VARCHAR(128) PRIMARY KEY,          -- Permanent storage permitted
    region_code VARCHAR(32) NOT NULL,           -- Internal domain metadata (OSAKA, KYOTO, etc.)
    theme_tags TEXT[] NOT NULL DEFAULT '{}',    -- Internally classified travel theme tags
    latitude DOUBLE PRECISION,                  -- Caching permitted up to 30 days
    longitude DOUBLE PRECISION,                 -- Caching permitted up to 30 days
    coord_cached_at TIMESTAMP WITH TIME ZONE    -- Timestamp for 30-day expiration check
);
```

With this separation, itinerary generation and route optimization run entirely inside our own database without external API calls. Only when rendering the finalized `place_id` list on screen do we hydrate the view with data from the Google API.

### ② `X-Goog-FieldMask` Tiering and Session Token Bundling

To prevent developers from accidentally mixing expensive fields into lightweight requests, I am considering enforcing request field masks per UI context through a three-tier `Enum`:

```java
public enum PlaceViewProfile {
    MAP_PIN("id,displayName,location"), // Map pin rendering (Basic/Pro)
    TIMELINE_CARD("id,displayName,location,rating,regularOpeningHours,photos"), // Itinerary card view (Enterprise)
    DETAIL_MODAL("id,displayName,rating,reviews,regularOpeningHours,editorialSummary"); // Detail modal view (Atmosphere)

    private final String fieldMask;
    // Constructor and getter omitted
}
```

For search autocomplete, applying [Session Tokens](https://developers.google.com/maps/documentation/places/web-service/using-session-tokens) bundles all keystroke requests from search start until final place selection into a single session charge.

### ③ Short-TTL Cache Filtering and Asynchronous Parallel Fan-out

When 2–4 companions open the same shared itinerary link simultaneously, we should avoid calling Google for the same 15 places multiple times. Placing a short-TTL cache (Caffeine or Redis) in front lets us look up only the cache-missed `place_id` entries via asynchronous parallel requests (Fan-out), reducing total wait time from the sum of 15 calls ($\sum T_i$) down to roughly **the latency of the slowest single call ($\max(T_i)$)**.

```mermaid
sequenceDiagram
    participant Client as Client
    participant API as Travel Maker WAS
    participant Cache as Short-TTL Cache
    participant Google as Google Places API

    Client->>API: Fetch itinerary details (15 place_ids)
    API->>Cache: Batch lookup (10 hits / 5 misses)
    par Async parallel requests for 5 misses only
        API->>Google: GET /v1/places/{id} (X-Goog-FieldMask)
    end
    Google-->>API: Receive responses (latency bounded by slowest single call)
    API-->>Client: Return merged response for 15 places
```

### ④ Lifecycle Management Using the Free (`$0`) ID Refresh Spec

According to the [official spec](https://developers.google.com/maps/documentation/places/web-service/place-id#refresh-id), calling Place Details with `X-Goog-FieldMask` set solely to `id` falls under the **ID Refresh SKU and costs \$0**.

```http
GET https://places.googleapis.com/v1/places/ChIJN1t_tDeuEmsRUsoyG83frY4
X-Goog-Api-Key: YOUR_API_KEY
X-Goog-FieldMask: id
```

When an older `place_id` becomes invalid, we can use this zero-cost endpoint as a fallback mechanism to refresh and replace stored IDs.

## 4. Key Challenges to Validate During Implementation

Since this architecture is still at the design stage on paper, a few edge cases need validation as we move into code and testing:

- **Concurrent Expiration on Popular Places (Cache Stampede)**: Iconic landmarks like Osaka's Dotonbori appear across many itineraries at once. When their cache entry expires, simultaneous requests can spike, so we will need request coalescing for identical `place_id` lookups.
- **Partial Failure Handling**: If one of the 15 parallel requests times out, the entire itinerary page should not crash with an error. We need a fallback path that degrades gracefully by rendering default placeholder text for only the failed item.

This started from a simple thought—"wouldn't it be easier to just save everything in our DB?"—but walking through the terms and billing structure clarified **exactly where to draw the boundary between our service data and external data**. Next, I plan to implement this architecture and validate realistic latency and cost metrics through testing.

## References

- [Google Maps Platform - Policies and Attributions for Places API (Section 3.2.3)](https://developers.google.com/maps/documentation/places/web-service/policies)
- [Places API (New) - Place IDs & Refreshing Stored Place IDs](https://developers.google.com/maps/documentation/places/web-service/place-id)
- [Places API (New) - Usage and Billing (FieldMask & SKU Tiers)](https://developers.google.com/maps/documentation/places/web-service/usage-and-billing)
- [Places API (New) - Using Session Tokens in Autocomplete](https://developers.google.com/maps/documentation/places/web-service/using-session-tokens)
