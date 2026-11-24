# Booking and payment (expected from PP)

Status: **Expected**. CP wrote this from the consumer side. It becomes part of the contract once it is matched with the APIs that PP provides.

CP is the payer team. It supplies the customer, the membership, the selected room, the dates, the quantity and the guest counts, and it collects the payment. PP is the beneficiary team. It owns reservations, the receptionist's approval or cancellation, and payouts (CP section 2.7, PP section 2.6). Neither team runs the whole booking lifecycle alone.

| ID | API | REST (Simplex, Medium) | Kafka (Ultimo) | Requirements |
|---|---|---|---|---|
| EXP-PP-05 | Price quote | `POST {PP}/bookings/quotes` | `rs.booking.quote.request` and `.response` | PP-DISCOUNT-S02, CP section 2.7.2 ("the selected discount is honored") |
| EXP-PP-06 | Create booking | `POST {PP}/bookings` | `rs.booking.create.request` and `.response` | CP-BOOK-S01, CP-BOOK-S02, CP-MONEY-M01, CP-MONEY-U01, CP-MONEY-U04, PP-BOOK-S01, PP-BOOK-S02, PP-MONEY-M01, PP-MONEY-U01 |
| EXP-PP-07 | Customer cancellation | `POST {PP}/bookings/{bookingId}/cancellation` | `rs.booking.cancel.request` and `.response` | CP-MONEY-M03, CP-MONEY-U03, PP-MONEY-M02 |
| EXP-PP-08 | Booking status | `GET {PP}/bookings/{bookingId}` | REST only | Lets CP repair an order after a missed outcome |
| EXP-PP-09 | Review eligibility | `GET {PP}/customers/{customerId}/review-eligibility` | `rs.booking.eligibility.request` and `.response` | CP-RATING-S01, PP-BOOK-S01 |
| EXP-PP-10 | Booking outcome delivery | PP calls CP-API-04 | PP publishes `rs.booking.outcome` | PP-MONEY-S01, PP-MONEY-M03 |

## Flow per level

**Simplex** (`payment.mode` is `SIMULATED`)

1. CP asks for a quote (EXP-PP-05).
2. CP issues a simulated transaction order, with no payment gateway (CP-MONEY-S01).
3. CP creates the booking (EXP-PP-06). PP holds the rooms as `PENDING_APPROVAL`, with no expiry.
4. The receptionist approves or cancels. PP completes or cancels the simulated order and sends the outcome to CP (EXP-PP-10). CP emails the customer when the booking is confirmed.

**Medium** (`payment.mode` is `DIRECT`)

1. CP asks for a quote.
2. CP charges `total` from the quote through the payment sandbox (CP-MONEY-M01). When the payment fails, CP shows the exact cause and sends nothing to PP.
3. CP creates the booking with the reference of the captured payment (PP-MONEY-M01).
4. Approval confirms the booking without charging again. A cancellation by the receptionist or by the customer releases the rooms, and PP sends the customer a separate return payout (PP-MONEY-M02). PP reports the cancellation and every change of the payout status to CP (PP-MONEY-M03).

**Ultimo** (`payment.mode` is `ESCROW`)

1. CP asks for a quote.
2. CP authorizes and captures the payment, and the gateway holds the funds (`CAPTURED_HELD`) before PP reviews the booking (CP-MONEY-U04, PP-MONEY-U01). A failed or incomplete capture is never sent as paid.
3. CP creates the booking through Kafka (CP-MONEY-U01).
4. On approval PP releases the held funds to the provider. On cancellation PP refunds them to the customer. PP reports each step on `rs.booking.outcome` (CP-MONEY-U02).
5. A redundant PP booking instance reads the same topics, so CP keeps the same entry point when the primary instance fails (PP-BOOK-U01).

## EXP-PP-05 Price quote

PP calculates the price because PP owns room prices and discount packages. CP charges exactly the quoted `total`.

**REST**: `POST {PP}/bookings/quotes`. **Kafka**: `QuoteRequest` on `rs.booking.quote.request`, answered with `Quote`.

`QuoteRequest`

| Field | Type | Required | Rule |
|---|---|---|---|
| `roomId` | string (UUID) | yes | |
| `checkIn`, `checkOut` | date | yes | `checkOut` after `checkIn`; at most 30 nights |
| `quantity` | integer | yes | At least 1 |
| `membership` | MembershipInfo | yes | |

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
| `discount` | object or null | `policyId`, `name`, `percentOff` and `amount` (Money); null when no discount applies |
| `total` | Money | `subtotal` minus `discount.amount` |
| `expiresAt` | timestamp | 15 minutes after the quote was made |

Discount rules (PP-DISCOUNT-S02)

- The room's discount policy applies when Premium is active on the day of the quote.
- `discount.amount` is `subtotal × percentOff / 100`, rounded to two decimals.
- A booking keeps its quoted price. A later change or cancellation of the discount program does not change existing bookings; new quotes use the current policy.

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
| `ROOM_NOT_FOUND` | 404 | |
| `INVALID_DATE_RANGE` | 400 | |
| `INVALID_QUANTITY` | 400 | `quantity` is out of range (R-11) |
| `NOT_ENOUGH_ROOMS` | 409 | Fewer available rooms than `quantity` |

## EXP-PP-06 Create booking

**REST**: `POST {PP}/bookings` with header `Idempotency-Key` set to `orderId`. **Kafka**: `BookingRequest` on `rs.booking.create.request`, answered with `Booking`.

`BookingRequest`

| Field | Type | Required | Rule |
|---|---|---|---|
| `orderId` | string (UUID) | yes | CP order |
| `quoteId` | string (UUID) | yes | Quote from EXP-PP-05 that has not expired |
| `customer.customerId` | string (UUID) | yes | CP customer |
| `customer.fullName` | string | yes | |
| `customer.email` | string | yes | Email checked at registration (CP-REG-M02, read as PP-REG-M02 words it): the local part has only letters, digits, hyphens and underscores, so it has no dot |
| `customer.phone` | string (E.164) | yes | |
| `customer.countryCode` | string | yes | Country of residence |
| `membership` | MembershipInfo | yes | |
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

Rules

- `quantity` must not be greater than `adults + children` (CP-BOOK-S02, PP-BOOK-S02). CP checks it in the form and PP checks it again.
- PP rejects a payment whose status does not match its mode.
- When PP answers `NOT_ENOUGH_ROOMS` or `QUOTE_EXPIRED` after CP has taken the payment, CP refunds the payment itself, because no booking exists.

Response `Booking` (201)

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
| `cancelledBy` | CancelledBy or null | |
| `funds` | object | `movement`, `status`, `amount`, `reference` and `failureReason`, as in CP-API-04 |
| `createdAt`, `updatedAt` | timestamp | |

```json
{
  "orderId": "4c9e2a7f-3d1b-4f8e-a6c2-9b0d5e1f7a38",
  "quoteId": "7f1d3b8e-9c2a-4e6f-b1d4-5a8c0e3f9b27",
  "customer": {
    "customerId": "a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62",
    "fullName": "Linh Nguyen",
    "email": "linh_nguyen@mail.example",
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
    "gateway": "STRIPE",
    "reference": "pi_3QxExample0001",
    "amount": { "currency": "USD", "value": "243.00" },
    "status": "CAPTURED"
  }
}
```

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
  "cancelledBy": null,
  "funds": { "movement": "NONE", "status": "NOT_APPLICABLE", "amount": null, "reference": null, "failureReason": null },
  "createdAt": "2026-11-30T09:05:00Z",
  "updatedAt": "2026-11-30T09:05:00Z"
}
```

Errors

| Code | HTTP | When |
|---|---|---|
| `QUOTE_NOT_FOUND` | 404 | Unknown `quoteId` (R-11) |
| `QUOTE_EXPIRED` | 410 | |
| `QUOTE_MISMATCH` | 422 | Room, dates or quantity differ from the quote |
| `QUANTITY_EXCEEDS_GUESTS` | 422 | |
| `PAYMENT_NOT_COMPLETED` | 422 | Payment status does not match the mode |
| `PAYMENT_AMOUNT_MISMATCH` | 422 | `payment.amount` differs from the quote `total` |
| `PAYOUT_RECEIVER_REQUIRED` | 422 | `payment.mode` is `DIRECT` and `payment.payoutReceiver` is missing (R-11, R-01) |
| `NOT_ENOUGH_ROOMS` | 409 | |
| `BOOKING_UNAVAILABLE` | 503 | No healthy booking instance at PP; `retryable` is true, and CP resends with the same `Idempotency-Key` (R-11) |

## EXP-PP-07 Customer cancellation

**REST**: `POST {PP}/bookings/{bookingId}/cancellation` with header `Idempotency-Key` set to `cancel-{bookingId}`. **Kafka**: `CancellationRequest` on `rs.booking.cancel.request`, answered with `Booking`.

`CancellationRequest`

| Field | Type | Required | Rule |
|---|---|---|---|
| `bookingId` | string (UUID) | Kafka only | In the path for REST |
| `orderId` | string (UUID) | yes | |
| `customerId` | string (UUID) | yes | Must be the customer of the booking |
| `reason` | string | no | Up to 500 characters |

Rules

- A customer may cancel while the booking is `PENDING_APPROVAL` or `CONFIRMED` and the check-in date has not been reached.
- PP cancels the booking, releases the rooms, starts the return payout (Medium) or the escrow refund (Ultimo), and answers with the cancelled booking. Later status changes of the payout or refund arrive through EXP-PP-10.

Response: `Booking` (200) with `status` `CANCELLED`, `cancelledBy` `CUSTOMER`, and `funds.status` `PENDING`, or `NOT_APPLICABLE` at Simplex.

```json
{
  "orderId": "4c9e2a7f-3d1b-4f8e-a6c2-9b0d5e1f7a38",
  "customerId": "a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62",
  "reason": "Change of travel plans"
}
```

Errors

| Code | HTTP | When |
|---|---|---|
| `BOOKING_NOT_FOUND` | 404 | |
| `NOT_BOOKING_OWNER` | 403 | `customerId` is not the customer of the booking |
| `ALREADY_CANCELLED` | 409 | |
| `CHECK_IN_REACHED` | 422 | The check-in date has been reached |

## EXP-PP-08 Booking status

**REST only**: `GET {PP}/bookings/{bookingId}?customerId={customerId}`, answered with `Booking` (200). CP uses it to repair an order when it may have missed an outcome.

Errors: `BOOKING_NOT_FOUND` (404), `NOT_BOOKING_OWNER` (403).

## EXP-PP-09 Review eligibility

PP owns the booking evidence that decides whether a customer may review a provider (CP-RATING-S01, PP-BOOK-S01).

**REST**: `GET {PP}/customers/{customerId}/review-eligibility?providerId={providerId}`. **Kafka**: `EligibilityRequest` on `rs.booking.eligibility.request`, answered with `ReviewEligibility`.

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
| `eligible` | boolean | True when the customer has a `CONFIRMED` booking with this provider whose check-in date is today or earlier, in the branch's time zone |
| `eligibleFrom` | date or null | Earliest check-in date of the customer's `CONFIRMED` bookings with this provider |
| `bookings[].bookingId` | string (UUID) | |
| `bookings[].branchId` | string (UUID) | |
| `bookings[].checkIn`, `bookings[].checkOut` | date | |
| `bookings[].status` | BookingStatus | |

A customer may start reviewing on the first day of the stay. Cancelled bookings never make a customer eligible.

Example, requested on 2027-01-06 during the stay:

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

## EXP-PP-10 Booking outcome delivery

PP sends an outcome to CP-API-04 at every moment listed in [02-booking-outcomes.md](../cp-provided/02-booking-outcomes.md): approval, cancellation by either side, and every change in the status of a payout, release or refund. At Simplex and Medium PP calls `POST {CP}/booking-outcomes` and retries until CP answers with a 2xx status. At Ultimo PP publishes on `rs.booking.outcome`.
