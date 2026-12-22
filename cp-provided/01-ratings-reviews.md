# Ratings and reviews (provided by CP)

Status: **Provided** by CP.

CP owns reviews and calculates every rating statistic. A review is about an accommodation provider as a whole, not about a room; Room is only a rating subcategory (CP section 2.6, PP section 2.7). PP shows CP's results and must not recalculate them (PP-RATING-S01, PP-RATING-M01). Statistics are returned on request, and nothing is pushed when a review changes (PP-RATING-U02).

| ID | API | REST (Simplex, Medium) | Kafka (Ultimo) | CP owner | Requirements |
|---|---|---|---|---|---|
| CP-API-01 | Rating statistics of one provider | `GET {CP}/providers/{providerId}/rating-statistics` | `rs.rating.statistics.request` and `.response` | review-service | CP-RATING-M03, CP-RATING-U01, PP-RATING-S01, PP-RATING-M01, PP-RATING-U01 |
| CP-API-02 | Rating summaries of many providers | `GET {CP}/rating-summaries` | `rs.rating.summaries.request` and `.response` | review-service | PP-SEARCH-S02, PP-EVENT-S02 |
| CP-API-03 | Reviews of one provider | `GET {CP}/providers/{providerId}/reviews` | `rs.rating.reviews.request` and `.response` | review-service | PP-RATING-S01 |

review-service consumes the three `.request` topics and produces the three `.response` topics. It runs at least two instances in one Kafka consumer group, so a request is still answered when one instance fails (CP section 3).

## Calculation rules

These rules define every number CP returns.

- Only active reviews count. A deleted review is moved to the archive and left out of every statistic (CP-RATING-S04).
- `overall` uses the Overall score that the customer enters on its own, from 1 to 5. It is not derived from the subcategory scores (CP-RATING-S02).
- `average` is the arithmetic mean rounded to one decimal, and null when the count is 0.
- `starCounts` gives the number of reviews for each score, with the keys `"1"` to `"5"`.
- Each subcategory has three star groups (1 to 2, 3, and 4 to 5 stars) with two preset feedback options per group (CP-RATING-M02). A customer may select zero, one or both options of the group that matches the score.
- The `percentage` of an option is `selectedCount / groupReviewCount × 100`, rounded to one decimal. `groupReviewCount` is the number of active reviews whose score in that subcategory falls in the option's star group, including reviews that selected no option. The two percentages of a group therefore do not have to add up to 100. When `groupReviewCount` is 0, `percentage` is null.
- `ratedCount` of a subcategory counts the reviews that have a score for it. Reviews written before subcategories existed have none.
- Editing a review changes the results of later requests.
- A provider without reviews returns counts of 0 and null averages. CP does not check whether the provider exists.

## Shard routing (R-10)

CP's review-service stores reviews in several PostgreSQL shards and reads only the shards relevant to each request (CP-RATING-U02).

- **Shard key:** `providerId`. Every rating request from PP (CP-API-01, CP-API-02, CP-API-03) already carries it, so CP knows the target shard before it queries any review data.
- **Shard lookup:** a provider directory in review-service's routing database maps each `providerId` to its shard. It is the source of truth and is cached in Redis. On a Redis miss, CP reads the directory and refills the cache; it never scans the shards to find a provider. When a provider receives its first review, CP assigns it to the shard that currently holds the fewest active reviews and records the mapping. To rebalance, CP copies one provider's reviews to another shard and then updates that provider's directory entry; no other provider moves.
- **One provider (CP-API-01, CP-API-03):** CP reads exactly one shard. A provider with no directory entry has no reviews yet, so CP returns zero counts and null averages (or an empty page) without reading any shard.
- **Many providers (CP-API-02):** CP looks up the shard of each `providerId`, groups the IDs by shard, and sends one query to each shard that holds at least one of them. Shards holding none of the requested providers are not queried. CP merges the results back into request order; providers without a directory entry are returned with `reviewCount` 0.
- **Archived reviews:** deleting a review moves it to an archive in the same shard in one transaction, keeping its `reviewId` and references (CP-RATING-S04). Statistics and review lists read only active reviews, so archived reviews never appear in any response.

Table names, database names and the number of shards are internal to CP. CP can change them without changing this contract.

## CP-API-01 Rating statistics of one provider

Returns the Overall statistics (Simplex) and, with `scope` `FULL`, the subcategory statistics and preset-option counts (Medium).

**REST**: `GET {CP}/providers/{providerId}/rating-statistics?scope=FULL`

| Parameter | In | Type | Required | Rule |
|---|---|---|---|---|
| `providerId` | path | string (UUID) | yes | PP provider ID |
| `scope` | query | `OVERALL` or `FULL` | no | Default `FULL` |

**Kafka**: PP sends `RatingStatisticsRequest` on `rs.rating.statistics.request` with `replyTo` set to `rs.rating.statistics.response`. CP answers with `RatingStatistics` under the same `correlationId`.

`RatingStatisticsRequest`

| Field | Type | Required | Rule |
|---|---|---|---|
| `providerId` | string (UUID) | yes | |
| `scope` | `OVERALL` or `FULL` | no | Default `FULL` |

Request example (Kafka payload; over REST the same values go in the path and query)

```json
{
  "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40",
  "scope": "FULL"
}
```

Response `RatingStatistics` (REST 200 body and Kafka payload)

| Field | Type | Rule |
|---|---|---|
| `providerId` | string (UUID) | |
| `calculatedAt` | timestamp | |
| `overall.average` | number or null | |
| `overall.reviewCount` | integer | |
| `overall.starCounts` | object, keys `"1"` to `"5"`, integer values | |
| `subcategories` | array or null | Null when `scope` is `OVERALL` |
| `subcategories[].subcategory` | RatingSubcategory | |
| `subcategories[].average` | number or null | |
| `subcategories[].ratedCount` | integer | |
| `subcategories[].starCounts` | object | Same shape as `overall.starCounts` |
| `subcategories[].presetOptions` | array | Six options, two per star group |
| `presetOptions[].optionId` | string | Stable ID |
| `presetOptions[].starGroup` | StarGroup | |
| `presetOptions[].label` | string | Text shown to customers |
| `presetOptions[].selectedCount` | integer | |
| `presetOptions[].groupReviewCount` | integer | |
| `presetOptions[].percentage` | number or null | |

Example. FRIENDLINESS and ROOM have the same shape as SERVICE and are left out to keep it short. The final list of the 18 options and their labels is in section 4 of [05-review-frontend-and-events.md](05-review-frontend-and-events.md) (2.0.0).

```json
{
  "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40",
  "calculatedAt": "2026-11-19T08:30:00Z",
  "overall": {
    "average": 4.4,
    "reviewCount": 128,
    "starCounts": { "1": 2, "2": 5, "3": 10, "4": 40, "5": 71 }
  },
  "subcategories": [
    {
      "subcategory": "SERVICE",
      "average": 4.2,
      "ratedCount": 120,
      "starCounts": { "1": 3, "2": 6, "3": 11, "4": 45, "5": 55 },
      "presetOptions": [
        { "optionId": "SERVICE_4_5_A", "starGroup": "STARS_4_5", "label": "The food is delicious", "selectedCount": 60, "groupReviewCount": 100, "percentage": 60.0 },
        { "optionId": "SERVICE_4_5_B", "starGroup": "STARS_4_5", "label": "The services are highly convenient and efficient", "selectedCount": 45, "groupReviewCount": 100, "percentage": 45.0 },
        { "optionId": "SERVICE_3_A", "starGroup": "STARS_3", "label": "Service was acceptable", "selectedCount": 4, "groupReviewCount": 11, "percentage": 36.4 },
        { "optionId": "SERVICE_3_B", "starGroup": "STARS_3", "label": "Staff were slow at busy times", "selectedCount": 3, "groupReviewCount": 11, "percentage": 27.3 },
        { "optionId": "SERVICE_1_2_A", "starGroup": "STARS_1_2", "label": "Requests were ignored", "selectedCount": 5, "groupReviewCount": 9, "percentage": 55.6 },
        { "optionId": "SERVICE_1_2_B", "starGroup": "STARS_1_2", "label": "Check-in took too long", "selectedCount": 2, "groupReviewCount": 9, "percentage": 22.2 }
      ]
    }
  ]
}
```

Errors

| Code | HTTP | When |
|---|---|---|
| `INVALID_INPUT` | 400 | `providerId` is missing or is not a UUID (added in 2.0.0) |
| `INVALID_SCOPE` | 400 | `scope` is not `OVERALL` or `FULL` |
| `REVIEW_STORE_UNAVAILABLE` | 503 | The provider's shard or the review routing database does not answer; `retryable` true (added in 2.0.0) |

## CP-API-02 Rating summaries of many providers

Lets PP show ratings in search results (PP-SEARCH-S02) and rank providers for event suggestions (PP-EVENT-S02) without one request per provider. PP may cache the result for up to 10 minutes.

**REST**: `GET {CP}/rating-summaries?providerIds={id},{id}`

| Parameter | In | Type | Required | Rule |
|---|---|---|---|---|
| `providerIds` | query | list of UUID | yes | 1 to 100 IDs |

**Kafka**: `RatingSummariesRequest` on `rs.rating.summaries.request`, answered with `RatingSummaries` on `rs.rating.summaries.response`.

`RatingSummariesRequest`

| Field | Type | Required | Rule |
|---|---|---|---|
| `providerIds` | array of UUID | yes | 1 to 100 IDs |

Request example (Kafka payload; over REST `providerIds` is a comma-separated query value)

```json
{
  "providerIds": [
    "5a1e9c3d-2b7f-4d6a-8e0c-1f4b6d9a2c71",
    "9d2c6b1a-4e8f-4a3b-b7d5-0c9e2f6a1b83"
  ]
}
```

Response `RatingSummaries`

| Field | Type | Rule |
|---|---|---|
| `items` | array | One entry per requested ID, in request order |
| `items[].providerId` | string (UUID) | |
| `items[].overallAverage` | number or null | |
| `items[].reviewCount` | integer | |
| `items[].asOf` | timestamp | |

```json
{
  "items": [
    { "providerId": "5a1e9c3d-2b7f-4d6a-8e0c-1f4b6d9a2c71", "overallAverage": 4.6, "reviewCount": 310, "asOf": "2026-11-19T08:00:00Z" },
    { "providerId": "9d2c6b1a-4e8f-4a3b-b7d5-0c9e2f6a1b83", "overallAverage": null, "reviewCount": 0, "asOf": "2026-11-19T08:00:00Z" }
  ]
}
```

Errors

| Code | HTTP | When |
|---|---|---|
| `INVALID_INPUT` | 400 | `providerIds` is missing or empty, or an entry is not a UUID (added in 2.0.0) |
| `TOO_MANY_IDS` | 400 | More than 100 IDs |
| `REVIEW_STORE_UNAVAILABLE` | 503 | The provider's shard or the review routing database does not answer; `retryable` true (added in 2.0.0) |

## CP-API-03 Reviews of one provider

Gives PP the comments to show next to the statistics (PP-RATING-S01), newest first. The reviewer is identified only by a display name.

**REST**: `GET {CP}/providers/{providerId}/reviews?limit=20&cursor={cursor}`

| Parameter | In | Type | Required | Rule |
|---|---|---|---|---|
| `providerId` | path | string (UUID) | yes | |
| `limit` | query | integer | no | 1 to 50, default 20 (conventions, pagination) |
| `cursor` | query | string | no | Opaque value from `nextCursor` of the previous page |

**Kafka**: `ReviewsRequest` on `rs.rating.reviews.request`, answered with `ReviewPage` on `rs.rating.reviews.response`.

`ReviewsRequest`

| Field | Type | Required | Rule |
|---|---|---|---|
| `providerId` | string (UUID) | yes | |
| `limit` | integer | no | 1 to 50, default 20 |
| `cursor` | string | no | |

Request example (Kafka payload, first page; send `cursor` from `nextCursor` to load the next page)

```json
{
  "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40",
  "limit": 20
}
```

Response `ReviewPage`

| Field | Type | Rule |
|---|---|---|
| `items[].reviewId` | string (UUID) | |
| `items[].overall` | integer | 1 to 5 |
| `items[].subcategoryScores` | object or null | Keys are RatingSubcategory values, values are integers from 1 to 5 |
| `items[].selectedOptionIds` | array of string | Preset options the customer selected |
| `items[].comment` | string or null | Up to 1,000 words (CP-RATING-S03) |
| `items[].reviewerName` | string | The optional display name from the customer's CP profile, saved with the review when it is created; `"Anonymous"` when none is set. CP registration collects no name, and CP never sends the email or phone number |
| `items[].createdAt`, `items[].updatedAt` | timestamp | |
| `nextCursor` | string or null | |

```json
{
  "items": [
    {
      "reviewId": "5e2a8c4f-9b1d-4e7a-b3c6-8f0d2a5e9c17",
      "overall": 5,
      "subcategoryScores": { "SERVICE": 5, "FRIENDLINESS": 5, "ROOM": 4 },
      "selectedOptionIds": ["SERVICE_4_5_A"],
      "comment": "Great stay. Clean rooms, friendly staff and a convenient location by the river.",
      "reviewerName": "Linh N.",
      "createdAt": "2026-12-25T10:12:00Z",
      "updatedAt": "2026-12-25T10:12:00Z"
    }
  ],
  "nextCursor": "eyJvZmZzZXQiOjIwfQ"
}
```

Errors

| Code | HTTP | When |
|---|---|---|
| `INVALID_INPUT` | 400 | `providerId` is missing or is not a UUID, or `limit` is not an integer from 1 to 50 (added in 2.0.0) |
| `INVALID_CURSOR` | 400 | `cursor` was not issued by CP for this provider |
| `REVIEW_STORE_UNAVAILABLE` | 503 | The provider's shard or the review routing database does not answer; `retryable` true (added in 2.0.0) |

## Contract check

Checked on 2026-11-24 for T33 (TW-M01, TW-U04). A script reads every table with a Type column and every JSON example in this file, then compares each example value with the type declared in the table it illustrates.

### Test cases

| ID | Test | Sample input | Expected | Actual | Result |
|---|---|---|---|---|---|
| TC-01 | CP-API-01: every field has a type | 3 tables (REST parameters, `RatingStatisticsRequest`, `RatingStatistics`) | 21 of 21 rows typed | 21 of 21 rows typed | Pass |
| TC-02 | CP-API-01 request example matches its table | `"scope": "FULL"` | Type `OVERALL` or `FULL` | `FULL` is an allowed value | Pass |
| TC-03 | CP-API-01 response example matches its table | `"overall.average": 4.4`, `"percentage": 60.0`, `"starCounts"."5": 71` | number or null; number or null; integer | number; number; integer | Pass |
| TC-04 | CP-API-01 request and response use the same provider | `providerId` in both examples | Same ID | `0b7f4c2e-…7f40` in both | Pass |
| TC-05 | CP-API-02: every field has a type | 3 tables (REST parameters, `RatingSummariesRequest`, `RatingSummaries`) | 7 of 7 rows typed | 7 of 7 rows typed | Pass |
| TC-06 | CP-API-02 request example matches its table | `"providerIds": ["5a1e9c3d-…", "9d2c6b1a-…"]` | array of UUID, 1 to 100 IDs | array of 2 UUIDs | Pass |
| TC-07 | CP-API-02 response example matches its table, including a provider without reviews | `"overallAverage": null`, `"reviewCount": 0` | number or null; integer | null; integer | Pass |
| TC-08 | CP-API-02 response lists the requested providers in request order | `items[].providerId` | Same IDs, same order as the request | Same IDs, same order | Pass |
| TC-09 | CP-API-03: every field has a type | 3 tables (REST parameters, `ReviewsRequest`, `ReviewPage`) | 14 of 14 rows typed | 14 of 14 rows typed (`limit` integer, `cursor` string) | Pass |
| TC-10 | CP-API-03 request example matches its table | `"limit": 20` | integer, 1 to 50 | integer 20 | Pass |
| TC-11 | CP-API-03 response example matches its table | `"overall": 5`, `"subcategoryScores": {"SERVICE": 5, …}`, `"nextCursor": "eyJvZmZzZXQiOjIwfQ"` | integer 1 to 5; object or null; string or null | integer; object; string | Pass |
| TC-12 | Every example is valid JSON | 6 examples (one request and one response per API) | 6 parse without error | 6 parse without error | Pass |

### Negative tests (does the check catch errors?)

Run on a copy of this file with errors added on purpose; the real file is unchanged.

| ID | Error added to the copy | Expected | Actual | Result |
|---|---|---|---|---|
| NT-01 | CP-API-01 request example: `"scope": 5` | Check reports a type mismatch on `scope` | `MISMATCH CP-API-01 scope 5 declared OVERALL or FULL` | Pass |
| NT-02 | CP-API-03 REST parameters: type of `limit` removed | Check reports an untyped row | `UNTYPED CP-API-03 limit` | Pass |

**Summary:** 12 of 12 test cases and 2 of 2 negative tests pass. 70 example values were compared with their declared types and none differ.
