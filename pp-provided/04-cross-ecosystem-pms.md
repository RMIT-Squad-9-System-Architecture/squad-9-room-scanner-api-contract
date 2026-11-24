# Cross-ecosystem PMS (provided by PP, proposal)

Status: **Proposed by PP, Ultimo only. Revised 2026-11-24 (draft 0.2.1), pending CP review.** This document fixes the part of the shared Property Management System (PMS) integration that lies **inside this squad**: who in the squad talks to the PMS, and for what. The fields exchanged with the partnered squad(s) belong to the two-squad PMS contract, which is an open item until a partner squad is assigned (PP-PMS-S01, CP section 3 "Cross-ecosystem PMS").

**Why this revision.** Draft 0.2.0 made PP the only component of the squad that talks to the PMS and had CP read partner rooms through the PP search APIs. The lecturer answered on the course forum on 23 November 2026 that this is not enough: *"The PMS would require every team in the participating Squads to contribute and connect to this PMS. For example, the Customer Portal needs to get the rooms provided by the other Squad from your PMS."* CP recorded the same decision (CP K36). Both portals of this squad now connect to the PMS directly, each for its own responsibility.

| ID | Item | Transport | Requirements |
|---|---|---|---|
| PP-API-13 | PP publishes shared rooms to the PMS and receives the bookings of those rooms made on partner platforms | PMS Kafka topics (names in the two-squad contract) | PP-PMS-S01, PP-PMS-S02, BE-U09, DEP-U05 |

## Responsibility split

| Concern | Owner | Rule |
|---|---|---|
| $200 annual PMS subscription, payment and active period | PP | Paid by the provider through the payment sandbox; status and period shown on the provider profile (PP-PMS-S01). Distinct from CP's $100 customer Premium |
| Publishing rooms to the PMS | PP | Only rooms of providers whose PMS subscription is active (PP-PMS-S02). Expiry withdraws them from the PMS within one scheduler run (1 minute) |
| Ratings shown with shared rooms | CP calculates, PP relays | PP attaches its CP-sourced `RatingSummary` snapshot to every listing it publishes to the PMS, so partner platforms see this squad's ratings without CP exposing a new interface |
| Reading partner-platform rooms | **CP** | CP's search service reads the rooms shared by the partner squad from the PMS over Kafka (BE-U09, Forum Discussion 02). PP search APIs (PP-API-02 to PP-API-05) keep returning this squad's rooms only |
| Booking a partner-platform room | **CP** | CP's order service quotes, books and cancels partner rooms through the PMS. PP is not on this path |
| Booking a room of this squad from a partner platform | PP | The PMS forwards the booking to PP, which holds the reservation like any other booking (PP-BOOK-S02); the receptionist decides; PP returns the decision to the PMS. PP stays authoritative for its reservations (PP SRS 2.6) |
| Customer-facing search, booking UI and reviews | CP | Unchanged for local rooms; CP marks partner rooms in its own UI |

```mermaid
flowchart LR
    PP["Provider Portal<br/>(this squad)"] -- "publishes shared rooms<br/>+ rating summary" --> PMS[("Shared PMS<br/>Machine 5")]
    PMS -- "forwards bookings of<br/>PP rooms" --> PP
    PP -- "receptionist decision" --> PMS
    CP["Customer Portal<br/>(this squad)"] -- "reads partner rooms,<br/>books partner rooms" --> PMS
    PSQ["Partner squad<br/>CP + PP"] <-- "same roles" --> PMS
```

## Customer data that leaves the squad

When CP books a partner room, or when the PMS forwards a partner guest's booking to PP, only the squad-agreed customer fields cross the PMS: `fullName`, `email`, `phone`, `countryCode`, plus guest counts and dates. Membership, passport, birthday and card data never leave this squad (CP section 3: "only squad-agreed customer/order fields").

## Schema impact on the squad APIs

Draft 0.2.0 added an optional `origin` object (schema version 2) to PP search and booking responses so that CP could tell partner rooms from local rooms. Because CP now reads partner rooms from the PMS itself, **PP responses no longer carry partner rooms and do not need `origin`**. PP's `origin` fields (`platform`, `squadCode`, `pmsListingId`) move to the two-squad PMS contract as a proposal for its listing schema, where every listing must name its owning squad. This squad contract no longer defines an `Origin` type. Example of a shared listing under that proposal:

```json
{
  "pmsListingId": "pms-lst-000781",
  "roomId": "91c4e7a2-5b3d-4f8e-a1c6-7d2e9b4f0a53",
  "name": "Canal View Double",
  "roomType": "DOUBLE_BED",
  "pricePerNight": { "currency": "USD", "value": "60.00" },
  "origin": { "platform": "PARTNER", "squadCode": "SQUAD-10", "pmsListingId": "pms-lst-000781" }
}
```

## Open items for the two-squad contract

- PMS message schemas, topic names and identifiers.
- Whether the PMS keeps a copy of shared rooms and answers searches itself (CP K37 position, supported by PP) or only forwards requests to the owning PP.
- Payment ownership for partner-room bookings (which squad's gateway account receives the funds).
- Whether partner platforms also need individual reviews (CP-API-03) or only rating summaries.
