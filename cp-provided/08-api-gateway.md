# CP API Gateway (provided by CP)

Status: **Provided** by CP, API contract 2.0.0, API Gateway.

Owner: **API Gateway** (Lam Dao Duc, `ddl0620`).

This document is the gateway part of API contract 2.0.0 for Milestone 2. It covers what is the same for every REST call into CP, from the CP frontend and from PP:

- the base URLs and the routes (section 2);
- request ID, CORS, session, CSRF and partner key (sections 3 and 4);
- rate limits (section 5) and the errors the gateway itself answers (section 6).

The gateway has no endpoint of its own and reads or writes no Kafka topic. The endpoints behind each route are in the parts of the service owners.

## 1. Status in Milestone 2

| Part | Status |
|---|---|
| Routes, timeouts, request ID, CORS, `503` and `504` errors | Built, T91 (cps-customer-portal-code#4), on `main` |
| Session check, CSRF token, `Origin` check of the WebSocket, partner key, rate limits | Built, T97 (cps-customer-portal-code#41, frontend part #42), on `main`. Not active on the live environment yet: the limits per client IP |
| Circuit breaker of the password sign-in (CP-LOGIN-U06), and a second try on another instance (BE-U07) | Built, T157 (cps-customer-portal-code#104), on `main` |

Sections and columns marked **T97** below describe what T97 built.

## 2. Base URLs and routes

| Placeholder | Value on the live environment |
|---|---|
| `{CP_GATEWAY_URL}` | `https://api-cp.roomscanner.me` |
| CP frontend origin | `https://app-cp.roomscanner.me` |
| `{CP}` in the partner APIs | `{CP_GATEWAY_URL}/api/v1/partner` |

The gateway forwards the full path unchanged, to an instance that Service Discovery lists as up.

| Path | Service | Session (T97) | Answer within | Endpoints defined in |
|---|---|---|---|---|
| `/api/identity/**` | identity-service | Needed, except on the public paths of identity-service | 10 s | identity-service part |
| `/api/search/**` | search-service | Public | 60 s | [06-room-search-frontend.md](06-room-search-frontend.md) |
| `/api/order/**` | order-service | Needed | 60 s | order-service part |
| `/api/premium/**` | premium-service | Needed | 10 s | premium-service part |
| `/api/review/**` | review-service | Needed, except the four public provider reads | 60 s | [05-review-frontend-and-events.md](05-review-frontend-and-events.md) |
| `/api/notification/ws` | notification-service | Needed | No limit once open | [07-notifications.md](07-notifications.md), 3.2 |
| `/api/notification/**` | notification-service | Needed | 10 s | [07-notifications.md](07-notifications.md) |
| `/api/v1/partner/providers/{providerId}/rating-statistics`, `/api/v1/partner/rating-summaries`, `/api/v1/partner/providers/{providerId}/reviews` | review-service | Partner key | 10 s | [01-ratings-reviews.md](01-ratings-reviews.md) |
| `/api/v1/partner/booking-outcomes` | order-service | Partner key | 10 s | [02-booking-outcomes.md](02-booking-outcomes.md) |

- The routes with 60 seconds are those whose service may wait for a Kafka answer, up to 54 seconds (conventions 8.3).
- The partner routes serve Simplex and Medium. At Ultimo PP uses the Kafka topics instead.
- "Public" lets a guest through. Roles and ownership are always checked by the service.

## 3. Rules for every request

| Rule | Detail |
|---|---|
| `X-Request-Id` | A request may send one. A valid UUID is kept; anything else, or nothing, is replaced by a new UUID. The gateway passes it to the service and returns it on every response. It is the `requestId` of an error |
| CORS | On `/api/**`, only for the CP frontend origin: methods `GET`, `POST`, `PUT`, `PATCH` and `DELETE`, any request header, with credentials. The frontend can read `Retry-After` and `X-Request-Id` of an answer. A browser may keep the preflight answer for 3,600 seconds. PP calls from its servers and needs no CORS |
| Instance down | When the connection to an instance cannot be opened, the gateway tries one other instance. A request that reached a service is never sent again. A service without a running instance answers `503 SERVICE_UNAVAILABLE` |

## 4. Session, CSRF and partner key (T97)

| Check | Applies to | Rule | When it fails |
|---|---|---|---|
| Session | Every route that needs a session, and public routes when the cookie is present | The `cp_access` cookie holds an access token that identity-service signed, not expired and not revoked (CP-LOGIN-M03, M04). Six paths ignore an old cookie, so it cannot block the request that replaces or clears it: `POST /api/identity/sessions`, `POST /api/identity/sessions/refresh`, the three under `/api/identity/sso/google`, and sign-out, `DELETE /api/identity/sessions/current` | `401 UNAUTHENTICATED`. The frontend refreshes the session once and repeats the call |
| Revocation store | Requests with a session | The store must answer within 100 ms | `503 AUTH_STATE_UNAVAILABLE` |
| CSRF token | `POST`, `PUT`, `PATCH` and `DELETE` from a browser | Header `X-XSRF-TOKEN` equals the cookie `XSRF-TOKEN`. The gateway sets the cookie on its first answer, whatever the status. If the first state-changing call of a browser is refused with `403` because it has no cookie yet, that answer brings the cookie and the frontend sends the call once more | `403 FORBIDDEN` |
| Origin | Upgrade of `/api/notification/ws` | `Origin` is the CP frontend origin | `403 FORBIDDEN` |
| Partner key | `/api/v1/partner/**` | `X-Partner-Id: PP` and the `X-Api-Key` that CP issued ([00-conventions.md](../00-conventions.md), section 3). No session and no CSRF token | `401 UNAUTHENTICATED` for a missing or unknown key. A path that is not in section 2 answers `404 NOT_FOUND` |

The service behind the gateway receives the same cookies and checks the token again.

## 5. Rate limits (T97, BE-U04)

Sliding windows. Over a limit, the gateway answers `429 RATE_LIMITED` with `Retry-After` in seconds.

| Scope | Limit | Window |
|---|---|---|
| Per client IP: password and Google sign-in | 20 requests | 60 s |
| Per client IP: registration, activation, its resend, password reset | 5 requests | 60 s |
| Per client IP: session refresh | 60 requests | 60 s |
| Per client IP: guests on public routes | 20 requests | 1 s |
| Per account: every request with a session | 20 requests | 1 s |
| Per partner key: `/api/v1/partner/**` | The values of [03-quality-attributes.md](../03-quality-attributes.md), section 4, unchanged | 1 s |

## 6. Errors of the gateway

They use the error object of [00-conventions.md](../00-conventions.md), section 6. A service's own errors pass through unchanged.

| HTTP | Code | When | Header | `retryable` | Status |
|---|---|---|---|---|---|
| 404 | `NOT_FOUND` | No route has this path. Another refused request gets the name of its HTTP status as code, for example `METHOD_NOT_ALLOWED` | | false | Built |
| 503 | `SERVICE_UNAVAILABLE` | The service has no running instance, or the connection fails | `Retry-After: 5` | true | Built |
| 504 | `GATEWAY_TIMEOUT` | The service did not answer in the time of section 2. The service may still have done the work, so a write is repeated only with the same idempotency key | | true | Built |
| 500 | `INTERNAL_ERROR` | Any other failure | | false | Built |
| 401 | `UNAUTHENTICATED` | Section 4 | | false | Built |
| 403 | `FORBIDDEN` | Section 4 | | false | Built |
| 429 | `RATE_LIMITED` | Section 5 | `Retry-After`, in seconds | true | Built |
| 503 | `AUTH_STATE_UNAVAILABLE` | The revocation store does not answer | | true | Built |
| 503 | `LOGIN_UNAVAILABLE` | Password sign-in: no instance can take it, or the circuit breaker is open. It is never used for wrong credentials | `Retry-After: 10` | true | Built |

```json
{
  "error": {
    "code": "SERVICE_UNAVAILABLE",
    "message": "The service is not available at the moment. Try again in a few seconds.",
    "retryable": true
  },
  "requestId": "7c1e9a52-0d6e-4c8b-a4a1-5d2f0b9e3c10"
}
```

## 7. Changes from 1.0.0

| Change | Where |
|---|---|
| Added the live base URLs, the routes with their timeouts, and the rules for `X-Request-Id` and CORS | Sections 2 and 3 |
| Added the session, CSRF and `Origin` checks of the CP frontend and its rate limits | Sections 4 and 5 |
| Added the errors of the gateway. PP can also receive `503 SERVICE_UNAVAILABLE` and `504 GATEWAY_TIMEOUT` on a partner call | Section 6 |
| Partner paths, partner key and partner rate limits: no change | |

## 8. Requirement coverage

| Requirement | Covered by |
|---|---|
| BE-U04 Rate limits | 5 |
| BE-U05, BE-U06 Gateway routing with service discovery | 2 |
| BE-U07 Unavailable destinations | 3, 6 |
| BE-U08, CP-LOGIN-U06 Circuit breaker of the sign-in | 1, 6 (`LOGIN_UNAVAILABLE`) |
| CP-LOGIN-M03, CP-LOGIN-M04 Revoked and expired tokens | 4 |
| INT-M03 Partner access | 4 |
