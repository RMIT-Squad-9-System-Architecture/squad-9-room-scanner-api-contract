# Cross-ecosystem PMS (provided by PP, proposal)

Status: **Proposed by PP, Ultimo only. Aligned on 2026-12-21 with the two-squad PMS contract (`technical-documents/pms-contract/`, parts 1 to 5, on `main` of the `pms-master` repository). Where the two documents differ, the PMS contract wins.** The PMS contract is still *Proposed by Squad 9* until Squad 10 confirms it, and part 5 (ratings) still waits for Team 17. This document fixes the part of the shared Property Management System (PMS) integration that lies **inside this squad**: who in the squad talks to the PMS, and for what. The messages, fields, topics and error codes exchanged through the PMS belong to the PMS contract, which this squad writes with Squad 10 (Teams 19 and 20) (PP-PMS-S01, CP section 3 "Cross-ecosystem PMS"). This document does not repeat them.

**Why both portals connect.** The lecturer answered on the course forum on 23 November 2026: *"The PMS would require every team in the participating Squads to contribute and connect to this PMS. For example, the Customer Portal needs to get the rooms provided by the other Squad from your PMS."* CP recorded the same decision (CP K36). Both portals of this squad connect to the PMS directly, each for its own responsibility.

| ID | Item | Transport | Requirements |
|---|---|---|---|
| PP-API-13 | PP publishes shared rooms to the PMS, acts as the **owner** of a booking that a partner platform makes for one of them (quote with a payment link, create, cancel, receptionist decision, refund of an unused payment), and asks the PMS for partner rating summaries | PMS Kafka topics `pms.listing.*`, `pms.reservation.*`, `pms.rating.request` and `pms.rating.response` | PP-PMS-S01, PP-PMS-S02, BE-U09, DEP-U05 |

## Operations that belong to this squad

| PMS contract operation | Topics | Who in this squad | What it does |
|---|---|---|---|
| PMS-API-10, PMS-API-11 (part 3, sections 6.1, 6.2) | `pms.listing.publish.*`, `pms.listing.withdraw.*` | PP | Publish, update and withdraw a shared room |
| PMS-API-12 to PMS-API-14 (part 3, sections 7 to 9; part 4) | `pms.reservation.quote.*`, `.create.*`, `.cancel.*` | PP | Answer, as the owner, the quote, create and cancellation that the PMS forwards from a partner Customer Portal |
| PMS-API-15 (part 3, section 10) | `pms.reservation.outcome` | PP | Send the receptionist's decision and refund changes |
| Refund outcome (part 4, section 6) | `pms.reservation.payment.outcome` | PP | Report the refund of an order, written only for PP's own orders |
| PMS-API-16 (part 3, section 11) | `pms.rating.request`, `pms.rating.response` | PP | Ask for the rating summaries that partner customers gave PP's providers |
| PMS-API-01 to PMS-API-05 (part 1) | `pms.search.*` | CP, Search Service | Read the rooms shared by the partner squad |
| PMS-API-06 to PMS-API-09 (part 2, part 4) | `pms.booking.*` | CP, Order Service | Quote, book and cancel a room of the partner squad, and receive its outcomes |
| PMS-API-17 to PMS-API-20 (part 5) | `pms.rating.summaries.*`, `pms.rating.reviews.*`, `pms.rating.partner-summaries.*`, `pms.rating.partner-reviews.*` | CP, Review Service | Answer the PMS with the summaries and reviews of CP's own customers, and ask for the ratings that customers of the other squad wrote |

## Responsibility split

| Concern | Owner | Rule |
|---|---|---|
| $200 annual PMS subscription, payment and active period | PP | Paid by the provider through the payment sandbox; status and period shown on the provider profile (PP-PMS-S01). Distinct from CP's $100 customer Premium. A provider may pay for the next year during the last 30 days of the current one; PP then publishes every shared room again with the new `subscriptionValidTo` |
| Publishing rooms to the PMS | PP | Only rooms of providers whose PMS subscription is active, with at least one image (PP-PMS-S02). Each publish sends the whole record with a higher `listingVersion`. PP publishes only rooms in its own squad's countries (Vietnam and Thailand). The PMS withdraws rooms whose subscription has ended in a job that runs every minute, and PP sends a withdrawal when the provider stops sharing or the room is archived |
| Ratings and reviews of this squad's customers | **CP** | Each Customer Portal keeps the reviews that its own customers wrote and calculates their summary. CP's Review Service answers the PMS (part 5, PMS-API-17 and PMS-API-18) in the shape of CP-API-02 and CP-API-03, with a smaller review page and labelled feedback (part 5) |
| Ratings shown to the receptionist | PP | PP asks the PMS (PMS-API-16) when it shows the ratings of a provider and keeps no copy. The answer has one row for each provider and partner squad. PP does not attach a `RatingSummary` to the listings it publishes and never talks to a partner Customer Portal. When the PMS has no answer, PP shows "ratings not available", never zero |
| Reading partner-platform rooms | **CP** | CP's search service reads the rooms shared by the partner squad from the PMS over Kafka (BE-U09, Forum Discussion 02). PP search APIs (PP-API-02 to PP-API-05) keep returning this squad's rooms only |
| Booking a partner-platform room | **CP** | CP's order service quotes, books and cancels partner rooms through the PMS. The owner of the room collects the payment (see "Payment of a booking through the PMS"). CP captures and refunds nothing for these bookings. PP is not on this path |
| Booking a room of this squad from a partner platform | PP, as the owner | The PMS forwards the quote, the booking and the cancellation to PP. PP holds the reservation like any other booking (PP-BOOK-S02), the receptionist decides, and PP returns the decision to the PMS. PP stays authoritative for its reservations (PP SRS 2.6) |
| Customer-facing search, booking UI and reviews | CP | Unchanged for local rooms; CP marks partner rooms in its own UI |

```mermaid
flowchart LR
    PP["Provider Portal<br/>(this squad)"] -- "publishes shared rooms,<br/>asks for partner ratings" --> PMS[("Shared PMS<br/>Machine 5")]
    PMS -- "forwards quote, booking, cancellation<br/>of PP rooms" --> PP
    PP -- "quote with payment link, decision,<br/>refund outcome" --> PMS
    CP["Customer Portal<br/>(this squad)"] -- "reads partner rooms,<br/>books partner rooms" --> PMS
    PMS -- "asks for rating summaries<br/>and reviews" --> CP
    PSQ["Partner squads<br/>(Squad 10: CP + PP;<br/>Squad 4: PP only)"] <-- "same roles" --> PMS
```

## Payment of a booking through the PMS

Every booking through the PMS is `OWNER_COLLECTED`: the owner of the room sells the room and collects and refunds the money for it (PMS contract part 4, principle P1). `PmsPaymentMode` has this one value and is defined in the PMS contract, not in the `PaymentMode` of this contract. The requester never captures, holds or refunds the money of a room of another squad. PP therefore does **not** use `ESCROW` for these bookings, and `PARTNER_COLLECTED` no longer exists.

- **A partner customer books a room of this squad.** PP answers the quote with an HTTPS `paymentUrl` of its own payment page (PayPal in Squad 9), a `paymentSessionId` and a `cancellationPolicy`. The customer pays on that page. The requester sends the create with the same `paymentSessionId`. PP never trusts the customer's return: it asks PayPal whether the session was paid, then records the booking as `PENDING_APPROVAL`, and the receptionist decides. A payment that has no booking is refunded in full by PP (part 4, section 5). The quote holds no room; rooms are checked and held when the create reaches PP.
- **A CP customer books a room of the partner squad.** The customer pays on the partner owner's payment page. CP captures nothing and refunds nothing. The partner squad decides cancellations by its own `cancellationPolicy` and refunds. CP shows the outcome to the customer, including `funds.movement` `OWNER_REFUND`. The earlier rule that CP refunds its own capture no longer applies.
- **Cancellation.** For a room of another squad the requester always sends the cancellation and **the owner decides** by the `cancellationPolicy` of the quote, judged at `requestedAt`. PP refuses with `CANCELLATION_NOT_ALLOWED` or `BOOKING_ENDED`, or accepts and refunds.
- **Time limits.** The owner answers a quote, create or cancel within about 2 seconds. A create carries `deadlineAt` (`sentAt` plus 30 seconds); PP makes no first write after `deadlineAt` plus 5 seconds, or after the subscription ends.
- **Unknown results.** A create or cancel may end as `OUTCOME_UNKNOWN`. PP answers repeated requests with the stored result of the same `pmsBookingId`, and `BOOKING_NOT_FOUND` is final only with `details.keyClosed` `true`.

## Customer data that leaves the squad

When CP books a partner room, or when the PMS forwards a partner guest's booking to PP, only the squad-agreed customer fields cross the PMS: `fullName`, `email`, `phone`, `countryCode`, plus guest counts and dates. Membership, passport, birthday and card data never leave this squad (CP section 3: "only squad-agreed customer/order fields"). The PMS carries no Premium discount, so `discount` is always null in a PMS booking, and `paymentReference` is always null.

## Schema impact on the squad APIs

PP responses carry no partner rooms and no `origin` object. This squad contract defines no `Origin` type. Every shared listing names its owning squad in the `squadCode` of the envelope, and the PMS gives each room a stable `pmsListingId` in the `ListingAck`. Example of the acknowledgement that PP gets after it publishes a room (`type` `ListingAck`, from the PMS contract, part 3, section 6.1):

```json
{
  "messageId": "9d3a6f1c-4e8b-4b2d-9a7e-5c1f0b8d2e43",
  "correlationId": "1c6f8a3e-2b9d-4f7a-8e5c-3d0b9a6f2e17",
  "type": "ListingAck",
  "version": 1,
  "source": "PMS",
  "squadCode": "SQUAD-9",
  "sentAt": "2026-11-30T08:00:01Z",
  "status": "OK",
  "payload": {
    "roomId": "91c4e7a2-5b3d-4f8e-a1c6-7d2e9b4f0a53",
    "pmsListingId": "e2b7c4a9-1d6f-4e3b-8a5c-7f0d9b2e6a18",
    "listingVersion": 3,
    "state": "PUBLISHED"
  }
}
```

The envelope of the PMS topics extends section 8.2 of [00-conventions.md](../00-conventions.md): `source` also takes `PMS`, `squadCode` (pattern `^SQUAD-[0-9]+$`) is added, and `deadlineAt` appears on a create forwarded to the owner. The enumerations `FundsMovement` (`OWNER_REFUND`) and the outcome types (`CREATE_RESOLVED`, `CANCELLATION_REFUSED`) gain values for the PMS only; see [01-shared-types.md](../01-shared-types.md).

## Positions agreed with Squad 10

These points are written in the PMS contract and wait for Squad 10's confirmation there. This document keeps no separate copy of the schemas.

- **Room data:** the PMS keeps a copy of the shared rooms and answers searches itself. It forwards each booking of a shared room to the Provider Portal that owns the room, which confirms or rejects it.
- **Payment:** `OWNER_COLLECTED` for every booking, as above.
- **Ratings and reviews:** CP's Review Service is a source for the PMS, and PP asks the PMS for the summaries of its own providers (PMS-API-16).
- **Squad 4:** a third squad that joins the PMS with its Provider Portal only (France and Germany). Squad 4 confirmed its Provider Portal design on PR #16 of `pms-master`; Team 20 has not. It is always an owner and never a requester.

## Open items for the two-squad contract

- Squad 10's confirmation of parts 1 to 4, and Team 17's confirmation of part 5 (ratings).
- Return addresses and payment domains for Squad 10's test, demo and production environments (part 4, section 8).
