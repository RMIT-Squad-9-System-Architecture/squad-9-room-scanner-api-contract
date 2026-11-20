# Cross-ecosystem PMS (provided by PP, proposal)

Status: **Proposed by PP, Ultimo only.** This document fixes the part of the shared Property Management System (PMS) integration that lies **inside this squad**: what CP sees and sends. The fields exchanged with the partnered squad(s) belong to the two-squad PMS contract, which is an open item until a partner squad is assigned (PP-PMS-S01, CP section 3 "Cross-ecosystem PMS").

| ID | Item | Transport | Requirements |
|---|---|---|---|
| PP-API-13 | Partner-platform rooms in search, room and booking APIs | Same APIs as PP-API-02 to PP-API-11, schema version 2 | PP-PMS-S01, PP-PMS-S02, BE-U09, DEP-U05 |

## Responsibility split

| Concern | Owner | Rule |
|---|---|---|
| $200 annual PMS subscription, payment and active period | PP | Paid by the provider through the payment sandbox; status and period shown on the provider profile (PP-PMS-S01). Distinct from CP's $100 customer Premium |
| Publishing rooms to the PMS | PP | Only rooms of providers whose PMS subscription is active (PP-PMS-S02). Expiry withdraws them from the PMS within one scheduler run (1 minute) |
| Reading partner-platform rooms from the PMS | PP | PP is the only component of this squad that talks to the PMS, over Kafka (BE-U09). CP never connects to the PMS |
| Customer-facing search, booking UI and reviews | CP | Unchanged; CP calls the same PP APIs for local and partner rooms |
| Ratings shown with shared rooms | CP calculates, PP relays | PP attaches its CP-sourced `RatingSummary` snapshot to every listing it publishes to the PMS, so partner platforms see this squad's ratings without CP exposing a new interface |

## Additive schema change (version 2)

PMS support is added without breaking version 1 consumers. The Kafka envelope `version` becomes `2` for search and booking payloads, and REST responses add one optional field. A consumer that ignores unknown fields keeps working unchanged.

| Object | New field | Type | Rule |
|---|---|---|---|
| `ProviderSummary`, `ProviderDetails`, `RoomListing`, `RoomDetails`, `Booking` | `origin` | object | Absent or `platform` `LOCAL` for this squad's rooms |
| | `origin.platform` | `LOCAL` or `PARTNER` | |
| | `origin.squadCode` | string or null | Code of the partner squad that owns the room |
| | `origin.pmsListingId` | string or null | PMS identifier of the shared listing |
| `ProviderSearchRequest` | `includePartnerPlatforms` | boolean | Default false; true adds PMS listings in the same city |

```json
{
  "roomId": "91c4e7a2-5b3d-4f8e-a1c6-7d2e9b4f0a53",
  "name": "Canal View Double",
  "roomType": "DOUBLE_BED",
  "pricePerNight": { "currency": "USD", "value": "60.00" },
  "origin": { "platform": "PARTNER", "squadCode": "SQUAD-WE", "pmsListingId": "pms-lst-000781" }
}
```

## Booking a partner-platform room

1. CP calls PP-API-06 and PP-API-07 exactly as for a local room.
2. PP forwards the request to the PMS on Kafka with only the squad-agreed customer fields: `fullName`, `email`, `phone`, `countryCode`, plus guest counts and dates. Membership, passport, birthday and card data never leave this squad (CP section 3: "only squad-agreed customer/order fields").
3. The owning squad's receptionist decides; the PMS returns the decision; PP turns it into the usual PP-API-11 outcome for CP.

## Open items for the two-squad contract

- PMS message schemas, topic names and identifiers.
- Payment ownership for partner-room bookings (which squad's gateway account receives the funds).
- Whether partner platforms also need individual reviews (CP-API-03) or only rating summaries.
