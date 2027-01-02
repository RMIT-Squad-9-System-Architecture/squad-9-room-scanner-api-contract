# RoomScanner API Contract

API contract between the two subsystems of the RoomScanner squad: **Customer Portal (CP)** and **Provider Portal (PP)**.

| Item | Value |
|---|---|
| Released version | 2.0.0, 2026-12-27 (approved by PP) |
| Released milestone | Milestone 2, due 2027-01-13 18:00 |
| Previous version | 1.0.0 for Milestone 1, due 2026-12-04 18:00 |
| Contract 1.0.0 due | 2026-11-20 18:00 (TW-S06: Friday of week N-2) |
| Contract 2.0.0 due | 2027-01-01 18:00. Squad merge target 2026-12-30 18:00 |
| Partner level definitions | REST with partner authentication for Simplex and Medium; Kafka request/response for Ultimo |

## Milestone 2 contract guide

The [T138 integration task](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/issues/271) records the owner confirmations and PP approval. Each document distinguishes implemented operations from planned ones. The partner matching tables below record the 1.0.0 agreement.

| Owner task | CP frontend and internal events | Source |
|---|---|---|
| T95 | [Room search](cp-provided/06-room-search-frontend.md), [notifications](cp-provided/07-notifications.md) and [gateway](cp-provided/08-api-gateway.md) | [#8](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/pull/8), [#9](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/pull/9), [#11](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/pull/11), [#12](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/pull/12), [#13](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/pull/13), [#15](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/pull/15), [#17](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/pull/17), [#18](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/pull/18), [#20](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/pull/20), [#22](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/pull/22) |
| T108 | [Identity, registration and account lock events](cp-provided/10-identity.md) | [#14](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/pull/14), [#19](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/pull/19), [#21](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/pull/21) |
| T118 | [Reviews and stay eligibility](cp-provided/05-review-frontend-and-events.md) | [#5](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/pull/5), [#7](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/pull/7), [#12](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/pull/12) |
| T127 | [Order checkout, cancellation and refunds](cp-provided/09-order-checkout.md) | [#10](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/pull/10), [#17](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/pull/17) |
| T136 | [Premium membership and event suggestions](cp-provided/04-premium-membership-and-events.md) | [#4](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/pull/4) |

### How the contracts fit together

- Identity publishes `cp.account.registered` and [account lock events](cp-provided/10-identity.md#52-cpaccountlocked). Both the Identity and [Notification](cp-provided/07-notifications.md#42-cpaccountlocked) examples include `customerId` and a one-time `token` in `resetUrl`. The example hosts vary by environment. Notification uses the supplied URL. In-app `linkUrl` is a frontend path.
- Premium publishes [membership changes](cp-provided/04-premium-membership-and-events.md#51-cpmembershipchanged) for Order pricing and [notification requests](cp-provided/07-notifications.md#44-cpnotificationrequested) for Notification.
- Review publishes [`cp.review.created`](cp-provided/05-review-frontend-and-events.md#51-cpreviewcreated) and [`cp.review.archived`](cp-provided/05-review-frontend-and-events.md#52-cpreviewarchived). Order reads them for the booking groups.
- Order publishes `cp.order.outcome`. Notification reads it for the booking emails and the cancellation notice. Review reads it too: it records a confirmed partner stay when `squadCode` identifies a room owner other than `SQUAD-9`. A cancellation removes the stay by `orderId`. See [order outcomes](cp-provided/07-notifications.md#43-cporderoutcome).

### Booking integration

For Squad 9 rooms, [T128](cp-provided/09-order-checkout.md#t128-delivery-and-refund-ownership) adopts the Ultimo transport and payment mode early under [decision #261](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/issues/261). Quote, create and cancel use Kafka request and response pairs. PP publishes booking outcomes on `rs.booking.outcome`.

Two other interactions with PP also use Kafka early: [room search](cp-provided/06-room-search-frontend.md#5-kafka-topics-of-search-service) (T154, PP-API-02 to PP-API-05, `rs.search.*`) and the [stay check for reviews](cp-provided/05-review-frontend-and-events.md) (PP-API-10, `rs.booking.eligibility.*`).

Two operations stay on REST: the city list (PP-API-01) and the booking status (PP-API-09). CP uses PP-API-09 only to reconcile a known booking ID. PP-API-09 is not available yet: PP plans it for its Sprint 6, so CP cannot reconcile over REST until then. For the interactions that use Kafka, the REST operations in the matching tables are not fallback routes.

CP sends `ESCROW`. Before a booking exists, CP refunds a captured payment in two cases:

- PP definitively rejects the create request.
- The payment was captured after the quote expired. CP then sends no create request to PP and records `QUOTE_EXPIRED` itself (K67, see [T126 mock failure and replay rules](cp-provided/09-order-checkout.md#t126-mock-failure-and-replay-rules)).

A timeout alone never triggers a refund. Once PP creates a booking, PP owns the refund. CP reports the result through [order outcomes](cp-provided/07-notifications.md#43-cporderoutcome). A `CONFIRMED` event requires the owning `squadCode`, `provider` and `branch` with `city.timeZone`. Cross-squad PMS bookings use `OWNER_COLLECTED` under the [PMS draft](pp-provided/04-cross-ecosystem-pms.md).

## How this repository is organised

Each team writes two kinds of documents.

- **Provided**: the APIs the team supplies to its partner. This is the team's contract under TW-S06.
- **Expected**: the APIs the team needs from its partner, written from the consumer side. An expected item is not a commitment of the partner. The two teams match every expected item against the partner's provided APIs, then mark it as matched or change one side.

| Path | Content | Written by | Status |
|---|---|---|---|
| [00-conventions.md](00-conventions.md) | Base URLs, authentication, data formats, pagination, errors, idempotency, Kafka envelope and retry | CP | Agreed by PP |
| [01-shared-types.md](01-shared-types.md) | Enumerations and shared objects | CP, PP additions | Agreed by PP; PP additions agreed by CP in 1.0.0 |
| [02-kafka-topics.md](02-kafka-topics.md) | Partner Kafka topics, including those used early for booking (T128), room search (T154) and the stay check for reviews. CP internal topics are documented in the owner sections above | CP, PP additions | Agreed by PP; PP additions agreed by CP in 1.0.0 |
| [03-quality-attributes.md](03-quality-attributes.md) | How the contract supports maintainability, scalability, performance, security, resilience and extensibility; partner rate limits | PP | Agreed by CP in 1.0.0 |
| [04-pp-review-of-cp-draft.md](04-pp-review-of-cp-draft.md) | PP's review items on version 0.1.0 and the full-marks checklist | PP | Answered by CP in 1.0.0 (R-01 to R-12) |
| [cp-provided/](cp-provided/) | Partner APIs (01–03) | CP | Matched by PP in 1.0.0 |
| [cp-provided/](cp-provided/) | CP frontend and internal events (04–10) | CP | Released in 2.0.0, approved by PP |
| [cp-expected/](cp-expected/) | APIs CP expects from PP | CP | Matched or changed, see below |
| [pp-provided/](pp-provided/) | APIs PP provides to CP | PP | Provided |
| [pp-expected/](pp-expected/) | APIs PP expects from CP | PP | Expected, matched against cp-provided |

Each API lists its transport per level, a short description, request and response fields with their types (TW-M01), an example JSON object (TW-U04), its errors, and the SRS requirements it serves. Paths are relative to the base URLs in [00-conventions.md](00-conventions.md).

## APIs provided by CP

| ID | API | REST (Simplex, Medium) | Kafka (Ultimo) | Document | Matched by |
|---|---|---|---|---|---|
| CP-API-01 | Rating statistics of one provider | `GET /providers/{providerId}/rating-statistics` | `rs.rating.statistics.request` and `.response` | [01-ratings-reviews.md](cp-provided/01-ratings-reviews.md) | EXP-CP-01, Matched |
| CP-API-02 | Rating summaries of many providers | `GET /rating-summaries` | `rs.rating.summaries.request` and `.response` | [01-ratings-reviews.md](cp-provided/01-ratings-reviews.md) | EXP-CP-02, Matched |
| CP-API-03 | Reviews of one provider | `GET /providers/{providerId}/reviews` | `rs.rating.reviews.request` and `.response` | [01-ratings-reviews.md](cp-provided/01-ratings-reviews.md) | EXP-CP-03, Matched |
| CP-API-04 | Booking outcome receiver | `POST /booking-outcomes` | `rs.booking.outcome` | [02-booking-outcomes.md](cp-provided/02-booking-outcomes.md) | EXP-CP-04, Matched (optional field accepted, R-07) |
| CP-API-05 | Event favorite messages and event topics | Body of PP-API-12 | `rs.event.favorite`, `rs.event.notification` | [03-regional-event-topics.md](cp-provided/03-regional-event-topics.md) | EXP-CP-05, Matched |

## APIs provided by PP

| ID | API | REST (Simplex, Medium) | Kafka (Ultimo) | Document |
|---|---|---|---|---|
| PP-API-01 | Supported cities | `GET /locations/cities` | REST only | [01-search-catalogue.md](pp-provided/01-search-catalogue.md) |
| PP-API-02 | Provider search (substring and full-text, lazy loading) | `GET /providers` | `rs.search.providers.request` and `.response` | [01-search-catalogue.md](pp-provided/01-search-catalogue.md) |
| PP-API-03 | Provider details | `GET /providers/{providerId}` | `rs.search.providers.request` with `providerId` | [01-search-catalogue.md](pp-provided/01-search-catalogue.md) |
| PP-API-04 | Room listings of a provider | `GET /providers/{providerId}/rooms` | `rs.search.rooms.request` and `.response` | [01-search-catalogue.md](pp-provided/01-search-catalogue.md) |
| PP-API-05 | Room details | `GET /rooms/{roomId}` | `rs.search.rooms.request` with `roomId` | [01-search-catalogue.md](pp-provided/01-search-catalogue.md) |
| PP-API-06 | Price quote with Premium discount | `POST /bookings/quotes` | `rs.booking.quote.request` and `.response` | [02-booking-payment.md](pp-provided/02-booking-payment.md) |
| PP-API-07 | Create booking | `POST /bookings` | `rs.booking.create.request` and `.response` | [02-booking-payment.md](pp-provided/02-booking-payment.md) |
| PP-API-08 | Customer cancellation | `POST /bookings/{bookingId}/cancellation` | `rs.booking.cancel.request` and `.response` | [02-booking-payment.md](pp-provided/02-booking-payment.md) |
| PP-API-09 | Booking status | `GET /bookings/{bookingId}` | REST only | [02-booking-payment.md](pp-provided/02-booking-payment.md) |
| PP-API-10 | Review eligibility | `GET /customers/{customerId}/review-eligibility` | `rs.booking.eligibility.request` and `.response` | [02-booking-payment.md](pp-provided/02-booking-payment.md) |
| PP-API-11 | Booking outcome delivery | PP calls CP-API-04 | PP publishes `rs.booking.outcome` | [02-booking-payment.md](pp-provided/02-booking-payment.md) |
| PP-API-12 | Event suggestions | `POST /event-suggestions`; Medium reply by WebSocket | PP publishes `rs.event.notification` | [03-event-suggestions.md](pp-provided/03-event-suggestions.md) |
| PP-API-13 | PP publishes shared rooms to the PMS, acts as owner of the bookings that partner platforms make for them (payment link, create, cancel, decision, refund) and asks the PMS for partner ratings; CP reads and books partner rooms from the PMS itself (Ultimo proposal) | - | PMS topics (two-squad PMS contract) | [04-cross-ecosystem-pms.md](pp-provided/04-cross-ecosystem-pms.md) |

## APIs expected from PP

Statuses are PP's proposal and become final when a CP reviewer approves the pull request.

| ID | Expected API | REST (Simplex, Medium) | Kafka (Ultimo) | Matching PP API | Status |
|---|---|---|---|---|---|
| EXP-PP-01 | Supported cities | `GET /locations/cities` | REST only | PP-API-01 | Changed: `cityCode` format rule (R-04) |
| EXP-PP-02 | Provider search | `GET /providers` | `rs.search.providers.request` and `.response` | PP-API-02 | Matched, plus `matchScore` |
| EXP-PP-03 | Room listings of a provider | `GET /providers/{providerId}/rooms` | `rs.search.rooms.request` and `.response` | PP-API-04 | Matched, plus `maxGuests` |
| EXP-PP-04 | Room details | `GET /rooms/{roomId}` | `rs.search.rooms.request` with `roomId` | PP-API-05 | Matched |
| EXP-PP-05 | Price quote with Premium discount | `POST /bookings/quotes` | `rs.booking.quote.request` and `.response` | PP-API-06 | Matched |
| EXP-PP-06 | Create booking | `POST /bookings` | `rs.booking.create.request` and `.response` | PP-API-07 | Changed: `payment.capturedAt`, `payment.payoutReceiver` (R-01, R-02) |
| EXP-PP-07 | Customer cancellation | `POST /bookings/{bookingId}/cancellation` | `rs.booking.cancel.request` and `.response` | PP-API-08 | Changed: repeat is idempotent (R-06) |
| EXP-PP-08 | Booking status | `GET /bookings/{bookingId}` | REST only | PP-API-09 | Matched |
| EXP-PP-09 | Review eligibility | `GET /customers/{customerId}/review-eligibility` | `rs.booking.eligibility.request` and `.response` | PP-API-10 | Matched |
| EXP-PP-10 | Booking outcome delivery | PP calls CP-API-04 | PP publishes `rs.booking.outcome` | PP-API-11 | Matched |
| EXP-PP-11 | Event suggestions | `POST /event-suggestions`, Medium reply by WebSocket | PP publishes `rs.event.notification` | PP-API-12 | Matched, plus fields (R-08) |
| EXP-PP-12 | Provider details | `GET /providers/{providerId}` | `rs.search.providers.request` with `providerId` | PP-API-03 | Matched: CP uses PP's API for the provider page (R-05) |

## APIs expected from CP

| ID | Expected API | Matching CP API | Status | Document |
|---|---|---|---|---|
| EXP-CP-01 | Rating statistics of one provider | CP-API-01 | Matched | [01-ratings-reviews.md](pp-expected/01-ratings-reviews.md) |
| EXP-CP-02 | Rating summaries of many providers | CP-API-02 | Matched | [01-ratings-reviews.md](pp-expected/01-ratings-reviews.md) |
| EXP-CP-03 | Reviews of one provider | CP-API-03 | Matched | [01-ratings-reviews.md](pp-expected/01-ratings-reviews.md) |
| EXP-CP-04 | Booking outcome receiver | CP-API-04 | Matched, optional field accepted (R-07) | [02-booking-outcomes.md](pp-expected/02-booking-outcomes.md) |
| EXP-CP-05 | Event favorite data and topics | CP-API-05 | Matched | [03-regional-event-topics.md](pp-expected/03-regional-event-topics.md) |
| EXP-CP-06 | Customer, membership and order data in booking requests | Request bodies of PP-API-06, PP-API-07 | Changed (R-01, R-02) | [02-booking-outcomes.md](pp-expected/02-booking-outcomes.md) |

## Requirement coverage (PP SRS section 3)

| PP exchange | Simplex | Medium | Ultimo | APIs |
|---|---|---|---|---|
| Room search, catalogue and availability | PP-SEARCH-S01, S02, S03 | PP-SEARCH-M01, M02 | PP-SEARCH-U01, U02, PP-ROOM-U02 | PP-API-01 to PP-API-05, EXP-CP-02 |
| Reservations, eligibility and booking outcomes | PP-BOOK-S01, S02 | | PP-BOOK-U01 | PP-API-07 to PP-API-11 |
| Monetary order and status | PP-MONEY-S01 | PP-MONEY-M01, M02, M03 | PP-MONEY-U01 | PP-API-07, PP-API-08, PP-API-11, EXP-CP-04, EXP-CP-06 |
| Reviews and rating statistics | PP-RATING-S01 | PP-RATING-M01 | PP-RATING-U01, U02 | EXP-CP-01 to EXP-CP-03, PP-API-10 |
| Premium discounts | PP-DISCOUNT-S01, S02 | | | PP-API-04, PP-API-06, EXP-CP-06 |
| Regional-event notifications | PP-EVENT-S01, S02 | PP-EVENT-M01 | PP-EVENT-U01, U02 | PP-API-12, EXP-CP-05 |
| Cross-ecosystem PMS | PP-PMS-S01 | | PP-PMS-S02 | PP-API-13 (two-squad PMS contract, `pms-master`) |
| Integration transport | INT-S01, INT-S02 | INT-M01, M02, M03 | INT-U01, U02, U03 | [00-conventions.md](00-conventions.md) |

## Matching process

1. PP writes `pp-provided/` for the APIs it supplies and `pp-expected/` for what it needs from CP.
2. Both teams compare each EXP-PP item with PP's provided API. The table above then gets the matching PP API and one status: **Matched** (same contract), **Changed** (both teams agreed on a difference and the expected document was updated), or **Dropped** (no longer needed).
3. CP does the same for every item in `pp-expected/` against `cp-provided/`.
4. Every change goes through a pull request reviewed by at least one member of the other team.

## Responsibility boundaries

- PP is authoritative for providers, branches, rooms, availability, prices, discount packages, bookings, receptionist decisions, payouts, escrow release and refund, and the PMS subscription.
- Bookings through the PMS are `OWNER_COLLECTED`: the owner of the room collects and refunds the money for its own room. PP uses no escrow for them, and CP captures and refunds nothing for a room of the partner squad ([pp-provided/04-cross-ecosystem-pms.md](pp-provided/04-cross-ecosystem-pms.md)).
- CP is authoritative for customers, memberships, orders, the payments it initiates, regional events, event favorites, reviews and rating statistics.
- A team keeps partner data only as a cache named in this contract, and never recalculates the partner's authoritative results. PP's only cache of CP data is the rating snapshot of EXP-CP-02.

## Open items

- Two-squad PMS contract with Squad 10 (Teams 19 and 20), the partner squad (PP-API-13). It is written and kept in the `pms-master` repository (`technical-documents/pms-contract/`, parts 1 to 5) and wins over this repository for every message, topic, field and error code of the PMS. Squad 10's confirmation is still open. Squad 10 serves Korea and Japan in Eastern Asia, a different sub-region from this squad's Vietnam and Thailand. Section 1 of both SRSs says the RoomScanner squad "collaborates with another squad serving a different subregion".

## Members

| Full name      | GitHub username | Team    | Portal          |
| -------------- | --------------- | ------- | --------------- |
| Bach Luong Chi | lbibi1805-dot   | Team 17 | Provider Portal |
| Hai Tran Dinh  | hai0w0          | Team 17 | Provider Portal |
| Neko Tran      | Nekoishere      | Team 17 | Provider Portal |
| Dat Tran Van   | trandat1305     | Team 18 | Customer Portal |
| Bach Nguyen    | bnt-R           | Team 18 | Customer Portal |
| Quan Le Dam    | damquan1001     | Team 18 | Customer Portal |
| Lam Dao Duc    | ddl0620         | Team 18 | Customer Portal |
| Ngoc Duong Bao | ngocbduong      | Team 18 | Customer Portal |

## Changelog

| Version | Date       | Change                                                                                                                                                          |
| ------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0.1.0   | 2026-11-19 | CP draft: conventions, shared types, Kafka topics, CP provided APIs and CP expected APIs                                                                        |
| 0.2.0   | 2026-11-20 | PP side: PP provided APIs (PP-API-01 to PP-API-13), PP expected APIs (EXP-CP-01 to EXP-CP-06), matching statuses, quality attributes, PP review of the CP draft |
| 0.2.1 (draft) | 2026-11-24 | PP-API-13 revised after Forum Discussion 02: CP connects to the PMS directly to read and book partner rooms; `origin` no longer added to PP responses. City list cached in memory instead of Redis (search pages stay in Redis). Extensibility example in `03-quality-attributes.md` aligned with the PMS change. Pending CP review |
| 1.0.0 | 2026-11-25 | CP answers PP's review of 0.1.0 (R-01 to R-12) and includes PP's draft 0.2.1 with the changes both teams agreed on 24/11 (X1 to X11): escrow only at Ultimo, released on the check-in day; PayPal as the payment gateway; room images and logos at public URLs that do not expire; the 12 squad cities; the `Origin` type moved to the PMS contract; Kafka topics named by their owner on one broker; search and gateway changes; review shard key `providerId`; event suggestion changes; partner rate limits on both sides. The README names Squad 10 as the PMS partner, and `pp-provided/04-cross-ecosystem-pms.md` records the squad's PMS positions, pending Squad 10, with CP answering the PMS on ratings and reviews and refunding its own captures for partner-room bookings. On 28/11 CP answered PP's PQ-57 and the quota part of PQ-53: PP-API-01 returns `LOCATIONS_UNAVAILABLE` (503); each service has its own Kafka user over TLS; the producer quotas of all PP users add up to at most 5 MiB per second and those of all CP users to at most 1 MiB per second, on every topic. On 29/11 `customer.email` in EXP-PP-06 allows any format for SSO customers, whose email CP does not validate (CP-REG-U02). Also on 29/11, CP proposes that `ALL` in EXP-PP-02 and PP-API-02 needs every selected amenity on one room listing, the rule Squad 9 proposed to Squad 10 for the PMS search (pms-master PR #5); pending PP's confirmation |
| 1.0.1 (draft) | 2026-12-21 | `pp-provided/04-cross-ecosystem-pms.md` aligned with the PMS contract in `pms-master` (parts 1 to 5): every PMS booking is `OWNER_COLLECTED` (the `PARTNER_COLLECTED` position and CP's refund of its own capture removed); PP is the owner that answers quote, create and cancel with a payment link and refunds; PMS-API-16 added for partner ratings; the `Origin` example replaced by `ListingAck`; PMS envelope and enumeration extensions noted in `00-conventions.md` and `01-shared-types.md`. Pending CP review |
| 2.0.0 | 2026-12-27 | Integrates CP frontend routes and internal events from T95, T108, T118, T127 and T136. Documents the early use of Kafka for booking, room search and the stay check for reviews, and refund ownership, for Squad 9. The city list (PP-API-01) and the booking status (PP-API-09) stay on REST. The 1.0.1 PMS draft remains subject to CP review. Approved by PP on 2026-12-27. Each part lists its own additions: [room search](cp-provided/06-room-search-frontend.md#6-changes-from-100), [notifications](cp-provided/07-notifications.md#5-changes-from-100), [gateway](cp-provided/08-api-gateway.md#7-changes-from-100), [order](cp-provided/09-order-checkout.md#changes-from-100), [reviews](cp-provided/05-review-frontend-and-events.md#7-changes-from-100), [identity](cp-provided/10-identity.md#7-changes-from-100) and [premium](cp-provided/04-premium-membership-and-events.md). Changes to the partner interfaces of 1.0.0: (1) PP answers a Kafka request on `rs.search.*` or `rs.booking.*` that misses a required field or has a value of the wrong type with `INVALID_REQUEST` (400, not retryable); (2) `rs.search.providers.request` uses `providerId` as its key when provider details are asked without a city, and the response uses the key of the request; (3) `rs.event.favorite.dlt` also takes a valid favorite that PP's Search did not answer, with the code `SEARCH_UNAVAILABLE`; (4) CP-API-01 to CP-API-03 can answer `INVALID_INPUT` (400) and `REVIEW_STORE_UNAVAILABLE` (503), and CP-API-03 can answer `INVALID_CURSOR` (400); (5) a partner call through the CP gateway can answer `SERVICE_UNAVAILABLE` (503) and `GATEWAY_TIMEOUT` (504). On 31/12 the consumer group of `rs.booking.outcome` was corrected to `cp-order-booking-outcomes` |
