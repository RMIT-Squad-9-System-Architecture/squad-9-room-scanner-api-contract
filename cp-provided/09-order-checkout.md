# Order checkout for the CP frontend

Draft for API contract 2.0.0 · T127 · Dat Tran Van. The frontend operations match [T126 PR #45](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/pull/45) at `d9eed5d`. The partner interfaces below also cover planned integrations.

Use an authenticated customer session through the [gateway](08-api-gateway.md). The service takes the customer ID from the principal. All three operations return HTTP 200 on success. Timestamps are UTC instants. IDs are UUIDs.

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

T126 has no GET order endpoint or CP-API-04 receiver. Its capture response cannot tell the browser whether a receptionist later confirms or cancels the stay. The [notification contract](07-notifications.md#43-cporderoutcome) describes the planned confirmation email and cancellation notice. T126 does not emit CONFIRMED or CANCELLED.

## Service errors

```json
{"error":{"code":"QUOTE_EXPIRED","message":"Request a fresh quote before paying.","retryable":false},"requestId":"5f628260-e8f3-4542-9fdc-b65408e20109"}
```

| Operation | HTTP and code |
|---|---|
| All | 400 INVALID_INPUT (also 405 or 415 for method or media type errors handled by the advice), 401 UNAUTHENTICATED |
| Quote | 400 INVALID_DATE_RANGE or INVALID_QUOTE_REQUEST, 404 ROOM_NOT_FOUND, 409 NOT_ENOUGH_ROOMS, 422 QUANTITY_EXCEEDS_GUESTS, 502 INVALID_PROVIDER_QUOTE, 503 PROVIDER_UNAVAILABLE |
| Start | 404 QUOTE_NOT_FOUND, 409 QUOTE_IN_USE or QUOTE_EXPIRED |
| Capture | 404 ORDER_NOT_FOUND, 409 QUOTE_EXPIRED, CHECKOUT_NOT_READY or RECONCILIATION_REQUIRED, 503 BOOKING_OUTCOME_UNKNOWN |
| Start and capture | 409 PAYPAL_APPROVAL_REQUIRED, 422 PAYMENT_REJECTED or stored payment/refund failure code, 503 CHECKOUT_UNAVAILABLE or PAYMENT_OUTCOME_UNKNOWN |

For any payment or refund 422, show the failure, retain the order reference and avoid automatic resubmission. A 422 response can carry a specific provider code such as `INSTRUMENT_DECLINED`, `AUTHORIZATION_EXPIRED`, `CAPTURE_DENIED` or `REFUND_FAILED`. The set is open. Fallback codes include PAYMENT_REJECTED, AUTHORIZATION_REJECTED, CAPTURE_REJECTED and REFUND_FAILED. A 503 CHECKOUT_UNAVAILABLE indicates missing configuration (including the T125 mock or return URLs) and has retryable=false.

Read error.retryable before retrying. Keep the same order for an unknown capture or booking outcome. Stop automatic retries for RECONCILIATION_REQUIRED.

A malformed PP amount or discount that fails deserialization yields 503 PROVIDER_UNAVAILABLE. A decoded quote that fails business checks yields 502 INVALID_PROVIDER_QUOTE.

[Gateway errors](08-api-gateway.md#6-errors-of-the-gateway) include 403 for CSRF, 429 for rate limits, 503 and 504. The order route has a 60-second timeout. A 504 leaves the operation unresolved. Keep orderId or repeat start with the original quote and guest if the response was lost.

## Internal Kafka delivery

The frontend operations above and the order producer for [cp.order.outcome](07-notifications.md#43-cporderoutcome) are documented for 2.0.0. See section 4.3 for the payload and examples. K101 replaces the earlier cp.order.confirmed and cp.order.cancelled topics with this single topic. The outbox uses orderId as key and OrderOutcome version 1. Simplex emits REJECTED when a refund is required and REFUND_UPDATED on success or failure. It emits no confirmation on PENDING_APPROVAL. Send an explicit null roomName when the name is unavailable on rejection or refund. CONFIRMED requires a room name.

## Partner interfaces and ownership

The following table maps the [PP REST operations](../pp-provided/02-booking-payment.md) to the [partner Kafka registry](../02-kafka-topics.md). Each link points to the payloads, errors and examples for the operation. The CP browser never calls these partner routes directly.

| Operation and REST path (Simplex and Medium, PP unless marked CP) | Kafka topic and key (Ultimo) | Message flow |
|---|---|---|
| [Quote](../cp-expected/02-booking-payment.md#exp-pp-05-price-quote) · POST /bookings/quotes | `rs.booking.quote.request`, `rs.booking.quote.response` · roomId | CP sends QuoteRequest, PP returns Quote |
| [Create](../cp-expected/02-booking-payment.md#exp-pp-06-create-booking) · POST /bookings | `rs.booking.create.request`, `rs.booking.create.response` · orderId | CP sends BookingRequest, PP returns Booking |
| [Cancel](../cp-expected/02-booking-payment.md#exp-pp-07-customer-cancellation) · POST /bookings/{bookingId}/cancellation | `rs.booking.cancel.request`, `rs.booking.cancel.response` · bookingId | CP sends CancellationRequest, PP returns Booking |
| [Reconcile](../cp-expected/02-booking-payment.md#exp-pp-08-booking-status) · GET /bookings/{bookingId}?customerId={customerId} | REST only | CP retrieves Booking after a missed outcome |
| [Receive outcome](02-booking-outcomes.md) · POST /api/v1/partner/booking-outcomes on CP | `rs.booking.outcome` · bookingId | PP sends BookingOutcome. REST returns 204, 404 ORDER_NOT_FOUND or 422 ORDER_BOOKING_MISMATCH |

In T126 the order client sends roomId, checkIn, checkOut, quantity and membership to PP-API-06. It keeps adults and children for PP-API-07. [PP-API-05 / EXP-PP-04](../cp-expected/01-search-catalogue.md) (`GET /rooms/{roomId}`, distinct from quote EXP-PP-05) supplies an optional display name. A failed lookup leaves roomName null. The Ultimo catalogue alternative uses rs.search.rooms.request and rs.search.rooms.response keyed by providerId. T126 uses REST. CP returns 409 QUOTE_EXPIRED before capture when the quote expires. PP can return 410 QUOTE_EXPIRED when processing a booking after capture.

T126 uses a PayPal Sandbox capture inside CP and a simulated payment in the T125 mock request. The mock receives the CP orderId as both Idempotency-Key and payment.reference. The amount equals the quote total. This test arrangement does not select DIRECT or ESCROW for real PP traffic.

```json
{
  "mode":"SIMULATED","gateway":"NONE",
  "reference":"69d83162-df22-4536-b513-bb55321faad7",
  "amount":{"currency":"USD","value":"270.00"},
  "status":"SIMULATED_ISSUED","capturedAt":null,"payoutReceiver":null
}
```

### Failure and replay rules

- K67 leaves inventory available during checkout. If capturedAt exceeds expiresAt, CP skips PP and records QUOTE_EXPIRED. The refund path can return HTTP 200 with REFUND_PENDING or REFUNDED. This is also a REJECTED event.
- After capture, the T125 adapter treats a definitive rejection as a reason to refund the original capture once. It checks HTTP 400, 404, 409, 410 or 422, a valid code and boolean retryable=false. Known codes must match the expected HTTP status. Examples include INVALID_INPUT (400), QUOTE_NOT_FOUND (404), NOT_ENOUGH_ROOMS (409), QUOTE_EXPIRED (410), QUOTE_MISMATCH and PAYMENT_AMOUNT_MISMATCH (422). A new code requires a matching requestId and nonblank error message. BOOKING_UNAVAILABLE and RATE_LIMITED remain uncertain.
- After an ambiguous create result, CP has no bookingId for a status lookup. It retries POST /bookings with the same Idempotency-Key within 23 hours of capture. The adapter accepts only a matching orderId, non-null bookingId and PENDING_APPROVAL. A replay returning CONFIRMED remains unresolved in this adapter.
- The automatic refund submission window is five hours from the REFUND_REQUIRED update. Later attempts at either expired replay window stop with 409 RECONCILIATION_REQUIRED. An existing REFUND_PENDING uses the refund ID to check progress.
- PP reports partner funds in BookingOutcome. CP_REFUND belongs only to the internal order event. Keep PP funds.failureReason separate from internal funds.failureCode.

**Compatibility note for notification-service.** Section 4.3 of 07-notifications lists two PP rejection reasons. T126 also emits the local expiry case and forwards other definitive rejection codes as described above. Consumers should use a generic explanation for unfamiliar codes. This implementation note leaves the shared schema unchanged.

### Transport decision pending for T128

The published partner contract assigns REST to Simplex and Medium and Kafka to Ultimo. [T128](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/issues/261) mentions booking topics at Medium. Confirm with PP which operations switch transport and when. Until agreed, the table describes alternatives. Do not submit the same booking over both transports.

## Changes from 1.0.0

| Area | 2.0.0 order part |
|---|---|
| CP frontend | Documents the three authenticated operations above, guest constraints, checkout response and retry rules. |
| Payment | Adds the CP Sandbox authorize and capture sequence, checkout states, refund progress, gateway timeout handling and service error codes listed above. |
| Partner contract | Unchanged. T128 transport at Medium remains open. |
| Booking integration | Documents the T125 mock boundary and K67 recovery rules. Existing partner paths and message names are retained. |
| Notifications | K101 consolidates confirmation and cancellation into cp.order.outcome and adds rejection and refund updates. T126 emits only REJECTED and REFUND_UPDATED, with explicit nulls for unknown room names. CONFIRMED and CANCELLED remain planned. |
