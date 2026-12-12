# Pattern 08 — Field Inspection & Sealed Evidence (Real Estate)

**Domain:** Real Estate — property inspection, condition documentation, transaction support
**Capabilities:** Power Platform · data patterns (evidence integrity) · Copilot assistance
**Pairs with:** [Pattern 03 — Reliable ERP Integration](03-reliable-erp-integration-logic-apps.md) ·
[Governance Pack](../governance/README.md)

---

## Business problem

Property condition is money: it decides prices, deposits, claims, and disputes.
Yet the record of a property's condition is usually a folder of phone photos,
a PDF form, and someone's memory — assembled after the fact, impossible to
verify, and worthless the first time two parties remember the same room
differently. Inspectors, property managers, landlords, and agents all produce
this evidence; almost none of them can prove when a photo was taken, that it
was not altered, or that both parties agreed to the same record at handover.

## When to use it

- Move-in / move-out documentation, periodic inspections, pre-listing condition
  reports, or claims evidence where two parties' interests diverge.
- A practice or portfolio that repeats inspections at volume and needs one
  standard: same rooms, same checks, same evidence discipline, every time.
- Any setting where "the photo was like that when we got there" has already
  cost somebody money.

**When not to use it:** as a substitute for licensed inspection judgment. The
pattern disciplines the *record*; the inspector's professional assessment
remains the inspector's.

## Architecture

A guided Power Platform capture flow on the inspector's phone is the front
door; the evidence discipline behind it is the product.

```mermaid
flowchart TB
    INSP["Inspector / manager<br/>mobile capture app"] --> GUIDE["Guided inspection<br/>rooms · checks · photos"]
    GUIDE --> SEAL["Seal at capture<br/>timestamp + SHA-256 hash"]
    SEAL --> STORE[("Evidence store<br/>hash-verified, versioned")]
    STORE --> REPORT["Report generation<br/>condition record per property"]
    REPORT --> SIGN{{"BOTH PARTIES CONFIRM<br/>name + timestamp"}}
    SIGN --> RECORD["Verified record<br/>move-in / move-out pair"]
    RECORD --> HIST["Property health history<br/>every inspection, one timeline"]
    STORE --> VERIFY["Verify seal<br/>tamper check, any time"]
    classDef core fill:#101C32,color:#FFFFFF,stroke:#3478F6
    classDef store fill:#F3F5F8,color:#101C32,stroke:#C0C6CE
    class GUIDE,SEAL,REPORT core
    class STORE,HIST store
```

Design decisions:

- **Sealed at capture, not at filing.** Each photo and note is timestamped and
  hashed (SHA-256) at the moment of capture. Any later alteration — crop,
  re-save, replacement — breaks the hash and is detectable on verification.
  The seal is an *integrity* proof: it proves the record was not changed after
  capture. It is not, and is never represented as, a legal certification.
- **Structured before free-form.** Rooms and standard checks come first, so
  records are comparable across properties and across time; free notes attach
  to structured findings, not instead of them.
- **Two-party confirmation.** The verified record closes when both parties
  (inspector/owner and tenant/buyer) confirm it with name and timestamp —
  the same record, agreed once, instead of two versions argued later.
- **History is the asset.** Sealed inspections accumulate into a property
  health history: condition over time, recurring findings, repairs between
  inspections. A single inspection is a document; the history is intelligence.
- **Offline-first capture.** Properties do not guarantee connectivity; capture
  works offline and seals locally, syncing when a connection returns.

## Workflow

1. **Open the property record** (or create it): address, parties, inspection type.
2. **Guided capture**, room by room: standard checks, condition ratings, photos,
   notes — each item sealed at capture.
3. **Exceptions flagged in the field**: damage, safety items, and access problems
   are marked during capture, while they can still be re-photographed.
4. **Report generated** from the structured record — no re-typing, no photo hunting.
5. **Both parties confirm** the record (in person on one device, or by signed
   share link where the parties are remote — the connected confirmation is a
   backend-phase capability and is labeled as such wherever it is offered).
6. **Record joins the property's history**; move-in and move-out records pair
   automatically for comparison at handover.

## Components

- Power Apps mobile capture (canvas app), offline-capable, photo capture with
  on-capture hashing.
- Dataverse or SharePoint evidence store with hash verification and versioning.
- Report generation (PDF) from the structured record.
- Optional: Copilot assistance for narrative summaries of findings — drafted
  from the structured record, reviewed by the inspector before issue, never
  a substitute for the findings themselves.

## Governance & security notes

- Evidence access is role-based and per-property; tenants and buyers see their
  own records, not the portfolio.
- Hash verification is available to any party to the record — verification that
  only the record-keeper can run is not verification.
- Retention follows the client's legal requirements for transaction records;
  sealed records are never edited — corrections are new, linked entries.
- Personal data in photos (occupants, documents in frame) is handled under the
  client's privacy policy; capture guidance covers it in the field checklist.

## What it delivers for a client

Disputes end at the record instead of starting there: both parties confirmed
the same sealed evidence at handover. Inspection practices get a consistent,
professional product whose reports carry proof, not just pictures. And the
portfolio owner accumulates the asset nobody else in their market has — a
verified condition history for every property they touch.
