# Premium membership, purchases and regional events (provided by CP)

Status: **Provided** by CP — API contract 2.0.0, premium-service.

Owner: **premium-service** (Bach Nguyen, `bnt-R`).

This document is the premium-service part of API contract 2.0.0 for Milestone 2. It covers the CP
frontend endpoints served by premium-service under `/api/premium/**`, and the two CP-internal Kafka
topics that premium-service publishes: `cp.membership.changed` and `cp.notification.requested`.

The PP-facing event topics `rs.event.favorite` and `rs.event.notification` are unchanged from
contract 1.0.0 and remain defined in [03-regional-event-topics.md](03-regional-event-topics.md) and
[../pp-provided/03-event-suggestions.md](../pp-provided/03-event-suggestions.md).

Premium-service also calls two PP APIs that are already in contract 1.0.0:

- `GET {PP}/locations/cities` (PP-API-01), once per 24 hours, to refresh `city_replica`;
- `POST {PP}/event-suggestions` (PP-API-12) at Simplex and Medium only; Ultimo uses the Kafka topics.

## 1. Conventions and authentication

These are CP frontend endpoints, not partner endpoints. Paths are relative to `{CP_GATEWAY_URL}` and
are routed by the API Gateway under `/api/premium/**`. They do not use the partner headers
`X-Partner-Id` and `X-Api-Key`.

- The API Gateway checks the user's access token before routing `/api/premium/**`.
- Premium-service checks the token again and reads `accountId`, `role` and `email` from the claims.
- Customer endpoints require a signed-in customer. Admin endpoints (`/api/premium/admin/**`) require
  role `ADMIN`; a signed-in non-admin caller receives `403 FORBIDDEN`.
- The customer's `accountId` is never in a request body; it is the `accountId` claim of the token.
- `email` is the validated contact email claim used by `POST /api/premium/purchases/{purchaseId}/capture`.
- Field formats, the common error object and the Kafka envelope are in
  [00-conventions.md](../00-conventions.md), sections 4, 6 and 8.

### Common errors

Every REST error uses the object of [00-conventions.md](../00-conventions.md) section 6:

```json
{
  "error": {
    "code": "PREMIUM_REQUIRED",
    "message": "Active Premium membership is required to view regional events.",
    "retryable": false,
    "details": {}
  },
  "requestId": "7c1e9a52-0d6e-4c8b-a4a1-5d2f0b9e3c10"
}
```

`details` is omitted when empty. `requestId` is the `X-Request-Id` header when supplied, otherwise a
generated UUID.

| HTTP | Code                   | When                                                                                                          | retryable                                                             |
| ---- | ---------------------- | ------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| 400  | `INVALID_INPUT`        | Request body fails validation, dates are invalid, or the caller's contact email is missing/invalid on capture | false                                                                 |
| 401  | `UNAUTHENTICATED`      | No signed-in caller                                                                                           | false                                                                 |
| 403  | `FORBIDDEN`            | Signed-in caller is not an `ADMIN` on an admin endpoint                                                       | false                                                                 |
| 403  | `PREMIUM_REQUIRED`     | Customer's Premium is not active for a Premium-only endpoint                                                  | false                                                                 |
| 404  | `EVENT_NOT_FOUND`      | Event does not exist, or is not `PUBLISHED` on a customer endpoint                                            | false                                                                 |
| 404  | `PURCHASE_NOT_FOUND`   | Purchase does not exist or belongs to another customer                                                        | false                                                                 |
| 409  | `MEMBERSHIP_ACTIVE`    | Customer already has active Premium when starting a purchase                                                  | false                                                                 |
| 409  | `PURCHASE_IN_PROGRESS` | Customer already has an `APPROVED` purchase, or a concurrent open purchase                                    | false                                                                 |
| 409  | `PURCHASE_ENDED`       | Capture is called on a purchase that already ended (`FAILED` or no longer open)                               | false                                                                 |
| 409  | `EVENT_STATE_CONFLICT`     | Admin operation is not allowed in the event's current status                                                  | false                                                                 |
| 409  | `FAVORITE_STATE_CONFLICT`  | A concurrent operation prevents the requested favorite-state change                                           | false                                                                 |
| 502  | `PAYPAL_ERROR`             | PayPal rejected or failed to create/capture the payment                                                       | false on definite rejection; true when the capture outcome is unknown |
| 500  | `INTERNAL_ERROR`       | Unexpected server error                                                                                       | false                                                                 |

The API Gateway may also return `429 RATE_LIMITED` with `Retry-After`, per
[00-conventions.md](../00-conventions.md) section 6.

---

## 2. Endpoint summary

### Customer endpoints

| Method   | Path                                          | Caller                  | Requirement                |
| -------- | --------------------------------------------- | ----------------------- | -------------------------- |
| `GET`    | `/api/premium/membership`                     | Signed-in customer      | CP-SUB-S01, CP-SUB-S02     |
| `POST`   | `/api/premium/purchases`                      | Signed-in customer      | CP-SUB-S01                 |
| `POST`   | `/api/premium/purchases/{purchaseId}/capture` | Signed-in customer      | CP-SUB-S01                 |
| `GET`    | `/api/premium/events`                         | Active Premium customer | CP-EVENT-S01               |
| `GET`    | `/api/premium/events/{eventId}`               | Active Premium customer | CP-EVENT-S01               |
| `POST`   | `/api/premium/events/{eventId}/favorite`      | Active Premium customer | CP-EVENT-M01, CP-EVENT-U01 |
| `DELETE` | `/api/premium/events/{eventId}/favorite`      | Active Premium customer | CP-EVENT-M01, CP-EVENT-U01 |
| `GET`    | `/api/premium/favorites`                      | Active Premium customer | CP-EVENT-M01, CP-EVENT-M03 |

### Admin endpoints

| Method   | Path                                          | Caller  | Requirement  |
| -------- | --------------------------------------------- | ------- | ------------ |
| `GET`    | `/api/premium/admin/events`                   | `ADMIN` | CP-EVENT-S01 |
| `POST`   | `/api/premium/admin/events`                   | `ADMIN` | CP-EVENT-S01 |
| `PUT`    | `/api/premium/admin/events/{eventId}`         | `ADMIN` | CP-EVENT-S01 |
| `DELETE` | `/api/premium/admin/events/{eventId}`         | `ADMIN` | CP-EVENT-S01 |
| `POST`   | `/api/premium/admin/events/{eventId}/restore` | `ADMIN` | CP-EVENT-S01 |

---

## 3. Customer endpoints

### 3.1 `GET /api/premium/membership` — CP-SUB-S01, CP-SUB-S02

Returns the signed-in customer's current membership status. A customer with no membership row is
`STANDARD`.

Response `200`:

| Field        | Type             | Rule                                                                                 |
| ------------ | ---------------- | ------------------------------------------------------------------------------------ |
| `tier`       | `MembershipTier` | `STANDARD` or `PREMIUM`                                                              |
| `validUntil` | date or null     | Last day of Premium; null for `STANDARD`                                             |
| `active`     | boolean          | True when Premium counts today: `tier = PREMIUM` and today is not after `validUntil` |

```json
{
  "tier": "PREMIUM",
  "validUntil": "2027-01-14",
  "active": true
}
```

Errors: `401 UNAUTHENTICATED`.

---

### 3.2 `POST /api/premium/purchases` — CP-SUB-S01

Starts one purchase attempt by creating a PayPal order for USD 100.00. No request body.

The service ends any earlier `CREATED` purchase of the same customer in the same transaction, so a
retry starts from a clean attempt. At most one `CREATED` or `APPROVED` purchase per customer is open
at a time.

Response `201`:

| Field           | Type          | Rule                                               |
| --------------- | ------------- | -------------------------------------------------- |
| `purchaseId`    | string (UUID) | CP purchase id                                     |
| `paypalOrderId` | string        | PayPal order id                                    |
| `approvalUrl`   | string (URL)  | PayPal page the browser opens to approve the order |

```json
{
  "purchaseId": "5f0e4f3a-88e4-4a2b-9f7c-1c6a2d4e8b91",
  "paypalOrderId": "4BH88204T9182736P",
  "approvalUrl": "https://www.sandbox.paypal.com/checkoutnow?token=4BH88204T9182736P"
}
```

Errors:

| HTTP | Code                   | When                                                                                    |
| ---- | ---------------------- | --------------------------------------------------------------------------------------- |
| 401  | `UNAUTHENTICATED`      | No signed-in caller                                                                     |
| 409  | `MEMBERSHIP_ACTIVE`    | Customer's Premium is already active                                                    |
| 409  | `PURCHASE_IN_PROGRESS` | Customer has an `APPROVED` purchase or a concurrent purchase won the open-purchase rule |
| 502  | `PAYPAL_ERROR`         | PayPal could not create the order (`retryable: false`)                                  |

---

### 3.3 `POST /api/premium/purchases/{purchaseId}/capture` — CP-SUB-S01

Captures the PayPal order for a purchase after the customer approves it on PayPal and activates
Premium. No request body.

The caller's `email` claim is the contact email. It is validated before any state change or PayPal
call; a missing or invalid email returns `400 INVALID_INPUT`.

The purchase moves from `CREATED` to `APPROVED` before PayPal is called, with a stable
`PayPal-Request-Id` of `premium-capture-<purchaseId>`. A retry after an unknown PayPal outcome is
therefore safe and does not take money twice. If the purchase is already `CAPTURED`, the call
returns the existing membership result.

Response `200`:

| Field        | Type             | Rule                          |
| ------------ | ---------------- | ----------------------------- |
| `purchaseId` | string (UUID)    | CP purchase id                |
| `tier`       | `MembershipTier` | Membership tier after capture |
| `validUntil` | date or null     | Last day of Premium           |
| `active`     | boolean          | Whether Premium counts today  |

```json
{
  "purchaseId": "5f0e4f3a-88e4-4a2b-9f7c-1c6a2d4e8b91",
  "tier": "PREMIUM",
  "validUntil": "2027-01-14",
  "active": true
}
```

Errors:

| HTTP | Code                 | When                                                                                                                                                                                       |
| ---- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 400  | `INVALID_INPUT`      | Caller's contact email claim is missing or invalid                                                                                                                                         |
| 401  | `UNAUTHENTICATED`    | No signed-in caller                                                                                                                                                                        |
| 404  | `PURCHASE_NOT_FOUND` | Purchase does not exist or belongs to another customer                                                                                                                                     |
| 409  | `PURCHASE_ENDED`     | Purchase already ended (`FAILED` or no longer in a capturable state)                                                                                                                       |
| 502  | `PAYPAL_ERROR`       | PayPal definitively rejected the capture (`retryable: false`, purchase becomes `FAILED`) or did not confirm the outcome (`retryable: true`, purchase stays `APPROVED` and a retry is safe) |

---

### 3.4 `GET /api/premium/events` — CP-EVENT-S01

Lists published regional events for an active Premium customer, ordered by `startDate` ascending.
The response is a JSON array of `EventSummary` items (empty array when there are no published events).

| Field       | Type          | Rule                                                               |
| ----------- | ------------- | ------------------------------------------------------------------ |
| `eventId`   | string (UUID) |                                                                    |
| `name`      | string        | Up to 120 characters                                               |
| `summary`   | string        | Up to 300 characters                                               |
| `cityCode`  | string        | `CityRef.cityCode` from `01-shared-types.md`, for example `VN-PTO` |
| `startDate` | date          | Local date in the event city's time zone                           |
| `endDate`   | date          | On or after `startDate`                                            |

```json
[
  {
    "eventId": "d4b7e2a9-8c1f-4a6d-9e3b-0f5c7a2d8e19",
    "name": "Hung King's Temple Festival",
    "summary": "Annual festival at the Hung Temple with processions and folk games.",
    "cityCode": "VN-PTO",
    "startDate": "2027-04-12",
    "endDate": "2027-04-12"
  }
]
```

Errors:

| HTTP | Code               | When                                   |
| ---- | ------------------ | -------------------------------------- |
| 401  | `UNAUTHENTICATED`  | No signed-in caller                    |
| 403  | `PREMIUM_REQUIRED` | Customer's Premium is not active today |

---

### 3.5 `GET /api/premium/events/{eventId}` — CP-EVENT-S01

Returns the full details of one published event for an active Premium customer.

Response `200`:

| Field         | Type          | Rule                                                                  |
| ------------- | ------------- | --------------------------------------------------------------------- |
| `eventId`     | string (UUID) |                                                                       |
| `name`        | string        | Up to 120 characters                                                  |
| `summary`     | string        | Up to 300 characters                                                  |
| `description` | string        | Full content, Premium-only                                            |
| `cityCode`    | string        | `CityRef.cityCode`                                                    |
| `startDate`   | date          | Local date in the event city's time zone                              |
| `endDate`     | date          | On or after `startDate`                                               |
| `status`      | `EventStatus` | `PUBLISHED` or `ARCHIVED`; customer endpoint returns only `PUBLISHED` |

```json
{
  "eventId": "d4b7e2a9-8c1f-4a6d-9e3b-0f5c7a2d8e19",
  "name": "Hung King's Temple Festival",
  "summary": "Annual festival at the Hung Temple with processions and folk games.",
  "description": "The annual Hung King's Temple Festival in Phu Tho includes processions, folk games and traditional performances.",
  "cityCode": "VN-PTO",
  "startDate": "2027-04-12",
  "endDate": "2027-04-12",
  "status": "PUBLISHED"
}
```

Errors:

| HTTP | Code               | When                                       |
| ---- | ------------------ | ------------------------------------------ |
| 401  | `UNAUTHENTICATED`  | No signed-in caller                        |
| 403  | `PREMIUM_REQUIRED` | Customer's Premium is not active today     |
| 404  | `EVENT_NOT_FOUND`  | Event does not exist or is not `PUBLISHED` |

---

### 3.6 Favorite endpoints — CP-EVENT-M01, CP-EVENT-U01

The endpoint paths are the same at each integration level, but their interaction with the Provider
Portal differs. At Simplex and Medium, including T137, premium-service calls PP-API-12 over REST and
does not publish `rs.event.favorite`. At Ultimo (T144), premium-service uses the `rs.event.favorite`
Kafka topic instead of PP-API-12. The `cp.notification.requested` topic is CP-internal and remains
separate from this level-specific PP integration.

#### 3.6.1 `POST /api/premium/events/{eventId}/favorite` — CP-EVENT-M01, CP-EVENT-U01

Adds the event to the signed-in active Premium customer's favorites. No request body. A new favorite
is saved as active. At Simplex and Medium, premium-service calls PP-API-12 over REST to request a
suggestion; repeating the request returns the existing favorite and retries the suggestion request.
Neither level writes `rs.event.favorite`. At Ultimo (T144), premium-service writes the
`rs.event.favorite` `ADDED` message to its outbox instead.

Response for a new favorite: `201 Created`. For a repeated request that finds the existing active
favorite: `200 OK`. Both responses return the favorite representation:

| Field         | Type          | Rule                                  |
| ------------- | ------------- | ------------------------------------- |
| `favoriteId`  | string (UUID) | Opaque id of the existing or new favorite |
| `eventId`     | string (UUID) |                                       |
| `eventName`   | string        | Name of the event                     |
| `favoritedAt` | timestamp     | When the favorite was first created   |

Example `201` or repeated-request `200`:

```json
{
  "favoriteId": "6c3a9f2e-1d8b-4e7c-a2f5-3b9d0e6c1a84",
  "eventId": "d4b7e2a9-8c1f-4a6d-9e3b-0f5c7a2d8e19",
  "eventName": "Hung King's Temple Festival",
  "favoritedAt": "2027-01-20T08:15:00Z"
}
```

Errors:

| HTTP | Code                      | When                                                                  |
| ---- | ------------------------- | --------------------------------------------------------------------- |
| 401  | `UNAUTHENTICATED`         | No signed-in caller                                                   |
| 403  | `PREMIUM_REQUIRED`        | Customer's Premium is not active today                                |
| 404  | `EVENT_NOT_FOUND`         | Event does not exist or is not `PUBLISHED`                            |
| 409  | `FAVORITE_STATE_CONFLICT` | A concurrent operation prevents the requested favorite-state change  |

#### 3.6.2 `DELETE /api/premium/events/{eventId}/favorite` — CP-EVENT-M01, CP-EVENT-U01

Removes the signed-in customer's active favorite of an event. No request body. At Simplex and
Medium, this operation does not publish `rs.event.favorite`; at Ultimo (T144), premium-service writes
the `REMOVED` message to its outbox. When applicable, the CP-internal
`cp.notification.requested` `EVENT_SUGGESTION_WITHDRAWN` request follows K71 independently of the PP
integration level.

Response: `204 No Content` when the favorite is removed and also when there is no active favorite
(the repeated request is idempotent). The response has no body.

Errors:

| HTTP | Code                      | When                                                                  |
| ---- | ------------------------- | --------------------------------------------------------------------- |
| 401  | `UNAUTHENTICATED`         | No signed-in caller                                                   |
| 403  | `PREMIUM_REQUIRED`        | Customer's Premium is not active today                                |
| 404  | `EVENT_NOT_FOUND`         | Event does not exist                                                   |
| 409  | `FAVORITE_STATE_CONFLICT` | A concurrent operation prevents the requested favorite-state change  |

#### 3.6.3 `GET /api/premium/favorites` — CP-EVENT-M01, CP-EVENT-M03

Returns the signed-in active Premium customer's active favorites as a JSON array. Event details and
any available suggestion are flattened into each item. `providers` is always an array and is empty
when PP has not returned providers; it is never `null`. `suggestionGeneratedAt` is null until a
suggestion is available.

| Field                  | Type                  | Rule                                                                     |
| ---------------------- | --------------------- | ------------------------------------------------------------------------ |
| `eventId`              | string (UUID)         |                                                                          |
| `eventName`            | string                |                                                                          |
| `eventSummary`         | string                |                                                                          |
| `cityCode`             | string                | `CityRef.cityCode`                                                       |
| `cityName`             | string                |                                                                          |
| `startDate`            | date                  | Local date in the event city's time zone                                 |
| `endDate`              | date                  | On or after `startDate`                                                  |
| `favoritedAt`          | timestamp             |                                                                          |
| `searchLink`           | string (URL)          | `{CP_FRONTEND_URL}/search?cityCode={cityCode}`                           |
| `providers`            | `SuggestedProvider[]` | 0 to 2 providers, best first; fields as in `pp-provided/03-event-suggestions.md` |
| `suggestionGeneratedAt`| timestamp or null     | When PP computed the ranking; null until a suggestion is available     |

`SuggestedProvider` fields: `providerId`, `providerName`, `branchName`, `category`, `logoUrl`,
`pricePerNight` (`Money`), `overallRating`, `reviewCount`.

```json
[
  {
    "eventId": "d4b7e2a9-8c1f-4a6d-9e3b-0f5c7a2d8e19",
    "eventName": "Hung King's Temple Festival",
    "eventSummary": "Annual festival at the Hung Temple with processions and folk games.",
    "cityCode": "VN-PTO",
    "cityName": "Phu Tho",
    "startDate": "2027-04-12",
    "endDate": "2027-04-12",
    "favoritedAt": "2027-01-20T08:15:00Z",
    "searchLink": "https://cp.roomscanner.example/search?cityCode=VN-PTO",
    "providers": [
      {
        "providerId": "3e9a1c5d-7f2b-4d8e-a6c4-1b5d9f3a7e20",
        "providerName": "Lotus Garden Hospitality",
        "branchName": "Lotus Garden Viet Tri",
        "category": "HOTEL",
        "logoUrl": "https://pp.roomscanner.example/media/providers/3e9a1c5d/logo.webp",
        "pricePerNight": { "currency": "USD", "value": "32.00" },
        "overallRating": 4.7,
        "reviewCount": 86
      }
    ],
    "suggestionGeneratedAt": "2027-02-10T17:00:00Z"
  }
]
```

Errors:

| HTTP | Code               | When                                   |
| ---- | ------------------ | -------------------------------------- |
| 401  | `UNAUTHENTICATED`  | No signed-in caller                    |
| 403  | `PREMIUM_REQUIRED` | Customer's Premium is not active today |

---

## 4. Admin endpoints

All admin endpoints require role `ADMIN`. A signed-in non-admin caller receives `403 FORBIDDEN`.

### `SaveEventRequest`

Request body for `POST /api/premium/admin/events` and `PUT /api/premium/admin/events/{eventId}`:

| Field         | Type   | Required | Rule                                                                        |
| ------------- | ------ | -------- | --------------------------------------------------------------------------- |
| `name`        | string | yes      | Not blank, up to 120 characters                                             |
| `summary`     | string | yes      | Not blank, up to 300 characters                                             |
| `description` | string | yes      | Not blank; Premium-only content                                             |
| `cityCode`    | string | yes      | Not blank, up to 6 characters; must be a city in `city_replica` / PP-API-01 |
| `startDate`   | date   | yes      | Local date in the city's time zone                                          |
| `endDate`     | date   | yes      | On or after `startDate`                                                     |

```json
{
  "name": "Hung King's Temple Festival",
  "summary": "Annual festival at the Hung Temple with processions and folk games.",
  "description": "The annual Hung King's Temple Festival in Phu Tho includes processions, folk games and traditional performances.",
  "cityCode": "VN-PTO",
  "startDate": "2027-04-12",
  "endDate": "2027-04-12"
}
```

### `EventDetail`

Response object for admin endpoints and customer event detail:

| Field         | Type          | Rule                      |
| ------------- | ------------- | ------------------------- |
| `eventId`     | string (UUID) |                           |
| `name`        | string        |                           |
| `summary`     | string        |                           |
| `description` | string        |                           |
| `cityCode`    | string        |                           |
| `startDate`   | date          |                           |
| `endDate`     | date          |                           |
| `status`      | `EventStatus` | `PUBLISHED` or `ARCHIVED` |

### 4.1 `GET /api/premium/admin/events`

Lists all events, published and archived, ordered by `startDate` ascending. Response `200`: array of
`EventDetail`.

Errors: `401 UNAUTHENTICATED`, `403 FORBIDDEN`.

### 4.2 `POST /api/premium/admin/events`

Creates a `PUBLISHED` event. Request body: `SaveEventRequest`. Response `201`: `EventDetail`.

Errors:

| HTTP | Code              | When                                                  |
| ---- | ----------------- | ----------------------------------------------------- |
| 400  | `INVALID_INPUT`   | Validation failed, invalid dates, or unsupported city |
| 401  | `UNAUTHENTICATED` | No signed-in caller                                   |
| 403  | `FORBIDDEN`       | Caller is not an `ADMIN`                              |

Example `201`:

```json
{
  "eventId": "d4b7e2a9-8c1f-4a6d-9e3b-0f5c7a2d8e19",
  "name": "Hung King's Temple Festival",
  "summary": "Annual festival at the Hung Temple with processions and folk games.",
  "description": "The annual Hung King's Temple Festival in Phu Tho includes processions, folk games and traditional performances.",
  "cityCode": "VN-PTO",
  "startDate": "2027-04-12",
  "endDate": "2027-04-12",
  "status": "PUBLISHED"
}
```

### 4.3 `PUT /api/premium/admin/events/{eventId}`

Edits an existing event. Request body: `SaveEventRequest`. Response `200`: updated `EventDetail`.
At Ultimo (T144), when `startDate` or `endDate` changes, premium-service re-sends `rs.event.favorite`
`ADDED` with the new dates for every active favorite of the event.

Errors: `400 INVALID_INPUT`, `401 UNAUTHENTICATED`, `403 FORBIDDEN`, `404 EVENT_NOT_FOUND`,
`409 EVENT_STATE_CONFLICT`.

### 4.4 `DELETE /api/premium/admin/events/{eventId}`

Archives a `PUBLISHED` event. No request body. Response `200`: `EventDetail` with
`status = ARCHIVED`. Customers no longer see the event.

Errors: `401 UNAUTHENTICATED`, `403 FORBIDDEN`, `404 EVENT_NOT_FOUND`, `409 EVENT_STATE_CONFLICT`
(event is not `PUBLISHED`).

### 4.5 `POST /api/premium/admin/events/{eventId}/restore`

Restores an `ARCHIVED` event to `PUBLISHED`. No request body. Response `200`: `EventDetail` with
`status = PUBLISHED`.

Errors: `401 UNAUTHENTICATED`, `403 FORBIDDEN`, `404 EVENT_NOT_FOUND`, `409 EVENT_STATE_CONFLICT`
(event is not `ARCHIVED`).

---

## 5. CP-internal Kafka topics

Both internal topics use the envelope of [00-conventions.md](../00-conventions.md) section 8.2 and
the Kafka access rules of section 8.4. They start with `cp.`, so no Provider Portal SASL user has
access to them. Each internal topic is created by its consuming service, with 3 partitions.

| Topic                       | Producer        | Consumer             | Created by           | Key                                                       | Payload                 | API             |
| --------------------------- | --------------- | -------------------- | -------------------- | --------------------------------------------------------- | ----------------------- | --------------- |
| `cp.membership.changed`     | premium-service | order-service        | order-service        | `customerId`                                              | `MembershipChanged`     | premium-service |
| `cp.notification.requested` | premium-service | notification-service | notification-service | `customerId` (same value as `recipientId` in the payload) | `NotificationRequested` | premium-service |

Envelope values for one-way messages: `source = "CP"`, `type` and `version` as below,
`correlationId` = the business event id (new per business change and kept on a resend), `messageId`
new per message including resends. Delivery is at least once. Request-only envelope fields
(`replyTo`, `attempt`, response `status`, `error`) are not used.

### 5.1 `cp.membership.changed`

Published by premium-service when Premium is bought (`reason = PURCHASED`) and by the daily expiry
job when Premium ends (`reason = EXPIRED`). Written to `outbox_message` in the same transaction as
the membership change. Consumed by order-service to keep `membership_replica` for the Premium
discount.

Envelope: `type = "MembershipChanged"`, `version = 1`.

| Field        | Type                     | Required | Rule                                                                                         |
| ------------ | ------------------------ | -------- | -------------------------------------------------------------------------------------------- |
| `customerId` | string (UUID)            | yes      | Customer whose membership changed; also the Kafka key                                        |
| `tier`       | `MembershipTier`         | yes      | `PREMIUM` after a purchase or expiry update; `STANDARD` when ended                           |
| `validUntil` | date or null             | yes      | Last day of Premium; null when `STANDARD`                                                    |
| `reason`     | `MembershipChangeReason` | yes      | `PURCHASED` or `EXPIRED`                                                                     |
| `changedAt`  | timestamp                | yes      | Commit time of the `membership` row (`membership.updated_at`), taken from the database clock |

Order-service ignores an event whose `changedAt` is older than or equal to its stored
`membership_replica.source_changed_at`, so replays and out-of-order records cannot overwrite a newer
tier. A consumer must handle a repeated delivery without changing the result.

Payload example:

```json
{
  "customerId": "b0e4d2f0-2f1d-4a54-9d71-0d7c4a8e5f12",
  "tier": "PREMIUM",
  "validUntil": "2027-01-14",
  "reason": "PURCHASED",
  "changedAt": "2026-01-15T08:30:00Z"
}
```

Full envelope example:

```json
{
  "messageId": "37f3c1d0-6b8e-4f1c-9a7c-4e2b9d1a6f30",
  "correlationId": "5a9c2e14-7f3b-4a8e-b6d1-2c8f0a4e9b57",
  "type": "MembershipChanged",
  "version": 1,
  "source": "CP",
  "sentAt": "2026-01-15T08:30:00Z",
  "payload": {
    "customerId": "b0e4d2f0-2f1d-4a54-9d71-0d7c4a8e5f12",
    "tier": "PREMIUM",
    "validUntil": "2027-01-14",
    "reason": "PURCHASED",
    "changedAt": "2026-01-15T08:30:00Z"
  }
}
```

Errors: not a request/response topic; no response is sent. Invalid messages are handled by the
consumer's normal error handling; the producer retries through its outbox.

### 5.2 `cp.notification.requested`

Published by premium-service when PP's event suggestion is eligible for delivery
(`EVENT_SUGGESTION`), when a customer removes a favorite and a waiting suggestion must be withdrawn
(`EVENT_SUGGESTION_WITHDRAWN`, K71), and by the daily expiry job for the expiry email
(`MEMBERSHIP_EXPIRED`). Consumed by notification-service.

Envelope: `type = "NotificationRequested"`, `version = 1`. Key is `customerId` (the value the payload
carries as `recipientId`).

| Field               | Type                      | Required                                                                                           | Rule                                                                                                                                                                      |
| ------------------- | ------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `recipientId`       | string (UUID)             | yes                                                                                                | Customer receiving the notification; equals the Kafka key                                                                                                                 |
| `type`              | `NotificationRequestType` | yes                                                                                                | `EVENT_SUGGESTION`, `EVENT_SUGGESTION_WITHDRAWN` or `MEMBERSHIP_EXPIRED`                                                                                                  |
| `channel`           | `NotificationChannel`     | yes                                                                                                | `IN_APP` for event suggestions and withdrawals; `EMAIL` for `MEMBERSHIP_EXPIRED`                                                                                          |
| `email`             | string                    | required only for `MEMBERSHIP_EXPIRED`                                                             | Recipient email address from `membership.contact_email`; omitted for other types                                                                                          |
| `premiumValidUntil` | date                      | present for `EVENT_SUGGESTION`                                                                     | Last day of Premium; notification-service drops a waiting suggestion after this date; omitted for `EVENT_SUGGESTION_WITHDRAWN` and `MEMBERSHIP_EXPIRED`                   |
| `title`             | string                    | present for `EVENT_SUGGESTION` and `MEMBERSHIP_EXPIRED`                                            | Notification title; omitted for `EVENT_SUGGESTION_WITHDRAWN`                                                                                                              |
| `data`              | object                    | required for `EVENT_SUGGESTION` and `EVENT_SUGGESTION_WITHDRAWN`; omitted for `MEMBERSHIP_EXPIRED` | `EVENT_SUGGESTION`: the `EventSuggestion` fields (`favoriteId`, `event`, `providers`, `searchLink`, `generatedAt`); `EVENT_SUGGESTION_WITHDRAWN`: `{ "favoriteId": ... }` |

`type` values:

| Value                        | Meaning                                                             |
| ---------------------------- | ------------------------------------------------------------------- |
| `EVENT_SUGGESTION`           | Show an in-app notification with the up to two suggested providers  |
| `EVENT_SUGGESTION_WITHDRAWN` | Drop waiting `EVENT_SUGGESTION` notifications for this `favoriteId` |
| `MEMBERSHIP_EXPIRED`         | Send the Premium expiry email through the email provider            |

Examples:

`EVENT_SUGGESTION`:

```json
{
  "recipientId": "b0e4d2f0-2f1d-4a54-9d71-0d7c4a8e5f12",
  "type": "EVENT_SUGGESTION",
  "channel": "IN_APP",
  "premiumValidUntil": "2028-01-14",
  "title": "Hung King's Temple Festival",
  "data": {
    "favoriteId": "6c3a9f2e-1d8b-4e7c-a2f5-3b9d0e6c1a84",
    "event": {
      "eventId": "d4b7e2a9-8c1f-4a6d-9e3b-0f5c7a2d8e19",
      "name": "Hung King's Temple Festival",
      "summary": "Annual festival at the Hung Temple with processions and folk games.",
      "city": {
        "cityCode": "VN-PTO",
        "name": "Phu Tho",
        "countryCode": "VN",
        "timeZone": "Asia/Ho_Chi_Minh"
      },
      "startDate": "2027-04-12",
      "endDate": "2027-04-12"
    },
    "providers": [
      {
        "providerId": "3e9a1c5d-7f2b-4d8e-a6c4-1b5d9f3a7e20",
        "providerName": "Lotus Garden Hospitality",
        "branchName": "Lotus Garden Viet Tri",
        "category": "HOTEL",
        "logoUrl": "https://pp.roomscanner.example/media/providers/3e9a1c5d/logo.webp",
        "pricePerNight": { "currency": "USD", "value": "32.00" },
        "overallRating": 4.7,
        "reviewCount": 86
      }
    ],
    "searchLink": "https://cp.roomscanner.example/search?cityCode=VN-PTO",
    "generatedAt": "2027-02-10T17:00:00Z"
  }
}
```

`EVENT_SUGGESTION_WITHDRAWN`:

```json
{
  "recipientId": "b0e4d2f0-2f1d-4a54-9d71-0d7c4a8e5f12",
  "type": "EVENT_SUGGESTION_WITHDRAWN",
  "channel": "IN_APP",
  "data": {
    "favoriteId": "6c3a9f2e-1d8b-4e7c-a2f5-3b9d0e6c1a84"
  }
}
```

`MEMBERSHIP_EXPIRED`:

```json
{
  "recipientId": "b0e4d2f0-2f1d-4a54-9d71-0d7c4a8e5f12",
  "type": "MEMBERSHIP_EXPIRED",
  "channel": "EMAIL",
  "email": "linh.nguyen@example.com",
  "title": "Your Premium membership has ended"
}
```

Ordering: `EVENT_SUGGESTION` and `EVENT_SUGGESTION_WITHDRAWN` use the same key (`customerId`), so
they go to the same partition and the withdrawal cannot overtake the suggestion it cancels.
Notification-service records each envelope `messageId` in `processed_message`, so a repeated delivery
is ignored.

Errors: not a request/response topic; no response is sent.

---

## 6. PP topics and APIs used by premium-service (unchanged from 1.0.0)

| Topic / API                               | Direction                                            | Contract                                                                                            | Change in 2.0.0 |
| ----------------------------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------- |
| `rs.event.favorite`                       | premium-service publishes → PP at Ultimo only        | [03-regional-event-topics.md](03-regional-event-topics.md), `EventFavorite`                         | None            |
| `rs.event.notification`                   | PP publishes → premium-service at Ultimo only        | [../pp-provided/03-event-suggestions.md](../pp-provided/03-event-suggestions.md), `EventSuggestion` | None            |
| `GET {PP}/locations/cities` (PP-API-01)   | premium-service calls PP over REST once per 24 hours | [../pp-provided/01-search-catalogue.md](../pp-provided/01-search-catalogue.md)                      | None            |
| `POST {PP}/event-suggestions` (PP-API-12) | premium-service calls PP at Simplex and Medium only  | [../pp-provided/03-event-suggestions.md](../pp-provided/03-event-suggestions.md)                    | None            |

`rs.event.favorite.dlt` is owned and read by PP; premium-service does not publish to it.

---

## 7. Requirement coverage

| Requirement  | Covered by                                                                                                                                              |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CP-SUB-S01   | `GET /api/premium/membership`, `POST /api/premium/purchases`, `POST /api/premium/purchases/{purchaseId}/capture`, `cp.membership.changed` (`PURCHASED`) |
| CP-SUB-S02   | `GET /api/premium/membership`, `cp.membership.changed` (`EXPIRED`), `cp.notification.requested` (`MEMBERSHIP_EXPIRED`)                                  |
| CP-EVENT-S01 | `GET /api/premium/events`, `GET /api/premium/events/{eventId}`, `/api/premium/admin/events` endpoints                                                   |
| CP-EVENT-M01 | favorite endpoints, `GET /api/premium/favorites`                                                                                                        |
| CP-EVENT-M02 | favorite endpoints and PP-API-12 over REST at Simplex/Medium; `rs.event.favorite` and `rs.event.notification` at Ultimo (see 1.0.0 docs)                 |
| CP-EVENT-M03 | `GET /api/premium/favorites`, `cp.notification.requested` (`EVENT_SUGGESTION`)                                                                          |
| CP-EVENT-U01 | favorite endpoints and `rs.event.favorite` at Ultimo (see 1.0.0 doc)                                                                                    |
| CP-EVENT-U02 | `rs.event.notification` consumer, `cp.notification.requested` (`EVENT_SUGGESTION`, `EVENT_SUGGESTION_WITHDRAWN`)                                        |
| CP-EVENT-U03 | `POST`/`PUT /api/premium/admin/events` resending `ADDED` on date change; PP owns publication timing                                                     |
