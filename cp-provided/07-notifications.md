# Notifications for the CP frontend and notification events (provided by CP)

Status: **Provided** by CP, API contract 2.0.0, notification-service.

Owner: **notification-service** (Lam Dao Duc, `ddl0620`).

This document is the notification part of API contract 2.0.0 for Milestone 2. It covers:

- the WebSocket and the three endpoints that notification-service serves under `/api/notification/**` (section 3);
- the four CP-internal Kafka topics that notification-service reads (section 4).

notification-service has no interface with PP. PP's event suggestions reach it through premium-service. It publishes no topic and calls no other service.

## 1. Conventions and authentication

These are CP frontend endpoints, not partner endpoints. Paths are relative to `{CP_GATEWAY_URL}`, and the API Gateway routes `/api/notification/**` to notification-service ([08-api-gateway.md](08-api-gateway.md)). They do not use the partner headers `X-Partner-Id` and `X-Api-Key`.

- Every endpoint is for a signed-in customer (**Customer**). The customer is the `accountId` claim of the access token in the `cp_access` cookie, and the role must be `CUSTOMER`. No request carries the customer's ID.
- Field formats, pagination, the error object and the Kafka envelope are those of [00-conventions.md](../00-conventions.md), sections 4, 5, 6 and 8.

## 2. Endpoint summary

| Method | Path | Access | Purpose | Requirements | Status in Milestone 2 |
|---|---|---|---|---|---|
| `GET` | `/api/notification/ws` | Customer | WebSocket that pushes in-app notifications | CP-MONEY-M02, CP-EVENT-M03, CP-EVENT-U02 | T94 (cps-customer-portal-code#12) |
| `GET` | `/api/notification/notifications` | Customer | The list under the bell | CP-MONEY-U02, CP-EVENT-M03 | T94 (#12) |
| `GET` | `/api/notification/notifications/unread-count` | Customer | The number on the bell | CP-EVENT-M03 | T94 (#12) |
| `POST` | `/api/notification/notifications/{notificationId}/read` | Customer | Mark one notification as read | CP-EVENT-M03 | T94 (#12) |

### Errors

| HTTP | Code | When | `retryable` |
|---|---|---|---|
| 400 | `INVALID_INPUT` | `limit` is out of range or not a number, `cursor` was not issued by this service, or `notificationId` is not a UUID | false |
| 401 | `UNAUTHENTICATED` | No `cp_access` cookie, or a token that is expired or not signed by identity-service | false |
| 403 | `FORBIDDEN` | A valid token whose role is not `CUSTOMER` | false |
| 404 | `NOTIFICATION_NOT_FOUND` | The caller has no in-app notification with this ID | false |
| 409 | `NOTIFICATION_NOT_SHOWN` | The notification has not been shown yet, or was dropped | false |
| 503 | `SERVICE_UNAVAILABLE` | The notification database does not answer | true |
| 500 | `INTERNAL_ERROR` | Any other failure. The log keeps the cause; the response has none | false |

No error here has values in `details`; the field is an empty object or left out.

```json
{
  "error": {
    "code": "NOTIFICATION_NOT_FOUND",
    "message": "No such notification.",
    "retryable": false,
    "details": {}
  },
  "requestId": "7c1e9a52-0d6e-4c8b-a4a1-5d2f0b9e3c10"
}
```

## 3. Endpoints

### 3.1 The `Notification` object

The WebSocket pushes this object, and the list of 3.3 returns it.

| Field | Type | Rule |
|---|---|---|
| `notificationId` | string (UUID) | |
| `type` | NotificationType | `BOOKING_CANCELLED` or `EVENT_SUGGESTION`. The other kinds of notification are emails and never appear here. A page ignores a `type` it does not know |
| `title` | string | Text for the customer |
| `body` | string | Text for the customer |
| `payload` | object or null | The data behind the text, by `type` (below) |
| `linkUrl` | string or null | Where a click leads: a path of the CP frontend |
| `createdAt` | timestamp | |
| `readAt` | timestamp or null | Null while unread |

`payload` by `type`

| `type` | Fields | Defined in | Status |
|---|---|---|---|
| `BOOKING_CANCELLED` | `orderId`, `bookingId`, `status` (always `CANCELLED`), `cancelledBy`, `reason`, `funds` | Section 4.3 | T102 |
| `EVENT_SUGGESTION` | `favoriteId`, `event`, `providers`, `searchLink`, `generatedAt` | `data` of `cp.notification.requested`, premium-service part | T102 |

### 3.2 `GET /api/notification/ws`: Customer, CP-MONEY-M02, CP-EVENT-M03, CP-EVENT-U02

Plain WebSocket (no STOMP, no SockJS). The page opens one connection when the customer signs in.

- **Upgrade.** Needs the `cp_access` cookie and an `Origin` that is the CP frontend. Without a valid session the upgrade is refused with `401` or `403` and the error object; with another `Origin` it is refused with `403`.
- **Server to browser.** One JSON text message for each notification, shaped as `Notification`. On connect, the server first sends the notifications that were stored while the customer was offline, oldest first. An event suggestion is dropped instead when the customer's Premium has ended or the favorite was removed.
- **Browser to server.** Nothing. A notification is marked as read with 3.5.
- **Several tabs.** Each open tab gets each new notification. A tab that connects later reads the older ones with 3.3.
- **End of the token.** When the access token of the connection expires, the server closes with code `1008` and reason `token expired`, at most 15 seconds later. The page renews the session and connects again. Whatever arrived in between is sent on the new connection.

Example of a message:

```json
{
  "notificationId": "9f3b7d21-4c8e-4a6f-b2d5-7e1c0a9f4b38",
  "type": "BOOKING_CANCELLED",
  "title": "Your booking was cancelled",
  "body": "The hotel cancelled your booking. A refund of 200.00 USD is on its way.",
  "payload": {
    "orderId": "4c9e2a7f-3d1b-4f8e-a6c2-9b0d5e1f7a38",
    "bookingId": "2e8b5f1c-6a3d-4b9e-8f7a-1c4d9e2b6a50",
    "status": "CANCELLED",
    "cancelledBy": "RECEPTIONIST",
    "reason": "Room under maintenance",
    "funds": {
      "movement": "ESCROW_REFUND",
      "status": "PENDING",
      "amount": { "currency": "USD", "value": "200.00" },
      "failureCode": null
    }
  },
  "linkUrl": "/bookings/4c9e2a7f-3d1b-4f8e-a6c2-9b0d5e1f7a38",
  "createdAt": "2026-12-20T09:15:00Z",
  "readAt": null
}
```

### 3.3 `GET /api/notification/notifications`: Customer, CP-MONEY-U02, CP-EVENT-M03

The customer's in-app notifications that were already pushed, newest first. One that still waits for a connection is not in the list; it appears after it is pushed.

| Parameter | In | Type | Required | Rule |
|---|---|---|---|---|
| `limit` | query | integer | no | 1 to 50, default 20 |
| `cursor` | query | string | no | The `nextCursor` of the previous page |

| Response field (200) | Type | Rule |
|---|---|---|
| `items` | Notification[] | Section 3.1 |
| `nextCursor` | string or null | Null on the last page |

```json
{
  "items": [
    {
      "notificationId": "9f3b7d21-4c8e-4a6f-b2d5-7e1c0a9f4b38",
      "type": "BOOKING_CANCELLED",
      "title": "Your booking was cancelled",
      "body": "The hotel cancelled your booking. A refund of 200.00 USD is on its way.",
      "payload": {
        "orderId": "4c9e2a7f-3d1b-4f8e-a6c2-9b0d5e1f7a38",
        "bookingId": "2e8b5f1c-6a3d-4b9e-8f7a-1c4d9e2b6a50",
        "status": "CANCELLED",
        "cancelledBy": "RECEPTIONIST",
        "reason": "Room under maintenance",
        "funds": {
          "movement": "ESCROW_REFUND",
          "status": "PENDING",
          "amount": { "currency": "USD", "value": "200.00" },
          "failureCode": null
        }
      },
      "linkUrl": "/bookings/4c9e2a7f-3d1b-4f8e-a6c2-9b0d5e1f7a38",
      "createdAt": "2026-12-20T09:15:00Z",
      "readAt": "2026-12-20T09:20:41Z"
    }
  ],
  "nextCursor": null
}
```

Errors: `INVALID_INPUT`, `UNAUTHENTICATED`, `FORBIDDEN`, `SERVICE_UNAVAILABLE`.

### 3.4 `GET /api/notification/notifications/unread-count`: Customer, CP-EVENT-M03

| Response field (200) | Type | Rule |
|---|---|---|
| `unreadCount` | integer | Notifications that were pushed and not read yet |

```json
{ "unreadCount": 3 }
```

Errors: `UNAUTHENTICATED`, `FORBIDDEN`, `SERVICE_UNAVAILABLE`.

### 3.5 `POST /api/notification/notifications/{notificationId}/read`: Customer, CP-EVENT-M03

No request body. Response: 204, no body. Reading a notification again changes nothing and also answers 204.

| Parameter | In | Type | Required | Rule |
|---|---|---|---|---|
| `notificationId` | path | string (UUID) | yes | |

Errors: `INVALID_INPUT`, `UNAUTHENTICATED`, `FORBIDDEN`, `NOTIFICATION_NOT_FOUND`, `NOTIFICATION_NOT_SHOWN`, `SERVICE_UNAVAILABLE`.

## 4. CP-internal Kafka topics that notification-service reads

notification-service creates these topics, with 3 partitions each (conventions 8.4), and reads them in the consumer group `cp-notification`. They start with `cp.`, so no user of PP can read or write them.

| Topic | Producer | Key | Payload type | Version | Retention | What the customer gets | Status |
|---|---|---|---|---|---|---|---|
| `cp.account.registered` | identity-service | `customerId` | `AccountRegistered` | 1 | 24 hours | Activation email | T94 (#12); producer T106, on `main` |
| `cp.account.locked` | identity-service | `customerId` | `AccountLocked` | 1 | 24 hours | Email with a password-reset link | T109 (#68), on `main`; producer T109 (#66), not on `main` yet |
| `cp.order.outcome` | order-service | `orderId` | `OrderOutcome` | 1 | Broker default | Booking emails and the cancellation notice | T145 (#32); producer T126 |
| `cp.notification.requested` | premium-service | `customerId` | `NotificationRequested` | 1 | Broker default | Event suggestion; Premium expiry email | T102; producer T137 (#31) |

Rules for all four topics:

- They are one-way events: no `replyTo`, `attempt` or `status`. The producer writes them through its outbox. Delivery is at least once, and a repeated `messageId` is ignored, so one event gives one email or one notification.
- A message with another `type` or `version`, or without a field it needs, is logged and skipped. It does not hold up the messages behind it.
- Emails are tried at once, then after 1, 5 and 30 minutes. After the fourth failure the email is given up.
- `cp.account.registered` and `cp.account.locked` carry one-time links. They therefore keep messages for 24 hours, in segments of 1 hour (`segment.ms`).

### 4.1 `cp.account.registered`

Sent when a customer registers (CP-REG-S03) and when the customer asks for a new link.

| Field | Type | Required | Rule |
|---|---|---|---|
| `customerId` | string (UUID) | yes | The key |
| `email` | string | yes | At most 254 characters |
| `activationUrl` | string (URL) | yes | At most 500 characters. Contains the one-time token |
| `expiresAt` | timestamp | yes | End of the link, shown in the email |

```json
{
  "messageId": "3d8f1a6c-2e4b-4f7a-9c0d-5b6e8a1f2c93",
  "correlationId": "6b1d4f8a-3c7e-4a2b-9d5f-0e8c2a6b4d71",
  "type": "AccountRegistered",
  "version": 1,
  "source": "CP",
  "sentAt": "2026-12-15T09:00:00.250Z",
  "payload": {
    "customerId": "a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62",
    "email": "linh_nguyen@mail.example",
    "activationUrl": "https://cp.roomscanner.example/activate?customerId=a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62&token=EXAMPLE",
    "expiresAt": "2026-12-16T09:00:00Z"
  }
}
```

### 4.2 `cp.account.locked`

Sent when five failed sign-ins lock an account (CP-LOGIN-M02). notification-service already reads it (cps-customer-portal-code#68, on `main`). identity-service does not send it on `main` yet (cps-customer-portal-code#66).

| Field | Type | Required | Rule |
|---|---|---|---|
| `customerId` | string (UUID) | yes | The key |
| `email` | string | yes | At most 254 characters |
| `lockedUntil` | timestamp | yes | End of the lock |
| `resetUrl` | string (URL) | yes | At most 500 characters. The path is `/reset-password?customerId=<uuid>&token=<one-time-token>`. The one-time token resets the password and ends the lock early |

```json
{
  "messageId": "9a2c5e8f-1b4d-4c7a-8e3f-6d0b9a2c5e17",
  "correlationId": "2f7a9c1e-8d4b-4e6a-a3c5-7b0d1e9f4a28",
  "type": "AccountLocked",
  "version": 1,
  "source": "CP",
  "sentAt": "2026-12-28T10:00:00.120Z",
  "payload": {
    "customerId": "a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62",
    "email": "linh_nguyen@mail.example",
    "lockedUntil": "2026-12-28T10:15:00Z",
    "resetUrl": "https://cp.roomscanner.example/reset-password?customerId=a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62&token=EXAMPLE"
  }
}
```

### 4.3 `cp.order.outcome`

Every result of an order that the customer must know (K101). One message for each change of the order's status or of its refund's status. It replaces `cp.order.confirmed` and `cp.order.cancelled` of the Milestone 1 design; those two are not used. The key `orderId` keeps the messages of one order in the order they were written.

| `type` | When | What the customer gets |
|---|---|---|
| `CONFIRMED` | PP confirms the booking | Email "Your booking is confirmed" |
| `REJECTED` | PP refuses the booking after CP captured the payment (K67) | Email "We could not book your room", with the amount being refunded |
| `CANCELLED` | The booking is cancelled | In-app notification `BOOKING_CANCELLED` (T102) |
| `REFUND_UPDATED` | The refund changes status after `REJECTED` or `CANCELLED` | `funds.status` `SUCCEEDED`: email "Your refund is complete". `FAILED` for a partner room: email (T152). Otherwise nothing |

| Field | Type | Required | Rule |
|---|---|---|---|
| `type` | `CONFIRMED`, `REJECTED`, `CANCELLED` or `REFUND_UPDATED` | yes | |
| `orderId` | string (UUID) | yes | The key |
| `bookingId` | string (UUID) or null | yes | Null for `REJECTED`: PP created no booking |
| `customerId` | string (UUID) | yes | |
| `guestEmail` | string | yes | Address of the booking emails, at most 254 characters |
| `squadCode` | string | `CONFIRMED` | The squad that owns the room, as in the PMS contract: `SQUAD-9` for a room of our own PP, another code such as `SQUAD-10` for a partner room |
| `provider` | object or null | yes | `providerId` and `name`. Never null for `CONFIRMED` |
| `branch` | BranchRef or null | yes | Never null for `CONFIRMED`, with `city.timeZone`. For the other types, null only when order-service does not know it |
| `roomId` | string (UUID) | yes | |
| `roomName` | string or null | yes | Never null for `CONFIRMED`. Null, not the room ID, when the name is unknown |
| `checkIn`, `checkOut` | date | yes | |
| `quantity`, `adults`, `children` | integer | yes | `quantity` and `adults` at least 1 |
| `total` | Money | yes | What the customer paid |
| `occurredAt` | timestamp | yes | When order-service applied the change |
| `rejectionCode` | string | `REJECTED` | PP's error code, `NOT_ENOUGH_ROOMS` or `QUOTE_EXPIRED` |
| `cancelledBy` | CancelledBy | `CANCELLED` | |
| `reason` | string or null | `CANCELLED` | At most 500 characters |
| `funds` | object | all but `CONFIRMED` | The refund, below |
| `funds.movement` | FundsMovement or `CP_REFUND` | with `funds` | `CP_REFUND` is a refund that order-service makes itself. It exists only on this topic; `FundsMovement` of the shared types does not change |
| `funds.status` | FundsStatus | with `funds` | |
| `funds.amount` | Money or null | with `funds` | Null when `movement` is `NONE` |
| `funds.failureCode` | string or null | with `funds` | Null unless `status` is `FAILED` |

A field marked with a `type` in the Required column is left out for the other types.

For `CONFIRMED`, order-service takes `provider` and `branch` from the `Booking` that PP or the PMS returned. If the confirmation arrives before that `Booking`, it sends `CONFIRMED` once it has the `Booking`.

review-service also reads this topic, in its own consumer group (K102). It keeps the stay of a `CONFIRMED` whose `squadCode` is not `SQUAD-9`, and removes it on `CANCELLED` with the same `orderId`.

```json
{
  "messageId": "37f3c1d0-6b8e-4f1c-9a7c-4e2b9d1a6f30",
  "correlationId": "5a9c2e14-7f3b-4a8e-b6d1-2c8f0a4e9b57",
  "type": "OrderOutcome",
  "version": 1,
  "source": "CP",
  "sentAt": "2026-12-22T09:00:01.080Z",
  "payload": {
    "type": "REJECTED",
    "orderId": "4c9e2a7f-3d1b-4f8e-a6c2-9b0d5e1f7a38",
    "bookingId": null,
    "customerId": "a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62",
    "guestEmail": "linh_nguyen@mail.example",
    "provider": { "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40", "name": "Sunrise Residence" },
    "branch": {
      "branchId": "b1d4f7a2-3c6e-4b9a-8d2f-5e1a7c3b9d06",
      "name": "Sunrise Residence Riverside",
      "address": "123 Lakeview Road",
      "city": { "cityCode": "VN-DAD", "name": "Da Nang", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" }
    },
    "roomId": "e6a2d9c4-1f7b-4e3a-8c5d-2b9f0a7e4c16",
    "roomName": null,
    "checkIn": "2026-12-24",
    "checkOut": "2026-12-27",
    "quantity": 2,
    "adults": 3,
    "children": 1,
    "total": { "currency": "USD", "value": "270.00" },
    "occurredAt": "2026-12-22T09:00:00Z",
    "rejectionCode": "NOT_ENOUGH_ROOMS",
    "funds": {
      "movement": "CP_REFUND",
      "status": "PENDING",
      "amount": { "currency": "USD", "value": "270.00" },
      "failureCode": null
    }
  }
}
```

### 4.4 `cp.notification.requested`

premium-service decides who gets an event suggestion or a Premium expiry email and asks for it here. The payload, its three request types and an example of each are in the premium-service part of contract 2.0.0 (T136, `04-premium-membership-and-events.md`, section 5.2). What notification-service does with them:

| `type` in the payload | Fields it reads | Result |
|---|---|---|
| `EVENT_SUGGESTION` | `recipientId`, `premiumValidUntil`, `title`, `data` | An in-app notification with `data` as its `payload` and the path and query of `data.searchLink` as its `linkUrl` (3.1), for example `/search?cityCode=VN-PTO`. Pushed at once, or kept until the customer connects. Dropped if `premiumValidUntil` has passed by then (UTC) |
| `EVENT_SUGGESTION_WITHDRAWN` | `recipientId`, `data.favoriteId` | Suggestions of this favorite that still wait are dropped (K71). One already shown stays |
| `MEMBERSHIP_EXPIRED` | `recipientId`, `email`, `title` | An email |

```json
{
  "messageId": "0e5c2a9d-4b8f-4d1a-9c7e-6f3b1d8a2e45",
  "correlationId": "6c3a9f2e-1d8b-4e7c-a2f5-3b9d0e6c1a84",
  "type": "NotificationRequested",
  "version": 1,
  "source": "CP",
  "sentAt": "2027-02-11T08:00:00.300Z",
  "payload": {
    "recipientId": "a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62",
    "type": "EVENT_SUGGESTION_WITHDRAWN",
    "channel": "IN_APP",
    "data": { "favoriteId": "6c3a9f2e-1d8b-4e7c-a2f5-3b9d0e6c1a84" }
  }
}
```

## 5. Changes from 1.0.0

| Change | Where |
|---|---|
| Added the WebSocket and the three endpoints of notification-service under `/api/notification/**`, with fields, errors and examples | Section 3 |
| Added the CP-internal topics `cp.account.registered`, `cp.account.locked` and `cp.order.outcome`, and what notification-service does with `cp.notification.requested` | Section 4 |
| Added the value `CP_REFUND`, only on `cp.order.outcome` | 4.3 |
| Added `squadCode` to `CONFIRMED` on `cp.order.outcome`, and made `provider` and `branch` required there | 4.3 |
| Nothing changes for PP | |

## 6. Requirement coverage

| Requirement | Covered by |
|---|---|
| CP-REG-S03 Activation email | 4.1 |
| CP-LOGIN-M02 Lockout and recovery | 4.2 |
| CP-MONEY-S01 Booking confirmation | 4.3 (`CONFIRMED`) |
| CP-MONEY-M02, CP-MONEY-U02 Cancellation notice with the refund | 3.2, 3.3, 4.3 (`CANCELLED`) |
| CP-SUB-S02 End of Premium | 4.4 (`MEMBERSHIP_EXPIRED`) |
| CP-EVENT-M03, U02, U03 Event suggestions in the frontend | 3.2, 3.3, 4.4 |
