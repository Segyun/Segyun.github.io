---
title: "Google Maps API 약관과 과금 제약을 고려한 장소 데이터 하이브리드 아키텍처 설계"
description: "Google Maps Platform의 영구 저장 제한 약관과 Places API (New) 과금·지연 시간 제약을 해결하기 위한 하이브리드 장소 데이터 아키텍처 설계 과정을 정리합니다."
pubDate: 2026-11-18
draft: false
thumbnail: "./thumbnail.png"
---

![[thumbnail.png]]

## 1. 초기 설계: 정적 데이터 적재 기반의 단순 모델

**트래블 메이커**(Travel Maker)는 2\~4인 동행자의 여행 조건을 조율해 일본(오사카·교토·도쿄) 맞춤 여행 타임라인을 만들어 주는 서비스입니다. 3박 4일 일정 하나를 만들거나 열람할 때마다 최소 12\~20개의 현지 장소 데이터(좌표, 평점, 영업시간, 사진, 리뷰 요약 등)를 함께 보여줘야 합니다.

그래서 처음 구조를 잡을 때는 아주 단순하게 생각했습니다.

> "오사카 주요 관광지와 맛집 데이터를 Google Maps API로 한 번 긁어와서 우리 PostgreSQL에 다 저장해 두고 쓰면, 조회 속도도 빠르고 API 비용도 안 들지 않을까요?"

실제로 많은 프로젝트에서 흔히 떠올리는 방식이기도 합니다. 외부 API 호출은 초기 데이터를 적재할 때만 쓰고, 서비스 운영 중에는 우리 DB에서 바로 꺼내 쓰면 깔끔하게 끝날 것 같았습니다.

## 2. 아키텍처 전환을 요구한 4가지 제약 사항

본격적으로 구현에 들어가기 전에 [Google Maps Platform 약관](https://developers.google.com/maps/documentation/places/web-service/policies)과 [Places API (New) 과금 체계](https://developers.google.com/maps/documentation/places/web-service/usage-and-billing)를 확인해 보니, 원래 설계대로 가면 서비스 운영 자체가 어려워지는 네 가지 벽에 부딪혔습니다.

### ① Google Maps Platform 약관상의 영구 저장 제한 (No Caching)

[Google Maps Platform 정책 문서(Section 3.2.3)](https://developers.google.com/maps/documentation/places/web-service/policies)에 따르면 장소명(`displayName`), 주소, 평점(`rating`), 사진(`photos`), 리뷰(`reviews`) 같은 데이터는 자체 DB에 영구 저장하거나 인덱싱할 수 없습니다. 예외적으로 허용되는 것은 딱 두 가지뿐입니다.

- **[Place ID(`place_id`)](https://developers.google.com/maps/documentation/places/web-service/place-id)**: 장소를 식별하는 고유 문자열이라 영구 저장이 가능합니다.
- **위경도 좌표(`latitude`, `longitude`)**: 최대 **30일** 동안만 임시 캐싱이 허용됩니다.

장소 이름조차 DB에 저장할 수 없다면, 일정을 짤 때 지역 필터링이나 동선 계산을 대체 어떻게 처리해야 할지 막막해졌습니다.

### ② 최고 등급 필드가 요청 단가를 결정하는 SKU 과금 구조

[Places API (New)](https://developers.google.com/maps/documentation/places/web-service/usage-and-billing)는 요청 헤더(`X-Goog-FieldMask`)에 담은 필드 가운데 **가장 높은 등급(Essentials → Pro → Enterprise → Enterprise + Atmosphere)** 하나를 기준으로 전체 요금을 매깁니다. 첫 유료 구간 기준 1,000건당 단가가 Essentials는 \$5, Pro는 \$17, Enterprise는 \$20, Enterprise + Atmosphere는 \$25까지 올라갑니다([가격표 참고](https://www.anygen.io/showcase/google-places-api-cost/index.html)).

편하자고 공통 DTO를 만들어서 `rating`(Enterprise)이나 `reviews`(Atmosphere)까지 한꺼번에 받아오면, 지도에 핀만 찍으면 되는 목록 화면에서도 매번 최고 등급 요금이 청구됩니다. 검색 자동완성([Autocomplete](https://developers.google.com/maps/documentation/places/web-service/place-autocomplete)) 역시 글자를 입력할 때마다 건당 과금되는 구조라 그대로 쓰기 부담스러웠습니다.

### ③ 실시간 단건 조회로 인한 순차 호출 지연 (Latency)

DB에 `place_id`만 저장해 두면, 사용자가 3박 4일 일정을 열 때마다 약 15개 장소의 상세 정보를 Google 서버에서 실시간으로 받아와야 합니다. 이를 단순 순차 호출로 구현하면 $15 \times 200\text{ms} \approx 3\text{초}$ 이상의 대기 시간이 발생하고, 외부 응답을 기다리는 동안 서버 스레드도 함께 점유됩니다.

### ④ `place_id` 유효성 만료 및 갱신 관리

영구 저장이 허용된 `place_id`라도 상점이 폐업하거나 지도 데이터가 병합되면 `NOT_FOUND`나 `INVALID_REQUEST`로 바뀔 수 있습니다. [Place ID 가이드](https://developers.google.com/maps/documentation/places/web-service/place-id)에서도 12개월이 지난 ID는 갱신을 권장하는 만큼, 저장해 둔 ID가 깨졌을 때 복구할 방법도 필요했습니다.

## 3. 하이브리드 아키텍처 설계 방향

앞서 정리한 네 가지 제약에 맞춰, 약관을 지키면서도 비용과 속도를 챙길 수 있는 대안을 1:1로 조합해 보고 있습니다.

### ① 소유권 기반 스키마 분리: 도메인 데이터와 외부 참조 데이터의 이원화

DB 테이블에 장소 이름이나 평점을 넣는 대신, 영구 저장이 허용되는 `place_id`와 **우리 서비스가 자체적으로 정의한 메타데이터**(`region_code`, `theme_tags` 등)만 저장하는 방향입니다. 동선 계산에 꼭 필요한 위경도 좌표는 `coord_cached_at`을 함께 두어 30일이 지나면 배치로 비우도록 설계하려 합니다.

```sql
CREATE TABLE places (
    place_id VARCHAR(128) PRIMARY KEY,          -- 영구 저장 허용
    region_code VARCHAR(32) NOT NULL,           -- 자체 도메인 메타데이터 (OSAKA, KYOTO 등)
    theme_tags TEXT[] NOT NULL DEFAULT '{}',    -- 자체 분류 여행 테마 태그
    latitude DOUBLE PRECISION,                  -- 최대 30일 캐싱 허용
    longitude DOUBLE PRECISION,                 -- 최대 30일 캐싱 허용
    coord_cached_at TIMESTAMP WITH TIME ZONE    -- 30일 만료 검증용 타임스탬프
);
```

이렇게 나누면 일정 생성이나 동선 계산은 외부 API를 부르지 않고 우리 DB 안에서 끝내고, 최종 확정된 `place_id`에 대해서만 화면에 보여줄 때 Google API로 데이터를 채워 넣을 수 있을 거라 보고 있습니다.

### ② `X-Goog-FieldMask` 티어링 및 Session Token 번들링

개발자가 실수로 비싼 필드를 섞어 부르지 않도록, 화면 맥락에 따라 요청 필드를 3단계 `Enum`으로 강제하는 방법을 고민 중입니다.

```java
public enum PlaceViewProfile {
    MAP_PIN("id,displayName,location"), // 지도 핀 렌더링용 (Basic/Pro)
    TIMELINE_CARD("id,displayName,location,rating,regularOpeningHours,photos"), // 일정 카드용 (Enterprise)
    DETAIL_MODAL("id,displayName,rating,reviews,regularOpeningHours,editorialSummary"); // 상세 클릭용 (Atmosphere)

    private final String fieldMask;
    // 생성자 및 getter 생략
}
```

여기에 검색창 자동완성은 [Session Token](https://developers.google.com/maps/documentation/places/web-service/using-session-tokens)을 적용해, 사용자가 검색을 시작해서 장소를 최종 선택할 때까지의 요청을 하나의 세션 요금으로 묶는 쪽으로 가닥을 잡았습니다.

### ③ 단기 TTL 캐시 필터링과 비동기 병렬 Fan-out

동행자 2~4명이 같은 일정 링크를 동시에 열었을 때 똑같은 15개 장소를 중복 호출하지 않도록, 앞단에 짧은 TTL을 가진 단기 캐시(Caffeine 또는 Redis)를 두려고 합니다. 캐시에 없는 `place_id`만 골라내어 비동기 병렬 요청(Fan-out)으로 한꺼번에 받아오면, 전체 대기 시간도 '15개 합산 시간($\sum T_i$)'에서 '**가장 느린 1건의 응답 시간($\max(T_i)$)**' 수준으로 줄어들 것으로 기대합니다.

```mermaid
sequenceDiagram
    participant Client as 클라이언트
    participant API as Travel Maker WAS
    participant Cache as 단기 캐시 (Short TTL)
    participant Google as Google Places API

    Client->>API: 일정 상세 조회 (15개 place_id)
    API->>Cache: 일괄 조회 (Hit 10개 / Miss 5개)
    par Miss 5개만 비동기 병렬 요청
        API->>Google: GET /v1/places/{id} (X-Goog-FieldMask)
    end
    Google-->>API: 응답 수신 (가장 느린 1건 시간만큼 소요)
    API-->>Client: 15개 장소 병합 응답 반환
```

### ④ 무과금(`$0`) ID Refresh 스펙을 활용한 수명주기 관리

Place Details 요청 시 `X-Goog-FieldMask`를 `id` 하나로만 지정하면 **ID Refresh SKU가 적용되어 무료(\$0)로 호출**할 수 있다는 [공식 스펙](https://developers.google.com/maps/documentation/places/web-service/place-id#refresh-id)을 찾았습니다.

```http
GET https://places.googleapis.com/v1/places/ChIJN1t_tDeuEmsRUsoyG83frY4
X-Goog-Api-Key: YOUR_API_KEY
X-Goog-FieldMask: id
```

나중에 오래된 `place_id`가 유효하지 않게 될 때, 이 무과금 요청을 폴백으로 활용해 최신 ID로 교체하는 방식을 붙여볼 생각입니다.

## 4. 구현 단계에서 검증할 주요 과제

아직 문서 위에서 그린 설계라, 실제로 코드를 짜면서 몇 가지 예외 상황은 더 검증해 봐야 합니다.

- **인기 장소 동시 만료(Cache Stampede)**: 오사카 '도톤보리'처럼 많은 일정에 공통으로 들어가는 장소는 캐시가 만료되는 순간 요청이 몰릴 수 있어, 같은 `place_id` 조회를 하나로 합치는 처리가 필요할 것 같습니다.
- **부분 실패 대응**: 15개 장소를 병렬로 부르다 1건이 타임아웃 나더라도 일정 화면 전체가 에러로 깨지지 않게, 실패한 장소만 기본 문구로 내려주는 폴백 처리를 함께 고민하고 있습니다.

처음에는 "그냥 DB에 다 저장해 두고 쓰면 편할 텐데"라는 생각에서 출발했지만, 약관과 과금 구조를 하나씩 따져보면서 오히려 **우리 서비스의 데이터와 외부 데이터를 어디서 나눌지** 명확하게 정리할 수 있었습니다. 이제 이 설계를 바탕으로 실제 구현과 테스트를 진행해 보면서 현실적인 수치들을 채워나갈 계획입니다.

## 참고 문서

- [Google Maps Platform - Policies and Attributions for Places API (Section 3.2.3)](https://developers.google.com/maps/documentation/places/web-service/policies)
- [Places API (New) - Place IDs & Refreshing Stored Place IDs](https://developers.google.com/maps/documentation/places/web-service/place-id)
- [Places API (New) - Usage and Billing (FieldMask & SKU Tiers)](https://developers.google.com/maps/documentation/places/web-service/usage-and-billing)
- [Places API (New) - Using Session Tokens in Autocomplete](https://developers.google.com/maps/documentation/places/web-service/using-session-tokens)
