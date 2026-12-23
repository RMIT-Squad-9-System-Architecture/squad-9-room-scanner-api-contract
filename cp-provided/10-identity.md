# Identity for the CP frontend and account events

**Status** · API contract 2.0.0, Milestone 2, T108. Seven business operations and one producer are implemented on the code baseline below. Eight operations and the lock event are planned.

**Owner** · identity-service, Quan Le Dam (`damquan1001`).

Identity owns CP accounts, sessions, profiles and email-link tokens. The CP frontend uses these REST routes at each level where the feature exists. They are relative to `{CP_GATEWAY_URL}` and the gateway forwards `/api/identity/**` unchanged. Notification sends the emails requested by the two CP-internal events. Identity consumes no Kafka topics and only calls Google for SSO. PP and the PMS use the booking and partner contracts for their integrations. They receive no identity routes, topics, credentials, passports or birthdays from this service. See [conventions §§2, 4, 6, 8 and 9](../00-conventions.md), [API Gateway](08-api-gateway.md), [Notifications](07-notifications.md) and [Order checkout](09-order-checkout.md).

## 1. Access and errors

The browser uses credentialed requests from the CP frontend origin. The gateway sets `XSRF-TOKEN` and requires the matching `X-XSRF-TOKEN` header on browser `POST`, `PUT`, `PATCH` and `DELETE`, including public writes. If the first write gets `403` and the response supplies the first CSRF cookie, the current HTTP client retries it once with the header. The gateway performs this check before forwarding. Identity leaves CSRF to the gateway. The read and Google navigation requests in this contract need no CSRF header. The CP frontend routes use cookie authentication and omit partner headers.

**Public** allows guests. Where the table says **checks cookie**, the gateway checks `cp_access` if present and can reject even a public call with `401 UNAUTHENTICATED`. Where it says **skips cookie**, the gateway leaves the cookie unverified and forwards the request so an old cookie cannot block sign-in, refresh or logout. Identity currently skips the access cookie on its implemented public routes. **Session** requires a valid `cp_access`. Identity checks it again and derives the caller from `accountId`. The implemented `GET /me` permits either signed-in role. The planned profile mutations and avatar routes are for the owning customer and take the account ID only from the verified session.

| Method | Path | Access | CSRF | Contract status |
|---|---|---|---|---|
| GET | `/api/identity/countries` | Public, checks cookie | — | Implemented §3.1 |
| POST | `/api/identity/registrations` | Public, checks cookie | Yes | Implemented §3.2 |
| POST | `/api/identity/activations` | Public, checks cookie | Yes | Implemented §3.3 |
| POST | `/api/identity/activations/resends` | Public, checks cookie | Yes | Implemented §3.4 |
| POST | `/api/identity/sessions` | Public, skips cookie | Yes | Implemented §3.5 |
| DELETE | `/api/identity/sessions/current` | Public, skips cookie | Yes | Implemented §3.6, revocation planned |
| GET | `/api/identity/me` | Session | — | Implemented §3.7, profile fields proposed |
| GET | `/api/identity/sso/google` | Public, skips cookie | — | Planned §4.1 |
| GET | `/api/identity/sso/google/callback` | Public, skips cookie, needs OAuth state cookie | — | Planned §4.2 |
| POST | `/api/identity/sso/google/registrations` | Public, skips cookie, needs pending SSO cookie | Yes | Planned §4.3 |
| POST | `/api/identity/sessions/refresh` | Public, skips access cookie, needs refresh cookie | Yes | Planned §4.4 |
| POST | `/api/identity/password-resets` | Public, checks cookie | Yes | Planned §4.5 |
| PUT | `/api/identity/me` | Session, owning customer | Yes | Planned §4.6 |
| PUT | `/api/identity/me/avatar` | Session, owning customer | Yes | Planned §4.7 |
| GET | `/api/identity/me/avatar` | Session, owning customer | — | Planned §4.8 |

The gateway already lists the planned public routes. A gateway access rule does not establish that the service implements a route.

Requests with JSON bodies use `Content-Type: application/json`. UUIDs are strings, dates are ISO local dates and timestamps are UTC. Response fields shown are present unless marked optional. Errors follow the shared envelope. The gateway supplies `X-Request-Id` and passes it through as `requestId`. Identity generates a UUID when called directly without the header. `details` is omitted when empty. `INVALID_INPUT` uses field names as keys and human-readable strings as values when field validation produces details.

```json
{
  "error": {
    "code": "INVALID_INPUT",
    "message": "The request has invalid fields.",
    "retryable": false,
    "details": {
      "countryCode": "Choose your country of residence from the list."
    }
  },
  "requestId": "7c1e9a52-0d6e-4c8b-a4a1-5d2f0b9e3c10"
}
```

| HTTP | Code | Applies when | Retryable |
|---|---|---|---|
| 400 | `INVALID_INPUT` | Bad JSON or invalid fields on a JSON route | false |
| 401 | `UNAUTHENTICATED` | Missing session on a session route, or invalid, expired or revoked access on a checked route | false |
| 403 | `FORBIDDEN` | Gateway CSRF rejection, or a planned customer-only route with the wrong role | false |
| 429 | `RATE_LIMITED` | Gateway limit reached. Wait the seconds in `Retry-After` | true |
| 503 | `SERVICE_UNAVAILABLE` | Gateway cannot reach an instance, or Identity cannot reach a required store | true |
| 503 | `AUTH_STATE_UNAVAILABLE` | Gateway cannot check a verified access token against the revocation store. Also proposed for a planned logout that cannot record revocation | true |
| 504 | `GATEWAY_TIMEOUT` | Identity did not answer within 10 seconds. The write may have committed | true |
| 500 | `INTERNAL_ERROR` | Unexpected failure. The caller gets a generic message | false |

Operation-specific 4xx errors below use `retryable: false` unless stated otherwise. Wrong methods and unsupported content types can get `405 METHOD_NOT_ALLOWED` and `415 UNSUPPORTED_MEDIA_TYPE`. The gateway owns rate limits and their rollout, including the password/Google sign-in, registration/link and refresh limits. The checked-in live deployment disables per-client-IP limits pending forwarding of client addresses. See [gateway §§4–6](08-api-gateway.md#4-session-csrf-and-partner-key-t97).

Identity has no implemented `Idempotency-Key` cache. Its operation-specific repeat behavior is below. A transport failure or `504` can leave a write unresolved. After an uncertain registration, try the activation link or request a resend if needed. An activation can be repeated with the same link. Repeating a resend can generate another email. For a planned profile or avatar write with an uncertain result, retrieve the saved data before retrying. A refresh may have already rotated the cookie; see §4.4.

## 2. Session transport

| Item | Implemented baseline | Planned Medium/Ultimo design |
|---|---|---|
| Access token in `cp_access` | Compact JWS, RS256, RSA-2048 signing, `typ: JWT`, no `kid` | T109 wraps the same signed JWT in compact JWE with `alg: dir` and `enc: A256GCM`. Only Identity holds the signing private key |
| `cp_access` cookie | Host-only, `HttpOnly; Secure; SameSite=Strict; Path=/`. `Max-Age=870` with the default token lifetime of 900 seconds. `Secure` defaults to true | Same attributes and 30-second margin before expiry. A profile reissue uses the remaining lifetime |
| `cp_refresh` cookie | Cleared on logout | Host-only, `HttpOnly; Secure; SameSite=Strict; Path=/api/identity/sessions/refresh; Max-Age=604800`. Holds an opaque refresh credential carrying the routing `customerId` and a random secret. The server stores the secret's hash |
| `cp_sso` cookie | Pending T112 | Host-only, `HttpOnly; Secure; SameSite=Lax; Path=/api/identity/sso; Max-Age=900`. Protects Google authorization state, nonce and PKCE verifier. The callback can reissue pending registration state for another 15 minutes |

The browser handles the cookies. JavaScript stores the account summary and sends credentialed requests. Session responses put the access and refresh credentials in `Set-Cookie`, with no token field in the JSON.

| Claim | JSON type | Meaning |
|---|---|---|
| `accountId` | string (UUID) | Stable directory/account ID, called `customerId` in registration, link requests and events. It is preserved across shard moves |
| `role` | string | `CUSTOMER` or `ADMIN`. Public registrations always create customers |
| `displayName` | string, optional | Absent from the token when unset. The REST account summary uses JSON `null` |
| `email` | string | Login email, normalized to lower case for local accounts. The premium service uses this claim and reviews use `displayName` |
| `jti` | string (UUID) | Unique per access token and used as the revocation key in the target |
| `iat`, `exp` | integer | Whole epoch seconds. Default `exp = iat + 900` |
| `sid` | string (UUID), planned | Refresh-token family ID when refresh is enabled |
| `idp` | object, planned, SSO only | `provider`, Google's `sub` and Google's `email`. Exact JSON spelling of the provider value is proposed as `GOOGLE` |

The current issuer omits `sub`, `iss`, `aud`, `sid`, `idp` and shard/country claims. Identity, gateway and shared-security verify the RS256 signature and expiry with a 60-second timestamp tolerance. The gateway and shared-security can decrypt JWE when configured. They still verify the inner signature. Verification keys are deployment configuration, with an X.509 SPKI PEM public key and the same Base64-encoded 32-byte JWE key for Identity and its verifiers. The baseline live gateway configuration permits plain JWS via `CP_GATEWAY_ACCESS_TOKEN_ACCEPT_PLAIN_JWS=true`. Coordinate enabling JWE in Identity and provisioning the verifier keys with T109 and T97, then set the gateway compatibility flag to `false` once the rollout can require JWE. Identity's current verifier reads JWS and must be updated in that rollout.

The gateway already checks `jti` against the dedicated revocation store. Writing revocations on logout and checks in Identity and downstream shared security are part of the target design. Expiry is enforced by the token check. Revocation entries use the remaining validity of the token. T109 and gateway owners need to confirm their TTL and expiry tolerance agree.

**Frontend behavior today** · T107 restores from `GET /me`. An absent session or missing account during restore results in a guest. On startup, a failed network call or service error also releases the route guards into guest state. A later `401 UNAUTHENTICATED` ends the frontend session and a protected page routes to sign-in with a return path. The hook named `refresh` re-reads `GET /me`. `401 INVALID_CREDENTIALS` is reported on the sign-in form.

**Ultimo target** · For ordinary protected calls, refresh once on `401 UNAUTHENTICATED` and replay the original call once if refresh succeeds. A replayed call cannot start another refresh. Exclude refresh itself and the explicit sign-out sequence in §3.6 from this automatic handling. A refresh refused with `401` clears both cookies and ends the frontend session. `403`, `429` and `503` preserve the cookies. Coordinate concurrent refreshes across tabs because reuse of a rotated credential revokes its family. The refresh flow and frontend retry are T112 work. See [T109](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/issues/242) and [T112](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/issues/245).

## 3. Implemented operations

Access and CSRF follow §1. Request examples omit the common headers except where the cookie or response format matters.

### 3.1 GET /api/identity/countries

No body or parameters. `200` returns unpaginated `items`, sorted by country name. Each entry carries `countryCode` (ISO 3166-1 alpha-2 string) and `name` (string). Use the selected residence code for placement. The phone calling code and the accommodation location are independent. A directory outage returns `503 SERVICE_UNAVAILABLE`.

Example `200`, shortened list.

```json
{
  "items": [
    {"countryCode": "TH", "name": "Thailand"},
    {"countryCode": "VN", "name": "Vietnam"}
  ]
}
```

### 3.2 POST /api/identity/registrations

| Request field | Type | Required | Validation in the baseline |
|---|---|---|---|
| `email` | string | Yes | Trim, lowercase on storage, max 254 characters. Exactly one `@`. Local part and each domain label allow ASCII letters, digits, hyphen and underscore. Domain has at least two dot-separated labels |
| `phone` | string | Yes | Trim and remove whitespace, hyphens and parentheses. The result must start with `+`, then 8–15 digits with a nonzero first digit. Store this E.164-shaped value. The baseline checks shape only. CP-REG-M03 also calls for a valid dialing code and fewer than 13 digits after it |
| `countryCode` | string | Yes | Trim, uppercase, then require a country from §3.1 |
| `birthday` | string (date) | Yes | Parse trimmed `YYYY-MM-DD`. No age or date-range rule |
| `password` | string | Yes | At least 8 UTF-16 code units, including a digit, uppercase letter and a special character (non-letter/digit). The frontend applies the same rules. At most 72 UTF-8 bytes for bcrypt |
| `confirmPassword` | string | Yes | Exact password match |
| `passportNumber` | string or null | No | Trim, max 20 characters. Blank, null or omitted means absent |

Other input fields are ignored, including any supplied role. The response is `201` with `customerId` (UUID string), normalized `email` (string) and `status` (string, `PENDING_ACTIVATION`). Identity reserves email and phone globally, creates the local customer and the activation outbox event in the residence shard, then confirms the reservation. A failed shard transaction rolls back the account and event and attempts to release the reservation. A crash before confirmation can leave a pending directory record. The baseline has no recovery job for that case. The notification is asynchronous.

```json
{
  "email": "linh_nguyen@mail.example",
  "phone": "+84901234567",
  "countryCode": "VN",
  "birthday": "1998-04-18",
  "password": "Example#2026",
  "confirmPassword": "Example#2026"
}
```

```json
{
  "customerId": "a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62",
  "email": "linh_nguyen@mail.example",
  "status": "PENDING_ACTIVATION"
}
```

`400 INVALID_INPUT` can report multiple invalid fields. A taken identifier gives `409 EMAIL_ALREADY_REGISTERED` or `409 PHONE_ALREADY_REGISTERED`, with `details.field` set to `email` or `phone`. The service checks email first. A directory or selected shard outage can return `503 SERVICE_UNAVAILABLE`.

### 3.3 POST /api/identity/activations

The activation link opens the CP frontend at `/activate`. The current page automatically submits required `customerId` (UUID string) and `token` (nonblank opaque string from the link). Only the POST consumes the token. A scanner that fetches the frontend URL without running the app leaves it unused. Issued tokens use 32 random bytes encoded as 43 unpadded Base64url characters. The stored hash, purpose and account bind the token to this action.

```json
{
  "customerId": "a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62",
  "token": "A1b2C3d4E5f6G7h8I9j0K1l2M3n4O5p6Q7r8S9t0U1A"
}
```

`204 No Content` marks the token used and activates the account in one shard transaction. Repeating a token that already activated the account also returns empty `204`. Other previously issued links can still validate until their own expiry. No session cookie is issued. Missing or unparseable fields give `400 INVALID_INPUT`, an unknown or mismatched link gives `400 ACTIVATION_LINK_INVALID`, and an unused link at or after its 24-hour expiry gives `410 ACTIVATION_LINK_EXPIRED`. Store failure can give `503 SERVICE_UNAVAILABLE`.

### 3.4 POST /api/identity/activations/resends

Required `email` (string) follows the local registration email rules. Example `{"email":"linh_nguyen@mail.example"}`. For a pending account, issue a fresh 24-hour token and publish another `cp.account.registered` via the outbox. Each token has its own expiry. A syntactically valid request returns empty `202 Accepted` whether the pending account exists, the account is already active or the email is unknown. Invalid input gives `400 INVALID_INPUT`. Store failure can give `503 SERVICE_UNAVAILABLE`.

### 3.5 POST /api/identity/sessions

Required `identifier` and `password` are nonblank strings. An identifier containing `@` is parsed using the local email rules. Otherwise it is parsed as the normalized phone in §3.2. The directory resolves either identifier to one account shard. A valid password and activated local account produce `200` and set `cp_access` as in §2.

```json
{"identifier":"linh_nguyen@mail.example","password":"Example#2026"}
```

```json
{
  "accountId": "a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62",
  "role": "CUSTOMER",
  "displayName": null
}
```

This **session summary** always carries `accountId` (UUID string), `role` (`CUSTOMER` or `ADMIN`) and `displayName` (string or null). Missing/blank fields give `400 INVALID_INPUT`. A nonblank invalid identifier, unknown account, wrong password or SSO-only account gets `401 INVALID_CREDENTIALS`. The service checks the password before returning `403 ACCOUNT_NOT_ACTIVATED`. An unavailable directory or shard gives `503 SERVICE_UNAVAILABLE`. These errors issue no access cookie.

**Planned T109 lockout** · The account's email and phone share one failure counter. The fifth failure in 60 seconds locks it for 15 minutes and produces §5.2. `423 ACCOUNT_LOCKED` is non-retryable with `details.lockedUntil` (UTC timestamp). The lock expires or is lifted through §4.5. Counter or account-store failure returns `503 SERVICE_UNAVAILABLE` and grants no access. Successful verification clears the failure counter. Use the retryable availability error separately from credential errors.

Example of a planned lockout response.

```json
{
  "error": {
    "code": "ACCOUNT_LOCKED",
    "message": "Your account is temporarily locked.",
    "retryable": false,
    "details": {"lockedUntil": "2026-12-24T10:15:00Z"}
  },
  "requestId": "7c1e9a52-0d6e-4c8b-a4a1-5d2f0b9e3c10"
}
```

**Planned Ultimo breaker** · The gateway skips an unavailable password sign-in instance, probes for recovery and resumes traffic when it recovers. `5xx` or transport failures count against the breaker. `4xx`, including lockout, do not. If neither instance can serve sign-in, the gateway returns `503 LOGIN_UNAVAILABLE` with `Retry-After: 10`. Google paths are outside this breaker.

### 3.6 DELETE /api/identity/sessions/current

No body or parameters. It works with a missing, expired or invalid access cookie, subject to gateway CSRF. The baseline returns empty `204` and clears both cookies, with no server-side revocation.

```http
HTTP/1.1 204 No Content
Set-Cookie: cp_access=; Path=/; Max-Age=0; Secure; HttpOnly; SameSite=Strict
Set-Cookie: cp_refresh=; Path=/api/identity/sessions/refresh; Max-Age=0; Secure; HttpOnly; SameSite=Strict
```

Today the frontend calls the public DELETE directly and clears its local session even if the call fails. The cookies may still be present if the server did not clear them.

**Planned revocation** · Identity verifies the access token, records `revoked:{jti}` for its remaining lifetime and, when `sid` exists, revokes every refresh token in that family before clearing both cookies. The browser sends `cp_refresh` only to `/api/identity/sessions/refresh`. SDD §11 therefore requires one refresh before revoking a session whose access token has expired. The new access token carries the same family's `sid`, which Identity can read on logout. The frontend never reads either session cookie. SDD §5 labels logout as Session. Keeping public gateway entry for cookie clearing is a compatibility proposal based on the current route. With public entry, an empty `204` can mean browser cookie clearing alone when no usable token reaches Identity.

**Planned frontend sequence once refresh is available** · When the client needs to establish whether access still works, use a credentialed `GET /api/identity/me` as a proposed preflight and handle its result within sign-out. A successful check allows the DELETE to proceed. A known expired or missing access token, including a preflight `401 UNAUTHENTICATED`, takes the refresh path first. Sending DELETE before that refresh could clear the only credential that can recover `sid`. When a refresh is already in progress, wait for its result instead of rotating again.

| Result | Frontend action and outcome |
|---|---|
| Access confirmed, or refresh returned `200` | After the browser has applied any new cookies, send the credentialed DELETE with CSRF once. On `204`, finish frontend sign-out. Identity can revoke the session when the DELETE carries usable access claims. The public response alone does not certify revocation |
| Refresh returned `401 UNAUTHENTICATED` | Both cookies are cleared by the refresh response. Finish frontend sign-out without a DELETE or another refresh. The response does not establish family revocation. Known rotated-token reuse is the case where refresh itself revokes the family (§4.4) |
| Session check or refresh is unavailable, or refresh returned `403`, `429` or `503` | Leave revocation unconfirmed. The refused refresh preserves the cookies. Pause sign-out and surface the failure. A deliberate retry can resume when the failure clears. Honor `Retry-After` where present |
| DELETE is rejected or fails | Leave revocation unconfirmed and report that sign-out could not be verified. Proposed Identity responses are `503 AUTH_STATE_UNAVAILABLE` for a revocation-store failure and `503 SERVICE_UNAVAILABLE` for a required account-store failure. Keep cookies on those refusals to allow a deliberate retry. Whether a partial revocation committed depends on the failure point |

A timeout or lost response can leave refresh rotation or logout revocation unresolved. Use at most one logical refresh and one logout DELETE per sign-out attempt, apart from the gateway's first-cookie CSRF bootstrap in §1. Do not feed failures from these calls back into the generic refresh-and-replay handler or automatically resend a refresh after an ambiguous result. The preflight and error handling above are proposed with the frontend, Identity and Gateway owners.

### 3.7 GET /api/identity/me

No body or parameters. `200` returns the session summary plus `email` and `phone` (strings) and `countryCode` (ISO alpha-2 string) from the caller's current account. The baseline keeps birthday and passport out of this response. It is used during startup and after a planned Google callback. No cookies are issued. `401 UNAUTHENTICATED` indicates an invalid/missing session. `404 ACCOUNT_NOT_FOUND` indicates that the verified caller's account no longer resolves. The read can return `503 SERVICE_UNAVAILABLE` if its directory or shard is unavailable.

```json
{
  "accountId": "a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62",
  "role": "CUSTOMER",
  "displayName": null,
  "email": "linh_nguyen@mail.example",
  "phone": "+84901234567",
  "countryCode": "VN"
}
```

**Diagnostic** · Public `GET /api/identity/hello` returns `200` with `{"service":"cp-identity-service"}` and needs no body or CSRF. It verifies gateway routing to the service without reading a store. It is a T91 smoke check outside the 15 business operations.


## 4. Planned operations

The methods, paths, access policy, business behavior and cookie design come from SDD §§5–7 and the tasks below. Proposed wire details include field names where the SDD gives only behavior, HTTP statuses and errors where it gives none, front-end redirect destinations, and avatar upload limits. These details are for owner review before clients depend on them.

### 4.1 GET /api/identity/sso/google

Start a top-level browser navigation. The request has no body or caller-supplied redirect URL. Identity creates Google authorization state, stores the flow material in `cp_sso` and redirects to the configured provider. Use OpenID Connect authorization code with PKCE, `state` and `nonce`. The callback URI is the registered gateway URI in §4.2. Example response, with placeholder values.

```http
HTTP/1.1 302 Found
Set-Cookie: cp_sso=<opaque-state>; Path=/api/identity/sso; Max-Age=900; Secure; HttpOnly; SameSite=Lax
Location: https://accounts.google.com/o/oauth2/v2/auth?response_type=code&client_id=CLIENT_ID&scope=openid%20email&redirect_uri=https%3A%2F%2Fapi-cp.roomscanner.me%2Fapi%2Fidentity%2Fsso%2Fgoogle%2Fcallback&state=STATE&nonce=NONCE&code_challenge=CHALLENGE&code_challenge_method=S256
```

No application session cookie is issued at initiation. Proposed `503 GOOGLE_UNAVAILABLE` for an unavailable Google integration, with `retryable: true`. A gateway `429` still takes precedence if the route limit is reached.

### 4.2 GET /api/identity/sso/google/callback

The browser carries `cp_sso`. Query `state` is a required nonempty opaque string matching the cookie and its lifetime. Google returns either `code` (required nonempty opaque string on success) or `error` (nonempty string on denial/failure). `error_description`, if present, is informational and is never echoed. There is no request body. Identity exchanges a valid code, verifies the provider ID token and correlates the request to the original flow. Google `sub` is the account lookup key.

| Outcome | Proposed response | Side effect |
|---|---|---|
| Known Google identity | `302` to the CP frontend root | Issue application access and refresh cookies, clear `cp_sso`. Frontend restores from `GET /me` |
| New Google identity | `302` to `/sign-up/google` on the CP frontend | Save the verified pending identity for 15 minutes and replace `cp_sso` for that flow. No access or refresh cookie is issued |
| Provider denial with valid state | `302` to `/sign-in?ssoError=GOOGLE_SIGN_IN_CANCELLED` | Clear `cp_sso`. The frontend can offer another sign-in attempt |
| State missing, expired, mismatched, or code/ID token invalid | `400 SSO_CALLBACK_INVALID` | Stop the flow. The browser starts a new Google sign-in |
| Provider service or Identity dependency unavailable | `503 GOOGLE_UNAVAILABLE` for Google, `503 SERVICE_UNAVAILABLE` for Identity dependencies | Retryable. A new browser flow is needed if the code is spent or the cookie expired |

Example of the new-customer redirect. The destination is a configured CP frontend origin and receives no Google code or token.

```http
HTTP/1.1 302 Found
Location: https://app-cp.roomscanner.me/sign-up/google
Set-Cookie: cp_sso=<opaque-pending-state>; Path=/api/identity/sso; Max-Age=900; Secure; HttpOnly; SameSite=Lax
```

### 4.3 POST /api/identity/sso/google/registrations

The pending `cp_sso` cookie and server-side pending Google data identify the verified user. The JSON body requires `phone` (string), `countryCode` (alpha-2 string) and `birthday` (ISO date string). `passportNumber` (string or null) is optional. Use §3.2 validation for those fields, always subject to any updated phone validation. Email and `sub` come from verified Google data. Local email format rules and local password fields do not apply. Email still has to fit storage and pass global uniqueness. There is no account linking.

```json
{"phone":"+84901234567","countryCode":"VN","birthday":"1998-04-18"}
```

Proposed `201 Created` returns the same session summary as §3.5. Identity creates an active SSO customer in the residence shard, binds the Google `sub`, issues access and refresh cookies carrying the SSO session, clears `cp_sso` and removes the pending state. The customer has no local password and there is no activation email or `cp.account.registered` event.

Proposed `410 SSO_REGISTRATION_EXPIRED` for missing/expired pending state, `400 INVALID_INPUT` for invalid form fields, `409 EMAIL_ALREADY_REGISTERED` or `PHONE_ALREADY_REGISTERED` for a taken identifier, and `409 SSO_ALREADY_REGISTERED` if the Google subject was registered by another attempt. A `503 SERVICE_UNAVAILABLE` indicates an unavailable directory, shard or pending-state store. A failed response sets no new application session. If registration already committed, the customer can start Google sign-in again.

### 4.4 POST /api/identity/sessions/refresh

No JSON body or parameters. The required input is the `cp_refresh` cookie in §2. The server looks up the account and token family by the cookie's routing ID and stored hash. It atomically rotates the valid credential within the family. Both local and SSO sessions receive `200` with the session summary from §3.5, a new `cp_access` and a new `cp_refresh`. Claims are drawn from the current account and, for SSO, its stored provider identity.

```http
POST /api/identity/sessions/refresh HTTP/1.1
Cookie: cp_refresh=<opaque-refresh>; XSRF-TOKEN=<csrf-token>
X-XSRF-TOKEN: <csrf-token>
```

`401 UNAUTHENTICATED` covers a missing, invalid, expired, revoked or reused credential. Reuse of a known rotated token revokes its family. The `401` clears both cookies using the paths in §3.6. Gateway CSRF failure, rate limiting and service unavailability clear neither cookie. This write has no replay guarantee. Sending the old credential again after an ambiguous response may revoke the family. During explicit sign-out after access expiry, use one successful refresh to recover `sid` through the new access cookie, then send DELETE with that cookie. A failed refresh follows the sign-out outcomes in §3.6. Ordinary protected calls follow §2.

### 4.5 POST /api/identity/password-resets

Identity owns password updates and lock release. Notification delivers the link in §5.2. The planned frontend form at `/reset-password?customerId=…&token=…` collects the password and confirmation. Use the link values in the POST after the customer submits the form. Fetching the link consumes nothing. Proposed required JSON fields are `customerId` (UUID string), `token` (nonblank opaque string), `password` and `confirmPassword` (strings with the password and exact-match rules in §3.2).

```json
{
  "customerId": "a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62",
  "token": "B1c2D3e4F5g6H7i8J9k0L1m2N3o4P5q6R7s8T9u0V1A",
  "password": "Changed#2026",
  "confirmPassword": "Changed#2026"
}
```

Proposed empty `204 No Content`. The server changes the local password hash, consumes the one-time token, releases any active lock and revokes all refresh families of the account. The link expires after one hour from issuance, independently of the 15-minute lock. No session is established by a reset. Already-issued access tokens can remain valid until expiry under the SDD's per-`jti` design. An SSO account cannot acquire a local password through this flow.

Proposed `400 INVALID_INPUT` for the form, `400 RESET_LINK_INVALID` for an unknown, used or mismatched token, `410 RESET_LINK_EXPIRED` for an expired unused token, and `503 SERVICE_UNAVAILABLE` if the required store is down. The baseline exception handler already reserves the `RESET_LINK_*` names by token purpose. It has no password reset controller.

### 4.6 PUT /api/identity/me

Proposed full editable profile representation for an authenticated customer. Identity derives the UUID from the session. The profile updates the account's contact and residence data without changing its role, account type, Google binding or password.

| Request field | Type | Required | Proposed rule |
|---|---|---|---|
| `email` | string | Yes | Local accounts use §3.2 normalization and uniqueness. For SSO, send the saved provider email unchanged with no local email format check. Proposed `400 INVALID_INPUT` if attempting to change it |
| `phone` | string | Yes | Normalize as in registration and enforce global uniqueness |
| `countryCode` | string | Yes | A selectable residence code |
| `birthday` | string (date) | Yes | Date syntax per §3.2 |
| `displayName` | string or null | Yes | Trim, max 100 characters. Send null to clear, and treat blank as null |
| `passportNumber` | string or null | Yes | Max 20 characters after trimming. Send null to clear, and treat blank as null |

```json
{
  "email": "linh_nguyen@mail.example",
  "phone": "+84901234567",
  "countryCode": "TH",
  "birthday": "1998-04-18",
  "displayName": "Linh",
  "passportNumber": null
}
```

Proposed `200` returns the saved §3.7 object with additive own-profile fields `birthday` (date string) and `passportNumber` (string or null). Proposed `GET /me` for a customer returns the same additions for form restore. For example, a successful move and name edit returns the following object.

```json
{
  "accountId": "a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62",
  "role": "CUSTOMER",
  "displayName": "Linh",
  "email": "linh_nguyen@mail.example",
  "phone": "+84901234567",
  "countryCode": "TH",
  "birthday": "1998-04-18",
  "passportNumber": null
}
```

An in-shard change updates the current record. A different destination shard moves the full account with the same ID and switches the directory after the copy is ready. Reads and sign-in use the source until the switch. The service invalidates affected routes and resumes interrupted moves. A failed pre-switch move preserves the source. Successful edits set a new `cp_access` from the saved row with a new `jti`, the existing expiry and the same `accountId`, `role`, `sid` and `idp`. The old access token is not revoked, and the refresh cookie is untouched. Other sessions see updated claims when they refresh. Rejected edits issue no cookie.

Proposed errors include `400 INVALID_INPUT` for fields, `404 ACCOUNT_NOT_FOUND`, `409 EMAIL_ALREADY_REGISTERED` or `PHONE_ALREADY_REGISTERED` with `details.field`, `409 PROFILE_UPDATE_CONFLICT` for an overlapping edit and `409 ACCOUNT_MIGRATING` while a move blocks writes. Read the saved profile before resubmitting after a conflict. `503 SERVICE_UNAVAILABLE` covers a required store outage. See [T110](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/issues/243).

### 4.7 PUT /api/identity/me/avatar

Proposed `multipart/form-data` with one required binary part named `file`, accepting a decodable JPEG, PNG or WebP image up to 5 MiB. With browser `FormData`, let the browser set the multipart boundary and supply the gateway CSRF header. Proposed successful response is empty `204 No Content`. The service resizes and compresses the image to WebP (256 × 256 pixels proposed), saves it in private object storage and replaces the profile's avatar reference. The previous avatar remains available on a rejected upload or failed save. After replacement the customer reloads §4.8.

```http
PUT /api/identity/me/avatar HTTP/1.1
Content-Type: multipart/form-data; boundary=AvatarExample
Cookie: cp_access=<access>; XSRF-TOKEN=<csrf-token>
X-XSRF-TOKEN: <csrf-token>

--AvatarExample
Content-Disposition: form-data; name="file"; filename="photo.png"
Content-Type: image/png

<PNG bytes>
--AvatarExample--
```

Proposed errors are `400 INVALID_INPUT` for missing/invalid multipart or corrupt image, `413 PAYLOAD_TOO_LARGE` (application error code) for the size limit, `415 UNSUPPORTED_MEDIA_TYPE` for unsupported content, `404 ACCOUNT_NOT_FOUND`, `409 ACCOUNT_MIGRATING` and `503 SERVICE_UNAVAILABLE` for account or avatar store failure. An infrastructure size limit may reject the request before Identity can return its envelope.

### 4.8 GET /api/identity/me/avatar

No body or parameters. Proposed `200` returns the caller's image as binary `image/webp`. Use credentialed fetch, or a same-site image request that sends the session cookie. The browser gets no direct MinIO URL. Proposed `404 AVATAR_NOT_FOUND` if no avatar is set, `404 ACCOUNT_NOT_FOUND` if the account is gone and `503 SERVICE_UNAVAILABLE` if the avatar store or account data is unavailable. The frontend can display its default avatar on `404 AVATAR_NOT_FOUND`.

```http
HTTP/1.1 200 OK
Content-Type: image/webp
Cache-Control: private, no-store

<WebP bytes>
```

## 5. Identity-produced Kafka events

Both topics are CP-internal, keyed by the UUID text of `customerId`. Identity is the producer and has write ACLs under its own SASL/SCRAM identity over TLS. Notification creates the topics and listens in `cp-notification`. The policy is 3 partitions, `retention.ms=86400000` and `segment.ms=3600000`, so a segment can retain a link for roughly 25 hours. This is configured in the baseline code for the registered topic and planned for the locked topic. See [notification consumer contract §4](07-notifications.md#4-cp-internal-kafka-topics-that-notification-service-reads) and [conventions §8](../00-conventions.md#8-kafka-ultimo).

| Topic | `type` | Version | Producer state | Consumer state |
|---|---|---|---|---|
| `cp.account.registered` | `AccountRegistered` | 1 | Implemented, T106 | Implemented, T94 |
| `cp.account.locked` | `AccountLocked` | 1 | Planned, T109 | Planned, notification owner |

These are one-way events. The envelope requires UUID strings `messageId` and `correlationId`, string `type`, integer `version`, `source: "CP"`, UTC timestamp `sentAt` and the typed object `payload`. `replyTo`, `attempt`, `status` and `error` are absent. `sentAt` is stamped when the event is created. During an outbox redelivery the same stored envelope is sent, preserving its `messageId`. A newly issued link is a new business event with new IDs.

### 5.1 cp.account.registered

Registration or an accepted resend for a pending local customer commits the activation token and this outbox event together in the customer's shard. The original registration also writes the pending account and profile. `correlationId` is the activation token record UUID, distinct from the token string in the URL. Google registration and activation itself publish no event here.

| Payload field | Type | Required | Producer and consumer rule |
|---|---|---|---|
| `customerId` | string (UUID) | Yes | Same as record key and registration result |
| `email` | string | Yes | Normalized local login email, max 254 characters |
| `activationUrl` | string (URL) | Yes | Configured CP frontend page with `customerId` and one-time `token`. Notification accepts up to 500 characters |
| `expiresAt` | timestamp | Yes | Token issue time plus 24 hours, shown in the activation email |

Record key `a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62`. Value example.

```json
{
  "messageId": "3d8f1a6c-2e4b-4f7a-9c0d-5b6e8a1f2c93",
  "correlationId": "6b1d4f8a-3c7e-4a2b-9d5f-0e8c2a6b4d71",
  "type": "AccountRegistered",
  "version": 1,
  "source": "CP",
  "sentAt": "2026-12-23T09:00:00.250Z",
  "payload": {
    "customerId": "a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62",
    "email": "linh_nguyen@mail.example",
    "activationUrl": "https://app-cp.roomscanner.me/activate?customerId=a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62&token=A1b2C3d4E5f6G7h8I9j0K1l2M3n4O5p6Q7r8S9t0U1A",
    "expiresAt": "2026-12-24T09:00:00Z"
  }
}
```

### 5.2 cp.account.locked

On the transition into a 15-minute lock (§3.5), the account lock, a one-time password-reset token and the outbox event commit in the same shard transaction. Publish once per lock transition. Further attempts during that lock use the existing lock expiry. `correlationId` is proposed as the reset token record UUID, mirroring activation. Notification sends the lock email including the reset link.

| Payload field | Type | Required | Producer and consumer rule |
|---|---|---|---|
| `customerId` | string (UUID) | Yes | Same as record key |
| `email` | string | Yes | Local login email, max 254 characters |
| `lockedUntil` | timestamp | Yes | Lock start plus 15 minutes |
| `resetUrl` | string (URL) | Yes | CP frontend `/reset-password` with `customerId` and one-time `token`, max 500 characters per Notification's draft |

The four payload fields match Notifications §4.2. The producer URL follows SDD §6 and the reset form in §4.5. Reset-token expiry stays server-side.

Record key `a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62`. Value example.

```json
{
  "messageId": "9a2c5e8f-1b4d-4c7a-8e3f-6d0b9a2c5e17",
  "correlationId": "2f7a9c1e-8d4b-4e6a-a3c5-7b0d1e9f4a28",
  "type": "AccountLocked",
  "version": 1,
  "source": "CP",
  "sentAt": "2026-12-24T10:00:00.120Z",
  "payload": {
    "customerId": "a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62",
    "email": "linh_nguyen@mail.example",
    "lockedUntil": "2026-12-24T10:15:00Z",
    "resetUrl": "https://app-cp.roomscanner.me/reset-password?customerId=a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62&token=B1c2D3e4F5g6H7i8J9k0L1m2N3o4P5q6R7s8T9u0V1A"
  }
}
```

### 5.3 Delivery and failures

- A failed shard/outbox transaction produces neither its business change nor an event. A broker outage leaves the committed row pending for the shard relay. Relay retries can redeliver. A permanent broker rejection marks the outbox row failed and requires operational follow-up. The registering browser does not wait for Kafka or SMTP.
- Notification deduplicates the stored `messageId` per consumer group. The email-queue insert and the `processed_message` update share a transaction. Offsets are committed after processing. One event queues one email. A new activation resend with its own IDs can queue another.
- Malformed envelopes, unsupported type/version or missing or oversized fields are logged and skipped by the implemented activation consumer without a reply or event error envelope. The same handling is planned for the lock consumer. Transient consumer failures roll back and retry. Email delivery has separate retries at 1, 5 and 30 minutes after the first try, then gives up. One-time URLs are private event data and should stay out of logs.
- An outage longer than topic retention can lose an unprocessed email, and a delayed delivery can contain an already expired link. Pending customers can request a fresh activation link. A lock expires independently of email delivery. See [Notification delivery rules](07-notifications.md#4-cp-internal-kafka-topics-that-notification-service-reads).

## 6. Dependency failures

| Dependency | Effect |
|---|---|
| Identity instance | The gateway can route to the other healthy instance. Without an available instance the gateway returns `503 SERVICE_UNAVAILABLE`. The password-specific breaker result is planned in §3.5 |
| Directory and account shards | Baseline routing reads the directory directly. An unavailable shard only affects accounts that map to it. Target cached routes can still locate a healthy shard during a directory outage. New registrations and target routing cache misses need the directory |
| Identity Cache (planned) | Missing shard-route hints can fall back to the directory. If the failed-attempt counter cannot be checked, password sign-in returns retryable `503 SERVICE_UNAVAILABLE` and issues no session |
| Dedicated token-revocation store | Checked authenticated requests fail closed with `503 AUTH_STATE_UNAVAILABLE`. See §3.6 for the public logout path and its proposed revocation failure behavior |
| Google or object storage (planned) | Google failure affects SSO only. Avatar store failure affects the upload and display paths only |
| Kafka, Notification or SMTP | Account and link changes rely on the shard outbox. See §5.3 for delivery and recovery |

## 7. Changes from 1.0.0

| Change in the 2.0.0 identity part | Where |
|---|---|
| Added seven implemented CP frontend identity business operations and documented the diagnostic separately | §3 |
| Added eight planned operations for Google SSO, session refresh, password reset, profile edit and avatar upload/read | §4 |
| Added application cookie and claims contracts, gateway CSRF, baseline JWS and planned JWE rollout, lockout and revocation behavior | §§1–4 |
| Added CP-internal `cp.account.registered` and `cp.account.locked` producer contracts and Notification delivery rules | §5 |

Contract 1.0.0 contains no identity-owned HTTP interface or Kafka topic. Its SSO-email allowance for booking remains part of the order/booking integration. Identity adds no PP or PMS interface. The per-part changes above feed the shared T138 changelog.

## 8. Requirements and review

| Requirement | Coverage |
|---|---|
| CP-REG-S01 to S04, CP-REG-M01 to M04 | Country list, limited registration form, duplicate handling, input checks, activation, resend and activation email (§§3.1–3.5, 5.1). Full phone calling-code validation remains a gap |
| CP-REG-U01 to U03 | Google registration and no local password or local email validation (§§4.1–4.3, planned), residence-based placement (§3.2, implemented) |
| CP-LOGIN-S01, S02 | Password sign-in by either identifier and signed access claims (§§2, 3.5) |
| CP-LOGIN-M01 to M04, C1 | T109 JWE, lockout, reset, logout revocation and dedicated Redis (§§2, 3.5–3.6, 4.5, 5.2) |
| CP-LOGIN-U01, U02 | Google provider identity in the application JWE and local/SSO refresh (§§2, 4.1–4.4, planned) |
| CP-LOGIN-U03, U04, U06 | Route directly to one shard (implemented) and add Redis routing and password sign-in circuit breaker (§§3.5, 6, planned) |
| CP-PROFILE-S01, M01, U01, U02 | Own-account read (§3.7, implemented), own-profile editing and persistence, avatar processing and shard migration (§§4.6–4.8, planned) |
| BE-M05, BE-U04, BE-U07, BE-U08, TW-M01, TW-U04 | Data minimisation, rate limits, availability errors and planned breaker, operation and event payloads and examples (§§1–6) |

Suggested T108 review samples are `POST /api/identity/registrations` and `cp.account.registered`. Compare the request and response records to `RegistrationController`, and compare the topic key, envelope type, version and four payload fields to `AccountRegisteredEventPublisher` and the notification consumer. `IdentityFlowTest` covers both operations through the shard outbox. For planned behavior, compare paths to SDD §5 and the lock payload to SDD §7 and Notification §4.2.

### Decisions to close during implementation review

| Owners | Decision |
|---|---|
| T109 and Gateway | Confirm revocation TTL and clock tolerance, logout errors and retry after a partial revocation, JWE rollout and the switch from signed-only compatibility. Complete the dialing-code validation required by CP-REG-M03 |
| T109 and Notification | Confirm reset request/response details and lock event correlation ID. Notifications §4.2 shows only `token` in its example `resetUrl`. The Notification owner can align the example with the SDD link, which contains both `customerId` and `token` |
| T110 and frontend | Confirm profile field inclusion and edit rules, especially provider email and passport, and avatar upload media, size limit and response |
| T112, frontend and Gateway | Confirm SSO redirect/error values and `idp.provider` spelling, `/me` session restore after callback, logout preflight and refresh coordination, and the breaker rollout |

### Sources

- [T108 issue and acceptance criteria](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/issues/241), [T109 Medium](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/issues/242), [T110 Profile](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/issues/243), [T112 Ultimo](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/issues/245) and [T138 integration](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/issues/271).
- Master `df50b03`. [Identity SDD](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/blob/df50b03ee8cb03a3f795b99a7fa22d60e9bd5898/technical-documents/sdd/18-identity-service-container.md), [Identity data model](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/blob/df50b03ee8cb03a3f795b99a7fa22d60e9bd5898/technical-documents/sdd/14-identity-service-data-model.md), [Frontend container](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/blob/df50b03ee8cb03a3f795b99a7fa22d60e9bd5898/technical-documents/c4/02-container-frontend.md), [account wireframes](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/blob/df50b03ee8cb03a3f795b99a7fa22d60e9bd5898/technical-documents/wireframes/03-identity-wireframes.md), [CP SRS §§2.1–2.3](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/blob/df50b03ee8cb03a3f795b99a7fa22d60e9bd5898/assignment-requirements/CustomerPortalSRS_v1.2.pdf#page=3) and [Common Requirements](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/blob/df50b03ee8cb03a3f795b99a7fa22d60e9bd5898/assignment-requirements/CommonRequirements_v1.1.pdf).
- Code `a93c12e`. [Identity API notes](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/blob/a93c12eaea15117d60489014724e045faa7944d8/services/identity/API.md), [controllers](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/tree/a93c12eaea15117d60489014724e045faa7944d8/services/identity/src/main/java/com/roomscanner/cp/identity/adapter/in/web), [domain validators](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/tree/a93c12eaea15117d60489014724e045faa7944d8/services/identity/src/main/java/com/roomscanner/cp/identity/domain), [producer](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/tree/a93c12eaea15117d60489014724e045faa7944d8/services/identity/src/main/java/com/roomscanner/cp/identity/adapter/out/messaging) and [IdentityFlowTest](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/blob/a93c12eaea15117d60489014724e045faa7944d8/services/identity/src/test/java/com/roomscanner/cp/identity/IdentityFlowTest.java).
- Code `a93c12e` integration. [Gateway access rules](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/blob/a93c12eaea15117d60489014724e045faa7944d8/gateway/src/main/java/com/roomscanner/cp/gateway/AccessRule.java), [Gateway security tests](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/blob/a93c12eaea15117d60489014724e045faa7944d8/gateway/src/test/java/com/roomscanner/cp/gateway/SecurityFilterTest.java), [live gateway configuration](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/blob/a93c12eaea15117d60489014724e045faa7944d8/deploy/live/m4-cp.yml), [shared security](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/blob/a93c12eaea15117d60489014724e045faa7944d8/libs/shared-security/README.md), [frontend session and HTTP client](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/tree/a93c12eaea15117d60489014724e045faa7944d8/frontend/src/shared/api), [activation consumer](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/blob/a93c12eaea15117d60489014724e045faa7944d8/services/notification/src/main/java/com/roomscanner/cp/notification/adapter/in/messaging/AccountRegisteredListener.java) and [shared Kafka](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/blob/a93c12eaea15117d60489014724e045faa7944d8/libs/shared-kafka/README.md).
- Contract baseline `995cb80`, [v1.0.0 comparison tree](https://github.com/RMIT-Squad-9-System-Architecture/squad-9-room-scanner-api-contract/tree/7fe521c) and [shared Kafka topic table](../02-kafka-topics.md).
