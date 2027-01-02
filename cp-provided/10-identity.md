# Identity for the CP frontend and account events

**Status** · API contract 2.0.0, Milestone 2, T108. On code `main` (`1e286fd`), **eight** business operations (T106 Simplex + T109 Medium, including `POST /api/identity/password-resets`, JWE access tokens, logout `jti` revocation, lockout, and libphonenumber 8–15 digit phone validation) and **both** CP-internal event producers (`cp.account.registered` and `cp.account.locked`) are implemented and merged, alongside the Gateway password sign-in circuit breaker and instance failover (`T157`). Checked-in live deploy manifests (`deploy/live/services.yml`, `deploy/live/m4-cp.yml`) enforce JWE-only tokens (`ACCEPT_PLAIN_JWS=false`) and pre-wire private R2 avatar storage env vars; no separate live runtime probe is claimed here. **Seven** operations remain **PR-only** (not yet merged on `main`): T110 profile editing and avatars (`#79–#82`) and T112 Google SSO, rotating refresh sessions, routing cache, per-shard breakers, and expired `PENDING` registration recovery (`#84–#87`, `#89`). The T109 frontend lock-expiry and password-reset UI is in open PR `#76`.

**Owner** · identity-service, Quan Le Dam (`damquan1001`).

Identity owns CP accounts, sessions, profiles and email-link tokens. The CP frontend uses these REST routes at each level where the feature exists. They are relative to `{CP_GATEWAY_URL}` and the gateway forwards `/api/identity/**` unchanged. Notification sends the emails requested by the two CP-internal events. Identity consumes no Kafka topics and only calls Google for SSO. PP and the PMS use the booking and partner contracts for their integrations. They receive no identity routes, topics, credentials, passports or birthdays from this service. See [conventions §§2, 4, 6, 8 and 9](../00-conventions.md), [API Gateway](08-api-gateway.md), [Notifications](07-notifications.md) and [Order checkout](09-order-checkout.md).

## 1. Access and errors

The browser uses credentialed requests from the CP frontend origin. The gateway sets `XSRF-TOKEN` and requires the matching `X-XSRF-TOKEN` header on browser `POST`, `PUT`, `PATCH` and `DELETE`, including public writes. If the first write gets `403` and the response supplies the first CSRF cookie, the current HTTP client retries it once with the header. The gateway performs this check before forwarding. Identity leaves CSRF to the gateway. The read and Google navigation requests in this contract need no CSRF header. The CP frontend routes use cookie authentication and omit partner headers.

**Public** allows guests. Where the table says **checks cookie**, the gateway checks `cp_access` if present and can reject even a public call with `401 UNAUTHENTICATED`. Where it says **skips cookie**, the gateway leaves the cookie unverified and forwards the request so an old cookie cannot block sign-in, refresh or logout. Identity currently skips the access cookie on its implemented public routes. **Session** requires a valid `cp_access`. Identity checks it again and derives the caller from `accountId`. The implemented `GET /me` permits either signed-in role. The planned profile mutations and avatar routes are for the owning customer and take the account ID only from the verified session.

| Method | Path | Access | CSRF | Contract status (vs. code `main` `1e286fd`) |
|---|---|---|---|---|
| GET | `/api/identity/countries` | Public, checks cookie | — | Merged on `main` §3.1 (T106) |
| POST | `/api/identity/registrations` | Public, checks cookie | Yes | Merged on `main` §3.2 (T106 + T109 8–15 digit calling-code check) |
| POST | `/api/identity/activations` | Public, checks cookie | Yes | Merged on `main` §3.3 (T106) |
| POST | `/api/identity/activations/resends` | Public, checks cookie | Yes | Merged on `main` §3.4 (T106) |
| POST | `/api/identity/sessions` | Public, skips cookie | Yes | Merged on `main` §3.5 (T106 + T109 lockout + T157 gateway breaker) |
| DELETE | `/api/identity/sessions/current` | Public, skips cookie | Yes | Merged on `main` §3.6 (`jti` revocation merged in T109; `sid` family revocation PR-only in T112 `#85`) |
| GET | `/api/identity/me` | Session | — | Merged on `main` §3.7 (customer `birthday`/`passportNumber` fields PR-only in T110 `#79`/`#82`) |
| GET | `/api/identity/sso/google` | Public, skips cookie | — | PR-only §4.1 (T112 `#86`/`#87`, not merged on `main`) |
| GET | `/api/identity/sso/google/callback` | Public, skips cookie, needs OAuth state cookie | — | PR-only §4.2 (T112 `#86`/`#87`, not merged on `main`) |
| POST | `/api/identity/sso/google/registrations` | Public, skips cookie, needs pending SSO cookie | Yes | PR-only §4.3 (T112 `#86`/`#87`, not merged on `main`) |
| POST | `/api/identity/sso/google/links` | Public, skips cookie, needs pending SSO link cookie | Yes | PR-only §4.9 (T163 Part 2; requires matching public `AccessRule` in gateway PR) |
| POST | `/api/identity/sessions/refresh` | Public, skips access cookie, needs refresh cookie | Yes | PR-only §4.4 (T112 `#85`/`#87`, not merged on `main`) |
| POST | `/api/identity/password-resets` | Public, checks cookie | Yes | Merged on `main` §4.5 (T109 backend `#66` merged; refresh revoke-all PR-only in T112 `#85`; frontend UI in PR `#76`) |
| PUT | `/api/identity/me` | Session, owning customer | Yes | PR-only §4.6 (T110 `#79`/`#80`/`#82`, not merged on `main`) |
| PUT | `/api/identity/me/avatar` | Session, owning customer | Yes | PR-only §4.7 (T110 `#81`/`#82`, not merged on `main`; live R2 env vars pre-wired on `main` via `#103`) |
| GET | `/api/identity/me/avatar` | Session, owning customer | — | PR-only §4.8 (T110 `#81`/`#82`, not merged on `main`) |

The gateway already lists the T106/T109/T110/T112 public routes above in `AccessRule.java`; `POST /api/identity/sso/google/links` (T163 Part 2) requires adding the corresponding `PUBLIC`/`IGNORED`/`SIGN_IN` rule in `gateway/src/main/java/com/roomscanner/cp/gateway/AccessRule.java`. A gateway access rule alone does not establish that a PR-only service route is merged on `main`.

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
| 503 | `AUTH_STATE_UNAVAILABLE` | Gateway, Identity or `libs/shared-security` cannot check a verified access token against the revocation store, or Identity logout (`DELETE /sessions/current`) cannot record `revoked:{jti}` | true |
| 504 | `GATEWAY_TIMEOUT` | Identity did not answer within 10 seconds. The write may have committed | true |
| 500 | `INTERNAL_ERROR` | Unexpected failure. The caller gets a generic message | false |

Operation-specific 4xx errors below use `retryable: false` unless stated otherwise. Wrong methods and unsupported content types can get `405 METHOD_NOT_ALLOWED` and `415 UNSUPPORTED_MEDIA_TYPE`. The gateway owns rate limits and their rollout, including the password/Google sign-in, registration/link and refresh limits. The checked-in live deployment disables per-client-IP limits pending forwarding of client addresses. See [gateway §§4–6](08-api-gateway.md#4-session-csrf-and-partner-key-t97).

Identity has no implemented `Idempotency-Key` cache. Its operation-specific repeat behavior is below. A transport failure or `504` can leave a write unresolved. After an uncertain registration, try the activation link or request a resend if needed. An activation can be repeated with the same link. Repeating a resend can generate another email. For a planned profile or avatar write with an uncertain result, retrieve the saved data before retrying. A refresh may have already rotated the cookie; see §4.4.

## 2. Session transport

| Item | Merged on `main` (`1e286fd`, T106 + T109) | PR-only additions (T110 / T112) |
|---|---|---|
| Access token in `cp_access` | Compact JWE (`alg: dir`, `enc: A256GCM`, `cty: JWT`) wrapping compact RS256 JWS (RSA-2048 signing, `typ: JWT`, no `kid`). Only Identity holds the signing private key. Checked-in live manifests enforce JWE-only (`ACCEPT_PLAIN_JWS=false`) | T110 `#79/#80` reissues `cp_access` with remaining lifetime on `PUT /me`; T112 `#85/#86` adds `sid` and `idp` claims |
| `cp_access` cookie | Host-only, `HttpOnly; Secure; SameSite=Strict; Path=/`. `Max-Age=870` with the default token lifetime of 900 seconds. `Secure` defaults to true | Same attributes and 30-second margin before expiry. A T110 profile reissue uses the remaining lifetime (`remaining - 30s` if `> 30s`, else `remaining`; omitted if `<= 0`) |
| `cp_refresh` cookie | Cleared on logout (`Path=/api/identity/sessions/refresh; Max-Age=0`) | PR-only (T112-B `#85`): host-only, `HttpOnly; Secure; SameSite=Strict; Path=/api/identity/sessions/refresh; Max-Age=604800`. Holds `<customerId>.<secret>`; server stores only the SHA-256 hash of `<secret>` |
| `cp_sso` cookie | Not on `main` | PR-only (T112-C `#86`, T163 Part 2): host-only, `HttpOnly; Secure; SameSite=Lax; Path=/api/identity/sso; Max-Age=900`. Compact JWE (`dir`/`A256GCM`) protecting phase-isolated Google `AUTH` state/nonce/PKCE verifier, `PENDING_REG` state (§4.3), or `PENDING_LINK` state (§4.9) for 15 minutes |

The browser handles the cookies. JavaScript stores the account summary and sends credentialed requests. Session responses put the access and refresh credentials in `Set-Cookie`, with no token field in the JSON.

| Claim | JSON type | Meaning |
|---|---|---|
| `accountId` | string (UUID) | Stable directory/account ID, called `customerId` in registration, link requests and events. It is preserved across shard moves |
| `role` | string | `CUSTOMER` or `ADMIN`. Public registrations always create customers |
| `displayName` | string, optional | Absent from the token when unset. The REST account summary uses JSON `null` |
| `email` | string | Login email, normalized to lower case for local accounts. The premium service uses this claim and reviews use `displayName` |
| `jti` | string (UUID) | Unique per access token and used as the `revoked:{jti}` key (merged on `main`, T109) |
| `iat`, `exp` | integer | Whole epoch seconds. Default `exp = iat + 900` |
| `sid` | string (UUID), PR-only (`T112-B` `#85`) | Refresh-token family ID when rotating refresh is enabled |
| `idp` | object, PR-only (`T112-C` `#86`), SSO only | `{"provider":"GOOGLE","sub":"...","email":"..."}` on Google SSO sessions |

On `main` (`1e286fd`), the issuer omits `sub`, `iss`, `aud`, `sid`, `idp` and shard/country claims. Identity (`AccessTokenEnvelope`), Gateway (`AccessTokenReader`) and `libs/shared-security` decrypt the JWE with the shared Base64-encoded 32-byte JWE key, verify the inner RS256 signature with Identity's X.509 SPKI PEM public key, and enforce expiry with a 60-second timestamp tolerance. Checked-in live deployment manifests (`deploy/live/services.yml` and `deploy/live/m4-cp.yml`, PR `#98`) set `CP_IDENTITY_ACCESS_TOKEN_ACCEPT_PLAIN_JWS=false` and `CP_GATEWAY_ACCESS_TOKEN_ACCEPT_PLAIN_JWS=false`, rejecting plain JWS without the JWE layer.

On `main` (`1e286fd`), Identity (`AccessTokenRevoker` / `RedisAccessRevocations`, T109 `#66`) writes `revoked:{jti}` on logout with TTL through `exp + 60s` (matching Nimbus's 60-second expiry tolerance), and Identity, Gateway, and `libs/shared-security` (`TokenRevocationStore`) all check `revoked:{jti}` against the dedicated revocation Redis, failing closed with `503 AUTH_STATE_UNAVAILABLE`.

**Frontend behavior on `main` vs. open PRs** · On `main` (T107), startup restores from `GET /me`, an absent session or startup error enters guest state, and a later `401 UNAUTHENTICATED` ends the session and routes protected pages to sign-in with `returnTo`. T109 frontend lock-expiry and password-reset UI is in open PR `#76`; T110 profile/avatar UI is in open PR `#82`.

**PR-only Ultimo frontend (`T112-D` `#87`)** · For ordinary protected calls, refresh once via single-flight `POST /api/identity/sessions/refresh` on `401 UNAUTHENTICATED` and replay the original call once if refresh succeeds (stopping replay on cross-tab account switch). Exclude refresh itself and the explicit sign-out preflight in §3.6 from automatic refresh. A refresh refused with `401` clears both cookies and ends the frontend session; `403`, `429` and `503` preserve cookies. See [T109](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/issues/242) and [T112](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/issues/245).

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
| `phone` | string | Yes | Trim and remove whitespace, hyphens and parentheses. Must start with `+`, then 8–15 digits with a nonzero first digit, an assigned international calling code (`libphonenumber` 9.0.20 supported calling codes), and fewer than 13 national digits (merged on `main` in T109 `#66` / `d581f4a`; CP-REG-M03). Store this E.164 value. Sign-in (`PhoneNumber.parseLogin`) retains 8–15 digit shape lookup for older Simplex accounts with unassigned calling codes |
| `countryCode` | string | Yes | Trim, uppercase, then require a country from §3.1 |
| `birthday` | string (date) | Yes | Parse trimmed `YYYY-MM-DD`. No age or date-range rule |
| `password` | string | Yes | At least 8 UTF-16 code units, including a digit, uppercase letter and a special character (non-letter/digit). The frontend applies the same rules. At most 72 UTF-8 bytes for bcrypt |
| `confirmPassword` | string | Yes | Exact password match |
| `passportNumber` | string or null | No | Trim, max 20 characters. Blank, null or omitted means absent |

Other input fields are ignored, including any supplied role. The response is `201` with `customerId` (UUID string), normalized `email` (string) and `status` (string, `PENDING_ACTIVATION`). Identity reserves email and phone globally, creates the local customer and the activation outbox event in the residence shard, then confirms the reservation. On `main` (`1e286fd`), a failed shard transaction rolls back the account and event and attempts to release the reservation, and no background recovery job exists yet; shard-fenced ambiguous-commit safety and periodic recovery of expired `PENDING` reservations (for both local and Google accounts) are implemented PR-only in T112-E (`#89`). The notification is asynchronous.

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

**Lockout (merged on `main`, T109 `#66`)** · The account's email and phone share one failure counter (`identity:login:fail:{customerId}` in Identity Cache Redis). The fifth failure in a rolling 60 seconds locks an active local account for 15 minutes (`account_lock`), commits a 1-hour password-reset token and `cp.account.locked` (§5.2) in the same shard transaction, and answers `423 ACCOUNT_LOCKED` (non-retryable) with `details.lockedUntil` (UTC timestamp). The lock expires automatically on the next attempt after `lockedUntil` or is lifted early through §4.5. Counter or account-store failure returns `503 SERVICE_UNAVAILABLE` and grants no access. Successful verification or password reset clears the failure counter.

Example lockout response.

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

**Gateway sign-in breaker (merged on `main`, T157 `#104`/`#106`)** · The gateway (`SignInBreakerFilter` / `SignInCircuitBreakers` and `InstanceFailoverFilter`) skips an unavailable password sign-in instance, probes for recovery and resumes traffic when it recovers. `5xx` or transport failures count against the breaker; `4xx`, including lockout, do not. If neither instance can serve sign-in, the gateway returns `503 LOGIN_UNAVAILABLE` with `Retry-After: 10`. Google paths are outside this breaker. See [API Gateway §6](08-api-gateway.md).

### 3.6 DELETE /api/identity/sessions/current

No body or parameters. It works with a missing, expired or invalid access cookie, subject to gateway CSRF. On `main` (`1e286fd`, T109 `#66`), when a usable `cp_access` cookie is present, Identity verifies the token and writes `revoked:{jti}` to the dedicated Token Revocation Store through `exp + 60s` before clearing both cookies and returning empty `204`. If the revocation store is unavailable, Identity returns retryable `503 AUTH_STATE_UNAVAILABLE` and leaves cookies intact for retry. A missing, expired or invalid cookie still permits browser cookie clearing (`204`).

```http
HTTP/1.1 204 No Content
Set-Cookie: cp_access=; Path=/; Max-Age=0; Secure; HttpOnly; SameSite=Strict
Set-Cookie: cp_refresh=; Path=/api/identity/sessions/refresh; Max-Age=0; Secure; HttpOnly; SameSite=Strict
```

On `main` (T107 frontend), the client calls the public DELETE directly and clears its local session.

**PR-only refresh-family revocation (`T112-B` `#85` & `T112-D` `#87`)** · When `sid` is present on a verified `cp_access`, Identity revokes every refresh token in that family on the owning shard *before* writing `revoked:{jti}` (returning `503 SERVICE_UNAVAILABLE` and leaving both cookies intact if the shard is down or migrating, so a failed logout never leaves `cp_refresh` live to resurrect the session). The browser sends `cp_refresh` only to `/api/identity/sessions/refresh`; SDD §11 therefore requires one refresh before revoking a session whose access token has expired so the new access token carries `sid`. Public gateway entry is preserved so browser cookie cleanup still works when no usable token reaches Identity.

**PR-only frontend preflight once refresh is available (`T112-D` `#87`)** · When the client needs to establish whether access still works, use a credentialed `GET /api/identity/me` preflight and handle its result within sign-out. A successful check allows the DELETE to proceed. A known expired or missing access token, including a preflight `401 UNAUTHENTICATED`, takes the refresh path first. Sending DELETE before that refresh could clear the only credential that can recover `sid`. When a refresh is already in progress, wait for its result instead of rotating again.

| Result | Frontend action and outcome |
|---|---|
| Access confirmed, or refresh returned `200` | After the browser has applied any new cookies, send the credentialed DELETE with CSRF once. On `204`, finish frontend sign-out. Identity can revoke the session when the DELETE carries usable access claims. The public response alone does not certify revocation |
| Refresh returned `401 UNAUTHENTICATED` | Both cookies are cleared by the refresh response. Finish frontend sign-out without a DELETE or another refresh. The response does not establish family revocation. Known rotated-token reuse is the case where refresh itself revokes the family (§4.4) |
| Session check or refresh is unavailable, or refresh returned `403`, `429` or `503` | Leave revocation unconfirmed. The refused refresh preserves the cookies. Pause sign-out and surface the failure. A deliberate retry can resume when the failure clears. Honor `Retry-After` where present |
| DELETE is rejected or fails | Leave revocation unconfirmed and report that sign-out could not be verified. Identity returns `503 AUTH_STATE_UNAVAILABLE` for a revocation-store failure (merged on `main`, T109 `#66`) and PR-only `503 SERVICE_UNAVAILABLE` (`T112-B` `#85`) when refresh-family revocation cannot reach a required account store. Keep cookies on those refusals to allow a deliberate retry. Whether a partial revocation committed depends on the failure point |

A timeout or lost response can leave refresh rotation or logout revocation unresolved. Use at most one logical refresh and one logout DELETE per sign-out attempt, apart from the gateway's first-cookie CSRF bootstrap in §1. Do not feed failures from these calls back into the generic refresh-and-replay handler or automatically resend a refresh after an ambiguous result. The frontend preflight and refresh-family sign-out error handling above are PR-only (`T112-B` `#85`, `T112-D` `#87`), coordinated with the frontend, Identity and Gateway owners.

### 3.7 GET /api/identity/me

No body or parameters. `200` returns the session summary plus `email` and `phone` (strings) and `countryCode` (ISO alpha-2 string) from the caller's current account. On `main` (`1e286fd`), `GET /me` verifies JWE + RS256 + `revoked:{jti}` (`503 AUTH_STATE_UNAVAILABLE` if the revocation store cannot be checked) and omits `birthday` and `passportNumber` (those customer-only fields are PR-only in T110 `#79`/`#82`). It is used during startup and after a Google callback. No cookies are issued. `401 UNAUTHENTICATED` indicates an invalid, expired, revoked or missing session. `404 ACCOUNT_NOT_FOUND` indicates that the verified caller's account no longer resolves. The read can return `503 SERVICE_UNAVAILABLE` if its directory or shard is unavailable.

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

Section headings below retain their stable 2.0.0 numbering and anchors. **§4.5 (`POST /api/identity/password-resets`) is now implemented and merged on `main` (`1e286fd`, T109 `#66`)**, with its frontend page in open PR `#76`. **§§4.1–4.4** (`T112` Google SSO and rotating refresh, PRs `#84–#87`) and **§§4.6–4.8** (`T110` profile editing and avatars, PRs `#79–#82`) are implemented **PR-only** (not yet merged on `main`). Checked-in live manifests (`deploy/live/services.yml`) already pre-wire the Cloudflare R2 avatar storage env vars (`#103`) while the service avatar routes themselves remain PR-only.

### 4.1 GET /api/identity/sso/google

Start a top-level browser navigation. The request has no body or caller-supplied redirect URL. Identity creates Google authorization state, stores the flow material in `cp_sso` and redirects to the configured provider. Use OpenID Connect authorization code with PKCE, `state` and `nonce`. The callback URI is the registered gateway URI in §4.2. Example response, with placeholder values.

```http
HTTP/1.1 302 Found
Set-Cookie: cp_sso=<opaque-state>; Path=/api/identity/sso; Max-Age=900; Secure; HttpOnly; SameSite=Lax
Location: https://accounts.google.com/o/oauth2/v2/auth?response_type=code&client_id=CLIENT_ID&scope=openid%20email&redirect_uri=https%3A%2F%2Fapi-cp.roomscanner.me%2Fapi%2Fidentity%2Fsso%2Fgoogle%2Fcallback&state=STATE&nonce=NONCE&code_challenge=CHALLENGE&code_challenge_method=S256
```

No application session cookie is issued at initiation. Because this endpoint is opened as a full-page browser navigation, failures redirect `302 Found` (`Cache-Control: no-store`) to the configured trusted CP frontend origin at `/sign-in?ssoError=<code>` using only an allowlisted code (never echoing secrets, exception messages, or caller-supplied redirect origins): `GOOGLE_UNAVAILABLE` when Google SSO is disabled, unconfigured, or circuit-broken, and `SERVICE_UNAVAILABLE` when Identity Cache or an internal dependency fails. `cp_sso` is not cleared on initiation failure. A gateway `429` still takes precedence if the route limit is reached.

### 4.2 GET /api/identity/sso/google/callback

The browser carries `cp_sso`. Query `state` is a required nonempty opaque string matching the cookie and its lifetime. Google returns either `code` (required nonempty opaque string on success) or `error` (nonempty string on denial/failure). `error_description`, if present, is informational and is never echoed. There is no request body. Identity exchanges a valid code, verifies the provider ID token and correlates the request to the original flow. Google `sub` is the account lookup key.

Because Google redirects the browser directly to this endpoint as a full-page navigation, every callback failure clears `cp_sso` (`Max-Age=0`) and redirects `302 Found` (`Cache-Control: no-store`) to the configured trusted CP frontend origin at `/sign-in?ssoError=<code>` using only an allowlisted code (never returning raw JSON or echoing provider details, stack traces, or lock timestamps):

| Outcome | Proposed response | Side effect |
|---|---|---|
| Known Google identity | `302` (`Cache-Control: no-store`) to the CP frontend root | Issue application access and refresh cookies, clear `cp_sso`. Frontend restores from `GET /me` |
| New Google identity (unregistered email) | `302` (`Cache-Control: no-store`) to `/sign-up/google` on the CP frontend | Save the verified pending identity for 15 minutes and replace `cp_sso` (`PENDING_REG`) for that flow. No access or refresh cookie is issued |
| Unknown Google `sub` matching an active local customer account's verified email (T163 Part 2) | `302` (`Cache-Control: no-store`) to `/sign-in?ssoLink=1` on the CP frontend | Save verified pending link state for 15 minutes and replace `cp_sso` (`PENDING_LINK`). No email/PII in URL, no auto-linking, and no session cookies until explicit password confirmation on §4.9 |
| Unknown Google `sub` matching an unactivated local account (`PENDING_ACTIVATION`, T163 Part 2) | `302` (`Cache-Control: no-store`) to `/sign-in?ssoError=ACCOUNT_NOT_ACTIVATED` | Clear `cp_sso` and create no pending link state. Unactivated accounts are never linked |
| Unknown Google `sub` matching a non-linkable existing account (T163 Part 1, or SSO-only / admin / local account already linked to another Google `sub`) | `302` (`Cache-Control: no-store`) to `/sign-in?ssoError=EMAIL_ALREADY_REGISTERED` | Clear `cp_sso` and create no pending state. No PII in URL and no auto-linking |
| Provider denial with valid state | `302` (`Cache-Control: no-store`) to `/sign-in?ssoError=GOOGLE_SIGN_IN_CANCELLED` | Clear `cp_sso`. Never echo `error_description`. The frontend can offer another sign-in attempt |
| State missing, expired, mismatched, or code/ID token invalid | `302` (`Cache-Control: no-store`) to `/sign-in?ssoError=SSO_CALLBACK_INVALID` | Clear `cp_sso` and stop the flow. The browser starts a new Google sign-in |
| Existing SSO or local account is currently locked | `302` (`Cache-Control: no-store`) to `/sign-in?ssoError=ACCOUNT_LOCKED` | Clear `cp_sso`. Locked accounts cannot sign in or be linked; do not place `lockedUntil` or account details in the redirect URL |
| Provider service or Identity dependency unavailable (including unconfirmed `PENDING` registration hold) | `302` (`Cache-Control: no-store`) to `/sign-in?ssoError=GOOGLE_UNAVAILABLE` (Google) or `/sign-in?ssoError=SERVICE_UNAVAILABLE` (Identity dependencies / unexpected error) | Clear `cp_sso`. A new browser flow is needed if the code is spent or the cookie expired |

Example of the new-customer redirect. The destination is a configured CP frontend origin and receives no Google code or token.

```http
HTTP/1.1 302 Found
Location: https://app-cp.roomscanner.me/sign-up/google
Set-Cookie: cp_sso=<opaque-pending-state>; Path=/api/identity/sso; Max-Age=900; Secure; HttpOnly; SameSite=Lax
```

### 4.3 POST /api/identity/sso/google/registrations

The pending `cp_sso` cookie and server-side pending Google data identify the verified user. The JSON body requires `phone` (string), `countryCode` (alpha-2 string) and `birthday` (ISO date string). `passportNumber` (string or null) is optional. Use §3.2 validation for those fields, always subject to any updated phone validation. Email and `sub` come from verified Google data. Local email format rules and local password fields do not apply. Email still has to fit storage and pass global uniqueness. Existing active local customer accounts with a matching verified Google email use explicit password-confirmed linking in §4.9 instead of this registration endpoint; Google-only accounts created here still cannot set or sign in with a password (CP-REG-U03).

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

**Status:** Merged on `main` (`1e286fd`, T109 `#66` — `PasswordResetController` and `ResetPasswordService`); refresh-family revoke-all is PR-only (`T112-B` `#85`), and the `/reset-password` frontend view is in open PR `#76`.

Identity owns password updates and lock release. Notification delivers the link in §5.2 (`AccountLockedListener`, merged on `main`). The frontend form at `/reset-password?customerId=…&token=…` collects the password and confirmation and sends the POST only after explicit submission; fetching the link consumes nothing. Required JSON fields are `customerId` (UUID string), `token` (nonblank opaque string), `password` and `confirmPassword` (strings with the password and exact-match rules in §3.2).

```json
{
  "customerId": "a8f3c1d7-6e2b-4a9c-b4e1-7d5f2c8a3b62",
  "token": "B1c2D3e4F5g6H7i8J9k0L1m2N3o4P5q6R7s8T9u0V1A",
  "password": "Changed#2026",
  "confirmPassword": "Changed#2026"
}
```

Returns empty `204 No Content`. In one shard transaction, the server consumes the one-time token, invalidates the account's other outstanding password-reset tokens, saves the new bcrypt hash, releases any active lock (`release_type = PASSWORD_RESET`), and clears the failed-login counter (and, in PR-only `T112-B` `#85`, revokes all refresh families of the account). The link expires after one hour from issuance, independently of the 15-minute lock. No session is established by a reset. Already-issued access tokens remain valid until expiry or individual logout. An SSO account cannot acquire a local password through this flow.

Errors: `400 INVALID_INPUT` for invalid form fields, `400 RESET_LINK_INVALID` for an unknown, used or mismatched token, `410 RESET_LINK_EXPIRED` for an expired unused token, and `503 SERVICE_UNAVAILABLE` if a required store is down.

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

### 4.9 POST /api/identity/sso/google/links

Password-confirmed Google account linking for an active local customer account whose canonical email matched a verified Google callback (§4.2, T163 Part 2, Decisions Log K103). Requires the browser-bound `PENDING_LINK` `cp_sso` cookie (`Path=/api/identity/sso`, 15-minute expiry) and gateway CSRF (`X-XSRF-TOKEN`); the gateway ignores any stale `cp_access` cookie on this path (`Cookie.IGNORED`, `RateLimitRule.SIGN_IN`).

```json
{"password":"Example#2026"}
```

Identity revalidates that the pending link has not expired, that the target account is still an active `LOCAL` customer account owning the verified email, and that neither the account nor the Google `sub` has been linked to a conflicting identity. It checks the supplied password against the account's bcrypt hash using the exact same shared failure counter and 5-attempt 15-minute lock + `cp.account.locked` reset-email policy as §3.5. An unactivated (`PENDING_ACTIVATION`) or locked account is never linked.

On success, Identity atomically binds the Google `sub` globally and on the account's shard (`sso_identity`), clears `cp_sso`, deletes the pending link state, and returns `200 OK` with the §3.5 session summary plus `cp_access` (carrying `sid` and `idp`) and `SessionType.SSO` `cp_refresh`. From then on, both Google sign-in and password sign-in open the same account. The account remains `LOCAL` (retaining its password, password reset in §4.5, and local email changes in §4.6), while refresh (§4.4), sign-out (§3.6), and cross-shard moves (§4.6) preserve the `idp` claim for Google sessions. Google-only accounts created via §4.3 still cannot set or sign in with a password (CP-REG-U03).

| HTTP | Code | Side effect & meaning |
|---|---|---|
| 400 | `INVALID_INPUT` | Blank or missing `password` (`details.password`). Keeps `cp_sso` intact for retry |
| 401 | `INVALID_CREDENTIALS` | Wrong password (increments the shared login failure counter). Keeps `cp_sso` intact for retry |
| 403 | `ACCOUNT_NOT_ACTIVATED` | Target local account is awaiting email activation. Clears `cp_sso` and deletes pending state |
| 409 | `SSO_ALREADY_REGISTERED` | Google `sub` is already bound to another account, or this local account is already linked to another Google `sub`. Clears `cp_sso` and deletes pending state |
| 410 | `SSO_LINK_EXPIRED` | Missing, wrong-phase, or expired `cp_sso` / pending link state (15 minutes), or the account no longer owns the verified email. Clears `cp_sso` |
| 423 | `ACCOUNT_LOCKED` | Account is locked or this wrong password triggered the 5th failure in 60 seconds (`details.lockedUntil`). Clears `cp_sso` and deletes pending state |
| 503 | `SERVICE_UNAVAILABLE` | Required store or concurrent migration/reservation coordination is temporarily unavailable (`retryable: true`). Keeps `cp_sso` intact for retry |

## 5. Identity-produced Kafka events

Both topics are CP-internal, keyed by the UUID text of `customerId`. Identity is the producer and has write ACLs under its own SASL/SCRAM identity over TLS. Notification creates the topics and listens in `cp-notification`. The policy is 3 partitions, `retention.ms=86400000` and `segment.ms=3600000`, so a segment can retain a link for roughly 25 hours. This is configured in the code for both topics. See [notification consumer contract §4](07-notifications.md#4-cp-internal-kafka-topics-that-notification-service-reads) and [conventions §8](../00-conventions.md#8-kafka-ultimo).

| Topic | `type` | Version | Producer state | Consumer state |
|---|---|---|---|---|
| `cp.account.registered` | `AccountRegistered` | 1 | Merged on `main`, T106 | Merged on `main`, T94 |
| `cp.account.locked` | `AccountLocked` | 1 | Merged on `main`, T109 (`#66`) | Merged on `main`, T109 |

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

**Status:** Producer (`AccountLockedEventPublisher`, T109 `#66`) and consumer (`AccountLockedListener`, T109) are both **implemented and merged on `main`** (`1e286fd`). Live deploy config (`deploy/live/services.yml`) sets `CP_IDENTITY_PASSWORD_RESET_PAGE_URL=https://app-cp.roomscanner.me/reset-password`.

On the transition into a 15-minute lock (§3.5), the account lock, a one-time password-reset token and the outbox event commit in the same shard transaction. Published once per lock transition; further attempts during that lock return the existing lock expiry without emitting a second event. `correlationId` is the reset token record UUID (`token_id`), mirroring `cp.account.registered`. Notification sends the lock email including the reset link.

| Payload field | Type | Required | Producer and consumer rule |
|---|---|---|---|
| `customerId` | string (UUID) | Yes | Same as record key |
| `email` | string | Yes | Local login email, max 254 characters |
| `lockedUntil` | timestamp | Yes | Lock start plus 15 minutes |
| `resetUrl` | string (URL) | Yes | Configured CP frontend `/reset-password` with `customerId` and one-time `token`, max 500 characters |

The four payload fields and `resetUrl` query format (`customerId` + `token`) match Notifications §4.2 (aligned in contract PR `#15`). Reset-token expiry (1 hour) stays server-side.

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
- Malformed envelopes, unsupported type/version or missing or oversized fields are logged and skipped by the activation and lock consumers without a reply or event error envelope. Transient consumer failures roll back and retry. Email delivery has separate retries at 1, 5 and 30 minutes after the first try, then gives up. One-time URLs are private event data and should stay out of logs.
- An outage longer than topic retention can lose an unprocessed email, and a delayed delivery can contain an already expired link. Pending customers can request a fresh activation link. A lock expires independently of email delivery. See [Notification delivery rules](07-notifications.md#4-cp-internal-kafka-topics-that-notification-service-reads).

## 6. Dependency failures

| Dependency | Effect |
|---|---|
| Identity instance | Merged on `main` (T157 `#104`/`#106`): Gateway fails over to the other healthy instance (`InstanceFailoverFilter`), returns `503 SERVICE_UNAVAILABLE` if none answers, and guards password sign-in with `SignInBreakerFilter` (`503 LOGIN_UNAVAILABLE`, `Retry-After: 10`) |
| Directory and account shards | On `main`, routing reads the directory directly and an unavailable shard affects only accounts mapped to it. PR-only (`T112-A` `#84`): Redis cached routes keep warm lookups serving during a directory outage, and independent per-shard circuit breakers isolate a failing shard |
| Identity Cache | Merged on `main` (T109 `#66`): failed-login counter (`identity:login:fail:*`) fails closed (`503 SERVICE_UNAVAILABLE`, no session issued). PR-only (`T112-A` `#84`): missing/unavailable shard-route hints fall back to `identity_directory` |
| Dedicated token-revocation store | Merged on `main` (T109 `#66`): checked authenticated requests and logout (`DELETE /sessions/current`) fail closed with `503 AUTH_STATE_UNAVAILABLE`; logout preserves cookies for retry |
| Google or object storage (PR-only) | Google failure (`T112-C` `#86`) affects SSO only (`302` to `/sign-in?ssoError=GOOGLE_UNAVAILABLE` on `GET /sso/google` and `/callback`, clearing `cp_sso` on callback). Avatar store failure (`T110-C` `#81`; live R2 env vars pre-wired in `#103`) affects avatar upload/read only (`503 SERVICE_UNAVAILABLE`) |
| Kafka, Notification or SMTP | Account and link changes rely on the shard outbox. See §5.3 for delivery and recovery |

## 7. Changes from 1.0.0

| Change in the 2.0.0 identity part | Status vs. `main` (`1e286fd`) | Where |
|---|---|---|
| Added eight CP frontend identity business operations (`GET /countries`, `POST /registrations` with 8–15 digit calling-code check, `POST /activations`, `POST /activations/resends`, `POST /sessions` with lockout, `DELETE /sessions/current` with `jti` revocation, `GET /me`, `POST /password-resets`) and documented the `GET /hello` diagnostic separately | Merged on `main` (T106 + T109 `#66`; T109 frontend UI in open PR `#76`) | §§3, 4.5 |
| Added seven Ultimo/Profile operations for Google SSO (`GET /sso/google`, `GET /sso/google/callback`, `POST /sso/google/registrations`), rotating refresh (`POST /sessions/refresh`), profile edit (`PUT /me`) and avatars (`PUT /me/avatar`, `GET /me/avatar`) | PR-only (`T110` `#79–#82`, `T112` `#84–#87`, `#89`; not merged on `main`) | §§4.1–4.4, 4.6–4.8 |
| Added application cookie and claims contracts, gateway CSRF, JWE-wrapped RS256 access tokens (JWE-only in checked-in live deploy manifests `#98`), lockout, `jti` revocation (`exp + 60s`), and Gateway password sign-in circuit breaker (`T157` `#104`/`#106`) | Merged on `main` (T109 + T157); `sid`/`idp` refresh & SSO claims and per-shard routing cache/breakers are PR-only (`T112`) | §§1–4, 6 |
| Added CP-internal `cp.account.registered` and `cp.account.locked` producer contracts and Notification consumer delivery rules | Both producers and consumers merged on `main` (T94, T106, T109 `#66`) | §5 |

Contract 1.0.0 contains no identity-owned HTTP interface or Kafka topic. Its SSO-email allowance for booking remains part of the order/booking integration. Identity adds no PP or PMS interface. The per-part changes above feed the shared T138 changelog (PR `#16`, `README.md`, which remains owned by T138 and is not edited here).

## 8. Requirements and review

| Requirement | Coverage (vs. code `main` `1e286fd`) |
|---|---|
| CP-REG-S01 to S04, CP-REG-M01 to M04 | **Merged on `main`** (T106 + T109 `#66` / `d581f4a`): country list, registration form, duplicate handling, password/email/8–15 digit libphonenumber calling-code validation (`PhoneNumber.parse`), activation, resend and `cp.account.registered` (§§3.1–3.4, 5.1) |
| CP-REG-U01 to U03 | Residence-based placement **merged on `main`** (§3.2); Google SSO registration without local password/email regex **PR-only** (`T112-C/D` `#86`/`#87`, §§4.1–4.3); fenced expired `PENDING` registration recovery **PR-only** (`T112-E` `#89`) |
| CP-LOGIN-S01, S02 | **Merged on `main`**: password sign-in by email or phone and signed access claims (§§2, 3.5) |
| CP-LOGIN-M01 to M04, C1 | **Merged on `main`** (T109 `#66`, `#67`, `#98`): JWE access tokens (JWE-only on live config), lockout, `cp.account.locked`, `POST /password-resets`, logout `jti` revocation and dedicated revocation Redis (§§2, 3.5–3.6, 4.5, 5.2); T109 frontend lock/reset UI in open PR `#76` |
| CP-LOGIN-U01, U02 | **PR-only** (`T112-B/C/D` `#85–#87`): Google `idp` claim and rotating `cp_refresh` sessions (§§2, 4.1–4.4) |
| CP-LOGIN-U03, U04, U06 | Single-shard routing and Gateway password sign-in breaker **merged on `main`** (`T106`, `T157` `#104`); Redis routing cache and independent per-shard DB breakers **PR-only** (`T112-A` `#84`, §§3.5, 6) |
| CP-PROFILE-S01, M01, U01, U02 | Basic `GET /me` **merged on `main`** (§3.7); customer profile fields, `PUT /me`, cross-shard account migration, and `PUT`/`GET /me/avatar` (including EXIF orientation before crop/resize) **PR-only** (`T110` `#79–#82`, §§4.6–4.8; live R2 env vars pre-wired in `#103`) |
| BE-M05, BE-U04, BE-U07, BE-U08, TW-M01, TW-U04 | Data minimisation, rate limits, availability errors and merged Gateway breaker, operation and event payloads and examples (§§1–6) |

### Code-verified traces on `main` (`1e286fd`)

1. **Trace 1 — Local registration & `cp.account.registered` (`§3.2`, `§5.1`):** Gateway `AccessRule` (`PUBLIC`, `CHECKED`, `SIGN_UP`) forwards `POST /api/identity/registrations` -> `RegistrationController.register` -> `RegisterCustomerService.register` -> `RegistrationForm.validate` (`EmailAddress.parse`, `PhoneNumber.parse` enforcing 8–15 digits + libphonenumber `CALLING_CODES` + `< 13` national digits, `PasswordPolicy` 72-byte UTF-8 cap) -> `CustomerDirectoryPersistenceAdapter.reserve` -> shard transaction (`CustomerAccountPersistenceAdapter.insert` + `AccountRegisteredEventPublisher.accountRegistered` appending `AccountRegistered` v1 to `outbox_message` on `cp.account.registered`, key `customerId`, `correlationId = tokenId`) -> `confirm` -> `notification-service` `AccountRegisteredListener`. Covered by `PhoneNumberTest` and `IdentityFlowTest.registerActivateAndSignIn`.
2. **Trace 2 — Failed sign-in lockout, `cp.account.locked` & `POST /api/identity/password-resets` (`§3.5`, `§4.5`, `§5.2`):** Gateway `AccessRule` (`PUBLIC`, `IGNORED`, `SIGN_IN`) + `SignInBreakerFilter` forwards `POST /api/identity/sessions` -> `SessionController.signIn` -> `SignInService` + `RedisLoginFailures` (`identity:login:fail:{customerId}`, 5th wrong password in 60s) -> shard transaction (`AccountLockPersistenceAdapter` + 1-hour `PASSWORD_RESET` token + `AccountLockedEventPublisher.accountLocked` appending `AccountLocked` v1 on `cp.account.locked`, key `customerId`, `correlationId = resetLink.token().tokenId()`, `resetUrl = {pageUrl}?customerId={id}&token={token}`) -> `423 ACCOUNT_LOCKED` (`details.lockedUntil`) -> `notification-service` `AccountLockedListener` (`LockEmailService`) -> customer submits `POST /api/identity/password-resets` (`PasswordResetController.reset` -> `ResetPasswordService.reset`, `204 No Content`, consumes token, invalidates sibling reset tokens, updates bcrypt hash, clears failure counter, releases lock). Covered by `IdentityFlowTest.concurrentMixedIdentifiersCreateOneLockAndOneResetEvent` and `aResetInvalidatesSiblingLinksAcrossLockCyclesButLeavesOtherLinksAlone`.

### Decisions closed on `main` vs. open PR-only items

| Owners | Status & decision |
|---|---|
| T109 and Gateway | **Closed on `main` (`#66`, `#67`, `#98`, `#104`):** `revoked:{jti}` uses `exp + 60s` matching Nimbus clock skew; logout returns `503 AUTH_STATE_UNAVAILABLE` preserving cookies; live config enforces JWE-only (`ACCEPT_PLAIN_JWS=false`); `PhoneNumber.parse` enforces 8–15 digits + libphonenumber calling codes + `< 13` national digits (frontend aligned in PR `#76`); Gateway sign-in breaker is merged (`T157`) |
| T109 and Notification | **Closed on `main` (`#66`, contract `#15` & `#19`):** `POST /password-resets` returns `204`; `AccountLockedEventPublisher` sets `correlationId = reset token UUID` and emits `resetUrl` with both `customerId` and `token`, matching Notifications §4.2 and `AccountLockedListener` |
| T110 and frontend | **PR-only (`#79–#82`):** Review & merge customer `GET /me` additions (`birthday`/`passportNumber`), `PUT /me` cross-shard migration, and `PUT`/`GET /me/avatar` (5 MiB JPEG/PNG/WebP -> EXIF-oriented 256×256 WebP in private S3/R2) |
| T112 and frontend | **PR-only (`#84–#87`, `#89`):** Review & merge Redis route cache, per-shard DB breakers, rotating `cp_refresh` (`sid`), Google OIDC (`idp.provider = "GOOGLE"`, `/sign-up/google`, `/sign-in?ssoError=<code>` navigation failure redirects), frontend single-flight refresh & logout preflight, and expired `PENDING` registration recovery |

### Sources

- [T108 issue and acceptance criteria](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/issues/241), [T109 Medium](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/issues/242), [T110 Profile](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/issues/243), [T112 Ultimo](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/issues/245) and [T138 integration](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/issues/271).
- Master `df50b03`. [Identity SDD](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/blob/df50b03ee8cb03a3f795b99a7fa22d60e9bd5898/technical-documents/sdd/18-identity-service-container.md), [Identity data model](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/blob/df50b03ee8cb03a3f795b99a7fa22d60e9bd5898/technical-documents/sdd/14-identity-service-data-model.md), [Frontend container](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/blob/df50b03ee8cb03a3f795b99a7fa22d60e9bd5898/technical-documents/c4/02-container-frontend.md), [account wireframes](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/blob/df50b03ee8cb03a3f795b99a7fa22d60e9bd5898/technical-documents/wireframes/03-identity-wireframes.md), [CP SRS §§2.1–2.3](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/blob/df50b03ee8cb03a3f795b99a7fa22d60e9bd5898/assignment-requirements/CustomerPortalSRS_v1.2.pdf#page=3) and [Common Requirements](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-master/blob/df50b03ee8cb03a3f795b99a7fa22d60e9bd5898/assignment-requirements/CommonRequirements_v1.1.pdf).
- Code `main` `1e286fd` (merged T106 + T109 `#66`/`#67`/`#98` + T110 live R2 env `#103` + T157 gateway breaker `#104`/`#106`). [Identity API notes](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/blob/1e286fdd2dd001a7c5471d327f06aeb1e2bb5174/services/identity/API.md), [controllers](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/tree/1e286fdd2dd001a7c5471d327f06aeb1e2bb5174/services/identity/src/main/java/com/roomscanner/cp/identity/adapter/in/web), [domain validators](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/tree/1e286fdd2dd001a7c5471d327f06aeb1e2bb5174/services/identity/src/main/java/com/roomscanner/cp/identity/domain), [producers](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/tree/1e286fdd2dd001a7c5471d327f06aeb1e2bb5174/services/identity/src/main/java/com/roomscanner/cp/identity/adapter/out/messaging), [IdentityFlowTest](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/blob/1e286fdd2dd001a7c5471d327f06aeb1e2bb5174/services/identity/src/test/java/com/roomscanner/cp/identity/IdentityFlowTest.java), [live services manifest](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/blob/1e286fdd2dd001a7c5471d327f06aeb1e2bb5174/deploy/live/services.yml), [live gateway manifest](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/blob/1e286fdd2dd001a7c5471d327f06aeb1e2bb5174/deploy/live/m4-cp.yml), [Gateway access rules](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/blob/1e286fdd2dd001a7c5471d327f06aeb1e2bb5174/gateway/src/main/java/com/roomscanner/cp/gateway/AccessRule.java), [shared security](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/blob/1e286fdd2dd001a7c5471d327f06aeb1e2bb5174/libs/shared-security/README.md), and [Notification lock consumer](https://github.com/RMIT-Squad-9-System-Architecture/cps-customer-portal-code/blob/1e286fdd2dd001a7c5471d327f06aeb1e2bb5174/services/notification/src/main/java/com/roomscanner/cp/notification/adapter/in/messaging/AccountLockedListener.java).
- Open PRs (not yet merged on `main`): `#76` (`T109-account-frontend`), `#79–#82` (`T110-A/B/C/D`), `#84–#87` & `#89` (`T112-A/B/C/D/E`).
- Contract baseline `9fd4fda`, [v1.0.0 comparison tree](https://github.com/8Knights-Squad-System-Architecture/squad-9-room-scanner-api-contract/tree/7fe521c) and [shared Kafka topic table](../02-kafka-topics.md).
