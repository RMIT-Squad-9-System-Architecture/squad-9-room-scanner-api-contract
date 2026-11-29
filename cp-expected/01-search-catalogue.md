# Search and catalogue (expected from PP)

Status: **Expected**. CP wrote this from the consumer side. It becomes part of the contract once it is matched with the APIs that PP provides.

PP owns rooms, availability and the authoritative search. CP supplies the customer search UI and shows the results (CP section 2.4, PP section 2.5).

| ID | API | REST (Simplex, Medium) | Kafka (Ultimo) | CP owner | Requirements |
|---|---|---|---|---|---|
| EXP-PP-01 | Supported cities | `GET {PP}/locations/cities` | REST only: reference data that CP caches for 24 hours | search-service. premium-service keeps its own cached copy to check the city of a regional event | CP-SEARCH-S01, PP-ROOM-S01 |
| EXP-PP-02 | Provider search | `GET {PP}/providers` | `rs.search.providers.request` and `.response` | search-service | CP-SEARCH-S01, CP-SEARCH-S02, CP-SEARCH-M01, CP-SEARCH-M02, PP-SEARCH-S01, PP-SEARCH-S02, PP-SEARCH-M01, PP-SEARCH-M02, PP-SEARCH-U01, PP-SEARCH-U02 |
| EXP-PP-03 | Room listings of a provider | `GET {PP}/providers/{providerId}/rooms` | `rs.search.rooms.request` and `.response` | search-service | CP-SEARCH-S03, PP-SEARCH-S03, PP-ROOM-U02 |
| EXP-PP-04 | Room details | `GET {PP}/rooms/{roomId}` | `rs.search.rooms.request` with `roomId` | search-service | CP-SEARCH-S03, PP-ROOM-S05 |
| EXP-PP-12 | Provider details, accepted from review R-05 | `GET {PP}/providers/{providerId}` | `rs.search.providers.request` with `providerId` | search-service | CP-SEARCH-S03, PP-SEARCH-S02 |

At Ultimo search-service produces `rs.search.providers.request` and `rs.search.rooms.request`, and consumes `rs.search.providers.response` and `rs.search.rooms.response`.

Archived rooms (PP-ROOM-S04) never appear in these results. No result contains private provider account data such as the login email, phone number or credentials (PP-SEARCH-S02).

## Availability rule

A room listing is available for a stay when, on every night of the stay, its quantity minus the rooms held by `PENDING_APPROVAL` and `CONFIRMED` bookings is at least the requested number of rooms. Pending bookings hold their rooms with no expiry (PP-BOOK-S02). When no dates are given, a listing is available when its quantity is at least the requested number of rooms.

## EXP-PP-01 Supported cities

The cities of the squad's sub-region where providers can create branches (PP-ROOM-S01). CP uses the list in the search form and as the locations of regional events.

**REST**: `GET {PP}/locations/cities`

**City code rule (review R-04, accepted by CP).** `cityCode` matches `^[A-Z]{2}-[A-Z]{3}$`: the ISO-3166-1 alpha-2 code of the country, a hyphen, and three uppercase letters, for example `VN-SGN`. PP routes a search to the shard of the country from this prefix without a lookup (PP-SEARCH-U01). The squad's two countries are Thailand (`TH`) and Vietnam (`VN`). On 24 November 2026 both teams agreed on 12 cities, listed under PP-API-01.

Response (200)

| Field | Type | Rule |
|---|---|---|
| `items` | CityRef[] | Sorted by `countryCode`, then `name` |
| `items[].cityCode` | string | Pattern `^[A-Z]{2}-[A-Z]{3}$` |
| `items[].name` | string | Display name |
| `items[].countryCode` | string | ISO-3166-1 alpha-2, `TH` or `VN` |
| `items[].timeZone` | string | IANA time zone |

```json
{
  "items": [
    { "cityCode": "TH-BKK", "name": "Bangkok", "countryCode": "TH", "timeZone": "Asia/Bangkok" },
    { "cityCode": "VN-DAD", "name": "Da Nang", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" },
    { "cityCode": "VN-SGN", "name": "Ho Chi Minh City", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" },
    { "cityCode": "VN-PTO", "name": "Phu Tho", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" }
  ]
}
```

Errors: `LOCATIONS_UNAVAILABLE` (503) when the service that serves the city list has no healthy instance or its circuit is open; `retryable` is true.

## EXP-PP-02 Provider search

**REST**: `GET {PP}/providers` with the fields below as query parameters.

**Kafka**: `ProviderSearchRequest` on `rs.search.providers.request`, answered with `ProviderSearchResponse` on `rs.search.providers.response`. The payload uses the same fields, with lists as JSON arrays.

`ProviderSearchRequest`

| Field | Type | Required | Rule |
|---|---|---|---|
| `cityCode` | string | yes | From EXP-PP-01, pattern `^[A-Z]{2}-[A-Z]{3}$` |
| `q` | string | no | Up to 100 characters; see the matching rules |
| `roomTypes` | RoomType[] | no | |
| `providerCategories` | ProviderCategory[] | no | |
| `amenities` | Amenity[] | no | |
| `matchMode` | `ALL` or `ANY` | no | Default `ALL` |
| `checkIn`, `checkOut` | date | no | Both or neither; `checkOut` after `checkIn`; at most 30 nights |
| `rooms` | integer | no | 1 to 20, default 1 |
| `limit` | integer | no | 1 to 50, default 20 |
| `cursor` | string | no | Opaque; the `nextCursor` of the previous page |

Matching rules

- A result is a provider with at least one available room listing in a branch in `cityCode`.
- `matchMode` `ALL` (Simplex, CP-SEARCH-S01, CP-SEARCH-S02): `q` is a case-insensitive substring of the provider name, so `he` matches "Sheraton Hotel" and "Henry Suites". A result must match `q` and every filter that is given. Within `roomTypes` and within `providerCategories` the values are alternatives, so `roomTypes=SINGLE_TWIN_BED,DOUBLE_BED` matches either type. Within `amenities` a room listing needs every value, and the type and the amenities are checked on the same listing, so `amenities=FREE_WIFI,KITCHEN` matches a provider only when one of its listings has both.
- `matchMode` `ANY` (Medium, CP-SEARCH-M01, PP-SEARCH-M01): `q` is a full-text search over the provider name, provider category, room types and amenities. Search terms and filter values are combined with OR, and results that match more terms come first. A search for "Single Bed Free WiFi Homestay" therefore puts Homestay providers that offer single beds and free WiFi at the top.
- At Ultimo PP reads only the shards that hold `cityCode` (PP-SEARCH-U01).

Response `ProviderSearchResponse` (REST 200 body and Kafka payload)

| Field | Type | Rule |
|---|---|---|
| `items` | ProviderSummary[] | |
| `nextCursor` | string or null | |

`ProviderSummary`

| Field | Type | Rule |
|---|---|---|
| `providerId` | string (UUID) | |
| `name` | string | Provider name |
| `category` | ProviderCategory | |
| `logoUrl` | string (URL) or null | Provider icon (PP-SEARCH-S02). Public URL in PP's object storage. It does not expire, so CP may cache it and keep it in stored orders and event suggestions |
| `branches` | BranchRef[] | Branches in `cityCode` that have matching rooms |
| `roomTypes` | RoomType[] | Room types offered by the matching rooms |
| `amenities` | Amenity[] | Amenities of the matching rooms |
| `availableQuantity` | integer | Sum of the available rooms of the matching listings |
| `lowestPricePerNight` | Money | Before any discount |
| `hasPremiumDiscount` | boolean | True when a matching room has a discount policy |
| `rating` | RatingSummary | Copied from CP-API-02, not calculated by PP |

Comments are not part of a search result; CP shows them from its own review data.

Example request: `GET {PP}/providers?cityCode=VN-SGN&q=he&roomTypes=SINGLE_TWIN_BED&limit=20`

The same request as a Kafka payload:

```json
{
  "cityCode": "VN-SGN",
  "q": "he",
  "roomTypes": ["SINGLE_TWIN_BED"],
  "matchMode": "ALL",
  "rooms": 1,
  "limit": 20
}
```

Example response:

```json
{
  "items": [
    {
      "providerId": "5a1e9c3d-2b7f-4d6a-8e0c-1f4b6d9a2c71",
      "name": "Sheraton Hotel",
      "category": "HOTEL",
      "logoUrl": "https://pp.roomscanner.example/media/providers/5a1e9c3d/logo.webp",
      "branches": [
        {
          "branchId": "c3e8a1f6-7b2d-4c9e-a5f1-8d0b3e6c2a95",
          "name": "Sheraton Hotel District 1",
          "address": "10 Riverside Road, District 1",
          "city": { "cityCode": "VN-SGN", "name": "Ho Chi Minh City", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" }
        }
      ],
      "roomTypes": ["SINGLE_TWIN_BED"],
      "amenities": ["FREE_WIFI", "AIR_CONDITIONING", "PRIVATE_BATHROOM"],
      "availableQuantity": 12,
      "lowestPricePerNight": { "currency": "USD", "value": "120.00" },
      "hasPremiumDiscount": true,
      "rating": { "overallAverage": 4.6, "reviewCount": 310, "asOf": "2026-11-19T08:00:00Z" }
    },
    {
      "providerId": "9d2c6b1a-4e8f-4a3b-b7d5-0c9e2f6a1b83",
      "name": "Henry Suites",
      "category": "HOTEL",
      "logoUrl": null,
      "branches": [
        {
          "branchId": "d7f1b3e9-5a2c-4d8f-b6e0-3c9a1f5d7b42",
          "name": "Henry Suites Central",
          "address": "22 Garden Street, District 3",
          "city": { "cityCode": "VN-SGN", "name": "Ho Chi Minh City", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" }
        }
      ],
      "roomTypes": ["SINGLE_TWIN_BED"],
      "amenities": ["FREE_WIFI", "KITCHEN"],
      "availableQuantity": 4,
      "lowestPricePerNight": { "currency": "USD", "value": "55.00" },
      "hasPremiumDiscount": false,
      "rating": { "overallAverage": null, "reviewCount": 0, "asOf": "2026-11-19T08:00:00Z" }
    }
  ],
  "nextCursor": null
}
```

Errors

| Code | HTTP | When |
|---|---|---|
| `CITY_REQUIRED` | 400 | `cityCode` is missing |
| `UNKNOWN_CITY` | 400 | `cityCode` is not in EXP-PP-01 |
| `INVALID_DATE_RANGE` | 400 | Only one date, `checkOut` not after `checkIn`, or more than 30 nights |
| `INVALID_FILTER` | 400 | An enumeration value is unknown, or `limit` or `rooms` is out of range (R-11) |
| `INVALID_CURSOR` | 400 | `cursor` was not issued by PP, or was issued for other criteria (R-11) |
| `RATE_LIMITED` | 429 | PP's partner rate limit is reached, see section 4 of [03-quality-attributes.md](../03-quality-attributes.md) (R-11, R-12) |
| `SEARCH_UNAVAILABLE` | 503 | The shard of the city is unavailable; `retryable` is true (R-11) |

## EXP-PP-03 Room listings of a provider

Called when the customer opens a provider from the results (CP-SEARCH-S03).

**REST**: `GET {PP}/providers/{providerId}/rooms`

**Kafka**: `RoomListingsRequest` on `rs.search.rooms.request`, answered with `RoomListingsResponse` on `rs.search.rooms.response`.

`RoomListingsRequest`

| Field | In (REST) | Type | Required | Rule |
|---|---|---|---|---|
| `providerId` | path | string (UUID) | yes | |
| `cityCode` | query | string | no | Only branches in this city |
| `roomId` | Kafka only | string (UUID) | no | Asks for the details of one room (EXP-PP-04) |
| `checkIn`, `checkOut` | query | date | no | Same rules as EXP-PP-02 |
| `rooms` | query | integer | no | 1 to 20, default 1 |
| `limit` | query | integer | no | 1 to 50, default 20 |
| `cursor` | query | string | no | Opaque; the `nextCursor` of the previous page |

Response `RoomListingsResponse`

| Field | Type | Rule |
|---|---|---|
| `items` | RoomListing[] | One `RoomDetails` item when `roomId` was sent |
| `nextCursor` | string or null | |

`RoomListing`

| Field | Type | Rule |
|---|---|---|
| `roomId` | string (UUID) | |
| `branch` | BranchRef | |
| `name` | string | Room name (PP-SEARCH-S03) |
| `roomType` | RoomType | |
| `amenities` | Amenity[] | |
| `availableQuantity` | integer | For the requested stay, or the listed quantity when no dates are given |
| `pricePerNight` | Money | Before any discount |
| `premiumDiscount` | DiscountPolicy or null | Active policy of this room (PP-DISCOUNT-S01, PP-DISCOUNT-S02) |
| `imageUrls` | array of string (URL) | At least one; the first one is the cover (PP-ROOM-S05). Public URLs in PP's object storage. They do not expire, so CP may cache them and keep them in stored orders |

Example request: `GET {PP}/providers/0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40/rooms?cityCode=VN-DAD&checkIn=2026-12-24&checkOut=2026-12-27&rooms=2`

The same request as a Kafka payload:

```json
{
  "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40",
  "cityCode": "VN-DAD",
  "checkIn": "2026-12-24",
  "checkOut": "2026-12-27",
  "rooms": 2
}
```

Example response:

```json
{
  "items": [
    {
      "roomId": "e6a2d9c4-1f7b-4e3a-8c5d-2b9f0a7e4c16",
      "branch": {
        "branchId": "b1d4f7a2-3c6e-4b9a-8d2f-5e1a7c3b9d06",
        "name": "Sunrise Residence Riverside",
        "address": "123 Lakeview Road",
        "city": { "cityCode": "VN-DAD", "name": "Da Nang", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" }
      },
      "name": "Deluxe Double Room",
      "roomType": "DOUBLE_BED",
      "amenities": ["FREE_WIFI", "AIR_CONDITIONING", "PRIVATE_BATHROOM"],
      "availableQuantity": 3,
      "pricePerNight": { "currency": "USD", "value": "45.00" },
      "premiumDiscount": { "policyId": "a3c5e7f9-2b4d-4f6a-8c1e-3d5f7a9b1c24", "name": "Premium 10% off", "percentOff": 10 },
      "imageUrls": [
        "https://pp.roomscanner.example/media/rooms/e6a2d9c4/1.webp",
        "https://pp.roomscanner.example/media/rooms/e6a2d9c4/2.webp"
      ]
    },
    {
      "roomId": "f4b8d2a6-0c3e-4a7f-9b1d-6e2c8a4f0b39",
      "branch": {
        "branchId": "b1d4f7a2-3c6e-4b9a-8d2f-5e1a7c3b9d06",
        "name": "Sunrise Residence Riverside",
        "address": "123 Lakeview Road",
        "city": { "cityCode": "VN-DAD", "name": "Da Nang", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" }
      },
      "name": "Twin Room",
      "roomType": "SINGLE_TWIN_BED",
      "amenities": ["FREE_WIFI", "KITCHEN"],
      "availableQuantity": 5,
      "pricePerNight": { "currency": "USD", "value": "38.00" },
      "premiumDiscount": null,
      "imageUrls": ["https://pp.roomscanner.example/media/rooms/f4b8d2a6/1.webp"]
    }
  ],
  "nextCursor": null
}
```

Errors

| Code | HTTP | When |
|---|---|---|
| `PROVIDER_NOT_FOUND` | 404 | |
| `INVALID_DATE_RANGE` | 400 | Same rule as EXP-PP-02 |
| `INVALID_CURSOR` | 400 | Same rule as EXP-PP-02 (R-11) |

## EXP-PP-04 Room details

Called when the customer opens one room (CP-SEARCH-S03).

**REST**: `GET {PP}/rooms/{roomId}?checkIn={date}&checkOut={date}&rooms={n}`, with the same optional dates and `rooms` as EXP-PP-03.

**Kafka**: `RoomListingsRequest` with `providerId` and `roomId` (EXP-PP-03). The response has one item.

Example Kafka payload:

```json
{
  "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40",
  "roomId": "e6a2d9c4-1f7b-4e3a-8c5d-2b9f0a7e4c16",
  "checkIn": "2026-12-24",
  "checkOut": "2026-12-27",
  "rooms": 2
}
```

Response `RoomDetails` (200): every field of `RoomListing`, plus:

| Field | Type | Rule |
|---|---|---|
| `description` | string | |
| `provider.providerId` | string (UUID) | |
| `provider.name` | string | |
| `provider.category` | ProviderCategory | |
| `provider.logoUrl` | string (URL) or null | |

```json
{
  "roomId": "e6a2d9c4-1f7b-4e3a-8c5d-2b9f0a7e4c16",
  "branch": {
    "branchId": "b1d4f7a2-3c6e-4b9a-8d2f-5e1a7c3b9d06",
    "name": "Sunrise Residence Riverside",
    "address": "123 Lakeview Road",
    "city": { "cityCode": "VN-DAD", "name": "Da Nang", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" }
  },
  "name": "Deluxe Double Room",
  "roomType": "DOUBLE_BED",
  "amenities": ["FREE_WIFI", "AIR_CONDITIONING", "PRIVATE_BATHROOM"],
  "availableQuantity": 3,
  "pricePerNight": { "currency": "USD", "value": "45.00" },
  "premiumDiscount": { "policyId": "a3c5e7f9-2b4d-4f6a-8c1e-3d5f7a9b1c24", "name": "Premium 10% off", "percentOff": 10 },
  "imageUrls": [
    "https://pp.roomscanner.example/media/rooms/e6a2d9c4/1.webp",
    "https://pp.roomscanner.example/media/rooms/e6a2d9c4/2.webp"
  ],
  "description": "Double room facing the river, 28 m2, with a work desk and a rain shower.",
  "provider": {
    "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40",
    "name": "Sunrise Residence",
    "category": "HOTEL",
    "logoUrl": "https://pp.roomscanner.example/media/providers/0b7f4c2e/logo.webp"
  }
}
```

Errors

| Code | HTTP | When |
|---|---|---|
| `ROOM_NOT_FOUND` | 404 | Unknown or archived room |

## EXP-PP-12 Provider details (accepted from review R-05)

Called when the customer opens a provider from the search results. The provider page shows the public profile of the provider above its room listings from EXP-PP-03 (CP-SEARCH-S03, PP-SEARCH-S02). CP accepts PP-API-03 of [pp-provided/01-search-catalogue.md](../pp-provided/01-search-catalogue.md) unchanged, and this section repeats it from the consumer side.

**REST**: `GET {PP}/providers/{providerId}?cityCode={cityCode}`

**Kafka**: `ProviderSearchRequest` on `rs.search.providers.request` with `providerId` set and no search field of EXP-PP-02 except an optional `cityCode`. The response payload has one item in `items`, shaped as `ProviderDetails`.

Request

| Field | In (REST) | Type | Required | Rule |
|---|---|---|---|---|
| `providerId` | path | string (UUID) | yes | |
| `cityCode` | query | string | no | Only branches in this city; pattern `^[A-Z]{2}-[A-Z]{3}$` |

Example request: `GET {PP}/providers/0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40?cityCode=VN-DAD`

The same request as a Kafka payload:

```json
{
  "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40",
  "cityCode": "VN-DAD"
}
```

Response `ProviderDetails` (200): every field of `ProviderSummary` (EXP-PP-02), plus:

| Field | Type | Rule |
|---|---|---|
| `description` | string | Public description, up to 2,000 characters |
| `publicContact.website` | string (URL) or null | Public contact chosen by the provider, never the login email or phone |
| `publicContact.phone` | string (E.164) or null | Front-desk phone, separate from the login phone |
| `branches[].roomCount` | integer | Number of active room listings in the branch |

Example response:

```json
{
  "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40",
  "name": "Sunrise Residence",
  "category": "HOTEL",
  "logoUrl": "https://pp.roomscanner.example/media/providers/0b7f4c2e/logo.webp",
  "branches": [
    {
      "branchId": "b1d4f7a2-3c6e-4b9a-8d2f-5e1a7c3b9d06",
      "name": "Sunrise Residence Riverside",
      "address": "123 Lakeview Road",
      "city": { "cityCode": "VN-DAD", "name": "Da Nang", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" },
      "roomCount": 2
    }
  ],
  "roomTypes": ["DOUBLE_BED", "SINGLE_TWIN_BED"],
  "amenities": ["FREE_WIFI", "AIR_CONDITIONING", "PRIVATE_BATHROOM", "KITCHEN"],
  "availableQuantity": 8,
  "lowestPricePerNight": { "currency": "USD", "value": "38.00" },
  "hasPremiumDiscount": true,
  "rating": { "overallAverage": 4.4, "reviewCount": 128, "asOf": "2026-11-19T08:30:00Z" },
  "description": "Family-run hotel on the Han River, ten minutes from the beach.",
  "publicContact": { "website": "https://sunrise-residence.example", "phone": "+842363888999" }
}
```

Errors

| Code | HTTP | When |
|---|---|---|
| `PROVIDER_NOT_FOUND` | 404 | |
| `UNKNOWN_CITY` | 400 | `cityCode` is not in EXP-PP-01 |

## Contract check

Checked on 2026-11-24 for T23 (TW-M01, TW-U04), covering EXP-PP-01 to EXP-PP-04 and EXP-PP-12, and the review items R-04, R-05, R-11 and A2. A script reads every table with a Type column and every JSON example in this file, together with the tables of [01-shared-types.md](../01-shared-types.md). It compares each example value with the type declared for its field. Before this check, the `limit` and `cursor` rows of EXP-PP-02 and EXP-PP-03 had no type; each is now its own typed row.

### Test cases

| ID | Test | Sample input | Expected | Actual | Result |
|---|---|---|---|---|---|
| TC-01 | Every row of every table with a Type column has a type | 10 tables, 57 rows | 57 of 57 rows typed | 57 of 57 rows typed | Pass |
| TC-02 | Every JSON example is valid JSON | 9 examples: 4 requests, 5 responses | 9 parse without error | 9 parse without error | Pass |
| TC-03 | Every value in an example matches its declared type | `"rooms": 2`, `"matchMode": "ALL"`, `"logoUrl": null`, `"phone": "+842363888999"` | integer; `ALL` or `ANY`; string (URL) or null; string (E.164) or null | 185 values, 0 mismatches | Pass |
| TC-04 | Every field in an example is declared in a table | All 185 values | 0 undeclared fields | 0 undeclared fields | Pass |
| TC-05 | Integer values stay inside the range of their rule | `"limit": 20`, `"rooms": 2` | 1 to 50; 1 to 20 | Both inside | Pass |
| TC-06 | R-04: every `cityCode` matches `^[A-Z]{2}-[A-Z]{3}$` | 13 values, including `TH-BKK` and `VN-PTO` | 13 match | 13 match | Pass |
| TC-07 | R-05: the EXP-PP-12 response example is the PP-API-03 example | Both `ProviderDetails` objects | Identical | Identical, 13 top-level fields | Pass |
| TC-08 | R-11: each of the ten codes is in a CP expected error table with the HTTP status of PP's table | `INVALID_FILTER` to `SUGGESTION_NOT_READY` in `cp-expected/` and `pp-provided/` | 10 of 10 found, same status | 10 of 10 found, same status | Pass |
| TC-09 | A2: every email in a CP example has the format of a locally registered customer (CP-REG-M02), with no dot in the local part | `linh_nguyen@mail.example` (cp-expected/02), `linh_nguyen@sandbox.example` (01-shared-types) | Both match `^[A-Za-z0-9_-]+@[A-Za-z0-9_-]+(\.[A-Za-z0-9_-]+)+$` | Both match | Pass |

TC-09 checks only the examples, which show a locally registered customer. An SSO customer's email is not validated (CP-REG-U02) and can contain a dot, so the `customer.email` rule of EXP-PP-06 asks PP to accept any format.

### Negative tests (does the check catch errors?)

Run on copies of this file with errors added on purpose; the real file is unchanged.

| ID | Error added to the copy | Expected | Actual | Result |
|---|---|---|---|---|
| NT-01 | EXP-PP-03 request example: `"rooms": "2"` | Type mismatch on `rooms` | `rooms = "2" declared integer` | Pass |
| NT-02 | EXP-PP-02 request table: type of `limit` removed | Untyped row | `limit` of EXP-PP-02 reported as untyped | Pass |
| NT-03 | EXP-PP-01 example: `"cityCode": "TH-BK"` | Pattern failure | `items[].cityCode = TH-BK` | Pass |
| NT-04 | EXP-PP-02 request example: `"limit": 80` | Out of range | `limit = 80 outside 1 to 50` | Pass |
| NT-05 | EXP-PP-12 example: an email with a dot in the local part | A2 failure | `publicContact.email = linh.nguyen@mail.example` | Pass |

**Summary:** 9 of 9 test cases and 5 of 5 negative tests pass.
