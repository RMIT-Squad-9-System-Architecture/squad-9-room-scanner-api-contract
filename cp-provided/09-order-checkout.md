# Order checkout for the CP frontend

API contract 2.0.0 · T127 · Dat Tran Van. The six customer routes below reflect [order-service at dd24cd9](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/tree/dd24cd9/services/order). Availability of the cancellation button depends on the frontend release.

The [gateway](08-api-gateway.md) routes requests to order-service. On all six routes, order-service validates the access token in the `cp_access` cookie and requires the `CUSTOMER` role. It reads the customer ID from the authenticated principal. Never take customerId from the browser body. IDs are UUIDs and timestamps are UTC instants.

| Route | Status in Milestone 2 | Success |
|---|---|---|
| POST /api/order/quotes | Implemented | 200 |
| POST /api/order/orders | Implemented | 200 |
| POST /api/order/orders/{orderId}/capture | Implemented | 200 |
| GET /api/order/orders | Implemented | 200 |
| GET /api/order/orders/{orderId} | Implemented | 200 |
| POST /api/order/orders/{orderId}/cancellation | Implemented | 202 pending or 200 already cancelled |

## POST /api/order/quotes

Send all six fields. The stay spans 1–30 nights, quantity is 1–20 rooms, adults is at least 1 and children is at least 0. Require `quantity <= adults + children`. Optional X-Request-Id accepts a UUID. The server resolves membership and gets the price from PP.

```json
{"roomId":"dd669de2-d154-43f1-8865-df26f76ef017","checkIn":"2027-02-10","checkOut":"2027-02-13","quantity":2,"adults":3,"children":1}
```

```json
{
  "quoteId":"b6215fb1-5461-482f-be75-231cdfab392a",
  "roomId":"dd669de2-d154-43f1-8865-df26f76ef017",
  "checkIn":"2027-02-10","checkOut":"2027-02-13","nights":3,
  "quantity":2,"adults":3,"children":1,
  "pricePerNight":{"currency":"USD","value":"45.00"},
  "subtotal":{"currency":"USD","value":"270.00"},"discount":null,
  "total":{"currency":"USD","value":"270.00"},"expiresAt":"2027-02-01T12:15:00Z"
}
```

Money uses a USD decimal string. A non-null discount contains policyId (UUID), name (string), percentOff (integer) and amount (Money).

## POST /api/order/orders

All fields are required. Use a nonblank fullName up to 120 characters, a valid email up to 254 characters, an international phone number (+ and 2–15 digits starting with a nonzero digit), and a two-letter uppercase countryCode. The stored quote supplies the amount.

```json
{"quoteId":"b6215fb1-5461-482f-be75-231cdfab392a","fullName":"Alex Nguyen","email":"alex@example.com","phone":"+84912345678","countryCode":"VN"}
```

```json
{"orderId":"69d83162-df22-4536-b513-bb55321faad7","status":"AWAITING_APPROVAL","approvalUrl":"https://www.sandbox.paypal.com/checkoutnow?token=EXAMPLE","capturedAt":null,"bookingId":null,"rejectionCode":null}
```

Reuse the same quoteId and guest fields on a retry. The existing order is reused. Changing guest details on that quote returns 409 QUOTE_IN_USE. Keep orderId and redirect the buyer to approvalUrl only in AWAITING_APPROVAL. A redirect back to CP does not prove capture.

## POST /api/order/orders/{orderId}/capture

After approval, use the CP orderId in the path with no request body. The service records capture before sending the booking. Both order endpoints use the same response shape. approvalUrl, capturedAt, bookingId and rejectionCode are nullable.

```json
{"orderId":"69d83162-df22-4536-b513-bb55321faad7","status":"PENDING_APPROVAL","approvalUrl":"https://www.sandbox.paypal.com/checkoutnow?token=EXAMPLE","capturedAt":"2027-02-01T12:04:00Z","bookingId":"fc42ee90-9281-41e5-b455-6f8ecf12f609","rejectionCode":null}
```

### Reading an order response

| State | Meaning and action |
|---|---|
| AWAITING_APPROVAL | Start returned an approval URL. Ask the buyer to approve. |
| CAPTURE_PENDING | PayPal has no final capture result. Resume capture with the same orderId. |
| PENDING_APPROVAL | PP accepted the booking request. Display pending and retain bookingId. |
| REFUND_PENDING, REFUNDED | Show refund progress or completion. bookingId is null and rejectionCode explains why. |
| CREATING, AUTHORIZING, AUTHORIZED, CAPTURING, PAID, REFUND_REQUIRED | Internal progress states. A repeated start may expose an intermediate snapshot. PAID alone does not confirm a booking. Resume the same checkout. |
| PAYMENT_FAILED, REFUND_FAILED | Stored failures surface as HTTP errors through checkFailure, including 409 for an expired unpaid quote and 422 for definitive payment or refund failures. |

The capture response does not predict the receptionist’s decision. Read [order detail](#get-apiorderordersorderid) for the current status. Order-service publishes `CONFIRMED` and `CANCELLED` on [cp.order.outcome](07-notifications.md#43-cporderoutcome). It defers confirmation until provider and branch details are available.

## GET /api/order/orders

No parameters or request body. Return only the session customer's bookings. Each array contains order summaries. Empty groups are empty arrays. Use the branch checkout date and the customer's provider review replica to classify stays.

- Exclude unpaid orders (CREATING, AWAITING_APPROVAL, AUTHORIZING, AUTHORIZED, CAPTURING, CAPTURE_PENDING and PAYMENT_FAILED) from booking lists. Detail exposes the checkout state until capture.
- Map REFUND_REQUIRED, REFUND_PENDING, REFUNDED and REFUND_FAILED after a failed create to REJECTED in list and detail. Keep the refund state in paymentStatus. The capture endpoint still reports the payment state directly.
- pendingAndActive includes PAID, PENDING_APPROVAL, CANCELLATION_REQUESTED and CONFIRMED before checkout.
- After checkout, a CONFIRMED stay goes into notReviewed until the customer reviews the provider, then past. Archiving the last review moves the stay back to notReviewed.
- The separate cancelled tab contains CANCELLED and REJECTED orders.

Both list and detail expose these fields.

- `status` is PAID, PENDING_APPROVAL, CONFIRMED, CANCELLATION_REQUESTED, CANCELLED or REJECTED. Detail also permits the unpaid states listed above.
- `paymentStatus` is CREATING, AWAITING_APPROVAL, AUTHORIZING, AUTHORIZED, CAPTURING, CAPTURE_PENDING, PAYMENT_FAILED, PAID, REFUND_REQUIRED, REFUND_PENDING, REFUNDED or REFUND_FAILED. Keep PAID while the booking is active. For PP-managed returns use `funds` for progress. It is null until a funds outcome exists.
- `provider` and `branch` are nullable until PP supplies the Booking. Use provider.providerId for the review link and branch.city.timeZone for the local check-in date. Hide the corresponding actions while required data is missing.

Example 200. Errors include UNAUTHENTICATED and FORBIDDEN.

```json
{
  "pendingAndActive": [{
    "orderId":"69d83162-df22-4536-b513-bb55321faad7",
    "status":"PENDING_APPROVAL","roomName":"Deluxe Double Room",
    "paymentStatus":"PAID","funds":null,
    "provider":{"providerId":"0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40","name":"Sunrise Residence"},
    "branch":{"name":"Sunrise Residence Riverside","city":{"timeZone":"Asia/Ho_Chi_Minh"}},
    "checkIn":"2027-02-10","checkOut":"2027-02-13",
    "total":{"currency":"USD","value":"270.00"}
  }],
  "notReviewed":[],"past":[],"cancelled":[]
}
```

## GET /api/order/orders/{orderId}

Send the CP orderId in the path, no body. Reload this resource after returning from PayPal. Reading never initiates a capture. Return the summary fields plus bookingId, capturedAt, rejectionCode, cancellationErrorCode and the nullable cancelledBy, reason and releasedQuantity from [BookingOutcome](02-booking-outcomes.md). roomName may be null when unknown. bookingId, capturedAt, rejectionCode and funds are nullable until applicable. See [funds fields](07-notifications.md#43-cporderoutcome). Before booking, status reflects checkout progress. Once rejected, status stays REJECTED while paymentStatus tracks the refund.

Example 200. Errors include INVALID_INPUT, UNAUTHENTICATED, FORBIDDEN and ORDER_NOT_FOUND for an unknown or other customer's order.

```json
{
  "orderId":"69d83162-df22-4536-b513-bb55321faad7",
  "bookingId":"fc42ee90-9281-41e5-b455-6f8ecf12f609",
  "status":"PENDING_APPROVAL","paymentStatus":"PAID","roomName":"Deluxe Double Room",
  "provider":{"providerId":"0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40","name":"Sunrise Residence"},
  "branch":{"name":"Sunrise Residence Riverside","city":{"timeZone":"Asia/Ho_Chi_Minh"}},
  "checkIn":"2027-02-10","checkOut":"2027-02-13",
  "total":{"currency":"USD","value":"270.00"},
  "cancelledBy":null,"reason":null,"releasedQuantity":null,"cancellationErrorCode":null,
  "capturedAt":"2027-02-01T12:04:00Z","rejectionCode":null,"funds":null
}
```

## POST /api/order/orders/{orderId}/cancellation

Send the CP orderId and a JSON object with optional reason (up to 500 characters). CP resolves bookingId and customerId. Allow PENDING_APPROVAL or CONFIRMED before check-in. Errors include INVALID_INPUT, UNAUTHENTICATED, FORBIDDEN, ORDER_NOT_FOUND, CANCELLATION_NOT_ALLOWED and CHECK_IN_REACHED.

```json
{"reason":"Change of travel plans"}
```

Example 202. Repeating while pending returns the same acknowledgement. A repeat after cancellation returns 200 with the same orderId and status CANCELLED. Neither repeat starts another refund. Read the detail endpoint for funds progress.

```json
{"orderId":"69d83162-df22-4536-b513-bb55321faad7","status":"CANCELLATION_REQUESTED"}
```

After 202, poll order detail while status is CANCELLATION_REQUESTED. On a definitive refusal such as CHECK_IN_REACHED on rs.booking.cancel.response, restore the prior PENDING_APPROVAL or CONFIRMED state and expose the refusal in cancellationErrorCode. Show the reason and refresh available actions. This field is null before a refusal and clears on a new attempt or success. CP never initiates a refund for this cancellation.

## Service errors

```json
{"error":{"code":"QUOTE_EXPIRED","message":"Request a fresh quote before paying.","retryable":false},"requestId":"5f628260-e8f3-4542-9fdc-b65408e20109"}
```

| HTTP | Code | retryable | Operation |
|---|---|---|---|
| 400 | `INVALID_INPUT` | false | All · malformed fields (405 or 415 for method or media errors handled by the advice) |
| 401 | `UNAUTHENTICATED` | false | All · missing identity |
| 403 | `FORBIDDEN` | false | All · valid session without CUSTOMER role |
| 400 | `INVALID_DATE_RANGE` | false | Quote · not 1 to 30 nights, or PP refuses the dates, for example a check-in in the past |
| 400 | `INVALID_QUANTITY` | false | Quote · PP refuses the number of rooms |
| 400 | `INVALID_QUOTE_REQUEST` | false | Quote |
| 404 | `ROOM_NOT_FOUND` | false | Quote |
| 409 | `NOT_ENOUGH_ROOMS` | false | Quote |
| 422 | `QUANTITY_EXCEEDS_GUESTS` | false | Quote |
| 502 | `INVALID_PROVIDER_QUOTE` | true | Quote |
| 503 | `PROVIDER_UNAVAILABLE` | true | Quote |
| 404 | `QUOTE_NOT_FOUND` | false | Start |
| 409 | `QUOTE_IN_USE` | false | Start |
| 409 | `QUOTE_EXPIRED` | false | Start or capture (before capture completes) |
| 404 | `ORDER_NOT_FOUND` | false | Capture, detail or cancellation |
| 409 | `CHECKOUT_NOT_READY` | false | Capture |
| 409 | `RECONCILIATION_REQUIRED` | false | Capture |
| 503 | `BOOKING_OUTCOME_UNKNOWN` | true | Capture |
| 409 | `PAYPAL_APPROVAL_REQUIRED` | false | Start or capture |
| 422 | `PAYMENT_REJECTED` | false | Start or capture |
| 503 | `CHECKOUT_UNAVAILABLE` | false | Start or capture |
| 503 | `PAYMENT_OUTCOME_UNKNOWN` | true | Start or capture |
| 409 | `CANCELLATION_NOT_ALLOWED` | false | Cancellation · invalid state |
| 422 | `CHECK_IN_REACHED` | false | Cancellation |

Stored provider-specific 422 codes also have retryable=false. For any payment or refund 422, show the failure, retain the order reference and avoid automatic resubmission. A 422 response can carry a specific provider code such as `INSTRUMENT_DECLINED`, `AUTHORIZATION_EXPIRED`, `CAPTURE_DENIED` or `REFUND_FAILED`. The set is open. Fallback codes include PAYMENT_REJECTED, AUTHORIZATION_REJECTED, CAPTURE_REJECTED and REFUND_FAILED. A 503 CHECKOUT_UNAVAILABLE indicates missing configuration (including the T125 mock or return URLs) and has retryable=false.

Read error.retryable before retrying. Keep the same order for an unknown capture or booking outcome. Stop automatic retries for RECONCILIATION_REQUIRED.

A malformed PP amount or discount that fails deserialization yields 503 PROVIDER_UNAVAILABLE. A decoded quote that fails business checks yields 502 INVALID_PROVIDER_QUOTE.

[Gateway errors](08-api-gateway.md#6-errors-of-the-gateway) include 403 for CSRF, 429 for rate limits, 503 and 504. The order route has a 60-second timeout. A 504 leaves the operation unresolved. Keep orderId or repeat start with the original quote and guest if the response was lost.

## Internal Kafka delivery

The frontend operations above and the order producer for [cp.order.outcome](07-notifications.md#43-cporderoutcome) are documented for 2.0.0. See section 4.3 for the payload and examples. K101 replaces the earlier cp.order.confirmed and cp.order.cancelled topics with this single topic. The outbox uses orderId as key and OrderOutcome version 1. Simplex emits REJECTED when a refund is required and REFUND_UPDATED on success or failure. It emits no confirmation on PENDING_APPROVAL. Send an explicit null roomName when the name is unavailable on rejection or refund. CONFIRMED requires a room name.

## Partner interfaces and ownership

The following table maps the [PP REST operations](../pp-provided/02-booking-payment.md) to the [partner Kafka registry](../02-kafka-topics.md). Each link points to the payloads, errors and examples for the operation. The CP browser never calls these partner routes directly.

| Operation and reference REST path (PP unless marked CP) | Kafka topics from T128 and key | Message flow |
|---|---|---|
| [Quote](../cp-expected/02-booking-payment.md#exp-pp-05-price-quote) · POST /bookings/quotes | `rs.booking.quote.request`, `rs.booking.quote.response` · roomId | CP sends QuoteRequest, PP returns Quote |
| [Create](../cp-expected/02-booking-payment.md#exp-pp-06-create-booking) · POST /bookings | `rs.booking.create.request`, `rs.booking.create.response` · orderId | CP sends BookingRequest, PP returns Booking |
| [Cancel](../cp-expected/02-booking-payment.md#exp-pp-07-customer-cancellation) · POST /bookings/{bookingId}/cancellation | `rs.booking.cancel.request`, `rs.booking.cancel.response` · bookingId | CP sends CancellationRequest, PP returns Booking |
| [Reconcile](../cp-expected/02-booking-payment.md#exp-pp-08-booking-status) · GET /bookings/{bookingId}?customerId={customerId} | REST only | CP retrieves Booking after a missed outcome |
| [Receive outcome](02-booking-outcomes.md) · POST /api/v1/partner/booking-outcomes on CP | `rs.booking.outcome` · bookingId | PP sends BookingOutcome. REST returns 204, 404 ORDER_NOT_FOUND or 422 ORDER_BOOKING_MISMATCH |

In T126 the order client sends roomId, checkIn, checkOut, quantity and membership to PP-API-06. It keeps adults and children for PP-API-07. [PP-API-05 / EXP-PP-04](../cp-expected/01-search-catalogue.md) (`GET /rooms/{roomId}`, distinct from quote EXP-PP-05) supplies an optional display name. A failed lookup leaves roomName null. The Ultimo catalogue alternative uses rs.search.rooms.request and rs.search.rooms.response keyed by providerId. T126 uses REST. CP returns 409 QUOTE_EXPIRED before capture when the quote expires. PP can return 410 QUOTE_EXPIRED when processing a booking after capture.

T126 uses a PayPal Sandbox capture inside CP and a simulated payment in the T125 mock request. The mock receives the CP orderId as both Idempotency-Key and payment.reference. The amount equals the quote total. SIMULATED is restricted to the T126 mock. T128 uses ESCROW.

```json
{
  "mode":"SIMULATED","gateway":"NONE",
  "reference":"69d83162-df22-4536-b513-bb55321faad7",
  "amount":{"currency":"USD","value":"270.00"},
  "status":"SIMULATED_ISSUED","capturedAt":null,"payoutReceiver":null
}
```

### T126 mock failure and replay rules

- K67 leaves inventory available during checkout. If capturedAt exceeds expiresAt, CP skips PP and records QUOTE_EXPIRED. The refund path can return HTTP 200 with REFUND_PENDING or REFUNDED. This is also a REJECTED event.
- After capture, the T125 adapter treats a definitive rejection as a reason to refund the original capture once. It checks HTTP 400, 404, 409, 410 or 422, a valid code and boolean retryable=false. Known codes must match the expected HTTP status. Examples include INVALID_INPUT (400), QUOTE_NOT_FOUND (404), NOT_ENOUGH_ROOMS (409), QUOTE_EXPIRED (410), QUOTE_MISMATCH and PAYMENT_AMOUNT_MISMATCH (422). A new code requires a matching requestId and nonblank error message. BOOKING_UNAVAILABLE and RATE_LIMITED remain uncertain.
- After an ambiguous create result, CP has no bookingId for a status lookup. It retries POST /bookings with the same Idempotency-Key within 23 hours of capture. The T126 mock adapter accepts only a matching orderId, non-null bookingId and PENDING_APPROVAL. A replay returning CONFIRMED remains unresolved in this adapter.
- The automatic refund submission window is five hours from the REFUND_REQUIRED update. Later attempts at either expired replay window stop with 409 RECONCILIATION_REQUIRED. An existing REFUND_PENDING uses the refund ID to check progress.
- PP reports partner funds in BookingOutcome. CP_REFUND belongs only to the internal order event. Keep PP funds.failureReason separate from internal funds.failureCode.

**Compatibility note for notification-service.** Section 4.3 of 07-notifications lists two PP rejection reasons. T126 also emits the local expiry case and forwards other definitive rejection codes as described above. Consumers should use a generic explanation for unfamiliar codes. This implementation note leaves the shared schema unchanged.

### T128 delivery and refund ownership

Per [the decision on #261](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/issues/261), T128 uses the Ultimo Kafka transport and ESCROW early for booking, without changing the level definitions in the shared contract. Quote, create, cancel and outcomes use the seven booking topics above. Only booking status uses REST, with a known bookingId. The REST paths for the other operations document the partner contract and are not fallback routes.

- Follow [conventions](../00-conventions.md) sections 8.2–8.4. Wait 10 seconds per attempt and back off 2, 4 and 8 seconds with the same correlationId, a new messageId and an incremented attempt. Retryable ERROR responses follow the same retry schedule. After four unsuccessful cancellation attempts, retain CANCELLATION_REQUESTED and retry later with the same correlationId. The original 202 stands. For synchronous quote and create calls only, four unsuccessful attempts return HTTP 503 (BOOKING_OUTCOME_UNKNOWN for create). For create, keep the paid order pending and retry later with the original orderId and correlationId. Never refund on silence.
- For a matching create response with status ERROR, a definitive error.code and error.retryable=false, CP refunds the capture once if no PP booking exists. Envelope fragment (the full response also carries the original correlationId and a null payload):
```json
{"status":"ERROR","error":{"code":"NOT_ENOUGH_ROOMS","message":"Insufficient rooms","retryable":false}}
```
- On a matching orderId with a bookingId, persist the returned ID and status, including CONFIRMED on replay. Once a booking exists, PP owns refunds. CP applies BOOKING_CANCELLED and FUNDS_UPDATED from rs.booking.outcome without calling PayPal again. A simulated PP reference beginning SIM- does not prove Sandbox funds moved.
- Set payment.mode to ESCROW, gateway to PAYPAL, reference to the PayPal capture ID, status to CAPTURED_HELD, amount to the quote total, capturedAt to the capture timestamp and payoutReceiver to null.

Order-service creates all topics it consumes. The seven partner topics above include three requests published by CP and three responses plus rs.booking.outcome consumed by CP. Internal topics are listed below.

| Topic | Direction | Key | Payload |
|---|---|---|---|
| cp.order.outcome | Publish | orderId | [OrderOutcome](07-notifications.md#43-cporderoutcome) |
| cp.membership.changed | Consume | customerId | [MembershipChanged §5.1](04-premium-membership-and-events.md#51-cpmembershipchanged) |
| cp.review.created | Consume | customerId | [ReviewCreated](05-review-frontend-and-events.md) |
| cp.review.archived | Consume | customerId | [ReviewArchived](05-review-frontend-and-events.md) |

Partner rooms follow the [PMS contract](https://github.com/RMIT-Squad-9-System-Architecture/pms-master/tree/main/technical-documents/pms-contract) in T131.

## Changes from 1.0.0

| Area | 2.0.0 order part |
|---|---|
| CP frontend | Adds list, detail and cancellation alongside quote, start and capture. Documents session checks, guest constraints, checkout response and retry rules. |
| Payment | Adds the CP Sandbox authorize and capture sequence, checkout states, refund progress, gateway timeout handling and service error codes listed above. |
| Partner contract | Partner schemas remain unchanged. T128 uses Ultimo booking Kafka and ESCROW early per #261. PP owns refunds after booking creation. |
| Booking integration | Documents the T125 mock boundary and K67 recovery rules. Existing partner paths and message names are retained. |
| Local replicas | Adds membership and review subscriptions for pricing and booking groups. |
| Notifications | K101 consolidates confirmation and cancellation into cp.order.outcome and adds rejection and refund updates. Order-service publishes CONFIRMED, CANCELLED, REJECTED and REFUND_UPDATED. Unknown room names are explicitly null on rejection or refund. |
