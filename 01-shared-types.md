# Shared types

Status: proposed by CP, agreed by PP with the additions marked "proposed by PP" (review [04-pp-review-of-cp-draft.md](04-pp-review-of-cp-draft.md)). Formats such as UUID, date and timestamp are defined in [00-conventions.md](00-conventions.md).

## Enumerations

| Type | Values | Source |
|---|---|---|
| `RoomType` | `BUNK_BED`, `SINGLE_TWIN_BED`, `DOUBLE_BED` | CP-SEARCH-S01 |
| `ProviderCategory` | `RESORT`, `HOTEL`, `MOTEL_HOSTEL`, `HOMESTAY` | PP section 2.3, PP-ROOM-S06, PP-SEARCH-S01 |
| `Amenity` | `FREE_WIFI`, `PRIVATE_BATHROOM`, `AIR_CONDITIONING`, `DISABLED_FACILITIES`, `KITCHEN`, `WASHING_MACHINE`, `PETS_ALLOWED` | CP-SEARCH-S02, PP-SEARCH-S01, PP-ROOM-S06 |
| `MembershipTier` | `STANDARD`, `PREMIUM` | CP section 2.5 |
| `BookingStatus` | `PENDING_APPROVAL`, `CONFIRMED`, `CANCELLED` | CP-BOOK-S02, PP-BOOK-S02, PP-MONEY-S01 |
| `CancelledBy` | `CUSTOMER`, `RECEPTIONIST` | CP section 2.7, PP section 2.6 |
| `PaymentMode` | `SIMULATED` (Simplex), `DIRECT` (Medium), `ESCROW` (Ultimo) | CP-MONEY-S01, CP-MONEY-M01, CP-MONEY-U04, PP-MONEY-S01, PP-MONEY-M01, PP-MONEY-U01 |
| `PaymentGateway` | `NONE`, `STRIPE`, `PAYPAL` | CP-MONEY-M01 |
| `PaymentStatus` | `SIMULATED_ISSUED`, `CAPTURED`, `CAPTURED_HELD` | State of the customer payment when CP sends a booking |
| `FundsMovement` | `NONE`, `RETURN_PAYOUT`, `ESCROW_RELEASE`, `ESCROW_REFUND` | PP-MONEY-M02, PP-MONEY-U01 |
| `FundsStatus` | `NOT_APPLICABLE`, `PENDING`, `SUCCEEDED`, `FAILED` | PP-MONEY-M03 |
| `RatingSubcategory` | `SERVICE`, `FRIENDLINESS`, `ROOM` | CP-RATING-M01 |
| `StarGroup` | `STARS_1_2`, `STARS_3`, `STARS_4_5` | CP-RATING-M02 |

The PMS contract (`pms-master`, part 2, section 5) copies `BookingStatus`, `CancelledBy`, `FundsMovement` and `FundsStatus` and adds values that only the `pms.*` topics use: `FundsMovement` `OWNER_REFUND` (the owner of a room refunds the customer), and the outcome types `CREATE_RESOLVED` and `CANCELLATION_REFUSED`. `PmsPaymentMode` has the single value `OWNER_COLLECTED` and is not a value of `PaymentMode`. None of these appears on the `rs.*` topics, so PP-API-07 and CP-API-04 do not change.

Squad 9 sends `ESCROW` for every paid booking at Ultimo, because escrow replaces the Medium direct payment and return payout (PP-MONEY-U01). The lecturer confirmed this in thread 5 of the Project Discussion on Canvas (25 November 2026): "Escrow payment indeed replaces the Medium payment in Milestone 2. For Milestone 1, escrow remains an optional payment scheme." `DIRECT`, `RETURN_PAYOUT` and `payoutReceiver` are kept for Medium and are not used by Squad 9. The squad's payment gateway is `PAYPAL` (R-03); `STRIPE` stays in `PaymentGateway` so that the enumeration does not change.

The two SRS name different services. CP-SEARCH-S02 lists Free WiFi, Private Bathroom, Air-conditioning and Facilities for Disabled Guests, while PP-ROOM-S06 lists Free WiFi, Kitchen, Washing Machine and Pets Allowed. `Amenity` holds all seven values so that both documents are satisfied.

## Objects

### Money

| Field | Type | Rule |
|---|---|---|
| `currency` | string | ISO-4217; every price in this squad is in `USD` |
| `value` | string | Decimal with two places |

### CityRef

| Field | Type | Rule |
|---|---|---|
| `cityCode` | string | Stable code defined by PP, taken from EXP-PP-01. Pattern `^[A-Z]{2}-[A-Z]{3}$`: `countryCode`, a hyphen and three uppercase letters (review R-04) |
| `name` | string | Display name |
| `countryCode` | string | ISO-3166-1 alpha-2 |
| `timeZone` | string | IANA time zone, used for local dates |

```json
{ "cityCode": "VN-SGN", "name": "Ho Chi Minh City", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" }
```

### BranchRef

| Field | Type | Rule |
|---|---|---|
| `branchId` | string (UUID) | |
| `name` | string | Property name shown to customers |
| `address` | string | Street address |
| `city` | CityRef | |

### MembershipInfo

| Field | Type | Rule |
|---|---|---|
| `tier` | MembershipTier | |
| `validUntil` | date or null | Last day of the Premium period (CP-SUB-S02); null for `STANDARD` |

Premium is active on a date when `tier` is `PREMIUM` and that date is not after `validUntil`.

### DiscountPolicy

| Field | Type | Rule |
|---|---|---|
| `policyId` | string (UUID) | Discount package selected for the room (PP-DISCOUNT-S01) |
| `name` | string | Package name |
| `percentOff` | number | From 0 to 100, at most two decimals |

A policy applies only to customers whose Premium is active. The calculation is defined in EXP-PP-05.

### RatingSummary

Values are copied from CP-API-02. PP shows them and never calculates them.

| Field | Type | Rule |
|---|---|---|
| `overallAverage` | number or null | One decimal; null when there is no review |
| `reviewCount` | integer | Number of active reviews |
| `asOf` | timestamp | When CP calculated the values |

### PayoutReceiver (proposed by PP, R-01, accepted by CP)

Where PP sends the separate return payout of a cancelled `DIRECT` booking (PP-MONEY-M02). Sent by CP in PP-API-07. Kept for Medium and not used by Squad 9, which sends `ESCROW` for every paid booking at Ultimo.

| Field | Type | Rule |
|---|---|---|
| `type` | `PAYPAL_EMAIL` or `STRIPE_ACCOUNT` | Matches `payment.gateway` |
| `value` | string | PayPal sandbox email, or Stripe sandbox account ID `acct_...` |

```json
{ "type": "PAYPAL_EMAIL", "value": "linh_nguyen@sandbox.example" }
```
