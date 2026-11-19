# RoomScanner API Contract

API contract between the two subsystems of the RoomScanner squad: **Customer Portal (CP)** and **Provider Portal (PP)**.

| Item | Value |
|---|---|
| Version | 0.1.0 (draft) |
| Milestone | Milestone 1, due 2026-12-04 18:00 |
| Contract due | 2026-11-20 18:00 (TW-S06: Friday of week N-2) |
| Next version due | 2027-01-01 18:00, for Milestone 2 |
| Transports | REST with partner authentication for Simplex and Medium; Kafka request/response for Ultimo |

## How this repository is organised

Each team writes two kinds of documents.

- **Provided**: the APIs the team supplies to its partner. This is the team's contract under TW-S06.
- **Expected**: the APIs the team needs from its partner, written from the consumer side. An expected item is not a commitment of the partner. The two teams match every expected item against the partner's provided APIs, then mark it as matched or change one side.

| Path | Content | Written by | Status |
|---|---|---|---|
| [00-conventions.md](00-conventions.md) | Base URLs, authentication, data formats, pagination, errors, idempotency, Kafka envelope and retry | CP | Proposed, needs PP agreement |
| [01-shared-types.md](01-shared-types.md) | Enumerations and shared objects | CP | Proposed, needs PP agreement |
| [02-kafka-topics.md](02-kafka-topics.md) | Every Kafka topic used at Ultimo | CP | Proposed, needs PP agreement |
| [cp-provided/](cp-provided/) | APIs CP provides to PP | CP | Draft |
| [cp-expected/](cp-expected/) | APIs CP expects from PP | CP | Expected, to be matched |
| `pp-provided/` | APIs PP provides to CP | PP | Not started |
| `pp-expected/` | APIs PP expects from CP | PP | Not started |

Each API lists its transport per level, a short description, request and response fields with their types (TW-M01), an example JSON object (TW-U04), its errors, and the SRS requirements it serves. Paths are relative to the base URLs in [00-conventions.md](00-conventions.md).

## APIs provided by CP

| ID | API | REST (Simplex, Medium) | Kafka (Ultimo) | Document |
|---|---|---|---|---|
| CP-API-01 | Rating statistics of one provider | `GET /providers/{providerId}/rating-statistics` | `rs.rating.statistics.request` and `.response` | [01-ratings-reviews.md](cp-provided/01-ratings-reviews.md) |
| CP-API-02 | Rating summaries of many providers | `GET /rating-summaries` | `rs.rating.summaries.request` and `.response` | [01-ratings-reviews.md](cp-provided/01-ratings-reviews.md) |
| CP-API-03 | Reviews of one provider | `GET /providers/{providerId}/reviews` | `rs.rating.reviews.request` and `.response` | [01-ratings-reviews.md](cp-provided/01-ratings-reviews.md) |
| CP-API-04 | Booking outcome receiver | `POST /booking-outcomes` | `rs.booking.outcome` | [02-booking-outcomes.md](cp-provided/02-booking-outcomes.md) |
| CP-API-05 | Event favorite messages and event topics | Body of EXP-PP-11 | `rs.event.favorite`, `rs.event.notification` | [03-regional-event-topics.md](cp-provided/03-regional-event-topics.md) |

## APIs expected from PP

| ID | Expected API | REST (Simplex, Medium) | Kafka (Ultimo) | Matching PP API | Status |
|---|---|---|---|---|---|
| EXP-PP-01 | Supported cities | `GET /locations/cities` | REST only | | Pending |
| EXP-PP-02 | Provider search | `GET /providers` | `rs.search.providers.request` and `.response` | | Pending |
| EXP-PP-03 | Room listings of a provider | `GET /providers/{providerId}/rooms` | `rs.search.rooms.request` and `.response` | | Pending |
| EXP-PP-04 | Room details | `GET /rooms/{roomId}` | `rs.search.rooms.request` with `roomId` | | Pending |
| EXP-PP-05 | Price quote with Premium discount | `POST /bookings/quotes` | `rs.booking.quote.request` and `.response` | | Pending |
| EXP-PP-06 | Create booking | `POST /bookings` | `rs.booking.create.request` and `.response` | | Pending |
| EXP-PP-07 | Customer cancellation | `POST /bookings/{bookingId}/cancellation` | `rs.booking.cancel.request` and `.response` | | Pending |
| EXP-PP-08 | Booking status | `GET /bookings/{bookingId}` | REST only | | Pending |
| EXP-PP-09 | Review eligibility | `GET /customers/{customerId}/review-eligibility` | `rs.booking.eligibility.request` and `.response` | | Pending |
| EXP-PP-10 | Booking outcome delivery | PP calls CP-API-04 | PP publishes `rs.booking.outcome` | | Pending |
| EXP-PP-11 | Event suggestions | `POST /event-suggestions`, Medium reply by WebSocket | PP publishes `rs.event.notification` | | Pending |

Details are in [cp-expected/01-search-catalogue.md](cp-expected/01-search-catalogue.md), [cp-expected/02-booking-payment.md](cp-expected/02-booking-payment.md) and [cp-expected/03-event-suggestions.md](cp-expected/03-event-suggestions.md).

## Matching process

1. PP writes `pp-provided/` for the APIs it supplies and `pp-expected/` for what it needs from CP.
2. Both teams compare each EXP-PP item with PP's provided API. The table above then gets the matching PP API and one status: **Matched** (same contract), **Changed** (both teams agreed on a difference and the expected document was updated), or **Dropped** (no longer needed).
3. CP does the same for every item in `pp-expected/` against `cp-provided/`.
4. Every change goes through a pull request reviewed by at least one member of the other team.

## Responsibility boundaries

- PP is authoritative for providers, branches, rooms, availability, prices, discount packages, bookings, receptionist decisions and payouts.
- CP is authoritative for customers, memberships, orders, the payments it initiates, regional events, event favorites, reviews and rating statistics.
- A team keeps partner data only as a cache named in this contract, and never recalculates the partner's authoritative results.

## Open items

- Countries and cities of the squad's assigned sub-region, which fix the values of `cityCode`.
- Payment sandbox: Stripe or PayPal.

## Members

| Full name | GitHub username | Team | Portal |
|---|---|---|---|
| Bach Luong Chi | lbibi1805-dot | Team 1 | Provider Portal |
| Hai Tran Dinh | hai0w0 | Team 1 | Provider Portal |
| Neko Tran | Nekoishere | Team 1 | Provider Portal |
| Dat Tran Van | trandat1305 | Team 2 | Customer Portal |
| Bach Nguyen | bnt-R | Team 2 | Customer Portal |
| Quan Le Dam | damquan1001 | Team 2 | Customer Portal |
| Lam Dao Duc | ddl0620 | Team 2 | Customer Portal |
| Ngoc Duong Bao | ngocbduong | Team 2 | Customer Portal |

## Changelog

| Version | Date | Change |
|---|---|---|
| 0.1.0 | 2026-11-19 | CP draft: conventions, shared types, Kafka topics, CP provided APIs and CP expected APIs |
