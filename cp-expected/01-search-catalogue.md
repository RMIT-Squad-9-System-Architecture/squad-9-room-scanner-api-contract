# Search and catalogue (expected from PP)

Status: **Expected**. CP wrote this from the consumer side. It becomes part of the contract once it is matched with the APIs that PP provides.

PP owns rooms, availability and the authoritative search. CP supplies the customer search UI and shows the results (CP section 2.4, PP section 2.5).

| ID | API | REST (Simplex, Medium) | Kafka (Ultimo) | Requirements |
|---|---|---|---|---|
| EXP-PP-01 | Supported cities | `GET {PP}/locations/cities` | REST only: reference data that CP caches for 24 hours | CP-SEARCH-S01, PP-ROOM-S01 |
| EXP-PP-02 | Provider search | `GET {PP}/providers` | `rs.search.providers.request` and `.response` | CP-SEARCH-S01, CP-SEARCH-S02, CP-SEARCH-M01, CP-SEARCH-M02, PP-SEARCH-S01, PP-SEARCH-S02, PP-SEARCH-M01, PP-SEARCH-M02, PP-SEARCH-U01, PP-SEARCH-U02 |
| EXP-PP-03 | Room listings of a provider | `GET {PP}/providers/{providerId}/rooms` | `rs.search.rooms.request` and `.response` | CP-SEARCH-S03, PP-SEARCH-S03, PP-ROOM-U02 |
| EXP-PP-04 | Room details | `GET {PP}/rooms/{roomId}` | `rs.search.rooms.request` with `roomId` | CP-SEARCH-S03, PP-ROOM-S05 |

Archived rooms (PP-ROOM-S04) never appear in these results. No result contains private provider account data such as the login email, phone number or credentials (PP-SEARCH-S02).

## Availability rule

A room listing is available for a stay when, on every night of the stay, its quantity minus the rooms held by `PENDING_APPROVAL` and `CONFIRMED` bookings is at least the requested number of rooms. Pending bookings hold their rooms with no expiry (PP-BOOK-S02). When no dates are given, a listing is available when its quantity is at least the requested number of rooms.

## EXP-PP-01 Supported cities

The cities of the squad's sub-region where providers can create branches (PP-ROOM-S01). CP uses the list in the search form and as the locations of regional events.

**REST**: `GET {PP}/locations/cities`

Response (200)

| Field | Type | Rule |
|---|---|---|
| `items` | CityRef[] | |

```json
{
  "items": [
    { "cityCode": "VN-SGN", "name": "Ho Chi Minh City", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" },
    { "cityCode": "VN-DAD", "name": "Da Nang", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" },
    { "cityCode": "VN-VTR", "name": "Viet Tri", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" }
  ]
}
```

## EXP-PP-02 Provider search

**REST**: `GET {PP}/providers` with the fields below as query parameters.

**Kafka**: `ProviderSearchRequest` on `rs.search.providers.request`, answered with `ProviderSearchResponse` on `rs.search.providers.response`. The payload uses the same fields, with lists as JSON arrays.

`ProviderSearchRequest`

| Field | Type | Required | Rule |
|---|---|---|---|
| `cityCode` | string | yes | From EXP-PP-01 |
| `q` | string | no | Up to 100 characters; see the matching rules |
| `roomTypes` | RoomType[] | no | |
| `providerCategories` | ProviderCategory[] | no | |
| `amenities` | Amenity[] | no | |
| `matchMode` | `ALL` or `ANY` | no | Default `ALL` |
| `checkIn`, `checkOut` | date | no | Both or neither; `checkOut` after `checkIn`; at most 30 nights |
| `rooms` | integer | no | At least 1, default 1 |
| `limit`, `cursor` | | no | Pagination, see conventions |

Matching rules

- A result is a provider with at least one available room listing in a branch in `cityCode`.
- `matchMode` `ALL` (Simplex, CP-SEARCH-S01, CP-SEARCH-S02): `q` is a case-insensitive substring of the provider name, so `he` matches "Sheraton Hotel" and "Henry Suites". A result must match `q` and every filter that is given. The values inside one filter are alternatives, so `roomTypes=SINGLE_TWIN_BED,DOUBLE_BED` matches either type.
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
| `logoUrl` | string (URL) or null | Provider icon (PP-SEARCH-S02) |
| `branches` | BranchRef[] | Branches in `cityCode` that have matching rooms |
| `roomTypes` | RoomType[] | Room types offered by the matching rooms |
| `amenities` | Amenity[] | Amenities of the matching rooms |
| `availableQuantity` | integer | Sum of the available rooms of the matching listings |
| `lowestPricePerNight` | Money | Before any discount |
| `hasPremiumDiscount` | boolean | True when a matching room has a discount policy |
| `rating` | RatingSummary | Copied from CP-API-02, not calculated by PP |

Comments are not part of a search result; CP shows them from its own review data.

Example request: `GET {PP}/providers?cityCode=VN-SGN&q=he&roomTypes=SINGLE_TWIN_BED&limit=20`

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
| `rooms` | query | integer | no | At least 1, default 1 |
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
| `name` | string | Room name (PP-SEARCH-S03) |
| `roomType` | RoomType | |
| `amenities` | Amenity[] | |
| `availableQuantity` | integer | For the requested stay, or the listed quantity when no dates are given |
| `pricePerNight` | Money | Before any discount |
| `premiumDiscount` | DiscountPolicy or null | Active policy of this room (PP-DISCOUNT-S01, PP-DISCOUNT-S02) |
| `imageUrls` | array of string (URL) | At least one; the first one is the cover (PP-ROOM-S05) |

Example request: `GET {PP}/providers/0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40/rooms?cityCode=VN-DAD&checkIn=2026-12-24&checkOut=2026-12-27&rooms=2`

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

## EXP-PP-04 Room details

Called when the customer opens one room (CP-SEARCH-S03).

**REST**: `GET {PP}/rooms/{roomId}?checkIn={date}&checkOut={date}&rooms={n}`, with the same optional dates and `rooms` as EXP-PP-03.

**Kafka**: `RoomListingsRequest` with `providerId` and `roomId` (EXP-PP-03). The response has one item.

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
