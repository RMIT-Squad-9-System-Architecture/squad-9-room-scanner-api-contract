# Regional-event topics (provided by CP)

Status: **Provided** by CP.

CP owns regional events and event favorites. At Ultimo CP creates both event topics, publishes a message each time a Premium customer adds or removes a favorite, and consumes the notifications that PP publishes (CP-EVENT-U01, CP-EVENT-U02, PP-EVENT-U01). The suggestions and the time they are published are expected from PP (EXP-PP-11). At Simplex and Medium the same `EventFavorite` data is the body of PP's `POST /event-suggestions` (EXP-PP-11).

| ID | Kafka topic | Producer | Consumer | Created by | Key |
|---|---|---|---|---|---|
| CP-API-05 | `rs.event.favorite` | CP | PP | CP | `eventId` |
| CP-API-05 | `rs.event.notification` | PP | CP | CP | `eventId` |

CP owner: premium-service. It publishes `rs.event.favorite` through its outbox and reads `rs.event.notification` with a dedicated consumer in the group `cp-premium-event-notification` (CP-EVENT-U02).

| Topic | Partitions | Retention | Write access (ACL) | Read access (ACL) |
|---|---|---|---|---|
| `rs.event.favorite` | 3 | 7 days | CP user | PP user |
| `rs.event.notification` | 3 | 7 days | PP user | CP user |

CP creates both topics before the first Ultimo test with PP, as PP-EVENT-U01 and the required evidence of CP section 2.5.3 state.

## `EventFavorite`

Payload on `rs.event.favorite`. The envelope `correlationId` is the `favoriteId`.

| Field             | Type                 | Required | Rule                                                                                                                        |
| ----------------- | -------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------- |
| `favoriteId`      | string (UUID)        | yes      | CP favorite record. PP treats it as an opaque ID, so no customer identity crosses the boundary                              |
| `action`          | `ADDED` or `REMOVED` | yes      | `REMOVED` cancels a notification that PP has not published yet                                                              |
| `event.eventId`   | string (UUID)        | yes      |                                                                                                                             |
| `event.name`      | string               | yes      |                                                                                                                             |
| `event.summary`   | string               | yes      | Up to 300 characters                                                                                                        |
| `event.city`      | CityRef              | yes      | `cityCode` taken from EXP-PP-01                                                                                             |
| `event.startDate` | date                 | yes      | Local date in `event.city.timeZone`                                                                                         |
| `event.endDate`   | date                 | yes      | Not before `startDate`                                                                                                      |
| `favoritedAt`     | timestamp            | yes      | Time the customer clicked "favorite", stored in `event_favorite.favorited_at`. A resent `ADDED` message keeps the original value, so PP's choice between immediate and scheduled publication never changes because of a resend |
| `searchLink`      | string (URL)         | yes      | CP page listing every provider in the event city, in the form `{CP_FRONTEND_URL}/search?cityCode={cityCode}` (CP-EVENT-M03) |

Only active Premium customers can favorite, and only events that have not ended (CP-EVENT-M01). When CP changes the `startDate` or `endDate` of an event, it sends `ADDED` again for every favorite of that event with the new dates, and PP replaces its record by `favoriteId`. Other event edits are not sent and never change the publication time.

```json
{
  "favoriteId": "6c3a9f2e-1d8b-4e7c-a2f5-3b9d0e6c1a84",
  "action": "ADDED",
  "event": {
    "eventId": "d4b7e2a9-8c1f-4a6d-9e3b-0f5c7a2d8e19",
    "name": "Hung King's Temple Festival",
    "summary": "Annual festival at the Hung Temple with processions and folk games.",
    "city": { "cityCode": "VN-VTR", "name": "Viet Tri", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" },
    "startDate": "2027-04-12",
    "endDate": "2027-04-12"
  },
  "favoritedAt": "2026-12-12T02:00:00Z",
  "searchLink": "https://cp.roomscanner.example/search?cityCode=VN-VTR"
}
```

## Display rule for `rs.event.notification`

A dedicated CP consumer reads the `EventSuggestion` messages (shape in EXP-PP-11). CP shows a notification in the frontend in real time only when the favorite still exists and the customer's Premium is active at that moment (CP-EVENT-U02). A notification for a removed favorite or an expired membership is dropped.
