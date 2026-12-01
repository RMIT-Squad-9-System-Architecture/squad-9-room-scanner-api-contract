# Booking and payment (provided by PP)

Status: **Provided** by PP. Each API states the CP expected item it answers and whether it is **Matched** or **Changed**.

CP is the payer team: it supplies the customer, the membership, the selected room, dates, quantity and guest counts, and it collects the payment. PP is the beneficiary team: it owns reservations, the receptionist's decision, cancellations, payouts, escrow release and escrow refund (PP section 2.6, CP section 2.7). Neither team runs the whole lifecycle alone (CP-MONEY-M02).

| ID | API | REST (Simplex, Medium) | Kafka (Ultimo) | Answers | Match | Requirements |
|---|---|---|---|---|---|---|
| PP-API-06 | Price quote with Premium discount | `POST {PP}/bookings/quotes` | `rs.booking.quote.request` and `.response` | EXP-PP-05 | Matched | PP-DISCOUNT-S01, PP-DISCOUNT-S02 |
| PP-API-07 | Create booking | `POST {PP}/bookings` | `rs.booking.create.request` and `.response` | EXP-PP-06 | Changed (two payment fields) | PP-BOOK-S01, PP-BOOK-S02, PP-MONEY-S01, PP-MONEY-M01, PP-MONEY-U01, PP-BOOK-U01, CP-BOOK-S01, CP-BOOK-S02, CP-MONEY-M01, CP-MONEY-U01, CP-MONEY-U04 |
| PP-API-08 | Customer cancellation | `POST {PP}/bookings/{bookingId}/cancellation` | `rs.booking.cancel.request` and `.response` | EXP-PP-07 | Changed (repeat returns the stored result instead of `ALREADY_CANCELLED`) | PP-MONEY-S01, PP-MONEY-M02, PP-MONEY-U01, CP-MONEY-M03, CP-MONEY-U03 |
| PP-API-09 | Booking status | `GET {PP}/bookings/{bookingId}` | REST only | EXP-PP-08 | Matched | PP-MONEY-M03, CP-MONEY-U02 |
| PP-API-10 | Review eligibility | `GET {PP}/customers/{customerId}/review-eligibility` | `rs.booking.eligibility.request` and `.response` | EXP-PP-09 | Matched | PP-BOOK-S01, PP-RATING-S01, CP-RATING-S01 |
| PP-API-11 | Booking outcome delivery | PP calls CP-API-04 | PP publishes `rs.booking.outcome` | EXP-PP-10 | Matched, one field proposed | PP-MONEY-S01, PP-MONEY-M03, PP-MONEY-U01, CP-MONEY-S01, CP-MONEY-M02, CP-MONEY-U02 |

The receptionist's approve and cancel actions are PP frontend operations, not partner APIs. Their effect reaches CP only through PP-API-11.

## Booking lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING_APPROVAL: PP-API-07 accepted, rooms held, no expiry
    PENDING_APPROVAL --> CONFIRMED: Receptionist approves
    PENDING_APPROVAL --> CANCELLED: Receptionist cancels, or customer cancels (PP-API-08)
    CONFIRMED --> CANCELLED: Receptionist cancels, or customer cancels before check-in
    CANCELLED --> [*]
```

| Transition | Rooms | Funds movement by level | Outcome sent (PP-API-11) |
|---|---|---|---|
| Create | Held | None; CP has already issued the simulated order (Simplex), captured (Medium) or captured-held (Ultimo) the payment | None; the synchronous response is the result |
| Approve | Stay held | Simplex: simulated order completed. Medium: nothing, no second charge (PP-MONEY-M01). Ultimo: the escrow stays held. PP releases it to the provider on the check-in day in the branch time zone, or at once when the approval comes on or after that day (PP-MONEY-U01) | `BOOKING_CONFIRMED` |
| Check-in day (Ultimo) | No change | Escrow **release** to the provider (PP-MONEY-U01) | `FUNDS_UPDATED` |
| Cancel | Released | Simplex: simulated order cancelled. Medium: separate **return payout** from the provider's account to the customer (PP-MONEY-M02). Ultimo: escrow **refund** of the held payment | `BOOKING_CANCELLED` |
| Funds status change | No change | `PENDING` → `SUCCEEDED` or `FAILED` | `FUNDS_UPDATED` |

A failed return payout or escrow refund keeps the booking `CANCELLED` and is reported with `funds.status` `FAILED` and the gateway's `failureReason`. The receptionist may retry it from the PP frontend; each retry sends a new `FUNDS_UPDATED` outcome. The original payment reference and every payout or refund reference are kept after cancellation (PP-MONEY-M03).

The booking is a saga across the two subsystems. CP's payment is the first step; PP-API-07 is the second. When PP rejects the booking after CP has taken the payment (`NOT_ENOUGH_ROOMS`, `QUOTE_EXPIRED`), CP runs the compensating step and refunds its own payment, because no PP booking exists.

## PP-API-06 Price quote

PP calculates the price because PP owns room prices and discount packages (PP-DISCOUNT-S02). CP charges exactly the quoted `total`. A quote does not hold rooms.

**REST**: `POST {PP}/bookings/quotes`. **Kafka**: `QuoteRequest` on `rs.booking.quote.request`, answered with `Quote` on `rs.booking.quote.response`.

`QuoteRequest`

| Field | Type | Required | Rule |
|---|---|---|---|
| `roomId` | string (UUID) | yes | |
| `checkIn`, `checkOut` | date | yes | `checkIn` not before today in the branch time zone; `checkOut` after `checkIn`; at most 30 nights |
| `quantity` | integer | yes | 1 to 20 |
| `membership` | MembershipInfo | yes | Supplied by CP, which is authoritative for memberships; PP does not re-check it |

Response `Quote` (200)

| Field | Type | Rule |
|---|---|---|
| `quoteId` | string (UUID) | |
| `roomId` | string (UUID) | |
| `checkIn`, `checkOut` | date | |
| `nights` | integer | |
| `quantity` | integer | |
| `pricePerNight` | Money | |
| `subtotal` | Money | `pricePerNight × nights × quantity` |
| `discount` | object or null | `policyId`, `name`, `percentOff`, `amount` (Money); null when no discount applies |
| `total` | Money | `subtotal − discount.amount` |
| `expiresAt` | timestamp | 15 minutes after the quote was created |

Discount rules (PP-DISCOUNT-S01, PP-DISCOUNT-S02)

- **Eligibility**: the room's active discount policy applies when `membership.tier` is `PREMIUM` and the quote date (today in the branch time zone) is not after `membership.validUntil`.
- **Calculation**: `discount.amount = round_half_up(subtotal × percentOff / 100, 2)`. One policy per room; policies never stack.
- **Changing or cancelling a policy**: affects new quotes only. A booking keeps the price of its quote. The receptionist cancelling a program ends it for every room it was assigned to.
- PP stores the quote, so the booking uses PP's stored price, not a price sent by CP.

```json
{
  "roomId": "e6a2d9c4-1f7b-4e3a-8c5d-2b9f0a7e4c16",
  "checkIn": "2026-12-24",
  "checkOut": "2026-12-27",
  "quantity": 2,
  "membership": { "tier": "PREMIUM", "validUntil": "2027-10-31" }
}
```

```json
{
  "quoteId": "7f1d3b8e-9c2a-4e6f-b1d4-5a8c0e3f9b27",
  "roomId": "e6a2d9c4-1f7b-4e3a-8c5d-2b9f0a7e4c16",
  "checkIn": "2026-12-24",
  "checkOut": "2026-12-27",
  "nights": 3,
  "quantity": 2,
  "pricePerNight": { "currency": "USD", "value": "45.00" },
  "subtotal": { "currency": "USD", "value": "270.00" },
  "discount": {
    "policyId": "a3c5e7f9-2b4d-4f6a-8c1e-3d5f7a9b1c24",
    "name": "Premium 10% off",
    "percentOff": 10,
    "amount": { "currency": "USD", "value": "27.00" }
  },
  "total": { "currency": "USD", "value": "243.00" },
  "expiresAt": "2026-11-30T09:15:00Z"
}
```

Errors

| Code | HTTP | When |
|---|---|---|
| `ROOM_NOT_FOUND` | 404 | Unknown or archived room |
| `INVALID_DATE_RANGE` | 400 | |
| `INVALID_QUANTITY` | 400 | `quantity` out of range |
| `NOT_ENOUGH_ROOMS` | 409 | Fewer available rooms than `quantity` for the stay |

## PP-API-07 Create booking

**REST**: `POST {PP}/bookings` with header `Idempotency-Key` set to `orderId`. **Kafka**: `BookingRequest` on `rs.booking.create.request`, key `orderId`, answered with `Booking` on `rs.booking.create.response`.

`BookingRequest`

| Field | Type | Required | Rule |
|---|---|---|---|
| `orderId` | string (UUID) | yes | CP order |
| `quoteId` | string (UUID) | yes | Quote from PP-API-06 |
| `customer.customerId` | string (UUID) | yes | CP customer |
| `customer.fullName` | string | yes | 1 to 120 characters |
| `customer.email` | string | yes | Contact email for the receptionist |
| `customer.phone` | string (E.164) | yes | |
| `customer.countryCode` | string | yes | Country of residence, ISO-3166-1 alpha-2 |
| `membership` | MembershipInfo | yes | Same value used for the quote |
| `roomId` | string (UUID) | yes | Same as the quote |
| `checkIn`, `checkOut` | date | yes | Same as the quote |
| `quantity` | integer | yes | Same as the quote |
| `adults` | integer | yes | At least 1 |
| `children` | integer | yes | At least 0 |
| `payment.mode` | PaymentMode | yes | |
| `payment.gateway` | PaymentGateway | yes | `NONE` when `mode` is `SIMULATED` |
| `payment.reference` | string | yes | Gateway payment ID, or the number of the simulated order |
| `payment.amount` | Money | yes | Equal to the quote `total` |
| `payment.status` | PaymentStatus | yes | `SIMULATED_ISSUED` for `SIMULATED`, `CAPTURED` for `DIRECT`, `CAPTURED_HELD` for `ESCROW` |
| `payment.capturedAt` | timestamp or null | **Changed: added by PP.** Required for `DIRECT` and `ESCROW` | Time the gateway confirmed the capture |
| `payment.payoutReceiver` | PayoutReceiver or null | **Changed: added by PP.** Required for `DIRECT` | Where PP sends the separate return payout on cancellation (PP-MONEY-M02). Null for `SIMULATED` and `ESCROW`, because escrow refunds go back to the original payment method |

`PayoutReceiver` (new shared type)

| Field | Type | Rule |
|---|---|---|
| `type` | `PAYPAL_EMAIL` or `STRIPE_ACCOUNT` | Matches `payment.gateway` |
| `value` | string | PayPal sandbox email of the customer, or Stripe sandbox account ID `acct_...` |

Why PP needs the two fields

- `payoutReceiver`: PP-MONEY-M02 forbids using the refund API of the original payment at Medium. A separate provider-to-customer payout needs a receiver, and only CP knows the customer's payment identity. It is not card data, so data minimisation holds.
- `capturedAt`: PP accepts a paid booking whose quote expired **after** the capture, as long as the capture happened before `expiresAt`. This removes the race in which a customer pays at minute 14 and the booking arrives at minute 16, and saves CP a refund.

Squad 9 sends `ESCROW` for every paid booking at Ultimo, because escrow replaces the Medium direct payment and return payout (PP-MONEY-U01). `DIRECT`, `RETURN_PAYOUT` and `payoutReceiver` are kept for Medium and are not used by Squad 9.

Rules

- `quantity ≤ adults + children` (PP-BOOK-S02, CP-BOOK-S02). CP checks it in the form and PP checks it again; direct calls that bypass CP's form are rejected.
- `payment.status` must match `payment.mode`; a failed or incomplete capture is never accepted as paid (CP-MONEY-U04).
- PP re-checks availability inside the same database transaction that holds the rooms, with a row lock per room and night, so two bookings can never take the last room.
- The request is idempotent by `orderId`. A repeated request, over REST or a Kafka resend, returns the stored `Booking` and never holds rooms twice.
- On success the booking is `PENDING_APPROVAL` and the rooms are held with no expiry until the receptionist decides (PP-BOOK-S02).

Response `Booking` (201; 200 for an idempotent repeat)

| Field | Type | Rule |
|---|---|---|
| `bookingId` | string (UUID) | |
| `orderId` | string (UUID) | |
| `status` | BookingStatus | `PENDING_APPROVAL` after creation |
| `provider.providerId` | string (UUID) | |
| `provider.name` | string | |
| `branch` | BranchRef | |
| `roomId` | string (UUID) | |
| `roomName` | string | |
| `checkIn`, `checkOut` | date | |
| `quantity`, `adults`, `children` | integer | |
| `total` | Money | |
| `discount` | object or null | Same shape as in `Quote`, kept for the customer's receipt |
| `cancelledBy` | CancelledBy or null | |
| `cancellationReason` | string or null | |
| `paymentReference` | string | Original payment reference, kept after cancellation |
| `funds` | object | `movement`, `status`, `amount`, `reference`, `failureReason`, as in CP-API-04 |
| `createdAt`, `updatedAt` | timestamp | |

Request example (Medium)

```json
{
  "orderId": "4c9e2a7f-3d1b-4f8e-a6c2-9b0d5e1f7a38",
  "quoteId": "7f1d3b8e-9c2a-4e6f-b1d4-5a8c0e3f9b27",
  "customer": {
    "customerId": "a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62",
    "fullName": "Linh Nguyen",
    "email": "linh.nguyen@mail.example",
    "phone": "+84901234567",
    "countryCode": "VN"
  },
  "membership": { "tier": "PREMIUM", "validUntil": "2027-10-31" },
  "roomId": "e6a2d9c4-1f7b-4e3a-8c5d-2b9f0a7e4c16",
  "checkIn": "2026-12-24",
  "checkOut": "2026-12-27",
  "quantity": 2,
  "adults": 3,
  "children": 1,
  "payment": {
    "mode": "DIRECT",
    "gateway": "PAYPAL",
    "reference": "5O190127TN364715T",
    "amount": { "currency": "USD", "value": "243.00" },
    "status": "CAPTURED",
    "capturedAt": "2026-11-30T09:04:40Z",
    "payoutReceiver": { "type": "PAYPAL_EMAIL", "value": "linh.nguyen@sandbox.example" }
  }
}
```

Response example

```json
{
  "bookingId": "2e8b5f1c-6a3d-4b9e-8f7a-1c4d9e2b6a50",
  "orderId": "4c9e2a7f-3d1b-4f8e-a6c2-9b0d5e1f7a38",
  "status": "PENDING_APPROVAL",
  "provider": { "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40", "name": "Sunrise Residence" },
  "branch": {
    "branchId": "b1d4f7a2-3c6e-4b9a-8d2f-5e1a7c3b9d06",
    "name": "Sunrise Residence Riverside",
    "address": "123 Lakeview Road",
    "city": { "cityCode": "VN-DAD", "name": "Da Nang", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" }
  },
  "roomId": "e6a2d9c4-1f7b-4e3a-8c5d-2b9f0a7e4c16",
  "roomName": "Deluxe Double Room",
  "checkIn": "2026-12-24",
  "checkOut": "2026-12-27",
  "quantity": 2,
  "adults": 3,
  "children": 1,
  "total": { "currency": "USD", "value": "243.00" },
  "discount": { "policyId": "a3c5e7f9-2b4d-4f6a-8c1e-3d5f7a9b1c24", "name": "Premium 10% off", "percentOff": 10, "amount": { "currency": "USD", "value": "27.00" } },
  "cancelledBy": null,
  "cancellationReason": null,
  "paymentReference": "5O190127TN364715T",
  "funds": { "movement": "NONE", "status": "NOT_APPLICABLE", "amount": null, "reference": null, "failureReason": null },
  "createdAt": "2026-11-30T09:05:00Z",
  "updatedAt": "2026-11-30T09:05:00Z"
}
```

Errors

| Code | HTTP | When |
|---|---|---|
| `QUOTE_NOT_FOUND` | 404 | Unknown `quoteId` |
| `QUOTE_EXPIRED` | 410 | Quote expired and `payment.capturedAt` is null or after `expiresAt` |
| `QUOTE_MISMATCH` | 422 | Room, dates or quantity differ from the quote |
| `QUANTITY_EXCEEDS_GUESTS` | 422 | `quantity > adults + children` |
| `PAYMENT_NOT_COMPLETED` | 422 | `payment.status` does not match `payment.mode` |
| `PAYMENT_AMOUNT_MISMATCH` | 422 | `payment.amount` differs from the quote `total` |
| `PAYOUT_RECEIVER_REQUIRED` | 422 | `mode` is `DIRECT` and `payoutReceiver` is missing |
| `NOT_ENOUGH_ROOMS` | 409 | Rooms were taken after the quote |
| `BOOKING_UNAVAILABLE` | 503 | No healthy booking instance; `retryable` is true. CP resends with the same `Idempotency-Key` |

### Redundancy of the booking service (PP-BOOK-U01)

| Entry point | How a failed primary is bypassed |
|---|---|
| CP over Kafka (Ultimo) | Two or more `booking-service` instances form one consumer group on every `rs.booking.*.request` topic (3 partitions). When one instance stops, Kafka reassigns its partitions to the healthy instance within the session timeout (10 seconds). Uncommitted requests are redelivered and answered once thanks to idempotency by `orderId` and `correlationId`. |
| CP over REST (PP-API-09) and the PP frontend | The API Gateway resolves `booking-service` through service discovery and sends requests only to instances that pass health checks. A failed instance is removed from routing; no client configuration changes. |
| Shared state | All instances use the same booking database shards and Redis, so the redundant instance serves the same bookings with compatible requests and responses. |

## PP-API-08 Customer cancellation

**REST**: `POST {PP}/bookings/{bookingId}/cancellation` with header `Idempotency-Key` `cancel-{bookingId}`. **Kafka**: `CancellationRequest` on `rs.booking.cancel.request`, key `bookingId`, answered with `Booking` on `rs.booking.cancel.response`.

`CancellationRequest`

| Field | Type | Required | Rule |
|---|---|---|---|
| `bookingId` | string (UUID) | Kafka only | In the path for REST |
| `orderId` | string (UUID) | yes | Must be the order of the booking |
| `customerId` | string (UUID) | yes | Must be the customer of the booking |
| `reason` | string | no | Up to 500 characters |

Rules

- Allowed while the booking is `PENDING_APPROVAL` or `CONFIRMED` and today, in the branch time zone, is before `checkIn`.
- PP cancels the booking, releases the rooms, and starts the return payout (Medium) or the escrow refund (Ultimo) in the same request. The response carries `funds.status` `PENDING`; later status changes arrive through PP-API-11.
- A repeated request for an already cancelled booking by the same customer returns the stored `Booking` (idempotent), not an error.

Response: `Booking` (200) with `status` `CANCELLED`, `cancelledBy` `CUSTOMER`, and `funds.status` `PENDING` (Medium, Ultimo) or `NOT_APPLICABLE` (Simplex).

```json
{
  "orderId": "4c9e2a7f-3d1b-4f8e-a6c2-9b0d5e1f7a38",
  "customerId": "a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62",
  "reason": "Change of travel plans"
}
```

```json
{
  "bookingId": "2e8b5f1c-6a3d-4b9e-8f7a-1c4d9e2b6a50",
  "orderId": "4c9e2a7f-3d1b-4f8e-a6c2-9b0d5e1f7a38",
  "status": "CANCELLED",
  "provider": { "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40", "name": "Sunrise Residence" },
  "branch": {
    "branchId": "b1d4f7a2-3c6e-4b9a-8d2f-5e1a7c3b9d06",
    "name": "Sunrise Residence Riverside",
    "address": "123 Lakeview Road",
    "city": { "cityCode": "VN-DAD", "name": "Da Nang", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" }
  },
  "roomId": "e6a2d9c4-1f7b-4e3a-8c5d-2b9f0a7e4c16",
  "roomName": "Deluxe Double Room",
  "checkIn": "2026-12-24",
  "checkOut": "2026-12-27",
  "quantity": 2,
  "adults": 3,
  "children": 1,
  "total": { "currency": "USD", "value": "243.00" },
  "discount": null,
  "cancelledBy": "CUSTOMER",
  "cancellationReason": "Change of travel plans",
  "paymentReference": "5O190127TN364715T",
  "funds": { "movement": "RETURN_PAYOUT", "status": "PENDING", "amount": { "currency": "USD", "value": "243.00" }, "reference": null, "failureReason": null },
  "createdAt": "2026-11-30T09:05:00Z",
  "updatedAt": "2026-12-01T03:15:00Z"
}
```

Errors

| Code | HTTP | When |
|---|---|---|
| `BOOKING_NOT_FOUND` | 404 | |
| `NOT_BOOKING_OWNER` | 403 | `customerId` or `orderId` does not belong to the booking |
| `CHECK_IN_REACHED` | 422 | Today is on or after `checkIn` |

## PP-API-09 Booking status

**REST only** at every level: `GET {PP}/bookings/{bookingId}?customerId={customerId}`, answered with `Booking` (200). CP uses it to repair an order after a missed outcome, or to show the current payout status. It goes through the API Gateway, so it also reaches the redundant booking instance (PP-BOOK-U01).

Example: `GET {PP}/bookings/2e8b5f1c-6a3d-4b9e-8f7a-1c4d9e2b6a50?customerId=a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62` returns the `Booking` object shown in PP-API-08.

Errors: `BOOKING_NOT_FOUND` (404), `NOT_BOOKING_OWNER` (403).

## PP-API-10 Review eligibility

PP owns the booking evidence that decides whether a customer may review a provider (PP-BOOK-S01, CP-RATING-S01).

**REST**: `GET {PP}/customers/{customerId}/review-eligibility?providerId={providerId}`. **Kafka**: `EligibilityRequest` on `rs.booking.eligibility.request`, answered with `ReviewEligibility` on `rs.booking.eligibility.response`.

`EligibilityRequest`

| Field | Type | Required | Rule |
|---|---|---|---|
| `customerId` | string (UUID) | yes | |
| `providerId` | string (UUID) | yes | |

Response `ReviewEligibility` (200)

| Field | Type | Rule |
|---|---|---|
| `customerId` | string (UUID) | |
| `providerId` | string (UUID) | |
| `eligible` | boolean | True when the customer has a `CONFIRMED` booking with this provider whose `checkIn` is today or earlier in the branch time zone |
| `eligibleFrom` | date or null | Earliest `checkIn` of the customer's `CONFIRMED` bookings with this provider; null when none |
| `bookings[].bookingId` | string (UUID) | |
| `bookings[].branchId` | string (UUID) | |
| `bookings[].checkIn`, `bookings[].checkOut` | date | |
| `bookings[].status` | BookingStatus | Only `CONFIRMED` and `CANCELLED` bookings are listed |

A customer may review from the first day of the stay; cancelled bookings never make a customer eligible. The response identifies the provider and the booking period, which is everything CP needs (PP-RATING-S01 evidence). No per-room review is involved.

```json
{
  "customerId": "a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62",
  "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40",
  "eligible": true,
  "eligibleFrom": "2027-01-05",
  "bookings": [
    {
      "bookingId": "9f4c1e7a-2d8b-4b6e-a3f9-5c0d7e2a8b14",
      "branchId": "b1d4f7a2-3c6e-4b9a-8d2f-5e1a7c3b9d06",
      "checkIn": "2027-01-05",
      "checkOut": "2027-01-08",
      "status": "CONFIRMED"
    }
  ]
}
```

Errors: `PROVIDER_NOT_FOUND` (404). An unknown customer is not an error: the answer is `eligible` false with no bookings.

## PP-API-11 Booking outcome delivery

PP sends a `BookingOutcome` to CP-API-04 at every moment listed in [cp-provided/02-booking-outcomes.md](../cp-provided/02-booking-outcomes.md): approval, cancellation by either side, and every status change of a return payout, escrow release or escrow refund. PP accepts the CP-API-04 schema unchanged, and proposes one optional field (see [04-pp-review-of-cp-draft.md](../04-pp-review-of-cp-draft.md), item R-07).

| Level | Transport | Delivery guarantee |
|---|---|---|
| Simplex, Medium | `POST {CP}/booking-outcomes` with `Idempotency-Key` = `outcomeId` | PP writes each outcome to an outbox table in the same transaction as the booking change. A relay sends it and retries after 1 s, 5 s, 30 s, 2 min and 10 min until CP answers 2xx. After the last retry the outcome stays in the outbox and is listed on the PP operations page; CP can also repair through PP-API-09. |
| Ultimo | PP publishes on `rs.booking.outcome`, key `bookingId`, envelope `correlationId` = `outcomeId` | The same outbox relay publishes to Kafka with `acks=all`. The key keeps all outcomes of one booking in order. |

Example: approval at Ultimo. The escrow stays held until the check-in day, so the outcome moves no funds.

```json
{
  "messageId": "3d8f1a6c-2e9b-4c7d-a5f0-8b1e6c3a9d42",
  "correlationId": "b7e3c9a1-5f2d-4e8b-9c6a-0d4f8b2e7a15",
  "type": "BookingOutcome",
  "version": 1,
  "source": "PP",
  "sentAt": "2026-12-01T03:20:05Z",
  "payload": {
    "outcomeId": "b7e3c9a1-5f2d-4e8b-9c6a-0d4f8b2e7a15",
    "type": "BOOKING_CONFIRMED",
    "bookingId": "2e8b5f1c-6a3d-4b9e-8f7a-1c4d9e2b6a50",
    "orderId": "4c9e2a7f-3d1b-4f8e-a6c2-9b0d5e1f7a38",
    "status": "CONFIRMED",
    "cancelledBy": null,
    "reason": null,
    "funds": {
      "movement": "NONE",
      "status": "NOT_APPLICABLE",
      "amount": null,
      "reference": null,
      "failureReason": null
    },
    "occurredAt": "2026-12-01T03:20:00Z"
  }
}
```

Example: the same booking checks in on 2026-12-20 in a Vietnamese branch. PP releases the escrow at the start of that day in `Asia/Ho_Chi_Minh` and reports the release.

```json
{
  "messageId": "e9d13e1c-8d92-4a75-8e2c-24cd80eab36d",
  "correlationId": "0b989dda-9df3-4532-956b-75247cc4dfff",
  "type": "BookingOutcome",
  "version": 1,
  "source": "PP",
  "sentAt": "2026-12-19T17:00:09Z",
  "payload": {
    "outcomeId": "0b989dda-9df3-4532-956b-75247cc4dfff",
    "type": "FUNDS_UPDATED",
    "bookingId": "2e8b5f1c-6a3d-4b9e-8f7a-1c4d9e2b6a50",
    "orderId": "4c9e2a7f-3d1b-4f8e-a6c2-9b0d5e1f7a38",
    "status": "CONFIRMED",
    "cancelledBy": null,
    "reason": null,
    "funds": {
      "movement": "ESCROW_RELEASE",
      "status": "SUCCEEDED",
      "amount": { "currency": "USD", "value": "243.00" },
      "reference": "8KQ2M7XW4RTPL",
      "failureReason": null
    },
    "occurredAt": "2026-12-19T17:00:06Z"
  }
}
```

## Escrow operations at Ultimo (PP-MONEY-U01, CP-MONEY-U04)

| Operation | Done by | When |
|---|---|---|
| 1. Authorize | CP | Customer confirms the quote |
| 2. Capture | CP | Before PP-API-07; funds held by the platform account (`CAPTURED_HELD`) |
| 3. Release or transfer | PP | On the check-in day of an approved booking; funds move to the provider's sandbox account |
| 4. Payout | PP | Provider moves released funds to its bank account (sandbox), shown in the PP frontend only |
| 5. Refund | PP | Booking cancelled by either side; held funds return to the customer |

Both teams use the same PayPal sandbox platform account, each with its own REST app, so PP can release or refund a payment that CP captured (R-03). The credentials are environment variables, never committed.
