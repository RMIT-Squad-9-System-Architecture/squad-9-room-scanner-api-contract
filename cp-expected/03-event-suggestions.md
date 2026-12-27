# Event suggestions (expected from PP)

Status: **Expected**. CP wrote this from the consumer side. It becomes part of the contract once it is matched with the APIs that PP provides.

When a Premium customer favorites a regional event, PP suggests the two most highly rated providers in the event's city. CP owns events, favorites and their display, and PP does not take over event administration (PP-EVENT-S01).

| ID | Level | Transport | Requirements |
|---|---|---|---|
| EXP-PP-11 | Simplex | CP calls `POST {PP}/event-suggestions` and PP answers in the REST response | PP-EVENT-S02 |
| EXP-PP-11 | Medium | CP calls `POST {PP}/event-suggestions`, PP answers `202 Accepted` and then sends the result as a WebSocket message | PP-EVENT-M01, CP-EVENT-M02, CP-EVENT-M03 |
| EXP-PP-11 | Ultimo | CP publishes `EventFavorite` on `rs.event.favorite`, and PP publishes `EventSuggestion` on `rs.event.notification` at the agreed time | PP-EVENT-U01, PP-EVENT-U02, CP-EVENT-U01, CP-EVENT-U03 |

CP consumer: premium-service at every level (REST call at Simplex, REST call and WebSocket subscription at Medium, Kafka at Ultimo).

## Request

The body of `POST {PP}/event-suggestions` is the `EventFavorite` object of [CP-API-05](../cp-provided/03-regional-event-topics.md) without `action`. The header `Idempotency-Key` is the `favoriteId`.

## `EventSuggestion`

The Simplex 200 body, the Medium WebSocket message and the Ultimo payload all have this shape.

| Field | Type | Rule |
|---|---|---|
| `favoriteId` | string (UUID) | Copied from the request |
| `event.eventId` | string (UUID) | Copied from the request |
| `event.name` | string | Copied from the request |
| `event.summary` | string | Copied from the request; up to 300 characters; shown as the brief event information of the notification (CP-EVENT-M03) |
| `event.city` | CityRef | Copied from the request |
| `event.startDate`, `event.endDate` | date | Copied from the request |
| `providers` | SuggestedProvider[] | 0 to 2 items, best first |
| `searchLink` | string (URL) | Copied from the request |
| `generatedAt` | timestamp | |

`SuggestedProvider` (PP-EVENT-S02, CP-EVENT-M02)

| Field | Type | Rule |
|---|---|---|
| `providerId` | string (UUID) | |
| `providerName` | string | Accommodation provider's name |
| `branchName` | string | Name of the property in the event city |
| `category` | ProviderCategory | Provider type |
| `logoUrl` | string (URL) or null | Public URL in PP's object storage. It does not expire, so CP may cache it and keep it in stored orders and event suggestions |
| `pricePerNight` | Money | Lowest price per night among its available rooms in the city |
| `overallRating` | number or null | Taken from CP-API-02 |
| `reviewCount` | integer | Copied from PP's rating snapshot of CP-API-02; tie-breaker of the ranking and shown next to the rating (CP-EVENT-M03) |

Ranking: highest `overallRating` first, then larger `reviewCount`, then provider name from A to Z. Providers without reviews come after rated ones. Only providers with available rooms in the event city are suggested (CP-EVENT-U01).

```json
{
  "favoriteId": "6c3a9f2e-1d8b-4e7c-a2f5-3b9d0e6c1a84",
  "event": {
    "eventId": "d4b7e2a9-8c1f-4a6d-9e3b-0f5c7a2d8e19",
    "name": "Hung King's Temple Festival",
    "summary": "Annual festival at the Hung Temple with processions and folk games.",
    "city": { "cityCode": "VN-PTO", "name": "Phu Tho", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" },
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
    },
    {
      "providerId": "7b2f6d1a-9e4c-4a3b-8d7f-2c6e0a4b9d15",
      "providerName": "Hill View Homestay",
      "branchName": "Hill View Homestay Viet Tri",
      "category": "HOMESTAY",
      "logoUrl": null,
      "pricePerNight": { "currency": "USD", "value": "18.00" },
      "overallRating": 4.5,
      "reviewCount": 40
    }
  ],
  "searchLink": "https://cp.roomscanner.example/search?cityCode=VN-PTO",
  "generatedAt": "2027-02-10T17:00:00Z"
}
```

Errors

| Code | HTTP | When |
|---|---|---|
| `UNKNOWN_CITY` | 400 | `event.city.cityCode` is not in EXP-PP-01 |
| `EVENT_ENDED` | 422 | `event.endDate` is in the past |
| `INVALID_EVENT` | 400 | A required field is missing, or `endDate` is before `startDate` (R-11) |
| `SUGGESTION_NOT_READY` | 404 | Answer of `GET {PP}/event-suggestions/{favoriteId}` (R-08) when PP has no stored suggestion for the favorite yet (R-11) |

## Medium: WebSocket message

PP exposes STOMP over WebSocket at `{PP_GATEWAY_URL}/ws/partner`. The CP backend connects with `X-Partner-Id` and `X-Api-Key` in the STOMP `CONNECT` headers and subscribes to `/topic/partner/event-suggestions`. Each message body is one `EventSuggestion`. CP matches it to the request by `favoriteId` and pushes it to the customer's browser (CP-EVENT-M03).

The REST answer at Medium is `202 Accepted` with this body:

```json
{ "favoriteId": "6c3a9f2e-1d8b-4e7c-a2f5-3b9d0e6c1a84", "status": "ACCEPTED" }
```

### Recovering a missed message

When the WebSocket connection of premium-service was down, premium-service calls `GET {PP}/event-suggestions/{favoriteId}` for every active favorite that has no stored suggestion yet. It sends the partner headers of [00-conventions.md](../00-conventions.md) section 3. This counts toward the limit of 5 event-suggestion requests per second.

| Status | Body | When | What CP does |
|---|---|---|---|
| 200 | The stored `EventSuggestion` | PP has already computed the suggestion | Stores it and forwards it to the customer if the favorite is still active and Premium is active |
| 404 | Error object with `SUGGESTION_NOT_READY` | No suggestion exists yet for this `favoriteId` | Tries again after the next reconnection |

## Ultimo: publication time (CP-EVENT-U03, PP-EVENT-U02)

PP stores each `ADDED` favorite and publishes its `EventSuggestion` on `rs.event.notification`:

- **immediately**, when the favorite is made on or after `startDate` minus 60 days and the event has not ended;
- **at 00:00 on `startDate` minus 60 days**, in the time zone of the event city, when the favorite is made earlier.

A `REMOVED` message cancels a notification that has not been published. A new `ADDED` message for the same `favoriteId` with changed dates recomputes the time when nothing has been published yet. PP never publishes two notifications for one favorite.

Two months are counted as 60 days, which matches the example in the Customer Portal SRS (CP-EVENT-U03):

| Customer | Event start | Favorited on | Window opens | Published |
|---|---|---|---|---|
| Tim | 2027-04-12 | 2027-02-15 | 2027-02-11 | Immediately, on 2027-02-15 |
| Andy | 2027-04-12 | 2026-12-12 | 2027-02-11 | 2027-02-11 00:00 Asia/Ho_Chi_Minh (2027-02-10T17:00:00Z) |

### Dead-letter topic `rs.event.favorite.dlt`

At Ultimo, PP does not answer an invalid favorite with an error message. It logs the favorite, publishes it on `rs.event.favorite.dlt`, and publishes nothing on `rs.event.notification`. PP creates this topic and reads it. CP does not consume it. A valid favorite also goes there when PP's Search still gives no answer after PP's last attempt (added in 2.0.0). Key: `eventId`. In the envelope of [00-conventions.md](../00-conventions.md) section 8.2, `type` is `RejectedEventFavorite`, `source` is `PP`, `correlationId` is the `favoriteId`, and `replyTo`, `attempt` and `status` are absent. CP prevents an invalid favorite by validating the event before it is saved: the city must exist in CP's copy of the supported cities and `endDate` must not be before `startDate`.

| Field | Type | Rule |
|---|---|---|
| `rejectedAt` | timestamp | When PP rejected the favorite |
| `error` | object | `code`, `message`, `retryable`, `details` as in conventions section 6; `code` is `INVALID_EVENT`, `UNKNOWN_CITY`, `EVENT_ENDED` or `SEARCH_UNAVAILABLE` (PP's Search did not answer, added in 2.0.0); `retryable` is false |
| `original` | EventFavorite or null | The message as received; null if it could not be parsed |

```json
{
  "messageId": "9a4d1f7c-3e2b-4b6a-8c5d-0e7f1a2b3c4d",
  "correlationId": "6c3a9f2e-1d8b-4e7c-a2f5-3b9d0e6c1a84",
  "type": "RejectedEventFavorite",
  "version": 1,
  "source": "PP",
  "sentAt": "2027-02-15T09:12:44Z",
  "payload": {
    "rejectedAt": "2027-02-15T09:12:44Z",
    "error": {
      "code": "INVALID_EVENT",
      "message": "event.endDate (2027-04-10) is before event.startDate (2027-04-12).",
      "retryable": false,
      "details": { "field": "event.endDate" }
    },
    "original": {
      "favoriteId": "6c3a9f2e-1d8b-4e7c-a2f5-3b9d0e6c1a84",
      "action": "ADDED",
      "event": {
        "eventId": "d4b7e2a9-8c1f-4a6d-9e3b-0f5c7a2d8e19",
        "name": "Hung King's Temple Festival",
        "summary": "Annual festival at the Hung Temple with processions and folk games.",
        "city": { "cityCode": "VN-PTO", "name": "Phu Tho", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" },
        "startDate": "2027-04-12",
        "endDate": "2027-04-10"
      },
      "favoritedAt": "2027-02-15T09:00:00Z",
      "searchLink": "https://cp.roomscanner.example/search?cityCode=VN-PTO"
    }
  }
}
```

## Owners on the CP side

| Interface | CP service | Role |
|---|---|---|
| `POST {PP}/event-suggestions` | premium-service | Calls it at Simplex and Medium |
| WebSocket `/topic/partner/event-suggestions` | premium-service | Subscribes and matches by `favoriteId` |
| `GET {PP}/event-suggestions/{favoriteId}` | premium-service | Calls it to recover a missed message |
| `rs.event.favorite` | premium-service | Produces `EventFavorite` |
| `rs.event.notification` | premium-service | Consumes `EventSuggestion` |
| `rs.event.favorite.dlt` | none | Created and read by PP |
