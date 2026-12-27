# Car Dossier: <MAKE MODEL VARIANT (MODEL YEAR)>

| Field | Value |
| --- | --- |
| Master version | v<N> |
| Last updated | <YYYY-MM-DD> |
| Owner | <OWNER, PRIVATE> |
| Status | Private master. Part B must be removed before any buyer export. |

Units: metric by default (km, bar, L); adapt consistently to miles, psi, qt if needed.

Tags used in this dossier:

- `[UNVERIFIED]`: not confirmed by a document (memory, statement, listing or unclear photo).
- `[OPEN]`: known open item or unresolved difference.
- `[GAP]`: a document or entry that is missing.
- `[PRIVATE — STRIP BEFORE SALE]`: belongs to Part B and must not reach a buyer.

---

# Part A: Buyer-Facing Chapters

## A1. Vehicle identification and basic data

| Item | Value | Source |
| --- | --- | --- |
| Make / model / variant | <MAKE MODEL VARIANT> | <S..> |
| Model year / first registration | <YYYY> / <YYYY-MM-DD> | <S..> |
| VIN | <VIN> | <S..> |
| License plate | <PLATE> | <S..> |
| Engine / transmission | <ENGINE CODE, POWER, FUEL> / <TRANSMISSION> | <S..> |
| Current mileage | <KM> km on <YYYY-MM-DD> | <S..> |
| Number of previous owners | <N> | <S..> |

## A2. Factory equipment

Equipment as documented, for example from the vehicle data sticker or the order sheet. Include what is **not** installed if the source shows it.

| Code | Equipment | Installed | Source |
| --- | --- | --- | --- |
| <CODE> | <EQUIPMENT> | Yes / No | <S..> |

## A3. Technical data and maintenance intervals

| Item | Value / interval | Source |
| --- | --- | --- |
| Service interval | <KM AND/OR TIME> | <S..> |
| Timing belt / chain | <INTERVAL OR "CHAIN, NO INTERVAL"> | <S..> |
| Brake fluid | <INTERVAL> | <S..> |
| Engine oil specification | <SPECIFICATION> | <S..> |
| Tire sizes (permitted) | <SIZES> | <S..> |
| Tire pressure | <FRONT / REAR, LOAD CONDITIONS> | <S..> |

## A4. Service history

| # | Date | Mileage (km) | Service / work done | Paper booklet | Digital record | Paper vs. digital | Source |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | <YYYY-MM-DD> | <KM> | <WORK> | Yes / No | Yes / No | Match / Paper only / Digital only / Mismatch / Not checked | <S..> |

Cross-check notes:

- <Describe every "Paper only", "Digital only" or "Mismatch" entry and how it was handled.>

## A5. Recalls and service campaigns

| Campaign | Description | Status | Date completed | Source |
| --- | --- | --- | --- | --- |
| <CAMPAIGN ID> | <DESCRIPTION> | Completed / Open / Not applicable / [UNVERIFIED] | <YYYY-MM-DD> | <S..> |

## A6. Inspection reports

| Date | Mileage (km) | Result | Notes / advisories | Source |
| --- | --- | --- | --- | --- |
| <YYYY-MM-DD> | <KM> | <PASSED / FAILED> | <NOTES> | <S..> |

### A6.1. Accident and damage history

Record only what the sources show. Do not give an unverified "accident-free" guarantee: state what the sources show, or mark the entry `[UNVERIFIED]`. The absence of a damage record does not prove that the car had no accidents.

| Date | Description | Repair status | Source |
| --- | --- | --- | --- |
| <YYYY-MM-DD / Unknown> | <ACCIDENT OR DAMAGE, OR WHAT THE AVAILABLE SOURCES SHOW> | <REPAIRED ON YYYY-MM-DD / NOT REPAIRED / [UNVERIFIED]> | <S..> |

## A7. Tires and wheels

| Set | Size | Brand / model | Tread depth | Mounted since | Source |
| --- | --- | --- | --- | --- | --- |
| Summer / Winter / All-season | <SIZE> | <BRAND MODEL> | <MM> on <YYYY-MM-DD> | <YYYY-MM-DD> | <S..> |

## A8. Consumables and small parts

| Item | Specification | Last replaced | Source |
| --- | --- | --- | --- |
| Engine oil | <SPECIFICATION, AMOUNT> | <YYYY-MM-DD / KM> | <S..> |
| Vehicle battery | <TYPE, CAPACITY> | <YYYY-MM-DD> | <S..> |
| Key / remote battery | <CELL TYPE> | <YYYY-MM-DD> | <S..> |
| Wiper blades | <SIZES> | <YYYY-MM-DD> | <S..> |
| Bulbs | <TYPES> | <YYYY-MM-DD> | <S..> |

## A9. Upcoming due dates

| Item | Due at (km) | Due by (date) | Basis | Source |
| --- | --- | --- | --- | --- |
| <NEXT SERVICE / INSPECTION / BELT / FLUID> | <KM> | <YYYY-MM-DD> | <INTERVAL RULE> | <S..> |

## A10. Open items and gaps

| ID | Item | Type | Status | Source |
| --- | --- | --- | --- | --- |
| O1 | <OPEN ITEM OR KNOWN DEFECT> | [OPEN] | <NOT REPAIRED / PLANNED / RESOLVED ON YYYY-MM-DD> | <S..> |
| G1 | <MISSING DOCUMENT OR ENTRY> | [GAP] | <WHAT WOULD CLOSE IT> | <S..> |

## A11. Source register (buyer-safe sources only)

| Source ID | Document | Date of document | Filed as |
| --- | --- | --- | --- |
| S01 | <E.G. REGISTRATION CERTIFICATE> | <YYYY-MM-DD> | sources/<YYYY-MM-DD>_registration.pdf |
| S02 | <E.G. PAPER SERVICE BOOKLET, PAGE ..> | <YYYY-MM-DD> | sources/<YYYY-MM-DD>_service-booklet_page-<N>.jpg |
| S03 | <E.G. DIGITAL SERVICE RECORD> | <YYYY-MM-DD> | sources/<YYYY-MM-DD>_digital-service-record.pdf |

## A12. Version changelog

| Version | Date | Changes | Caused by |
| --- | --- | --- | --- |
| v1 | <YYYY-MM-DD> | <INITIAL DOSSIER FROM ...> | <S..> |
| v2 | <YYYY-MM-DD> | <ADDED / CORRECTED ...; OLD VALUE: ...> | <S..> |

---

# Part B: Private Owner Chapters [PRIVATE — STRIP BEFORE SALE]

> Remove this entire part, including B6, before exporting a buyer version.

## B1. Insurance and breakdown cover [PRIVATE — STRIP BEFORE SALE]

| Item | Value | Source |
| --- | --- | --- |
| Insurer | <INSURER> | <P..> |
| Policy number | <POLICY NUMBER> | <P..> |
| Cover type / deductible | <COVER> / <AMOUNT> | <P..> |
| Breakdown cover / club | <PROVIDER, MEMBERSHIP NUMBER> | <P..> |
| Workshop binding or other conditions | <CONDITIONS> | <P..> |

## B2. Purchase contract and seller [PRIVATE — STRIP BEFORE SALE]

| Item | Value | Source |
| --- | --- | --- |
| Purchase date | <YYYY-MM-DD> | <P..> |
| Seller | <SELLER NAME, ADDRESS> | <P..> |
| Purchase price | <AMOUNT> | <P..> |
| Mileage at handover | <KM> | <P..> |
| Agreed conditions | <CONDITIONS> | <P..> |

## B3. Warranty and goodwill notes [PRIVATE — STRIP BEFORE SALE]

| Item | Value | Source |
| --- | --- | --- |
| Seller warranty | <TERMS, END DATE> | <P..> |
| Manufacturer warranty | <TERMS, END DATE> | <P..> |
| Extended warranty | <PROVIDER, TERMS, END DATE> | <P..> |
| Goodwill history | <REQUESTS, OUTCOMES> | <P..> |

## B4. Personal codes and accounts [PRIVATE — STRIP BEFORE SALE]

| Item | Value | Source |
| --- | --- | --- |
| App / online account references | <REFERENCE, NEVER THE PASSWORD> | <P..> |
| Radio / navigation codes | <CODE> | <P..> |
| Key codes | <CODE> | <P..> |

## B5. Owner details, value and price notes [PRIVATE — STRIP BEFORE SALE]

| Item | Value | Source |
| --- | --- | --- |
| Owner name and address | <NAME, ADDRESS> | <P..> |
| Market value estimate | <AMOUNT ON YYYY-MM-DD, METHOD> | <P..> |
| Price notes for a later sale | <NOTES> | <P..> |

## B6. Private source register [PRIVATE — STRIP BEFORE SALE]

| Source ID | Document | Date of document | Filed as |
| --- | --- | --- | --- |
| P01 | <E.G. INSURANCE POLICY> | <YYYY-MM-DD> | private/<YYYY-MM-DD>_insurance.pdf |
| P02 | <E.G. PURCHASE CONTRACT> | <YYYY-MM-DD> | private/<YYYY-MM-DD>_purchase-contract.pdf |
