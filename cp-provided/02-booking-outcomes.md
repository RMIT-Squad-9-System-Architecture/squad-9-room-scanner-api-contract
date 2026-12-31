# Booking outcomes (provided by CP)

Status: **Provided** by CP.

PP tells CP what happened to a booking. CP uses the outcome to email the customer when a booking is confirmed (CP-MONEY-S01), to show a real-time notification when a booking is cancelled (CP section 2.7.2), and to show the status of a payout or refund (PP-MONEY-M03, CP-MONEY-U02). PP is the sender (EXP-PP-10).

| ID | REST (Simplex, Medium) | Kafka (Ultimo) | Requirements |
|---|---|---|---|
| CP-API-04 | `POST {CP}/booking-outcomes` | PP publishes `BookingOutcome` on `rs.booking.outcome` | PP-MONEY-S01, PP-MONEY-M03, CP-MONEY-S01, CP-MONEY-U02 |

CP owner: order-service. At Simplex and Medium the API Gateway routes `{CP}/booking-outcomes` to order-service. At Ultimo order-service reads `rs.booking.outcome` with a dedicated consumer in the group `cp-order-booking-outcomes`.

## When PP sends an outcome

| `type` | Sent when | `status` | `funds.movement` |
|---|---|---|---|
| `BOOKING_CONFIRMED` | The receptionist approves the booking | `CONFIRMED` | `NONE` at every level; at Ultimo the escrow stays held until the check-in day |
| `BOOKING_CANCELLED` | The receptionist cancels, or PP completes a customer cancellation (EXP-PP-07) | `CANCELLED` | `NONE` at Simplex; `RETURN_PAYOUT` at Medium; `ESCROW_REFUND` at Ultimo |
| `FUNDS_UPDATED` | The payout, release or refund of a booking changes status | Current booking status | `ESCROW_RELEASE` when PP releases the escrow on the check-in day; otherwise the movement started by the cancellation |

## Request `BookingOutcome`

REST header `Idempotency-Key`: the `outcomeId`.

| Field | Type | Required | Rule |
|---|---|---|---|
| `outcomeId` | string (UUID) | yes | Unique per outcome; CP ignores a repeated ID |
| `type` | `BOOKING_CONFIRMED`, `BOOKING_CANCELLED` or `FUNDS_UPDATED` | yes | |
| `bookingId` | string (UUID) | yes | PP booking |
| `orderId` | string (UUID) | yes | CP order sent in EXP-PP-06 |
| `status` | BookingStatus | yes | Booking status after the outcome |
| `cancelledBy` | CancelledBy or null | yes | Set when `status` is `CANCELLED` |
| `reason` | string or null | yes | Up to 500 characters; shown to the customer |
| `funds.movement` | FundsMovement | yes | |
| `funds.status` | FundsStatus | yes | `NOT_APPLICABLE` when `movement` is `NONE` |
| `funds.amount` | Money or null | yes | Null when `movement` is `NONE` |
| `funds.reference` | string or null | yes | Gateway reference of the payout, release or refund |
| `funds.failureReason` | string or null | yes | Failure cause reported by the gateway when `status` is `FAILED` (PP-MONEY-M03) |
| `inventory.releasedQuantity` | integer or null | no | Accepted from PP's review item R-07. Number of rooms PP released when `status` became `CANCELLED`; null or absent for every other outcome. CP shows it on the cancelled order (the "inventory outcomes" of CP section 3) and never uses it to calculate money |
| `occurredAt` | timestamp | yes | |

Response: `204 No Content`.

Example: a Medium customer cancellation whose return payout has started. PP released the 2 rooms of the booking.

```json
{
  "outcomeId": "8a5d2c7f-4b9e-4d1a-b6c3-0e7f9a2d5b61",
  "type": "BOOKING_CANCELLED",
  "bookingId": "2e8b5f1c-6a3d-4b9e-8f7a-1c4d9e2b6a50",
  "orderId": "4c9e2a7f-3d1b-4f8e-a6c2-9b0d5e1f7a38",
  "status": "CANCELLED",
  "cancelledBy": "CUSTOMER",
  "reason": "Change of travel plans",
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

Errors

| Code | HTTP | When |
|---|---|---|
| `ORDER_NOT_FOUND` | 404 | CP has no order with this `orderId` |
| `ORDER_BOOKING_MISMATCH` | 422 | `bookingId` is not the booking of that order |

## Delivery

- REST: when CP does not answer with a 2xx status, PP retries after 1 second, 5 seconds, 30 seconds, 2 minutes and 10 minutes. CP handles a repeated `outcomeId` once.
- Kafka: PP publishes the outcome once on `rs.booking.outcome`. The envelope `correlationId` is the `outcomeId`. Kafka keeps the message until CP consumes it.

## What CP does with each outcome

- `BOOKING_CONFIRMED`: marks the order as confirmed and emails the customer.
- `BOOKING_CANCELLED`: marks the order as cancelled, keeps `inventory.releasedQuantity` when present, and sends the customer a real-time in-app notification.
- `FUNDS_UPDATED`: updates the payout, release or refund status shown on the order, including `failureReason` when it failed.

## Contract check

CP-API-04 is checked together with the booking APIs, in the "Contract check" section of [cp-expected/02-booking-payment.md](../cp-expected/02-booking-payment.md) (TC-01 to TC-04, TC-09, NT-03).
