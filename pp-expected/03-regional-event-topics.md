# Regional-event topics (expected from CP)

Status: **Expected**, written by PP and checked against [cp-provided/03-regional-event-topics.md](../cp-provided/03-regional-event-topics.md).

CP owns events, favorites and both event topics; PP publishes suggestions (PP section 2.10, PP section 3 "Regional-event notifications").

| ID | PP needs | Matching CP API | Status | PP requirements |
|---|---|---|---|---|
| EXP-CP-05 | Favorite event and city data, and the two CP-created topics | CP-API-05 | Matched | PP-EVENT-S01, PP-EVENT-U01, PP-EVENT-U02 |

## What PP relies on

| Item | Rule PP depends on |
|---|---|
| Topics | CP creates `rs.event.favorite` and `rs.event.notification` with 3 partitions and grants PP write on `rs.event.notification` and read on `rs.event.favorite` (PP-EVENT-U01) |
| Premium filter | CP sends only favorites of active Premium customers, and filters again at display time; PP does not check membership |
| Identity | `favoriteId` is opaque; no customer identity crosses the boundary |
| Date changes | When an event's `startDate` or `endDate` changes, CP re-sends `ADDED` for each favorite of that event, so PP can recompute an unpublished notification |
| City | `event.city.cityCode` is a code from PP-API-01 |
| Search link | `searchLink` is ready to use; PP copies it unchanged into the notification |

## Fields PP uses from `EventFavorite`

`favoriteId`, `action`, `event.eventId`, `event.name`, `event.summary`, `event.city`, `event.startDate`, `event.endDate`, `favoritedAt`, `searchLink`. `favoritedAt` decides between immediate and scheduled publication, so PP asks CP to set it to the time the customer clicked "favorite", not the time the message was sent.
