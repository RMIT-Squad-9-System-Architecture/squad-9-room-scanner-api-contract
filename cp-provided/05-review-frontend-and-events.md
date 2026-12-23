# Reviews for the CP frontend and review events (provided by CP)

Status: **Provided** by CP, API contract 2.0.0, review-service.

Owner: **review-service** (Ngoc Duong Bao, `ngocbduong`).

This document is the review-service part of API contract 2.0.0 for Milestone 2. It covers:

- the CP frontend endpoints that review-service serves under `/api/review/**` (section 3);
- the final list of the 18 preset feedback options (section 4);
- the two CP-internal Kafka topics that review-service publishes, `cp.review.created` and `cp.review.archived` (section 5);
- the partner APIs and topics that review-service answers or calls, which stay as in 1.0.0 (section 6).

The partner APIs for PP (CP-API-01 to CP-API-03) stay in [01-ratings-reviews.md](01-ratings-reviews.md). Their shapes do not change in 2.0.0.

## 1. Conventions and authentication

These are CP frontend endpoints, not partner endpoints. Paths are relative to `{CP_GATEWAY_URL}`, and the API Gateway routes `/api/review/**` to review-service. They do not use the partner headers `X-Partner-Id` and `X-Api-Key`.

- The customer is identified by the access token in the `cp_access` cookie. review-service reads `accountId` and `displayName` from its claims. A request body never carries the customer's ID.
- Endpoints marked **Customer** need a signed-in customer; the API Gateway refuses them without a session. Only the four provider-page reads (3.8 to 3.11) are **Public** and answer guests too (sdd note 13 section 2.2, T35 section 6).
- Field formats, the error object and the Kafka envelope are those of [00-conventions.md](../00-conventions.md), sections 4, 6 and 8.

## 2. Endpoint summary

| Method | Path | Access | Purpose | Requirements | Status in Milestone 2 |
|---|---|---|---|---|---|
| `GET` | `/api/review/eligibility?providerId=` | Customer | Show or hide "Write a review" | CP-RATING-S01 | T117 (cps-customer-portal-code#8) |
| `GET` | `/api/review/preset-options` | Customer | The 18 preset options for the review form | CP-RATING-M02 | T117 (cps-customer-portal-code#8) |
| `POST` | `/api/review/reviews` | Customer | Create a review | CP-RATING-S01, S02, S03, M01, M02 | T117 (cps-customer-portal-code#8) |
| `PUT` | `/api/review/reviews/{reviewId}` | Customer | Edit the caller's own review | CP-RATING-S02 | T117 (cps-customer-portal-code#8) |
| `DELETE` | `/api/review/reviews/{reviewId}` | Customer | Archive the caller's own review | CP-RATING-S04 | T117 (cps-customer-portal-code#8) |
| `GET` | `/api/review/reviews/me` | Customer | The caller's reviews, newest first | CP-RATING-S02 | T117 (cps-customer-portal-code#8) |
| `GET` | `/api/review/reviews/{reviewId}` | Customer | One of the caller's reviews, so the edit page survives a reload (K69) | CP-RATING-S02 | T121 |
| `GET` | `/api/review/providers/{providerId}/rating-statistics` | Public | Statistics on CP's provider page | CP-RATING-M03 | T121 |
| `GET` | `/api/review/providers/{providerId}/reviews` | Public | Comments on CP's provider page, newest first | CP-RATING-M03 | T121 |
| `GET` | `/api/review/providers/{providerId}/combined-rating` | Public | One rating from the reviews of Squad 9 and Squad 10 | PMS-API-19 | T156 |
| `GET` | `/api/review/providers/{providerId}/partner-reviews` | Public | Reviews by customers of Squad 10, newest first | PMS-API-20 | T156 |

### Errors

Every error uses the error object of [00-conventions.md](../00-conventions.md) section 6. `details` is left out when it is empty.

| HTTP | Code | When | `details` | `retryable` |
|---|---|---|---|---|
| 400 | `INVALID_INPUT` | A required field is missing, or a value has the wrong type (for example a `reviewId` that is not a UUID, a missing `providerId` parameter or a wrong JSON type) | One entry per invalid field, only when a body field fails validation (for example a missing `overallScore`). Left out in the other cases | false |
| 400 | `INVALID_REVIEW` | The content breaks a review rule (section 3.3) | `rule`: one of the codes of section 3.3 | false |
| 401 | `UNAUTHENTICATED` | No valid session on a Customer endpoint | | false |
| 403 | `NOT_REVIEW_OWNER` | `GET`, `PUT` or `DELETE` on a review of another customer | | false |
| 404 | `REVIEW_NOT_FOUND` | Unknown `reviewId`, or a review already archived | | false |
| 404 | `PROVIDER_NOT_FOUND` | PP does not know the provider (PP-API-10 answers `PROVIDER_NOT_FOUND`) | | false |
| 409 | `REVIEW_EXISTS` | The caller already has an active review of this provider | `reviewId` (optional): the existing review, so the page can open "Edit your review". Left out when two creates run at the same time and the database refuses the second one; the page then reads the ID from 3.1 | false |
| 422 | `NOT_ELIGIBLE` | PP answers that the caller's stay at this provider has not started, or names no confirmed booking (CP-RATING-S01) | `eligibleFrom`: the first day a review is allowed, when PP knows it | false |
| 503 | `ELIGIBILITY_UNAVAILABLE` | PP did not answer the eligibility check, or answered with an error other than `PROVIDER_NOT_FOUND`. Nothing is saved | | true |
| 503 | `REVIEW_STORE_UNAVAILABLE` | The provider's shard or the review routing database does not answer | | true |
| 500 | `INTERNAL_ERROR` | Any other failure. The log keeps the cause; the response has none | | false |

```json
{
  "error": {
    "code": "REVIEW_EXISTS",
    "message": "You have already reviewed this provider.",
    "retryable": false,
    "details": { "reviewId": "5e2a8c4f-9b1d-4e7a-b3c6-8f0d2a5e9c17" }
  },
  "requestId": "7c1e9a52-0d6e-4c8b-a4a1-5d2f0b9e3c10"
}
```

## 3. Endpoints

### 3.1 `GET /api/review/eligibility?providerId=`: Customer, CP-RATING-S01

review-service first looks for the caller's active review of the provider. When there is one, it answers `eligible: false`, `eligibleFrom: null` and the `reviewId` without asking PP. Otherwise it asks PP with PP-API-10 (REST at Simplex and Medium, `rs.booking.eligibility.*` at Ultimo) and answers with `reviewId: null`.

The frontend checks `reviewId` first: when it is set, the page offers "Edit your review"; otherwise `eligible` decides whether "Write a review" is shown.

| Parameter | In | Type | Required | Rule |
|---|---|---|---|---|
| `providerId` | query | string (UUID) | yes | PP provider ID |

Response `Eligibility` (200)

| Field | Type | Rule |
|---|---|---|
| `providerId` | string (UUID) | As requested |
| `eligible` | boolean | True when the caller's stay at this provider has started (PP-API-10) and the caller has no active review of it. False when `reviewId` is set |
| `eligibleFrom` | date or null | The first day a review is allowed, when PP gives it. Null when `reviewId` is set |
| `reviewId` | string (UUID) or null | The caller's active review of this provider. When set, the page offers "Edit your review" instead of "Write a review" |

```json
{
  "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40",
  "eligible": true,
  "eligibleFrom": "2026-12-20",
  "reviewId": null
}
```

Errors: `INVALID_INPUT`, `UNAUTHENTICATED`, `PROVIDER_NOT_FOUND`, `ELIGIBILITY_UNAVAILABLE`, `REVIEW_STORE_UNAVAILABLE`.

### 3.2 `GET /api/review/preset-options`: Customer, CP-RATING-M02

Response `PresetOptions` (200): `items`, the 18 options of section 4, ordered by subcategory, then star group, then `sortOrder`.

| Field | Type | Rule |
|---|---|---|
| `items[].optionCode` | string | Stable code. The form sends it back in `selectedOptionCodes`. It is the same value as `optionId` in CP-API-01 and `selectedOptionIds` in CP-API-03 |
| `items[].subcategory` | RatingSubcategory | `SERVICE`, `FRIENDLINESS` or `ROOM` |
| `items[].starGroup` | StarGroup | `STARS_1_2`, `STARS_3` or `STARS_4_5` |
| `items[].label` | string | Text shown to the customer |

```json
{
  "items": [
    { "optionCode": "SERVICE_1_2_A", "subcategory": "SERVICE", "starGroup": "STARS_1_2", "label": "Requests were ignored" },
    { "optionCode": "SERVICE_1_2_B", "subcategory": "SERVICE", "starGroup": "STARS_1_2", "label": "Check-in took too long" }
  ]
}
```

The example shows two of the 18 items.

Errors: `UNAUTHENTICATED`, `REVIEW_STORE_UNAVAILABLE`.

### 3.3 `POST /api/review/reviews`: Customer, CP-RATING-S01 to S03, M01, M02

Creates a review after PP confirms that the caller's stay has started. review-service saves the review only after PP answers. With the review it saves the caller's `displayName` as `reviewerName` for CP-API-03 (`"Anonymous"` when the profile has none).

Request `CreateReview`

| Field | Type | Required | Rule |
|---|---|---|---|
| `providerId` | string (UUID) | yes | PP provider ID |
| `overallScore` | integer | yes | 1 to 5, entered on its own (CP-RATING-S02) |
| `serviceScore` | integer or null | no | 1 to 5 when given (CP-RATING-M01) |
| `friendlinessScore` | integer or null | no | 1 to 5 when given |
| `roomScore` | integer or null | no | 1 to 5 when given |
| `selectedOptionCodes` | array of string | no | Codes of section 4. Each code must match the star group of its subcategory's score, at most two per subcategory, each once (CP-RATING-M02) |
| `comment` | string or null | no | At most 1,000 words (CP-RATING-S03) and 10,000 characters |

```json
{
  "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40",
  "overallScore": 5,
  "serviceScore": 5,
  "friendlinessScore": 5,
  "roomScore": 4,
  "selectedOptionCodes": ["SERVICE_4_5_A", "ROOM_4_5_B"],
  "comment": "Great stay. Clean rooms, friendly staff and a convenient location by the river."
}
```

Response `Review` (201, with `Location: /api/review/reviews/{reviewId}`)

| Field | Type | Rule |
|---|---|---|
| `reviewId` | string (UUID) | |
| `providerId` | string (UUID) | |
| `overallScore` | integer | 1 to 5 |
| `serviceScore`, `friendlinessScore`, `roomScore` | integer or null | 1 to 5, null when not given |
| `selectedOptionCodes` | array of string | |
| `comment` | string or null | |
| `createdAt`, `updatedAt` | timestamp | |

```json
{
  "reviewId": "5e2a8c4f-9b1d-4e7a-b3c6-8f0d2a5e9c17",
  "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40",
  "overallScore": 5,
  "serviceScore": 5,
  "friendlinessScore": 5,
  "roomScore": 4,
  "selectedOptionCodes": ["SERVICE_4_5_A", "ROOM_4_5_B"],
  "comment": "Great stay. Clean rooms, friendly staff and a convenient location by the river.",
  "createdAt": "2026-12-25T10:12:00Z",
  "updatedAt": "2026-12-25T10:12:00Z"
}
```

`INVALID_REVIEW` rules (`details.rule`)

| Rule | When |
|---|---|
| `OVERALL_SCORE_OUT_OF_RANGE` | `overallScore` is not 1 to 5 |
| `SUBCATEGORY_SCORE_OUT_OF_RANGE` | A subcategory score is given and is not 1 to 5 |
| `COMMENT_TOO_LONG` | The comment has more than 1,000 words or 10,000 characters |
| `UNKNOWN_PRESET_OPTION` | A code is not one of section 4 |
| `DUPLICATE_PRESET_OPTION` | A code is sent twice |
| `PRESET_OPTION_MISMATCH` | A code belongs to a subcategory without a score, or to another star group than the score |
| `TOO_MANY_PRESET_OPTIONS` | More than two codes for one subcategory |

Errors: `INVALID_INPUT`, `INVALID_REVIEW`, `UNAUTHENTICATED`, `PROVIDER_NOT_FOUND`, `REVIEW_EXISTS`, `NOT_ELIGIBLE`, `ELIGIBILITY_UNAVAILABLE`, `REVIEW_STORE_UNAVAILABLE`.

Effect: `cp.review.created` is written to the outbox in the same transaction (section 5.1).

### 3.4 `PUT /api/review/reviews/{reviewId}`: Customer, CP-RATING-S02

Replaces the whole content of the caller's own review. The request is `CreateReview` without `providerId`. The response is `Review` (200) with a new `updatedAt`. The same `INVALID_REVIEW` rules apply. PP is not asked again.

Errors: `INVALID_INPUT`, `INVALID_REVIEW`, `UNAUTHENTICATED`, `NOT_REVIEW_OWNER`, `REVIEW_NOT_FOUND`, `REVIEW_STORE_UNAVAILABLE`.

### 3.5 `DELETE /api/review/reviews/{reviewId}`: Customer, CP-RATING-S04

Moves the caller's own review to the archive of its shard in one transaction, keeping its `reviewId`. The review leaves every statistic and list at once. Response: 204, no body.

Errors: `INVALID_INPUT`, `UNAUTHENTICATED`, `NOT_REVIEW_OWNER`, `REVIEW_NOT_FOUND`, `REVIEW_STORE_UNAVAILABLE`.

Effect: `cp.review.archived` is written to the outbox in the same transaction (section 5.2).

### 3.6 `GET /api/review/reviews/me`: Customer, CP-RATING-S02

Response `MyReviews` (200): `items`, an array of `Review` (section 3.3), newest first. The provider's name is not stored with the review: the My Reviews page reads it from `GET /api/search/providers/{providerId}`, so a renamed provider shows its current name.

```json
{
  "items": [
    {
      "reviewId": "5e2a8c4f-9b1d-4e7a-b3c6-8f0d2a5e9c17",
      "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40",
      "overallScore": 5,
      "serviceScore": 5,
      "friendlinessScore": 5,
      "roomScore": 4,
      "selectedOptionCodes": ["SERVICE_4_5_A", "ROOM_4_5_B"],
      "comment": "Great stay. Clean rooms, friendly staff and a convenient location by the river.",
      "createdAt": "2026-12-25T10:12:00Z",
      "updatedAt": "2026-12-25T10:12:00Z"
    }
  ]
}
```

Errors: `UNAUTHENTICATED`, `REVIEW_STORE_UNAVAILABLE`.

### 3.7 `GET /api/review/reviews/{reviewId}`: Customer, CP-RATING-S02

One of the caller's own active reviews, for the edit page (K69). With it the edit page loads the review again after a reload, instead of returning to My Reviews. Built in T121.

| Parameter | In | Type | Required | Rule |
|---|---|---|---|---|
| `reviewId` | path | string (UUID) | yes | |

Response: `Review` (200), the shape of 3.3.

Errors: `INVALID_INPUT`, `UNAUTHENTICATED`, `NOT_REVIEW_OWNER`, `REVIEW_NOT_FOUND`, `REVIEW_STORE_UNAVAILABLE`.

### 3.8 `GET /api/review/providers/{providerId}/rating-statistics`: Public, CP-RATING-M03

Same parameters, response `RatingStatistics` and errors as CP-API-01 in [01-ratings-reviews.md](01-ratings-reviews.md), and the same calculation rules. CP's provider page and PP read one result, so the two portals cannot show different numbers.

### 3.9 `GET /api/review/providers/{providerId}/reviews`: Public, CP-RATING-M03

Same parameters (`limit`, `cursor`), response `ReviewPage` and errors as CP-API-03 in [01-ratings-reviews.md](01-ratings-reviews.md). `reviewerName` is the only information about the reviewer; the email and phone number are never sent.

### 3.10 `GET /api/review/providers/{providerId}/combined-rating`: Public, PMS-API-19

The rating of a provider from the reviews of our own customers and of Squad 10's customers. review-service asks the PMS with PMS-API-19 and combines the rows by the rule of the PMS contract, part 5, section 3.4. The page loads it apart from 3.8, so it never waits for the other squad to show our own statistics.

Response (200):

| Field | Type | Rule |
|---|---|---|
| `providerId` | string (UUID) | |
| `overallAverage` | number or null | One decimal, rounded half up. Null when no review was counted |
| `reviewCount` | integer | Sum of the reviews that were counted |
| `asOf` | timestamp | The oldest time of the summaries in it |
| `partnerRatings` | array | The summary of each partner squad in this rating: `partnerSquadCode`, `overallAverage` (number or null), `reviewCount`, `asOf`. Empty for a provider that is not shared |
| `missingSources` | array of string | Squad codes whose ratings are not available now. They never count as zero reviews |

```json
{
  "providerId": "6b1e4d8a-2c9f-4a57-8e30-d5f7a0c3b924",
  "overallAverage": 4.3,
  "reviewCount": 25,
  "asOf": "2026-12-28T09:26:00Z",
  "partnerRatings": [
    { "partnerSquadCode": "SQUAD-10", "overallAverage": 4.8, "reviewCount": 5, "asOf": "2026-12-28T09:26:00Z" }
  ],
  "missingSources": []
}
```

When the PMS does not answer within 10 seconds, or answers `RATING_UNAVAILABLE` (PMS contract, part 5, section 10), the response is still 200, with our own rating and `SQUAD-10` in `missingSources`. When `reviewCount` is then 0, the page says that some ratings are not available, not "No reviews yet" (part 5, section 3.3).

Errors: `INVALID_INPUT`, `REVIEW_STORE_UNAVAILABLE`.

### 3.11 `GET /api/review/providers/{providerId}/partner-reviews`: Public, PMS-API-20

Reviews that Squad 10's customers wrote. review-service asks the PMS for each page and stores none.

| Parameter | In | Type | Required | Rule |
|---|---|---|---|---|
| `providerId` | path | string (UUID) | yes | |
| `limit` | query | integer | no | 1 to 10, default 10 |
| `cursor` | query | string | no | `nextCursor` of the previous page |

Response: `PublicReviewPage` (200), the payload of the PMS contract, part 5, section 6. It has `presetFeedback` (`subcategory` and `label`) instead of `selectedOptionIds`, because Squad 10 has its own options. The page shows comments and labels as plain text.

Errors: `INVALID_INPUT`, `INVALID_CURSOR`, `PROVIDER_NOT_FOUND` (404, the provider is not shared) and `RATING_SOURCE_UNAVAILABLE` (503, `retryable` true: the PMS or Squad 10 did not answer, or the PMS answered `RATING_UNAVAILABLE`).

## 4. Preset feedback options (final list)

This is the final list that CP-API-01 promised for Milestone 2. Each subcategory has two options per star group (CP-RATING-M02). The two labels of `SERVICE_4_5` come from the Customer Portal SRS.

| `optionCode` | Subcategory | Star group | Label |
|---|---|---|---|
| `SERVICE_1_2_A` | `SERVICE` | `STARS_1_2` | Requests were ignored |
| `SERVICE_1_2_B` | `SERVICE` | `STARS_1_2` | Check-in took too long |
| `SERVICE_3_A` | `SERVICE` | `STARS_3` | Service was acceptable |
| `SERVICE_3_B` | `SERVICE` | `STARS_3` | Staff were slow at busy times |
| `SERVICE_4_5_A` | `SERVICE` | `STARS_4_5` | The food is delicious |
| `SERVICE_4_5_B` | `SERVICE` | `STARS_4_5` | The services are highly convenient and efficient |
| `FRIENDLINESS_1_2_A` | `FRIENDLINESS` | `STARS_1_2` | Staff were rude |
| `FRIENDLINESS_1_2_B` | `FRIENDLINESS` | `STARS_1_2` | Staff did not help when asked |
| `FRIENDLINESS_3_A` | `FRIENDLINESS` | `STARS_3` | Staff were polite but distant |
| `FRIENDLINESS_3_B` | `FRIENDLINESS` | `STARS_3` | Staff were friendly only some of the time |
| `FRIENDLINESS_4_5_A` | `FRIENDLINESS` | `STARS_4_5` | Staff were warm and welcoming |
| `FRIENDLINESS_4_5_B` | `FRIENDLINESS` | `STARS_4_5` | Staff went out of their way to help |
| `ROOM_1_2_A` | `ROOM` | `STARS_1_2` | The room was dirty |
| `ROOM_1_2_B` | `ROOM` | `STARS_1_2` | The room was noisy |
| `ROOM_3_A` | `ROOM` | `STARS_3` | The room was clean but basic |
| `ROOM_3_B` | `ROOM` | `STARS_3` | The room was smaller than shown |
| `ROOM_4_5_A` | `ROOM` | `STARS_4_5` | The room was spotless |
| `ROOM_4_5_B` | `ROOM` | `STARS_4_5` | The room was quiet and comfortable |

A code never changes meaning. A new option gets a new code, so reviews that selected an old code keep their meaning.

## 5. CP-internal Kafka topics

review-service writes both events to its outbox in the transaction of the change, and the relay of `libs/shared-kafka` sends them afterwards. order-service consumes them and keeps its copy of "which customer has reviewed which provider" for the three booking groups (CP-BOOK-S02). Under rule 8.4 of the conventions, order-service creates both topics, with 3 partitions.

| Topic | Producer | Consumer | Created by | Key | Payload type | Version |
|---|---|---|---|---|---|---|
| `cp.review.created` | review-service | order-service | order-service | `customerId` | `ReviewCreated` | 1 |
| `cp.review.archived` | review-service | order-service | order-service | `customerId` | `ReviewArchived` | 1 |

The key `customerId` keeps the events of one customer in order. They are one-way events: no `replyTo`, `attempt` or `status`. `correlationId` is a new ID for each event (conventions 8.2). Delivery is at least once: the relay sends an event again with the same `messageId`, and CP consumers drop a repeated `messageId` (`IdempotentConsumer` and `ProcessedMessages` of `libs/shared-kafka`).

### 5.1 `cp.review.created`

| Field | Type | Rule |
|---|---|---|
| `reviewId` | string (UUID) | |
| `customerId` | string (UUID) | CP account ID of the reviewer |
| `providerId` | string (UUID) | |
| `bookingId` | string (UUID) | The confirmed booking that PP-API-10 named as evidence. Never null: without one, create answers `NOT_ELIGIBLE` |

```json
{
  "messageId": "3d8f1a6c-2e4b-4f7a-9c0d-5b6e8a1f2c93",
  "correlationId": "6b1d4f8a-3c7e-4a2b-9d5f-0e8c2a6b4d71",
  "type": "ReviewCreated",
  "version": 1,
  "source": "CP",
  "sentAt": "2026-12-25T10:12:01Z",
  "payload": {
    "reviewId": "5e2a8c4f-9b1d-4e7a-b3c6-8f0d2a5e9c17",
    "customerId": "8c3b1e7a-6d2f-4a9b-b5e0-1f7c4d9a2e68",
    "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40",
    "bookingId": "a4f9c2e1-7b3d-4e8a-9f6c-0d2b5e8a1c37"
  }
}
```

### 5.2 `cp.review.archived`

| Field | Type | Rule |
|---|---|---|
| `reviewId` | string (UUID) | |
| `customerId` | string (UUID) | |
| `providerId` | string (UUID) | |

```json
{
  "messageId": "9a2c5e8f-1b4d-4c7a-8e3f-6d0b9a2c5e17",
  "correlationId": "2f7a9c1e-8d4b-4e6a-a3c5-7b0d1e9f4a28",
  "type": "ReviewArchived",
  "version": 1,
  "source": "CP",
  "sentAt": "2026-12-27T09:00:00Z",
  "payload": {
    "reviewId": "5e2a8c4f-9b1d-4e7a-b3c6-8f0d2a5e9c17",
    "customerId": "8c3b1e7a-6d2f-4a9b-b5e0-1f7c4d9a2e68",
    "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40"
  }
}
```

## 6. Partner APIs and topics of review-service (unchanged from 1.0.0)

| API | Direction | REST (Simplex, Medium) | Kafka (Ultimo) | Defined in |
|---|---|---|---|---|
| CP-API-01 Rating statistics | PP calls CP | `GET {CP}/providers/{providerId}/rating-statistics` | `rs.rating.statistics.request` and `.response` | [01-ratings-reviews.md](01-ratings-reviews.md) |
| CP-API-02 Rating summaries | PP calls CP | `GET {CP}/rating-summaries` | `rs.rating.summaries.request` and `.response` | [01-ratings-reviews.md](01-ratings-reviews.md) |
| CP-API-03 Reviews of one provider | PP calls CP | `GET {CP}/providers/{providerId}/reviews` | `rs.rating.reviews.request` and `.response` | [01-ratings-reviews.md](01-ratings-reviews.md) |
| PP-API-10 Review eligibility | CP calls PP | `GET {PP}/customers/{customerId}/review-eligibility` | `rs.booking.eligibility.request` and `.response` | [../pp-provided/02-booking-payment.md](../pp-provided/02-booking-payment.md) |

## 7. Changes from 1.0.0

| Change | Where |
|---|---|
| Added the CP frontend endpoints of review-service under `/api/review/**`, with fields, errors and examples | Section 3 |
| Added `GET /api/review/reviews/{reviewId}` for the edit page (K69) | 3.7 |
| Added the two reads of Squad 10's ratings and reviews for the provider page (T156) | 3.10, 3.11 |
| Published the final list of the 18 preset options, which CP-API-01 announced for Milestone 2 | Section 4; note in CP-API-01 |
| Added the CP-internal topics `cp.review.created` and `cp.review.archived` (K52, K54) | Section 5 |
| CP-API-01 to CP-API-03 can answer `503 REVIEW_STORE_UNAVAILABLE` with `retryable` true when a shard does not answer, and `400 INVALID_INPUT` for a missing or invalid parameter or payload field. CP-API-03 answers `400 INVALID_CURSOR` for a cursor CP did not issue. 1.0.0 listed no error for CP-API-03. Shapes and the other errors are unchanged | [01-ratings-reviews.md](01-ratings-reviews.md) |

## 8. Requirement coverage

| Requirement | Covered by |
|---|---|
| CP-RATING-S01 Only a customer whose stay has started may review | 3.1, 3.3 (`NOT_ELIGIBLE`), PP-API-10 |
| CP-RATING-S02 Overall score, own review editable | 3.3, 3.4, 3.6, 3.7 |
| CP-RATING-S03 Comment up to 1,000 words | 3.3 (`COMMENT_TOO_LONG`) |
| CP-RATING-S04 Deleted reviews archived | 3.5, 5.2 |
| CP-RATING-M01 Subcategory scores | 3.3 |
| CP-RATING-M02 Preset options per star group | 3.2, 3.3, 4 |
| CP-RATING-M03 Rating data for both portals | 3.8, 3.9, CP-API-01 to CP-API-03 |
| CP-BOOK-S02 Booking groups know which stays were reviewed | 5 |
