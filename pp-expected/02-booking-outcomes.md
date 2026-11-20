# Booking outcomes and order data (expected from CP)

Status: **Expected**, written by PP and checked against [cp-provided/02-booking-outcomes.md](../cp-provided/02-booking-outcomes.md).

PP is the beneficiary team and the sender of outcomes. CP is the payer team: it supplies customer, membership and order data, and receives outcomes (PP section 2.6, PP section 3 "Reservations" and "Monetary order and status").

| ID | PP needs | Matching CP API | Status | PP requirements |
|---|---|---|---|---|
| EXP-CP-04 | A receiver for confirmation, cancellation and funds outcomes | CP-API-04 | Matched, one optional field proposed | PP-MONEY-S01, PP-MONEY-M03, PP-MONEY-U01 |
| EXP-CP-06 | Customer, membership and order data inside quote and booking requests | Request bodies of PP-API-06 and PP-API-07 | Changed: two payment fields | PP-BOOK-S01, PP-DISCOUNT-S02, PP-MONEY-M01, PP-MONEY-M02 |

## EXP-CP-04 Booking outcome receiver (CP-API-04)

PP accepts the `BookingOutcome` schema, the `204 No Content` answer, the error codes and the delivery rules of CP-API-04 as written.

| What PP needs from CP | Why |
|---|---|
| CP handles a repeated `outcomeId` once | PP's outbox relay delivers at least once |
| A 2xx answer only after CP has stored the outcome | PP deletes an outcome from its outbox only on 2xx |
| `422 ORDER_BOOKING_MISMATCH` is not retryable | PP stops retrying and flags the booking for the operations page |
| At Ultimo, a dedicated CP consumer group on `rs.booking.outcome` that commits offsets only after processing | Outcomes are never lost when a CP instance fails |

**Proposed optional field** (review item R-07): `inventory.releasedQuantity` (integer or null), the number of rooms released when `status` becomes `CANCELLED`. CP SRS section 3 lists "inventory outcomes" among the data CP consumes; today CP could only infer it from the booking.

```json
{
  "outcomeId": "8a5d2c7f-4b9e-4d1a-b6c3-0e7f9a2d5b61",
  "type": "BOOKING_CANCELLED",
  "bookingId": "2e8b5f1c-6a3d-4b9e-8f7a-1c4d9e2b6a50",
  "orderId": "4c9e2a7f-3d1b-4f8e-a6c2-9b0d5e1f7a38",
  "status": "CANCELLED",
  "cancelledBy": "RECEPTIONIST",
  "reason": "Room under maintenance on the requested dates",
  "funds": {
    "movement": "RETURN_PAYOUT",
    "status": "PENDING",
    "amount": { "currency": "USD", "value": "243.00" },
    "reference": null,
    "failureReason": null
  },
  "inventory": { "releasedQuantity": 2 },
  "occurredAt": "2026-12-01T03:15:00Z"
}
```

## EXP-CP-06 Customer, membership and order data

PP does not call CP to read customers or memberships. CP sends what PP needs inside the request, which keeps one round trip per booking and avoids PP storing more customer data than the booking needs (BE-M05).

| Data | Sent in | Used by PP for |
|---|---|---|
| `membership` (tier, validUntil) | PP-API-06, PP-API-07 | Premium discount eligibility (PP-DISCOUNT-S02) |
| `customer` (id, name, email, phone, country) | PP-API-07 | Receptionist's booking list and contact |
| `orderId`, `payment.*` | PP-API-07 | Linking the CP order, simulated order completion (PP-MONEY-S01), no second charge (PP-MONEY-M01), escrow release or refund (PP-MONEY-U01) |
| `payment.capturedAt` | PP-API-07 | **New**: accept a booking paid before the quote expired |
| `payment.payoutReceiver` | PP-API-07 | **New**: separate return payout at Medium (PP-MONEY-M02) |

PP never receives passwords, passport numbers, birthdays or card data.
