# Kafka topics (Ultimo)

Status: proposed by CP, agreed by PP with the rows marked "proposed by PP". The envelope, retry and ownership rules are in section 8 of [00-conventions.md](00-conventions.md).

| Topic | Producer | Consumer | Created by | Key | Payload | API |
|---|---|---|---|---|---|---|
| `rs.search.providers.request` | CP | PP | PP | `cityCode`; `providerId` when provider details are asked without a city (2.0.0) | `ProviderSearchRequest` | EXP-PP-02, PP-API-02, PP-API-03 (with `providerId`) |
| `rs.search.providers.response` | PP | CP | CP | As the request (2.0.0) | `ProviderSearchResponse` | EXP-PP-02 |
| `rs.search.rooms.request` | CP | PP | PP | `providerId` | `RoomListingsRequest` | EXP-PP-03, EXP-PP-04 |
| `rs.search.rooms.response` | PP | CP | CP | `providerId` | `RoomListingsResponse` | EXP-PP-03, EXP-PP-04 |
| `rs.booking.quote.request` | CP | PP | PP | `roomId` | `QuoteRequest` | EXP-PP-05 |
| `rs.booking.quote.response` | PP | CP | CP | `roomId` | `Quote` | EXP-PP-05 |
| `rs.booking.create.request` | CP | PP | PP | `orderId` | `BookingRequest` | EXP-PP-06 |
| `rs.booking.create.response` | PP | CP | CP | `orderId` | `Booking` | EXP-PP-06 |
| `rs.booking.cancel.request` | CP | PP | PP | `bookingId` | `CancellationRequest` | EXP-PP-07 |
| `rs.booking.cancel.response` | PP | CP | CP | `bookingId` | `Booking` | EXP-PP-07 |
| `rs.booking.eligibility.request` | CP | PP | PP | `customerId` | `EligibilityRequest` | EXP-PP-09 |
| `rs.booking.eligibility.response` | PP | CP | CP | `customerId` | `ReviewEligibility` | EXP-PP-09 |
| `rs.booking.outcome` | PP | CP | CP | `bookingId` | `BookingOutcome` | CP-API-04, EXP-PP-10, PP-API-11 |
| `rs.rating.statistics.request` | PP | CP | CP | `providerId` | `RatingStatisticsRequest` | CP-API-01 |
| `rs.rating.statistics.response` | CP | PP | PP | `providerId` | `RatingStatistics` | CP-API-01 |
| `rs.rating.summaries.request` | PP | CP | CP | none | `RatingSummariesRequest` | CP-API-02 |
| `rs.rating.summaries.response` | CP | PP | PP | none | `RatingSummaries` | CP-API-02 |
| `rs.rating.reviews.request` | PP | CP | CP | `providerId` | `ReviewsRequest` | CP-API-03 |
| `rs.rating.reviews.response` | CP | PP | PP | `providerId` | `ReviewPage` | CP-API-03 |
| `rs.event.favorite` | CP | PP | CP | `eventId` | `EventFavorite` | CP-API-05, EXP-PP-11 |
| `rs.event.notification` | PP | CP | CP | `eventId` | `EventSuggestion` | CP-API-05, EXP-PP-11, PP-API-12 |
| `rs.event.favorite.dlt` (proposed by PP) | PP | PP | PP | `eventId` | Rejected `EventFavorite` with the error | PP-API-12, review R-09 |

Keys keep the messages about one booking, provider or event in order. Topics without a key spread their messages over all partitions.

Each request topic is read by at least two instances of the responding service in one consumer group. A request is still answered when one instance fails, which covers the redundant booking service of PP-BOOK-U01 and the redundant rating service required in section 3 of the Customer Portal SRS.
