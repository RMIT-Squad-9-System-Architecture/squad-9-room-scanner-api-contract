# Quality attributes of the contract

Status: proposed by PP, agreed by CP in version 1.0.0. This document explains how the integration design in this repository supports the six qualities assessed in Milestone 1 (M1-P03), with two advantages and two limitations for each, taken from concrete APIs. Each team's report covers its internal architecture; this document covers only what crosses the CP–PP boundary.

| Quality | Definition used |
|---|---|
| Maintainability | How readily the system can be kept in, or restored to, a working state by people with defined skills using prescribed procedures |
| Scalability | Keeping acceptable performance as workload, data or users grow, and using fewer resources when demand falls |
| Performance | Executing functions within limits of time and resources |
| Security | Protecting systems and data from unauthorized access, damage or attack |
| Resilience | Anticipating disruption, absorbing it, adapting, and recovering in time |
| Extensibility | Adding a feature, field or protocol message by supplying a new component rather than rewriting existing ones |

## 1. Maintainability

Mechanisms: one error object with stable `error.code` values (conventions section 6); one Kafka envelope for every message (section 8.2); one shape per payload across REST, WebSocket and Kafka (for example `EventSuggestion`, `Booking`); `X-Request-Id` and `correlationId` logged by both sides; every API traced to SRS IDs.

| | Concrete example |
|---|---|
| Advantage 1 | A failed booking is diagnosed by searching both teams' logs for one `X-Request-Id` or `correlationId`, instead of matching timestamps. |
| Advantage 2 | CP has a single parser for `EventSuggestion` at all three levels, so moving from Medium (WebSocket) to Ultimo (Kafka) changes the transport adapter only. |
| Limitation 1 | Every contract change needs a cross-team pull request review, which slows small fixes such as adding an error code. |
| Limitation 2 | The contract is Markdown, not OpenAPI or AsyncAPI, so it cannot generate clients or validate payloads automatically; drift is caught only in review or integration tests. |

## 2. Scalability

Mechanisms: keyset pagination with `limit` ≤ 50 (PP-API-02, PP-API-04, CP-API-03); shard routing from `cityCode` and Redis ID maps (PP-SEARCH-U01, BE-M07); batch CP-API-02 for up to 100 providers; Kafka topics with 3 partitions and consumer groups.

| | Concrete example |
|---|---|
| Advantage 1 | A provider search for `VN-SGN` reads only the VN shard; adding a country adds a shard without slowing searches of existing countries. |
| Advantage 2 | Under booking peaks PP adds `booking-service` instances to the consumer group, up to one per partition, with no change on CP. |
| Limitation 1 | Three partitions cap parallel consumers at three per topic; more requires repartitioning, which reorders keys during the change. |
| Limitation 2 | Sharding by country puts most data on one shard if one country dominates (hot shard); finer keys such as city would spread load but make provider-wide queries touch more shards. |

## 3. Performance

Mechanisms: Redis caches (cities 24 h, search pages 60 s, rating snapshots 10 min); rating snapshot stored next to the provider row; batched rating summaries; quotes computed once and stored; response DTOs that carry only the fields CP displays.

| | Concrete example |
|---|---|
| Advantage 1 | A search page with 20 providers needs zero calls to CP, because ratings come from the local snapshot instead of 20 calls to CP-API-01. |
| Advantage 2 | Keyset cursors keep page 50 as fast as page 1, unlike `OFFSET`, which scans all earlier rows. |
| Limitation 1 | Cached search pages and rating snapshots can be up to 60 seconds and 10 minutes stale; the SRS allows it for ratings (no real-time update), but a room may show as available until the next quote rejects it. |
| Limitation 2 | Kafka request/response at Ultimo adds broker latency and a 10-second timeout per attempt, so an interactive search is slower than a direct REST call. |

## 4. Security

Mechanisms: partner API key per subsystem with `401`/`403` (INT-M03); HTTPS at Medium and above; SASL/SCRAM users over TLS and topic ACLs on Kafka; ownership checks (`NOT_BOOKING_OWNER`); data minimisation (no passwords, passports, cards or provider credentials cross the boundary; `favoriteId` is opaque); idempotency keys; partner rate limits.

Partner rate limits applied by the PP API Gateway (BE-U04), agreed by CP (review R-12)

| Scope | Threshold | Window | When exceeded |
|---|---|---|---|
| Per partner key, search APIs (PP-API-01 to PP-API-05) | 50 requests | 1 second, sliding | `429 RATE_LIMITED`, `Retry-After` in seconds |
| Per partner key, booking APIs (PP-API-06 to PP-API-10) | 10 requests | 1 second, sliding | `429 RATE_LIMITED` |
| Per partner key, event suggestions | 5 requests | 1 second, sliding | `429 RATE_LIMITED` |

At Ultimo, CP's messages go straight into the topics that PP consumes (the two `rs.search.*.request` topics, the four `rs.booking.*.request` topics, the three `rs.rating.*.response` topics and `rs.event.favorite`), so they never pass the PP API Gateway. PP limits them with Kafka client quotas on CP's SASL/SCRAM users (conventions section 3), proposed by PP and agreed by CP.

| Scope | Threshold | Window | When exceeded |
|---|---|---|---|
| Every message produced by CP's SASL users, on every topic they write, counted on the broker | `producer_byte_rate` set per user; together at most 1,048,576 bytes (1 MiB) per second | Kafka's default quota window: 11 samples of 1 second | The broker rejects nothing. It returns a throttle time to CP's producer and stops reading from that connection until the time has passed, so CP's messages wait in its producer buffer and arrive later |

The largest of CP's flows is rating summary responses: 25 requests per second, each for up to 100 providers of about 130 bytes, is about 0.3 MB per second. With rating statistics, reviews and CP's own requests, CP's peak is about 0.6 MB per second, below the 1 MiB total.

Partner rate limits applied by CP to PP (BE-U04), proposed by CP

BE-U04 asks to rate-limit the requests that enter the microservice system. CP reads this as covering both doors PP uses: the CP API Gateway for REST, and the Kafka topics that CP consumes.

At Simplex and Medium, PP's calls reach CP through the CP API Gateway at `{CP_GATEWAY_URL}/api/v1/partner`, which counts them per partner key.

| Scope | Threshold | Window | When exceeded | Basis |
|---|---|---|---|---|
| Per partner key, rating summaries (CP-API-02) | 25 requests | 1 second, sliding | `429 RATE_LIMITED`, `Retry-After` in seconds | PP reads ratings from its own snapshot and refreshes it in batches of up to 100 providers. If every result of 50 searches per second, with 50 providers each, needed a refresh, that is 2,500 providers, or 25 calls |
| Per partner key, rating statistics and reviews (CP-API-01, CP-API-03) | 10 requests | 1 second, sliding | `429 RATE_LIMITED`, `Retry-After` in seconds | PP calls them only when a receptionist opens the rating or review page of a provider |
| Per partner key, booking outcomes (CP-API-04) | 30 requests | 1 second, sliding | `429 RATE_LIMITED`, `Retry-After` in seconds. PP sends the same outcome again after the wait; CP handles each `outcomeId` once, so no outcome is lost or applied twice | Three times PP's booking limit for CP (10 per second), because one booking can be followed by a confirmation, a cancellation and funds updates |

At Ultimo, PP's messages go straight into the topics that CP consumes (`rs.rating.statistics.request`, `rs.rating.summaries.request`, `rs.rating.reviews.request`, `rs.booking.outcome` and `rs.event.notification`), so they never pass the gateway. CP limits them with Kafka client quotas on PP's SASL/SCRAM users (conventions section 3).

| Scope | Threshold | Window | When exceeded |
|---|---|---|---|
| Every message produced by PP's SASL users, on every topic they write, counted on the broker | `producer_byte_rate` set per user; together at most 5,242,880 bytes (5 MiB) per second | Kafka's default quota window: 11 samples of 1 second | The broker rejects nothing. It returns a throttle time to PP's producer and stops reading from that connection until the time has passed, so PP's messages wait in its producer buffer and arrive later |

Kafka counts a quota per user, not per topic, so the total covers every message PP produces: on the `rs.*` topics, including its responses to CP's own requests, and on its internal `pp.*` and its `pms.*` topics. PP gives each of its services its own user and records in its own design how it splits the 5 MiB among them; a new split needs no change to this contract while the total stays within 5 MiB. The largest flow to CP is search responses: 50 searches per second, with 50 providers of about 1 KB each, is about 2.5 MB per second. The total is twice that, but only the share of PP's search service carries these responses, so near the agreed peak they can be slowed a little.

| | Concrete example |
|---|---|
| Advantage 1 | A stolen CP frontend token cannot call PP partner endpoints: they accept only the server-side partner key, which never reaches a browser. |
| Advantage 2 | Even a compromised PP never learns which customer favorited an event, because only `favoriteId` crosses the boundary. |
| Limitation 1 | A static shared API key has no expiry; rotation needs a coordinated redeploy of both teams, and mutual TLS or OAuth client credentials would be stronger but heavier. |
| Limitation 2 | PP trusts the `membership` that CP sends; a bug in CP could grant a Premium discount wrongly, because PP does not re-verify it. |

## 5. Resilience

Mechanisms: idempotent state changes by `orderId`, `cancel-{bookingId}`, `outcomeId`, `favoriteId` and `correlationId`; Kafka resend with backoff (INT-U03); transactional outbox for outcomes; redundant booking instances (PP-BOOK-U01); `503` with `retryable` when a circuit is open; rating snapshot served when CP is down; persistent event scheduler; booking saga with CP's refund as compensating step.

| | Concrete example |
|---|---|
| Advantage 1 | When the primary `booking-service` dies mid-request, Kafka gives its partitions to the redundant instance and the resent `BookingRequest` returns the stored booking, so rooms are never held twice. |
| Advantage 2 | If CP's rating service is down, PP search keeps working with the last snapshot and its `asOf`, instead of failing the whole search. |
| Limitation 1 | At-least-once delivery means every consumer must store processed IDs; forgetting one handler (for example a new outcome type) reintroduces duplicates. |
| Limitation 2 | The saga is eventually consistent: between CP's capture and PP's answer, money is taken with no booking, and a PP rejection needs CP's refund to complete. |

## 6. Extensibility

Mechanisms: Kafka envelope `version` and `type`; additive optional fields that consumers must ignore when unknown; enumerations shared in [01-shared-types.md](01-shared-types.md); separate topic per request type; level-specific behaviour selected by `payment.mode` and `matchMode`, not by new endpoints; PMS support added without changing the squad APIs: CP and PP each connect to the PMS directly ([pp-provided/04-cross-ecosystem-pms.md](pp-provided/04-cross-ecosystem-pms.md), aligned with the PMS contract).

| | Concrete example |
|---|---|
| Advantage 1 | Partner-platform rooms were added without touching PP-API-02 to PP-API-07: CP reads and books them from the PMS, and PP answers as the room owner (PP-API-13), so existing PP search and booking consumers keep working unchanged. |
| Advantage 2 | Escrow was added to booking by a new `PaymentMode` value `ESCROW` and new `FundsMovement` values, with the same PP-API-07 and CP-API-04. |
| Limitation 1 | Adding an enumeration value (a new amenity or room type) is not backward compatible for a consumer that validates strictly; both teams must deploy the new value first. |
| Limitation 2 | Reusing one topic for two requests (`rs.search.rooms.request` for listings and room details) saves topics but couples them: a schema change for one affects the other. |
