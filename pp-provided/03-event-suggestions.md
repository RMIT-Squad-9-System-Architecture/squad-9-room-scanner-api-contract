# Event suggestions (provided by PP)

Status: **Provided** by PP. Answers EXP-PP-11: **Matched**, with the delivery rules below made explicit.

CP owns regional events, favorites, topics and their display; PP never administers events or favorites (PP-EVENT-S01). When a Premium customer favorites an event, PP returns the two most highly rated providers with available rooms in the event city. The benefit is Premium-only: CP sends only favorites of active Premium customers and shows notifications only to them (CP-EVENT-M01, CP-EVENT-U02). PP receives an opaque `favoriteId`, never the customer's identity.

| ID | Level | Transport | Requirements |
|---|---|---|---|
| PP-API-12 | Simplex | CP calls `POST {PP}/event-suggestions`; PP answers `EventSuggestion` in the 200 response | PP-EVENT-S01, PP-EVENT-S02, CP-EVENT-M02 |
| PP-API-12 | Medium | CP calls `POST {PP}/event-suggestions`; PP answers `202 Accepted`, then pushes `EventSuggestion` as a WebSocket message | PP-EVENT-M01, CP-EVENT-M02, CP-EVENT-M03 |
| PP-API-12 | Ultimo | CP publishes `EventFavorite` on `rs.event.favorite`; PP publishes `EventSuggestion` on `rs.event.notification` at the agreed time. Both topics are created by CP | PP-EVENT-U01, PP-EVENT-U02, CP-EVENT-U01, CP-EVENT-U03 |

## Request

The body of `POST {PP}/event-suggestions` is the `EventFavorite` object of [CP-API-05](../cp-provided/03-regional-event-topics.md) without `action`. Header `Idempotency-Key` = `favoriteId`. A repeated request returns the stored result.

## `EventSuggestion`

The Simplex 200 body, the Medium WebSocket message and the Ultimo Kafka payload all have this shape, so CP has one parser for all levels.

| Field | Type | Rule |
|---|---|---|
| `favoriteId` | string (UUID) | Copied from the request |
| `event.eventId` | string (UUID) | Copied |
| `event.name` | string | Copied |
| `event.summary` | string | Copied; brief event information for the notification (PP-EVENT-U01) |
| `event.city` | CityRef | Copied; the event location |
| `event.startDate`, `event.endDate` | date | Copied |
| `providers` | SuggestedProvider[] | 0 to 2 items, best first |
| `searchLink` | string (URL) | Copied from the request; opens CP's city search (CP-EVENT-M03) |
| `generatedAt` | timestamp | When PP computed the ranking |

`SuggestedProvider` (PP-EVENT-S02 lists every field)

| Field | Type | Rule |
|---|---|---|
| `providerId` | string (UUID) | |
| `providerName` | string | Accommodation provider's name |
| `branchName` | string | Name of the property in the event city |
| `category` | ProviderCategory | Provider type |
| `logoUrl` | string (URL) or null | Public URL in PP's object storage. It does not expire, so CP may cache it and keep it in stored orders and event suggestions |
| `pricePerNight` | Money | Lowest price per night among its available rooms in the city, before discount |
| `overallRating` | number or null | Copied from the provider's rating snapshot (CP-API-02) |
| `reviewCount` | integer | Copied; used as the tie-breaker and shown next to the rating |

Ranking: highest `overallRating` first, then larger `reviewCount`, then `providerName` A to Z. Providers without reviews come after rated ones. Only providers with at least one available room in the event city during the event dates are suggested (CP-EVENT-U01). PP uses its stored rating snapshot and never recalculates ratings.

Example

```json
{
  "favoriteId": "6c3a9f2e-1d8b-4e7c-a2f5-3b9d0e6c1a84",
  "event": {
    "eventId": "d4b7e2a9-8c1f-4a6d-9e3b-0f5c7a2d8e19",
    "name": "Hung King's Temple Festival",
    "summary": "Annual festival at the Hung Temple with processions and folk games.",
    "city": { "cityCode": "VN-VTR", "name": "Viet Tri", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" },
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
  "searchLink": "https://cp.roomscanner.example/search?cityCode=VN-VTR",
  "generatedAt": "2027-02-10T17:00:00Z"
}
```

Errors (REST)

| Code | HTTP | When |
|---|---|---|
| `UNKNOWN_CITY` | 400 | `event.city.cityCode` is not in PP-API-01 |
| `EVENT_ENDED` | 422 | `event.endDate` is before today in the event city |
| `INVALID_EVENT` | 400 | Required field missing, or `endDate` before `startDate` |

At Ultimo an invalid favorite is not answered with an error message: PP logs it, sends it to the dead-letter topic `rs.event.favorite.dlt` (created by PP), and publishes nothing.

## Medium: WebSocket delivery (PP-EVENT-M01)

| Item | Value |
|---|---|
| Endpoint | STOMP over WebSocket at `wss://{PP_GATEWAY_URL}/ws/partner` |
| Authentication | `X-Partner-Id` and `X-Api-Key` in the STOMP `CONNECT` headers; an invalid key closes the connection with an `ERROR` frame |
| Destination | `/topic/partner/event-suggestions` |
| Message body | One `EventSuggestion` |
| Matching | CP matches each message to its request by `favoriteId`, then pushes it to the customer's browser (CP-EVENT-M03) |
| Missed messages | When the socket was down, CP calls `GET {PP}/event-suggestions/{favoriteId}`, which returns the stored `EventSuggestion` (200) or `404 SUGGESTION_NOT_READY` |

REST answer at Medium: `202 Accepted`

```json
{ "favoriteId": "6c3a9f2e-1d8b-4e7c-a2f5-3b9d0e6c1a84", "status": "ACCEPTED" }
```

## Ultimo: publication time (PP-EVENT-U02, CP-EVENT-U03)

PP stores each `ADDED` favorite and publishes exactly one `EventSuggestion` per favorite on `rs.event.notification`, key `eventId`, envelope `correlationId` = `favoriteId`:

- **immediately** when the favorite arrives on or after `startDate − 60 days` and the event has not ended (ongoing events included);
- **at 00:00 on `startDate − 60 days`** in the event city's time zone when the favorite arrives earlier. The ranking is computed at publication time, so it reflects current availability and ratings.

| Message | Effect |
|---|---|
| `ADDED`, new `favoriteId` | Schedule or publish as above |
| `ADDED`, same `favoriteId`, changed dates, not yet published | Recompute the publication time |
| `ADDED`, same `favoriteId`, already published | Ignored; never two notifications for one favorite |
| `REMOVED`, not yet published | Cancel the scheduled publication |
| Any other event edit | Not sent by CP; never changes timing |

Two months are counted as 60 days, which reproduces the CP SRS example:

| Customer | Event start | Favorited on | Window opens | Published |
|---|---|---|---|---|
| Tim | 2027-04-12 | 2027-02-15 | 2027-02-11 | Immediately, on 2027-02-15 |
| Andy | 2027-04-12 | 2026-12-12 | 2027-02-11 | 2027-02-11 00:00 Asia/Ho_Chi_Minh (2027-02-10T17:00:00Z) |

The scheduler stores due times in the PP database, not in memory, so a restart or failover of the event service never loses a scheduled notification. A scan every minute publishes due notifications, and a published flag per `favoriteId` keeps it to one.
