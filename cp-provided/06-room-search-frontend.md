# Room search for the CP frontend (provided by CP)

Status: **Provided** by CP, API contract 2.0.0, search-service.

Owner: **search-service** (Lam Dao Duc, `ddl0620`).

This document is the search part of API contract 2.0.0 for Milestone 2. It covers:

- the CP frontend endpoints that search-service serves under `/api/search/**` (section 3);
- the rooms of the partner squads in those endpoints (section 4);
- the Kafka topics that search-service writes and reads (section 5).

search-service owns no room data. It asks PP, or the PMS for the cities of the partner squads, and returns the answer. The partner APIs it calls stay in [../pp-provided/01-search-catalogue.md](../pp-provided/01-search-catalogue.md), and their shapes do not change in 2.0.0.

## 1. Conventions

These are CP frontend endpoints, not partner endpoints. Paths are relative to `{CP_GATEWAY_URL}`, and the API Gateway routes `/api/search/**` to search-service ([08-api-gateway.md](08-api-gateway.md)). They do not use the partner headers `X-Partner-Id` and `X-Api-Key`.

- Every endpoint is a `GET` and is **Public**: guests may search. The answer is the same for every caller, and nothing about the caller is stored.
- Field formats, pagination, the error object and the Kafka envelope are those of [00-conventions.md](../00-conventions.md), sections 4, 5, 6 and 8. A list in the query string is separated by commas.
- `RoomType`, `ProviderCategory`, `Amenity`, `Money`, `BranchRef`, `DiscountPolicy` and `RatingSummary` are those of [01-shared-types.md](../01-shared-types.md).
- Answers can be old by the time search-service keeps them in its cache: 24 hours for the city list, 60 seconds for everything else. The quote (PP-API-06) is the real check of price and availability.

## 2. Endpoint summary

| Method | Path | Purpose | Asks | Requirements | Status in Milestone 2 |
|---|---|---|---|---|---|
| `GET` | `/api/search/cities` | Cities of the search form | PP-API-01 | CP-SEARCH-S01 | Built, T93 (cps-customer-portal-code#13) |
| `GET` | `/api/search/providers` | Provider search in one city | PP-API-02 | CP-SEARCH-S01, S02, S03, M01, M02 | Built, T93 (#13) and T98 (#33) |
| `GET` | `/api/search/providers/{providerId}` | Provider page | PP-API-03 | CP-SEARCH-S03, M03 | Built, T93 (#13) |
| `GET` | `/api/search/providers/{providerId}/rooms` | Room listings of a provider | PP-API-04 | CP-SEARCH-S03 | Built, T93 (#13) |
| `GET` | `/api/search/providers/{providerId}/rooms/{roomId}` | One room | PP-API-05 | CP-SEARCH-S03 | Built, T93 (#13) |

Two parts are not on `main` yet: asking PP over Kafka instead of REST (T154, #39) and the rooms of the partner squads (T99). Neither changes the paths.

### Errors

| HTTP | Code | When | `details` | `retryable` |
|---|---|---|---|---|
| 400 | `INVALID_INPUT` | `providerId` or `roomId` is not a UUID, or `rooms` or `limit` is not a number. Also when PP answers `INVALID_REQUEST` ([conventions, section 6](../00-conventions.md#6-errors)) | | false |
| 400 | `CITY_REQUIRED` | `cityCode` is missing in a provider search | | false |
| 400 | `UNKNOWN_CITY` | `cityCode` is not in the list of 3.1 | `cityCode` | false |
| 400 | `INVALID_DATE_RANGE` | Only one date, a value that is not a date, `checkOut` not after `checkIn`, or more than 30 nights | The values concerned, when there are any | false |
| 400 | `INVALID_FILTER` | An unknown enumeration value, `q` longer than 100 characters, or `limit` or `rooms` out of range | The field concerned | false |
| 400 | `INVALID_CURSOR` | `cursor` was not issued for this search | As the partner sent it | false |
| 404 | `PROVIDER_NOT_FOUND` | Unknown provider | `providerId` | false |
| 404 | `ROOM_NOT_FOUND` | Unknown or archived room, or a room of another provider | `roomId` | false |
| 429 | `RATE_LIMITED` | PP's partner limit is reached on a REST call. At Ultimo only the city list is REST | | true |
| 503 | `LOCATIONS_UNAVAILABLE` | The city list is not in the cache and PP does not give it | | true |
| 503 | `SEARCH_UNAVAILABLE` | PP or the PMS does not answer after four attempts, or answers with an error not listed here | | true |
| 500 | `INTERNAL_ERROR` | Any other failure. The log keeps the cause; the response has none | | false |

`details` is left out when it is empty. The gateway adds its own errors ([08-api-gateway.md](08-api-gateway.md), section 6).

```json
{
  "error": {
    "code": "UNKNOWN_CITY",
    "message": "This city is not offered.",
    "retryable": false,
    "details": { "cityCode": "VN-XXX" }
  },
  "requestId": "7c1e9a52-0d6e-4c8b-a4a1-5d2f0b9e3c10"
}
```

A search that finds nothing is not an error: it answers 200 with empty `items`. An unanswered search is always `503 SEARCH_UNAVAILABLE`, up to 54 seconds after the request (conventions 8.3), so the page can tell the two apart.

## 3. Endpoints

### 3.1 `GET /api/search/cities`: Public, CP-SEARCH-S01

No parameters. The response is not paginated.

| Field | Type | Rule |
|---|---|---|
| `items` | array | Cities in the order of PP-API-01: by `countryCode`, then `name` |
| `items[].cityCode` | string | Pattern `^[A-Z]{2}-[A-Z]{3}$` |
| `items[].name` | string | Display name |
| `items[].countryCode` | string | ISO-3166-1 alpha-2 |
| `items[].timeZone` | string | IANA time zone |
| `items[].partnerSquad` | boolean | True when the city belongs to a partner squad and the PMS answers for it (section 4). False for the cities of PP. Always false until T99 |

```json
{
  "items": [
    { "cityCode": "TH-BKK", "name": "Bangkok", "countryCode": "TH", "timeZone": "Asia/Bangkok", "partnerSquad": false },
    { "cityCode": "VN-DAD", "name": "Da Nang", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh", "partnerSquad": false }
  ]
}
```

Errors: `RATE_LIMITED`, `LOCATIONS_UNAVAILABLE`.

### 3.2 `GET /api/search/providers`: Public, CP-SEARCH-S01 to S03, M01, M02

| Parameter | In | Type | Required | Rule |
|---|---|---|---|---|
| `cityCode` | query | string | yes | From 3.1 |
| `q` | query | string | no | At most 100 characters after trimming. An empty value counts as not sent |
| `roomTypes` | query | RoomType[] | no | Comma-separated |
| `providerCategories` | query | ProviderCategory[] | no | Comma-separated |
| `amenities` | query | Amenity[] | no | Comma-separated |
| `matchMode` | query | `ALL` or `ANY` | no | Default `ALL`. The matching rules are those of PP-API-02: `ALL` is the substring search, `ANY` the Full Text Search |
| `checkIn`, `checkOut` | query | date | no | Both or neither; `checkOut` after `checkIn`; at most 30 nights |
| `rooms` | query | integer | no | 1 to 20, default 1 |
| `limit` | query | integer | no | 1 to 50, default 20 |
| `cursor` | query | string | no | The `nextCursor` of the previous page, with the other parameters unchanged |

Response (200): `ProviderSearchResponse` of PP-API-02, in PP's order.

| Field | Type | Rule |
|---|---|---|
| `items[].providerId` | string (UUID) | |
| `items[].name` | string | |
| `items[].category` | ProviderCategory | |
| `items[].logoUrl` | string (URL) or null | |
| `items[].branches` | BranchRef[] | Branches in `cityCode` with matching rooms |
| `items[].roomTypes` | RoomType[] | Of the matching rooms |
| `items[].amenities` | Amenity[] | Of the matching rooms |
| `items[].availableQuantity` | integer | Free rooms of the matching listings for the stay; the listed quantity without dates |
| `items[].lowestPricePerNight` | Money | Before any discount |
| `items[].hasPremiumDiscount` | boolean | |
| `items[].rating` | RatingSummary | |
| `items[].matchScore` | integer | Matched terms and filters; 0 with `ALL` |
| `nextCursor` | string or null | Null on the last page |

Example: `GET /api/search/providers?cityCode=VN-DAD&roomTypes=DOUBLE_BED&amenities=FREE_WIFI&checkIn=2026-12-24&checkOut=2026-12-27&rooms=2`

```json
{
  "items": [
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
          "city": { "cityCode": "VN-DAD", "name": "Da Nang", "countryCode": "VN", "timeZone": "Asia/Ho_Chi_Minh" }
        }
      ],
      "roomTypes": ["DOUBLE_BED"],
      "amenities": ["FREE_WIFI", "AIR_CONDITIONING", "PRIVATE_BATHROOM"],
      "availableQuantity": 3,
      "lowestPricePerNight": { "currency": "USD", "value": "45.00" },
      "hasPremiumDiscount": true,
      "rating": { "overallAverage": 4.4, "reviewCount": 128, "asOf": "2026-12-20T08:30:00Z" },
      "matchScore": 0
    }
  ],
  "nextCursor": null
}
```

Errors: `INVALID_INPUT`, `CITY_REQUIRED`, `UNKNOWN_CITY`, `INVALID_DATE_RANGE`, `INVALID_FILTER`, `INVALID_CURSOR`, `RATE_LIMITED`, `LOCATIONS_UNAVAILABLE`, `SEARCH_UNAVAILABLE`.

### 3.3 `GET /api/search/providers/{providerId}`: Public, CP-SEARCH-S03, M03

| Parameter | In | Type | Required | Rule |
|---|---|---|---|---|
| `providerId` | path | string (UUID) | yes | |
| `cityCode` | query | string | no | Only branches in this city. Required for a provider of a partner squad (section 4) |

Response (200): `ProviderDetails` of PP-API-03. It has every field of `items[]` in 3.2 except `matchScore`, plus:

| Field | Type | Rule |
|---|---|---|
| `branches[].roomCount` | integer | Active room listings in the branch |
| `description` | string | At most 2,000 characters |
| `publicContact.website` | string (URL) or null | Never the login email or phone |
| `publicContact.phone` | string (E.164) or null | |

The rating statistics and reviews of the page come from review-service ([05-review-frontend-and-events.md](05-review-frontend-and-events.md), 3.8 and 3.9).

Example: `GET /api/search/providers/0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40?cityCode=VN-DAD`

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
  "rating": { "overallAverage": 4.4, "reviewCount": 128, "asOf": "2026-12-20T08:30:00Z" },
  "description": "Family-run hotel on the Han River, ten minutes from the beach.",
  "publicContact": { "website": "https://sunrise-residence.example", "phone": "+842363888999" }
}
```

Errors: `INVALID_INPUT`, `UNKNOWN_CITY`, `PROVIDER_NOT_FOUND`, `RATE_LIMITED`, `LOCATIONS_UNAVAILABLE`, `SEARCH_UNAVAILABLE`.

### 3.4 `GET /api/search/providers/{providerId}/rooms`: Public, CP-SEARCH-S03

| Parameter | In | Type | Required | Rule |
|---|---|---|---|---|
| `providerId` | path | string (UUID) | yes | |
| `cityCode` | query | string | no | As in 3.3 |
| `checkIn`, `checkOut`, `rooms`, `limit`, `cursor` | query | | no | As in 3.2 |

Response (200): `RoomListingsResponse` of PP-API-04.

| Field | Type | Rule |
|---|---|---|
| `items[].roomId` | string (UUID) | |
| `items[].branch` | BranchRef | |
| `items[].name` | string | |
| `items[].roomType` | RoomType | |
| `items[].amenities` | Amenity[] | |
| `items[].maxGuests` | integer | Adults plus children that one room holds |
| `items[].availableQuantity` | integer | Rooms free on every night of the stay; the listed quantity without dates |
| `items[].pricePerNight` | Money | Before any discount |
| `items[].premiumDiscount` | DiscountPolicy or null | |
| `items[].imageUrls` | string (URL)[] | 1 to 10; the first is the cover |
| `nextCursor` | string or null | Null on the last page |

Example: `GET /api/search/providers/0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40/rooms?cityCode=VN-DAD&checkIn=2026-12-24&checkOut=2026-12-27&rooms=2`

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
      "imageUrls": ["https://pp.roomscanner.example/media/rooms/e6a2d9c4/1.webp"]
    }
  ],
  "nextCursor": null
}
```

Errors: `INVALID_INPUT`, `UNKNOWN_CITY`, `INVALID_DATE_RANGE`, `INVALID_FILTER`, `INVALID_CURSOR`, `PROVIDER_NOT_FOUND`, `RATE_LIMITED`, `LOCATIONS_UNAVAILABLE`, `SEARCH_UNAVAILABLE`.

### 3.5 `GET /api/search/providers/{providerId}/rooms/{roomId}`: Public, CP-SEARCH-S03

| Parameter | In | Type | Required | Rule |
|---|---|---|---|---|
| `providerId` | path | string (UUID) | yes | The provider that owns the room |
| `roomId` | path | string (UUID) | yes | |
| `cityCode` | query | string | no | Not read until T99. Required for a room of a partner squad (section 4) |
| `checkIn`, `checkOut`, `rooms` | query | | no | As in 3.2 |

Response (200): `RoomDetails` of PP-API-05. It has every field of `items[]` in 3.4, plus:

| Field | Type | Rule |
|---|---|---|
| `description` | string | At most 2,000 characters |
| `provider.providerId` | string (UUID) | |
| `provider.name` | string | |
| `provider.category` | ProviderCategory | |
| `provider.logoUrl` | string (URL) or null | |

Example: `GET /api/search/providers/0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40/rooms/e6a2d9c4-1f7b-4e3a-8c5d-2b9f0a7e4c16?checkIn=2026-12-24&checkOut=2026-12-27&rooms=2`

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

Errors: `INVALID_INPUT`, `INVALID_DATE_RANGE`, `INVALID_FILTER`, `ROOM_NOT_FOUND`, `SEARCH_UNAVAILABLE`, and from T99, when `cityCode` is sent, `UNKNOWN_CITY`, `RATE_LIMITED` and `LOCATIONS_UNAVAILABLE`. A REST call at Simplex or Medium can also answer `RATE_LIMITED`.

## 4. Rooms of the partner squads (T99, Ultimo)

For a city with `partnerSquad` true, search-service asks the PMS instead of PP. The paths and shapes of section 3 stay, with these differences. The messages between CP and the PMS are defined in the PMS contract (`pms-master`, `technical-documents/pms-contract/01-search-operations.md`, PMS-API-01 to PMS-API-05), which wins over this section.

| Point | Rule |
|---|---|
| `cityCode` | Required on 3.3, 3.4 and 3.5, because it selects the source. Without it search-service asks PP, which answers `PROVIDER_NOT_FOUND` or `ROOM_NOT_FOUND` |
| `checkIn`, `checkOut`, `rooms` | Checked as in 3.2, then not sent to the PMS (K70). The page shows "Availability is checked when you book" |
| `availableQuantity`, prices | The listed quantity and the base price. They say nothing about the stay |
| `hasPremiumDiscount`, `premiumDiscount` | Always false and null |
| `squadCode` | string, added to `items[]` of 3.2 and 3.4 and to the objects of 3.3 and 3.5. The squad that owns the provider or room, for example `SQUAD-10`. Left out for PP's rooms. The booking pages send it back when the customer books the room |
| `rating` | `overallAverage`, `reviewCount` and `asOf` are null when no squad has sent a rating. `rating.missingSources` (string[]) lists the squads without a rating from the last 24 hours |

One item of 3.4 for a partner room:

```json
{
  "roomId": "c9e4b2a7-6f1d-4a3c-8e5b-2d7f0a9c6e31",
  "branch": {
    "branchId": "7a2c5e9f-1d4b-4e8a-b6c3-9f0d2a7e5b48",
    "name": "Sakura Hotel Shinjuku",
    "address": "3-12-1 Shinjuku, Shinjuku-ku",
    "city": { "cityCode": "JP-TYO", "name": "Tokyo", "countryCode": "JP", "timeZone": "Asia/Tokyo" }
  },
  "name": "Standard Double Room",
  "roomType": "DOUBLE_BED",
  "amenities": ["FREE_WIFI", "AIR_CONDITIONING", "PRIVATE_BATHROOM"],
  "maxGuests": 2,
  "availableQuantity": 10,
  "pricePerNight": { "currency": "USD", "value": "120.00" },
  "premiumDiscount": null,
  "imageUrls": ["https://pp.squad10.example/media/rooms/c9e4b2a7/1.webp"],
  "squadCode": "SQUAD-10"
}
```

## 5. Kafka topics of search-service

| Topic | Producer | Consumer | Created by | Key | Payload type | Status |
|---|---|---|---|---|---|---|
| `rs.search.providers.request` | search-service | PP | PP | `cityCode`; `providerId` when provider details are asked without a city | `ProviderSearchRequest` | T154 (#39) |
| `rs.search.providers.response` | PP | search-service | search-service | As the request | `ProviderSearchResponse` | T154 (#39) |
| `rs.search.rooms.request` | search-service | PP | PP | `providerId` | `RoomListingsRequest` | T154 (#39) |
| `rs.search.rooms.response` | PP | search-service | search-service | `providerId` | `RoomListingsResponse` | T154 (#39) |
| `pms.search.cities`, `pms.search.providers` and `pms.search.rooms`, each `.request` and `.response` | search-service, PMS | PMS, search-service | The consumer | PMS contract, part 1, section 4.2 | PMS contract, part 1 | T99 |

- Payload fields, rules and Kafka errors of the four `rs.search.*` topics are those of PP-API-02 to PP-API-05. All types have version 1.
- search-service always sends `matchMode`, `rooms` and `limit` in a search, with the defaults filled in, and sends an empty list for a filter the customer did not choose. Other fields without a value are left out.
- `replyTo` names the response topic. Timeouts and resends follow conventions 8.3: 10 seconds for each of four attempts, with pauses of 2, 4 and 8 seconds.
- Each instance reads the two response topics in its own consumer group, `cp-search-service-replies-<random UUID>`, from the latest message. It keeps only the answers whose `correlationId` it waits for. The broker therefore has to let the user `cp-search-service` use groups with the prefix `cp-search-service`.
- PP's error codes reach the frontend as section 2 lists them. `PROVIDER_NOT_FOUND` on a request for one room becomes `ROOM_NOT_FOUND`.

Provider search on `rs.search.providers.request`, the search of 3.2:

```json
{
  "messageId": "4e9a1c7b-2d5f-4b8e-a3c6-7f0d9e2b5a14",
  "correlationId": "c8e2a5f1-3b7d-4a6c-9e1f-5d0b8a3c6e27",
  "type": "ProviderSearchRequest",
  "version": 1,
  "source": "CP",
  "replyTo": "rs.search.providers.response",
  "attempt": 1,
  "sentAt": "2026-12-22T08:30:00.120Z",
  "payload": {
    "cityCode": "VN-DAD",
    "roomTypes": ["DOUBLE_BED"],
    "providerCategories": [],
    "amenities": ["FREE_WIFI"],
    "matchMode": "ALL",
    "checkIn": "2026-12-24",
    "checkOut": "2026-12-27",
    "rooms": 2,
    "limit": 20
  }
}
```

An error answer on `rs.search.providers.response`:

```json
{
  "messageId": "0f3b7a1e-6c2d-4e9a-b8f4-1d5c9e2a7b30",
  "correlationId": "c8e2a5f1-3b7d-4a6c-9e1f-5d0b8a3c6e27",
  "type": "ProviderSearchResponse",
  "version": 1,
  "source": "PP",
  "sentAt": "2026-12-22T08:30:00.480Z",
  "status": "ERROR",
  "error": {
    "code": "SEARCH_UNAVAILABLE",
    "message": "The rooms of this country cannot be read right now.",
    "retryable": true
  },
  "payload": null
}
```

One room on `rs.search.rooms.request`, the call of 3.5:

```json
{
  "messageId": "9f2b6d4e-7a1c-4e3b-8d5a-3c6e0b9f2a71",
  "correlationId": "b1f6d3a8-9c2e-4f7a-8b5d-1e4c7a0f3d62",
  "type": "RoomListingsRequest",
  "version": 1,
  "source": "CP",
  "replyTo": "rs.search.rooms.response",
  "attempt": 1,
  "sentAt": "2026-12-22T08:31:00.050Z",
  "payload": {
    "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40",
    "roomId": "e6a2d9c4-1f7b-4e3a-8c5d-2b9f0a7e4c16",
    "checkIn": "2026-12-24",
    "checkOut": "2026-12-27",
    "rooms": 2
  }
}
```

The answer on `rs.search.rooms.response` has one `RoomDetails` item:

```json
{
  "messageId": "6a3d8f2c-1b7e-4c9a-8e5f-0d4b2a7c9e16",
  "correlationId": "b1f6d3a8-9c2e-4f7a-8b5d-1e4c7a0f3d62",
  "type": "RoomListingsResponse",
  "version": 1,
  "source": "PP",
  "sentAt": "2026-12-22T08:31:00.310Z",
  "status": "OK",
  "payload": {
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
        "premiumDiscount": null,
        "imageUrls": ["https://pp.roomscanner.example/media/rooms/e6a2d9c4/1.webp"],
        "description": "Double room facing the river, 28 m2, with a work desk and a rain shower.",
        "provider": {
          "providerId": "0b7f4c2e-5d1a-4e8b-9c3f-6a2d8e1b7f40",
          "name": "Sunrise Residence",
          "category": "HOTEL",
          "logoUrl": null
        }
      }
    ],
    "nextCursor": null
  }
}
```

## 6. Changes from 1.0.0

| Change | Where |
|---|---|
| Added the CP frontend endpoints of search-service under `/api/search/**`, with fields, errors and examples | Section 3 |
| Added what those endpoints return for rooms of the partner squads | Section 4 |
| `rs.search.providers.request`: the key is `providerId`, not `cityCode`, when provider details are asked without a city (PP-API-03 has `cityCode` optional) | Section 5 |
| Named the consumer groups of the two `rs.search.*.response` topics | Section 5 |
| PP-API-02 to PP-API-05 over Kafka: PP can answer `INVALID_REQUEST`; the frontend gets `400 INVALID_INPUT` | Section 2, [conventions, section 6](../00-conventions.md#6-errors) |
| PP-API-01 to PP-API-05: no change of path or payload | [../pp-provided/01-search-catalogue.md](../pp-provided/01-search-catalogue.md) |

## 7. Requirement coverage

| Requirement | Covered by |
|---|---|
| CP-SEARCH-S01 Substring search in a city by room or provider type | 3.1, 3.2 |
| CP-SEARCH-S02 The term goes to PP, which returns the matching providers | 3.2, 5 |
| CP-SEARCH-S03 Service filters, room listings and room details | 3.2 (`amenities`), 3.3, 3.4, 3.5 |
| CP-SEARCH-M01 Full Text Search with OR | 3.2 (`matchMode` `ANY`) |
| CP-SEARCH-M02 Lazy loading | 3.2, 3.4 (`limit`, `cursor`) |
| CP-SEARCH-M03 Classifications with results | 3.2 to 3.5 (`category`, `roomType`, `roomTypes`, `amenities`) |
| BE-U09 Rooms of other ecosystems | 4 |
| INT-U01 to INT-U03 Kafka request and response | 5 |
