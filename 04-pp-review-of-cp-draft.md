# PP review of the CP draft

Status: review by PP of contract version 0.1.0, for CP to accept or answer in the pull request. Each item names the requirement or rubric point it protects.

## Summary

PP **agrees** with [00-conventions.md](00-conventions.md), [01-shared-types.md](01-shared-types.md) and [02-kafka-topics.md](02-kafka-topics.md), with the amendments below. Eight of the eleven EXP-PP items are **Matched**; three are **Changed** with small additive fields. No PP change removes or renames a field CP already uses.

| Result | Items |
|---|---|
| Matched | EXP-PP-02 (plus `matchScore`), EXP-PP-03, EXP-PP-04, EXP-PP-05, EXP-PP-08, EXP-PP-09, EXP-PP-10, EXP-PP-11 (plus fields) |
| Changed | EXP-PP-01 (code rule), EXP-PP-06 (two payment fields), EXP-PP-07 (idempotent repeat) |
| Added by PP | PP-API-03 Provider details, PP-API-13 PMS (Ultimo proposal; later aligned with the PMS contract) |
| CP provided APIs | CP-API-01 to CP-API-05 all matched by EXP-CP-01 to EXP-CP-05 |

## Items for CP

| ID | Priority | Item | Requirement | Request to CP |
|---|---|---|---|---|
| R-01 | High | Medium return payout has no receiver. PP-MONEY-M02 forbids the refund API of the original payment, so PP needs to know where to send a separate payout | PP-MONEY-M02, CP-MONEY-M03 | Send `payment.payoutReceiver` in PP-API-07; add `PayoutReceiver` to shared types |
| R-02 | High | Quote expiry race: a customer who pays at minute 14 reaches PP after expiry, and CP must refund | PP-MONEY-M01, CP-MONEY-M01 | Send `payment.capturedAt`; PP accepts bookings captured before `expiresAt` |
| R-03 | High | Payment gateway is still open, and escrow needs PP to release or refund a payment CP captured | PP-MONEY-U01, CP-MONEY-U04 | Decide Stripe or PayPal this week, and one shared sandbox platform account with a restricted key per team |
| R-04 | Medium | `cityCode` format is only shown by example | PP-SEARCH-U01 | Accept the rule `^[A-Z]{2}-[A-Z]{3}$` (country prefix routes to a shard) |
| R-05 | Medium | PP-SEARCH-S02 asks for provider "summaries and detailed data"; the draft has no provider page API | PP-SEARCH-S02, CP-SEARCH-S03 | Use PP-API-03 `GET /providers/{providerId}` for the provider page |
| R-06 | Medium | `ALREADY_CANCELLED` (409) on a resent cancellation breaks idempotency: a resend after a timeout would show an error although the cancellation succeeded | INT-U03, conventions section 7 | Accept that a repeat returns the stored `Booking` (200) |
| R-07 | Low | CP SRS section 3 says CP consumes "inventory outcomes" | CP section 3 | Add optional `inventory.releasedQuantity` to CP-API-04 |
| R-08 | Low | Notification must show brief event information; ranking has a review-count tie-breaker that CP cannot display | PP-EVENT-U01, CP-EVENT-M03 | Accept `event.summary` and `reviewCount` in `EventSuggestion`; accept `GET /event-suggestions/{favoriteId}` to recover a missed WebSocket message |
| R-09 | Low | Invalid favorites at Ultimo have no error channel | INT-U03 | Accept dead-letter topic `rs.event.favorite.dlt`, created and read by PP |
| R-10 | Low | CP-RATING-U02 needs CP to read only the relevant rating shard, but CP-API-01 does not say which key routes the request | CP-RATING-U02 | State CP's rating shard key (for example `providerId`) in cp-provided/01 |
| R-11 | Low | New error codes | Conventions section 6 | Accept `INVALID_FILTER`, `INVALID_CURSOR`, `INVALID_QUANTITY`, `RATE_LIMITED`, `SEARCH_UNAVAILABLE`, `QUOTE_NOT_FOUND`, `PAYOUT_RECEIVER_REQUIRED`, `BOOKING_UNAVAILABLE`, `INVALID_EVENT`, `SUGGESTION_NOT_READY` |
| R-12 | Low | Rate limits are mentioned (429) but not defined | BE-U04 | Accept the thresholds in [03-quality-attributes.md](03-quality-attributes.md) section 4 |

## Checklist for full marks on the contract

Rubric points that the contract supports: Functional Requirements (3.5), Architecture Design (4), Teamwork (3.5), Presentation (4). The contract is also explicitly required by M1-D02 and TW-S06.

| # | Check | Requirement | State |
|---|---|---|---|
| 1 | Every API supplied to the partner lists endpoint, protocol, description and request/response objects | TW-S06 | Done for CP and PP |
| 2 | Every field has a type | TW-M01 | Done |
| 3 | Every endpoint has an example JSON object | TW-U04 | Done |
| 4 | Transport per level: mock REST (Simplex), authenticated REST (Medium), Kafka request/response with correlation and resend (Ultimo) | INT-S01 to INT-U03 | Done |
| 5 | Every Simplex, Medium and Ultimo PP integration requirement maps to an API | PP section 3 | Done, see README matrix |
| 6 | Six quality attributes with two advantages and two limitations | M1-P03 | Done in 03-quality-attributes.md |
| 7 | Contract committed by **2026-11-20 18:00** (Friday of week N−2) | TW-S06, Common section 4 | Open: merge today |
| 8 | Changes go through a pull request reviewed by the other team; the owner records how each review comment was addressed | TW-M02, README matching process | Open: CP reviewer to approve this PR |
| 9 | "API contract" exists as its own task in the Documentation column of the GitHub Project Board, with assignee, deadline, estimate and checkbox Definition of Done | Common section 4.1, TW-S03, TW-U01 | Open |
| 10 | Both teams' C4 container diagrams show the same partner connections, protocols and topics as this contract | ARCH-D01, ARCH-D05, M1-P02 | Open |
| 11 | Every member can explain the APIs of their features in the interview | Presentation rubric | Open |
