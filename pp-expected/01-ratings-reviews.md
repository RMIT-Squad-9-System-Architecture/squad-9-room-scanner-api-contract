# Ratings and reviews (expected from CP)

Status: **Expected**, written by PP from the consumer side and checked against [cp-provided/01-ratings-reviews.md](../cp-provided/01-ratings-reviews.md). Every item is **Matched** unless a change is listed.

CP owns reviews and calculates every rating statistic. PP shows CP's results to the receptionist and in search and event suggestions, and never recalculates them (PP-RATING-S01, PP-RATING-M01: "PP must not compute these statistics").

| ID | PP needs | Matching CP API | Status | PP requirements |
|---|---|---|---|---|
| EXP-CP-01 | Overall and subcategory statistics of one provider, on demand | CP-API-01 | Matched | PP-RATING-S01, PP-RATING-M01, PP-RATING-U01, PP-RATING-U02 |
| EXP-CP-02 | Rating summaries of many providers, for search results and event ranking | CP-API-02 | Matched, one note | PP-SEARCH-S02, PP-SEARCH-U01, PP-EVENT-S02 |
| EXP-CP-03 | Comments of one provider, newest first | CP-API-03 | Matched | PP-RATING-S01 |

## EXP-CP-01 Rating statistics (CP-API-01)

| Level | How PP calls it |
|---|---|
| Simplex | `GET {CP}/providers/{providerId}/rating-statistics?scope=OVERALL`; PP shows `overall` only |
| Medium | `GET {CP}/providers/{providerId}/rating-statistics?scope=FULL`; PP shows `overall`, the three subcategories and the six preset options of each, with `selectedCount` and `percentage` exactly as returned |
| Ultimo | `RatingStatisticsRequest` on `rs.rating.statistics.request`, `replyTo` `rs.rating.statistics.response`; PP matches the response by `correlationId` |

Fields PP uses: `providerId`, `calculatedAt`, `overall.average`, `overall.reviewCount`, `overall.starCounts`, `subcategories[].subcategory`, `.average`, `.ratedCount`, `.starCounts`, `.presetOptions[].optionId`, `.starGroup`, `.label`, `.selectedCount`, `.groupReviewCount`, `.percentage`.

Display rules on the PP side

- A `percentage` of null is shown as "no reviews in this star group", never as 0 %.
- The two options of a group are shown independently; PP does not expect them to add up to 100 (reviews may select zero or both options).
- `calculatedAt` is shown as "Statistics as of ..."; no real-time refresh (PP-RATING-U02).

Retry at Ultimo (PP-RATING-U02, INT-U03): PP follows section 8.3 of the conventions. The receptionist sees "Loading statistics" while PP resends after 2, 4 and 8 seconds, then a "Statistics temporarily unavailable, Retry" message after the fourth attempt. A late response with a known `correlationId` still updates the screen.

## EXP-CP-02 Rating summaries (CP-API-02)

PP keeps one `RatingSummary` snapshot per provider in the provider row of the provider's shard. Search results and event suggestions read the snapshot, so they need no call to CP per request and read no unrelated shard (PP-SEARCH-U01).

| Item | Rule |
|---|---|
| Refresh | A scheduled job calls CP-API-02 every 10 minutes with up to 100 provider IDs per call, per shard. A provider whose snapshot is older than 10 minutes is also refreshed lazily after a search returns it |
| Failure | When CP is unavailable, PP keeps serving the last snapshot with its `asOf`; it never invents or recalculates a value |
| New provider | Snapshot starts as `overallAverage` null, `reviewCount` 0, until the first refresh |

Note to CP: PP relies on `items` being returned in request order and on one entry per requested ID, as CP-API-02 states.

## EXP-CP-03 Reviews (CP-API-03)

PP shows the comments next to the statistics in the receptionist's provider dashboard (PP-RATING-S01), newest first, with lazy loading through `nextCursor`. Fields used: `reviewId`, `overall`, `subcategoryScores`, `selectedOptionIds` (shown with the labels from EXP-CP-01), `comment`, `reviewerName`, `createdAt`, `updatedAt`. PP never stores comments; it fetches them on demand.
