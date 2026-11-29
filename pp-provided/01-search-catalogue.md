# Search and catalogue (provided by PP)

Status: **Provided** by PP. Each API states the CP expected item it answers and whether it is **Matched** (same contract) or **Changed** (PP proposes a difference that CP must approve in review).

PP is the authoritative owner of providers, branches, rooms, images, amenities, availability and search (PP section 2.4, PP section 2.5, CP section 2.4). CP supplies the customer search UI and shows PP's results.

| ID | API | REST (Simplex, Medium) | Kafka (Ultimo) | Answers | Match | Requirements |
|---|---|---|---|---|---|---|
| PP-API-01 | Supported cities | `GET {PP}/locations/cities` | REST only | EXP-PP-01 | Changed (city code rule) | PP-ROOM-S01, CP-SEARCH-S01 |
| PP-API-02 | Provider search | `GET {PP}/providers` | `rs.search.providers.request` and `.response` | EXP-PP-02 | Matched, plus one field | PP-SEARCH-S01, PP-SEARCH-S02, PP-SEARCH-M01, PP-SEARCH-M02, PP-SEARCH-U01, PP-SEARCH-U02, CP-SEARCH-S01, CP-SEARCH-S02, CP-SEARCH-M01, CP-SEARCH-M02 |
| PP-API-03 | Provider details | `GET {PP}/providers/{providerId}` | `rs.search.providers.request` with `providerId` | New | Added by PP | PP-SEARCH-S02, CP-SEARCH-S03, CP-SEARCH-M03 |
| PP-API-04 | Room listings of a provider | `GET {PP}/providers/{providerId}/rooms` | `rs.search.rooms.request` and `.response` | EXP-PP-03 | Matched | PP-SEARCH-S03, PP-ROOM-U02, CP-SEARCH-S03 |
| PP-API-05 | Room details | `GET {PP}/rooms/{roomId}` | `rs.search.rooms.request` with `roomId` | EXP-PP-04 | Matched | PP-ROOM-S05, PP-SEARCH-S03, CP-SEARCH-S03 |

## Common rules of this group

- Archived rooms (PP-ROOM-S04) and archived branches never appear. Archived rooms live in a separate archive table and are not read by any search query.
- No response contains private provider account data: login email, login phone, password hash, SSO subject, account shard, PMS payment data (PP-SEARCH-S02, BE-M05). PP builds each response from a dedicated partner DTO, never from its internal entity.
- `rating` values are copied from CP-API-02 and never calculated by PP (PP-RATING-S01). PP stores the last `RatingSummary` of each provider next to the provider row in the same shard, so a search reads rating data only from the shards it already reads (PP-SEARCH-U01). The snapshot is refreshed from CP-API-02 when it is older than 10 minutes (EXP-CP-02).
- Every search result is read-only and cacheable. PP caches search pages for 60 seconds in Redis (BE-M08) and keeps the city list in the memory of the service that serves PP-API-01 for 24 hours, because it is reference data that changes only when the squad changes its countries. A change to a room, its price, its quantity or a booking of that room evicts the cached pages of its city.

### Availability rule (accepted from EXP-PP-02)

A room listing is available for a stay when, on every night of the stay, its quantity minus the rooms held by `PENDING_APPROVAL` and `CONFIRMED` bookings is at least the requested number of rooms. Pending bookings hold their rooms with no expiry (PP-BOOK-S02). When no dates are given, a listing is available when its quantity is at least the requested number of rooms.

### Shard routing at Ultimo (PP-SEARCH-U01, BE-M07)

PP shards its primary resource data (branches, rooms, bookings) by the **country of the branch**. The squad serves two countries, so there is one shard per country.

| Request carries | How PP selects shards |
|---|---|
| `cityCode` | The country prefix of `cityCode` gives the shard directly, with no lookup (see PP-API-01 code rule) |
| `providerId` only | Redis map `provider:{providerId}:shards` gives the set of shards where the provider has branches; on a cache miss PP reads the provider directory table, never every shard |
| `roomId` or `bookingId` | Redis map `room:{roomId}:shard` or `booking:{bookingId}:shard`; on a miss PP reads the global ID directory table |

## PP-API-01 Supported cities

The cities of the squad's sub-region in which providers can create branches (PP-ROOM-S01). CP uses the list in the search form and as the location of regional events.

**REST only**: `GET {PP}/locations/cities`. This is reference data that changes only when the squad changes its countries; CP may cache it for 24 hours.

**Changed: city code rule.** `cityCode` has the fixed format `{countryCode}-{XXX}`, where `countryCode` is ISO-3166-1 alpha-2 and `XXX` is three uppercase letters, for example `VN-SGN`. The prefix lets PP route a search to one shard without a lookup. CP's examples already follow this format.

Response (200)

| Field | Type | Rule |
|---|---|---|
| `items` | CityRef[] | Sorted by `countryCode`, then `name` |
| `items[].cityCode` | string | Pattern `^[A-Z]{2}-[A-Z]{3}$` |
| `items[].name` | string | Display name |
| `items[].countryCode` | string | ISO-3166-1 alpha-2, one of the squad's two countries |
| `items[].timeZone` | string | IANA time zone |

```json
{
  "items": [
    { "cityCode": "VN-DAD", "name": "Da Nang", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" },
    { "cityCode": "VN-SGN", "name": "Ho Chi Minh City", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" },
    { "cityCode": "VN-PTO", "name": "Phu Tho", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" }
  ]
}
```

The squad chose Vietnam and Thailand, both in South-eastern Asia. The lecturer assigns no countries: "You are free to choose two countries at the interest of your squad" (Canvas announcement "Group Formation Published", 19 November 2026). On 24 November 2026 both teams agreed that PP-API-01 returns these 12 cities, listed in response order:

| `cityCode` | `name` | `countryCode` | `timeZone` |
|---|---|---|---|
| `TH-BKK` | Bangkok | `TH` | `Asia/Bangkok` |
| `TH-CNX` | Chiang Mai | `TH` | `Asia/Bangkok` |
| `TH-CBI` | Chon Buri (Pattaya) | `TH` | `Asia/Bangkok` |
| `TH-KBV` | Krabi | `TH` | `Asia/Bangkok` |
| `TH-HKT` | Phuket | `TH` | `Asia/Bangkok` |
| `TH-URT` | Surat Thani (Koh Samui) | `TH` | `Asia/Bangkok` |
| `VN-DLI` | Da Lat (Lam Dong) | `VN` | `Asia/Ho_Chi_Minh` |
| `VN-DAD` | Da Nang | `VN` | `Asia/Ho_Chi_Minh` |
| `VN-HAN` | Hanoi | `VN` | `Asia/Ho_Chi_Minh` |
| `VN-SGN` | Ho Chi Minh City | `VN` | `Asia/Ho_Chi_Minh` |
| `VN-HUI` | Hue | `VN` | `Asia/Ho_Chi_Minh` |
| `VN-PTO` | Phu Tho | `VN` | `Asia/Ho_Chi_Minh` |

A city is a first-level administrative unit (a province or a city at that level), so a destination belongs to the city of its province: Viet Tri is in `VN-PTO`, Da Lat in `VN-DLI` and Pattaya in `TH-CBI`.

Errors: `LOCATIONS_UNAVAILABLE` (503) when the service that serves the city list has no healthy instance or its circuit is open; `retryable` is true.

## PP-API-02 Provider search

**REST**: `GET {PP}/providers` with the request fields as query parameters; lists are comma-separated.

**Kafka**: CP sends `ProviderSearchRequest` on `rs.search.providers.request` with `replyTo` `rs.search.providers.response`. PP answers `ProviderSearchResponse` with the same `correlationId` (INT-U02). The payload uses the same fields, with lists as JSON arrays.

`ProviderSearchRequest`

| Field | Type | Required | Rule |
|---|---|---|---|
| `cityCode` | string | yes | From PP-API-01 |
| `q` | string | no | 1 to 100 characters, trimmed; case-insensitive |
| `roomTypes` | RoomType[] | no | A room listing qualifies with any of the values |
| `providerCategories` | ProviderCategory[] | no | The provider has any of the values |
| `amenities` | Amenity[] | no | A room listing qualifies only with every value |
| `matchMode` | `ALL` or `ANY` | no | Default `ALL`. `ALL` is the Simplex substring search; `ANY` is the Medium full-text search |
| `checkIn`, `checkOut` | date | no | Both or neither; `checkOut` after `checkIn`; at most 30 nights |
| `rooms` | integer | no | 1 to 20, default 1 |
| `limit` | integer | no | 1 to 50, default 20 |
| `cursor` | string | no | Opaque, from the previous page |

Matching rules

- A result is a provider with at least one available, non-archived room listing in a branch in `cityCode`.
- `ALL` (PP-SEARCH-S01, CP-SEARCH-S01 to CP-SEARCH-S03): `q` is a case-insensitive substring of the provider name, so `he` matches "Sheraton Hotel" and "Henry Suites". A result matches `q`, its category is one of `providerCategories`, and at least one of the room listings of the first rule qualifies: its room type is one of `roomTypes`, and it has every value of `amenities`. A filter that is not sent restricts nothing. Type and amenities are checked on the same listing, so two listings never add up to a match, and the result fields cover the qualifying listings only. With `amenities=FREE_WIFI,KITCHEN`, a provider whose Double room has only `FREE_WIFI` and whose Twin room has only `KITCHEN` does not match. The PMS contract uses the same rule for the other squad's rooms.
- `ANY` (PP-SEARCH-M01, CP-SEARCH-M01): `q` is tokenised and searched with full-text search over provider name, provider category, room names, room types and amenities. Terms and filter values are combined with OR. Results are ordered by the number of matched terms and filters, then by `rating.overallAverage`, then by name. "Single Bed Free WiFi Homestay" therefore ranks Homestay providers offering single beds and free WiFi first.
- Synonyms used by full-text search: "single bed", "twin bed" → `SINGLE_TWIN_BED`; "double bed" → `DOUBLE_BED`; "bunk bed" → `BUNK_BED`; "wifi" → `FREE_WIFI`; "hostel", "motel" → `MOTEL_HOSTEL`.
- Lazy loading (PP-SEARCH-M02, CP-SEARCH-M02): keyset pagination. `nextCursor` encodes the sort key of the last item, so the next page never re-reads earlier rows and stays stable while new providers are added.
- At Ultimo PP reads only the shard of the `cityCode` country (PP-SEARCH-U01).

Response `ProviderSearchResponse` (REST 200 body and Kafka payload)

| Field | Type | Rule |
|---|---|---|
| `items` | ProviderSummary[] | |
| `nextCursor` | string or null | Null on the last page |

`ProviderSummary`

| Field | Type | Rule |
|---|---|---|
| `providerId` | string (UUID) | |
| `name` | string | Provider name |
| `category` | ProviderCategory | |
| `logoUrl` | string (URL) or null | Resized provider logo (PP-PROFILE-M01, PP-SEARCH-S02). Public URL in PP's object storage. It does not expire, so CP may cache it and keep it in stored orders and event suggestions |
| `branches` | BranchRef[] | Branches in `cityCode` that have matching rooms |
| `roomTypes` | RoomType[] | Offered room types of the matching rooms |
| `amenities` | Amenity[] | Amenities of the matching rooms |
| `availableQuantity` | integer | Sum of available rooms of the matching listings |
| `lowestPricePerNight` | Money | Before any discount |
| `hasPremiumDiscount` | boolean | True when a matching room has an active discount policy |
| `rating` | RatingSummary | Copied from CP-API-02 |
| `matchScore` | integer | **Added by PP.** Number of matched terms and filters; 0 in `ALL` mode. Lets CP show why a result ranks first |

Comments are not part of a search result: CP owns reviews and shows comments from its own data (PP-SEARCH-S02 is met because CP already holds them).

Example: `GET {PP}/providers?cityCode=VN-SGN&q=he&roomTypes=SINGLE_TWIN_BED&limit=20`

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
      "rating": { "overallAverage": 4.6, "reviewCount": 310, "asOf": "2026-11-19T08:00:00Z" },
      "matchScore": 0
    }
  ],
  "nextCursor": "eyJyIjo0LjYsIm4iOiJTaGVyYXRvbiBIb3RlbCJ9"
}
```

Kafka example (Ultimo)

```json
{
  "messageId": "0f3b7a1e-6c2d-4e9a-b8f4-1d5c9e2a7b30",
  "correlationId": "c8e2a5f1-3b7d-4a6c-9e1f-5d0b8a3c6e27",
  "type": "ProviderSearchResponse",
  "version": 1,
  "source": "PP",
  "sentAt": "2026-11-19T08:30:01Z",
  "status": "OK",
  "payload": { "items": [], "nextCursor": null }
}
```

Errors

| Code | HTTP | When |
|---|---|---|
| `CITY_REQUIRED` | 400 | `cityCode` is missing |
| `UNKNOWN_CITY` | 400 | `cityCode` is not in PP-API-01 |
| `INVALID_DATE_RANGE` | 400 | One date only, `checkOut` not after `checkIn`, or more than 30 nights |
| `INVALID_FILTER` | 400 | An enumeration value is unknown, or `limit` or `rooms` is out of range |
| `INVALID_CURSOR` | 400 | `cursor` was not issued by PP or was issued for different criteria |
| `RATE_LIMITED` | 429 | Partner rate limit reached (see [03-quality-attributes.md](../03-quality-attributes.md)) |
| `SEARCH_UNAVAILABLE` | 503 | The shard of the city is unavailable; `retryable` is true |

## PP-API-03 Provider details

**Added by PP** to cover "provider summaries **and detailed data**" in PP-SEARCH-S02 and the provider page of CP-SEARCH-S03 ("Explore a provider and its rooms"). It returns the public provider profile; rooms come from PP-API-04.

**REST**: `GET {PP}/providers/{providerId}?cityCode={cityCode}`

**Kafka**: `ProviderSearchRequest` with `providerId` (and optional `cityCode`) on `rs.search.providers.request`. The response payload has one item in `items`, shaped as `ProviderDetails`.

| Parameter | In | Type | Required | Rule |
|---|---|---|---|---|
| `providerId` | path | string (UUID) | yes | |
| `cityCode` | query | string | no | Only branches in this city |

Response `ProviderDetails` (200): every field of `ProviderSummary` except `matchScore`, plus:

| Field | Type | Rule |
|---|---|---|
| `description` | string | Public description, up to 2,000 characters |
| `publicContact.website` | string (URL) or null | Public contact chosen by the provider, never the login email or phone |
| `publicContact.phone` | string (E.164) or null | Front-desk phone, separate from the login phone |
| `branches[].roomCount` | integer | Number of active room listings in the branch |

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

Errors: `PROVIDER_NOT_FOUND` (404), `UNKNOWN_CITY` (400).

## PP-API-04 Room listings of a provider

Called when the customer opens a provider from the results (CP-SEARCH-S03, PP-SEARCH-S03).

**REST**: `GET {PP}/providers/{providerId}/rooms`

**Kafka**: `RoomListingsRequest` on `rs.search.rooms.request`, answered with `RoomListingsResponse` on `rs.search.rooms.response` (PP-ROOM-U02).

`RoomListingsRequest`

| Field | In (REST) | Type | Required | Rule |
|---|---|---|---|---|
| `providerId` | path | string (UUID) | yes | |
| `cityCode` | query | string | no | Only branches in this city |
| `roomId` | Kafka only | string (UUID) | no | Asks for one room (PP-API-05) |
| `checkIn`, `checkOut` | query | date | no | Same rule as PP-API-02 |
| `rooms` | query | integer | no | 1 to 20, default 1 |
| `limit`, `cursor` | query | | no | Pagination |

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
| `name` | string | Room name |
| `roomType` | RoomType | |
| `amenities` | Amenity[] | Fixed classification, no free-form tags (PP-ROOM-M01) |
| `maxGuests` | integer | **Added by PP.** Adults plus children one room can hold; lets CP warn before a quote |
| `availableQuantity` | integer | For the requested stay, or the listed quantity when no dates are given |
| `pricePerNight` | Money | Before any discount |
| `premiumDiscount` | DiscountPolicy or null | Active policy of this room (PP-DISCOUNT-S01) |
| `imageUrls` | string (URL)[] | 1 to 10 images; the first is the cover (PP-ROOM-S05). Public URLs in PP's object storage. They do not expire, so CP may cache them and keep them in stored orders |

Example: `GET {PP}/providers/0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40/rooms?cityCode=VN-DAD&checkIn=2026-12-24&checkOut=2026-12-27&rooms=2`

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
      "maxGuests": 2,
      "availableQuantity": 3,
      "pricePerNight": { "currency": "USD", "value": "45.00" },
      "premiumDiscount": { "policyId": "a3c5e7f9-2b4d-4f6a-8c1e-3d5f7a9b1c24", "name": "Premium 10% off", "percentOff": 10 },
      "imageUrls": [
        "https://pp.roomscanner.example/media/rooms/e6a2d9c4/1.webp",
        "https://pp.roomscanner.example/media/rooms/e6a2d9c4/2.webp"
      ]
    }
  ],
  "nextCursor": null
}
```

Errors: `PROVIDER_NOT_FOUND` (404), `INVALID_DATE_RANGE` (400), `INVALID_CURSOR` (400).

## PP-API-05 Room details

Called when the customer opens one room (CP-SEARCH-S03).

**REST**: `GET {PP}/rooms/{roomId}?checkIn={date}&checkOut={date}&rooms={n}`; dates and `rooms` optional, same rules as PP-API-04.

**Kafka**: `RoomListingsRequest` with `providerId` and `roomId` (PP-API-04); the response has one item.

Response `RoomDetails` (200): every field of `RoomListing`, plus:

| Field | Type | Rule |
|---|---|---|
| `description` | string | Up to 2,000 characters |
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
  "maxGuests": 2,
  "availableQuantity": 3,
  "pricePerNight": { "currency": "USD", "value": "45.00" },
  "premiumDiscount": { "policyId": "a3c5e7f9-2b4d-4f6a-8c1e-3d5f7a9b1c24", "name": "Premium 10% off", "percentOff": 10 },
  "imageUrls": ["https://pp.roomscanner.example/media/rooms/e6a2d9c4/1.webp"],
  "description": "Double room facing the river, 28 m2, with a work desk and a rain shower.",
  "provider": {
    "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40",
    "name": "Sunrise Residence",
    "category": "HOTEL",
    "logoUrl": "https://pp.roomscanner.example/media/providers/0b7f4c2e/logo.webp"
  }
}
```

Errors: `ROOM_NOT_FOUND` (404), returned for an unknown room and for an archived room, so archive state is never disclosed.
