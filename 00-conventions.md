# Conventions

Status: proposed by CP, agreed by PP (review [04-pp-review-of-cp-draft.md](04-pp-review-of-cp-draft.md)). These rules apply to every API in this repository.

## 1. Transport per level

| Level | Transport | Requirements |
|---|---|---|
| Simplex | REST over HTTP. A team may test against a standalone mock of the partner built from this contract. | INT-S01, INT-S02 |
| Medium | REST over HTTPS between the real subsystems, with partner authentication. One reply uses a WebSocket message (EXP-PP-11). | INT-M01, INT-M02, INT-M03 |
| Ultimo | Kafka request/response. Every request topic has its own response topic, and every response carries the correlation ID of its request. | INT-U01, INT-U02, INT-U03 |

At Ultimo the Kafka topics replace the REST endpoints of the same interaction, so one interaction never runs on both. APIs marked "REST only" stay on REST at every level.

## 2. Base URLs

| Supplier | Base URL |
|---|---|
| PP | `{PP_GATEWAY_URL}/api/v1/partner` |
| CP | `{CP_GATEWAY_URL}/api/v1/partner` |

The variables are set per environment in each team's deployment registry. Partner endpoints are separate from the endpoints each subsystem serves to its own frontend. Paths in this repository are relative to these base URLs, and `{PP}` or `{CP}` in front of a path names the supplier.

## 3. Partner authentication (INT-M03)

Each subsystem issues one API key to its partner. Keys are kept in environment variables and are never committed.

| Header | Type | Example | Rule |
|---|---|---|---|
| `X-Partner-Id` | string, `CP` or `PP` | `CP` | Identity of the caller |
| `X-Api-Key` | string | (secret) | Must equal the key issued to that caller |
| `X-Request-Id` | string (UUID) | `7c1e9a52-0d6e-4c8b-a4a1-5d2f0b9e3c10` | Logged by both sides for tracing |

- A missing or unknown key returns `401 Unauthorized`.
- A known partner calling an endpoint it is not allowed to use returns `403 Forbidden`.
- On Kafka each service of a subsystem connects with its own SASL/SCRAM user over TLS (`SASL_SSL`). Topic ACLs let each user write only the topics its service produces and read only the topics its service consumes ([02-kafka-topics.md](02-kafka-topics.md)). The producer quotas that each subsystem's users share are in section 4 of [03-quality-attributes.md](03-quality-attributes.md).

## 4. Data formats

| Kind | Format | Example |
|---|---|---|
| Identifier | UUID string | `"0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40"` |
| Date | ISO-8601 local date `YYYY-MM-DD`, in the time zone of the branch or event city | `"2026-12-24"` |
| Timestamp | ISO-8601 in UTC | `"2026-11-19T08:30:00Z"` |
| Money | object with `currency` (ISO-4217) and `value` (decimal string with two places) | `{ "currency": "USD", "value": "45.00" }` |
| Country | ISO-3166-1 alpha-2 | `"VN"` |
| Phone | E.164 | `"+84901234567"` |
| Enumeration | UPPER_SNAKE_CASE string | `"DOUBLE_BED"` |
| Field name | camelCase | `checkIn` |
| List in a query string | comma-separated values | `roomTypes=SINGLE_TWIN_BED,DOUBLE_BED` |

A stay from `checkIn` to `checkOut` covers the nights from `checkIn` up to the night before `checkOut`.

## 5. Pagination

Lists that support lazy loading (CP-SEARCH-M02, PP-SEARCH-M02) take two query parameters and return two fields.

| Parameter | Type | Rule |
|---|---|---|
| `limit` | integer | 1 to 50, default 20 |
| `cursor` | string, optional | Opaque value taken from the previous page |

| Response field | Type | Rule |
|---|---|---|
| `items` | array | Items of this page |
| `nextCursor` | string or null | Send it as `cursor` to load the next page; null on the last page |

## 6. Errors

Every REST error, and every Kafka response with `status` `ERROR`, uses this object.

```json
{
  "error": {
    "code": "QUANTITY_EXCEEDS_GUESTS",
    "message": "Requested room quantity (5) is greater than adults plus children (4).",
    "retryable": false,
    "details": { "quantity": 5, "guests": 4 }
  },
  "requestId": "7c1e9a52-0d6e-4c8b-a4a1-5d2f0b9e3c10"
}
```

| Field | Type | Rule |
|---|---|---|
| `error.code` | string | Stable code, listed with each API |
| `error.message` | string | Readable text that a frontend may show |
| `error.retryable` | boolean | True when the same request may succeed later |
| `error.details` | object, optional | Extra values about the error |
| `requestId` | string (UUID) | The `X-Request-Id` of the request, or the Kafka `correlationId` |

| HTTP status | Use |
|---|---|
| 400 | Invalid input |
| 401, 403 | Partner authentication or authorization failed |
| 404 | Resource not found |
| 409 | Conflict with the current state, for example not enough rooms |
| 410 | Resource expired, for example a quote |
| 422 | Business rule violated |
| 429 | Rate limit reached, code `RATE_LIMITED`; the `Retry-After` header gives the seconds to wait. The thresholds of both sides are in section 4 of [03-quality-attributes.md](03-quality-attributes.md) |
| 503 | Destination unavailable because its circuit is open or no instance is healthy, for example `SEARCH_UNAVAILABLE` or `BOOKING_UNAVAILABLE`; `retryable` is true |

**`INVALID_REQUEST` (added in 2.0.0).** PP answers a Kafka request on `rs.search.*` or `rs.booking.*` with `INVALID_REQUEST` when a required field is missing or a value has the wrong type. It counts as HTTP 400 and `retryable` is false, so the requester does not resend it. When the API lists a more specific code for the case, for example `INVALID_FILTER` or `INVALID_DATE_RANGE`, PP sends that code instead.

## 7. Idempotency

Requests that change state send an `Idempotency-Key` header. The supplier stores the first result for 24 hours and returns it again for a repeated key without repeating the effect. CP uses its `orderId` as the key when it creates a booking, so a resent request never reserves rooms twice.

## 8. Kafka (Ultimo)

### 8.1 Topic names

Request/response pairs are named `rs.<domain>.<action>.request` and `rs.<domain>.<action>.response`. One-way messages are named `rs.<domain>.<event>`.

Topics shared by the two teams start with `rs.`. Each team's internal topics start with `cp.` or `pp.`, for example `cp.membership.changed`, and no SASL user of the other team has access to them. Topics with the shared PMS are named in the two-squad PMS contract.

### 8.2 Envelope

The value of every Kafka message is this envelope. The message key of each topic is given in [02-kafka-topics.md](02-kafka-topics.md).

| Field | Type | Rule |
|---|---|---|
| `messageId` | string (UUID) | New for every message, including resends |
| `correlationId` | string (UUID) | Request: the request ID, the same on every resend. Response: copied from the request. One-way message: the ID of the business event. |
| `type` | string | Payload type, for example `RatingStatisticsRequest` |
| `version` | integer | Payload schema version, starting at 1 |
| `source` | string, `CP` or `PP` | Producer |
| `replyTo` | string, requests only | Topic that must receive the response |
| `attempt` | integer, requests only | 1 on the first send, increased by 1 on each resend |
| `sentAt` | timestamp | Time the producer sent the message |
| `status` | string, responses only | `OK` or `ERROR` |
| `error` | object, responses only | The `error` object of section 6 when `status` is `ERROR` |
| `payload` | object or null | Defined with each API; null on an error response |

Messages on the PMS topics (`pms.*`) use this envelope with the extensions of the two-squad PMS contract (`pms-master`, part 1, section 4.1, and part 3, section 4.1): `source` also takes `PMS`, `squadCode` (pattern `^SQUAD-[0-9]+$`) is added, and `deadlineAt` appears on a create that the PMS forwards to the owning Provider Portal. They are not used on the `rs.*` topics of this contract.

```json
{
  "messageId": "1b6e9d3a-7c2f-4a8e-9d5b-2f0c6a3e8b17",
  "correlationId": "f2a7c4e9-5b1d-4c3a-8e6f-9d2b0a5c7e38",
  "type": "RatingStatisticsRequest",
  "version": 1,
  "source": "PP",
  "replyTo": "rs.rating.statistics.response",
  "attempt": 1,
  "sentAt": "2026-11-19T08:30:00Z",
  "payload": {
    "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40",
    "scope": "FULL"
  }
}
```

### 8.3 Request and response rules (INT-U02, INT-U03)

- The requester keeps a pending entry for each `correlationId` and matches every response by that ID. A response with an unknown `correlationId` is logged and dropped.
- The requester waits 10 seconds for a response. On a timeout, or on an `ERROR` response with `retryable` true, it resends the request through Kafka with a new `messageId`, the same `correlationId`, and `attempt` increased by 1. The resends wait 2, 4 and 8 seconds. After the fourth attempt the request fails and the user sees the error.
- The responder handles each `correlationId` once. When a resend arrives for a request it already handled, it sends the stored response again.
- Consumers commit offsets only after processing. Delivery is therefore at least once, and handling by `correlationId` stops an effect from happening twice.

### 8.4 Topic ownership

The subsystem that consumes a topic creates it and sets its partitions and retention. The two regional-event topics are the exception: CP creates both of them (PP-EVENT-U01). Every topic has 3 partitions, so two or more instances of the consuming service can share the load and one can take over when another fails. Both teams use one Kafka broker on Machine 4 (DEP-U04).

## 9. Data minimisation (BE-M05)

Only the fields listed in this repository cross the boundary. PP never receives customer passwords, passport numbers or card data. CP never receives provider credentials or private provider account data.
