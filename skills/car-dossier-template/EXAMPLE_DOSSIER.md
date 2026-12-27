> **Example Data Only:** This file uses a fictional vehicle and synthetic entries to demonstrate the dossier structure.

# Example Car Dossier: ExampleCar Compact Wagon 1.5 (2019)

| Field | Value |
| --- | --- |
| Master version | v2 |
| Last updated | 2024-10-05 |
| Owner | Example Owner [EXAMPLE] |
| Status | Private master. Part B must be removed before any buyer export. |

Units: metric by default (km, bar, L); adapt consistently to miles, psi, qt if needed.

Tags: `[UNVERIFIED]` not confirmed by a document · `[OPEN]` open item · `[GAP]` missing document or entry · `[PRIVATE — STRIP BEFORE SALE]` Part B.

---

# Part A: Buyer-Facing Chapters

## A1. Vehicle identification and basic data

| Item | Value | Source |
| --- | --- | --- |
| Make / model / variant | ExampleCar Compact Wagon 1.5 | S01 |
| Model year / first registration | 2019 / 2019-04-12 | S01 |
| VIN | WXX00000000000000 [EXAMPLE] | S01 |
| License plate | XX-EX-0000 [EXAMPLE] | S01 |
| Engine / transmission | 1.5 petrol, 96 kW, engine code EXA / 6-speed manual | S01 |
| Current mileage | 62,480 km on 2024-09-20 | S10 |
| Number of previous owners | 1 | S01 |

## A2. Factory equipment

| Code | Equipment | Installed | Source |
| --- | --- | --- | --- |
| EX-4B | Automatic climate control, two zones | Yes | S02 |
| EX-7P | Parking sensors, rear | Yes | S02 |
| EX-1S | Spare wheel | No (tire repair kit instead) | S02 |

## A3. Technical data and maintenance intervals

| Item | Value / interval | Source |
| --- | --- | --- |
| Service interval | 15,000 km or 12 months, whichever comes first | S03 |
| Timing belt | 150,000 km or 8 years | S03 |
| Brake fluid | Every 2 years | S03 |
| Engine oil specification | ExampleSpec 0W-20, 4.3 l | S03 |
| Tire pressure | Front 2.3 bar / rear 2.5 bar (full load: 2.5 / 2.9 bar) | S02 |

## A4. Service history

| # | Date | Mileage (km) | Service / work done | Paper booklet | Digital record | Paper vs. digital | Source |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 2020-04-08 | 14,920 | Inspection service, oil and oil filter | Yes | Yes | Match | S03, S04 |
| 2 | 2021-05-14 | 30,105 | Inspection service, oil, oil filter, pollen filter | Yes | Yes | Match | S03, S04 |
| 3 | 2022-06-02 | 44,870 | Inspection service, oil and oil filter, brake fluid | Yes | No | Paper only | S03, S04 |
| 4 | 2023-06-16 | 53,640 | Inspection service, oil, oil filter, air filter | Yes | Yes | Match | S03, S04 |
| 5 | 2024-06-21 | 61,300 | Inspection service, oil and oil filter, brake fluid | Yes | Yes | Match | S03, S04 |

Cross-check notes:

- Service 3 (2022-06-02) is stamped in the paper service booklet but missing from the digital service record. Both records are kept as they are, and the difference is listed as gap G1 until the workshop confirms whether the digital entry can be added.

## A5. Recalls and service campaigns

| Campaign | Description | Status | Date completed | Source |
| --- | --- | --- | --- | --- |
| EX-RC-07 [EXAMPLE] | Replace fuel line clip in the engine bay | Completed | 2021-05-14 | S06 |

## A6. Inspection reports

| Date | Mileage (km) | Result | Notes / advisories | Source |
| --- | --- | --- | --- | --- |
| 2022-04-25 | 43,510 | Passed | No defects noted | S05 |
| 2024-04-19 | 60,870 | Passed | Advisory: front brake pads worn to about 4 mm | S05 |

### A6.1. Accident and damage history

Record only what the sources show. Do not give an unverified "accident-free" guarantee: state what the sources show, or mark the entry `[UNVERIFIED]`. The absence of a damage record does not prove that the car had no accidents.

| Date | Description | Repair status | Source |
| --- | --- | --- | --- |
| 2022-04-25 and 2024-04-19 | The available inspection reports do not record any accident or damage history. Earlier accidents or damage cannot be ruled out from these documents. [UNVERIFIED] | [UNVERIFIED] | S05 |

## A7. Tires and wheels

| Set | Size | Brand / model | Tread depth | Mounted since | Source |
| --- | --- | --- | --- | --- | --- |
| Summer | 205/55 R16 | ExampleTire Road 5 | 5.5 mm on 2024-09-20 | 2024-04-02 | S07 |
| Winter | 205/55 R16 | ExampleTire Snow 3 | 6.0 mm on 2024-09-20 | Stored | S07 |

## A8. Consumables and small parts

| Item | Specification | Last replaced | Source |
| --- | --- | --- | --- |
| Engine oil | ExampleSpec 0W-20, 4.3 l | 2024-06-21 / 61,300 km | S04 |
| Vehicle battery | 12 V, 60 Ah, EFB | 2023-11-10 | S08 |
| Key fob battery | CR2016, confirmed from a photo of the old cell | 2024-02-03 | S09 |
| Wiper blades, front | 600 mm / 450 mm | 2023-10-28 | S08 |

## A9. Upcoming due dates

| Item | Due at (km) | Due by (date) | Basis | Source |
| --- | --- | --- | --- | --- |
| Next inspection service | 76,300 km | 2025-06-21 | 15,000 km or 12 months after service 5 | S03, S04 |
| Front brake pads | Check at next service | Not fixed | Advisory in inspection report 2024 | S05 |
| Next periodic inspection | Not applicable | 2026-04 | Every 2 years after 2024-04-19 | S05 |
| Timing belt | 150,000 km | 2027-04 | 150,000 km or 8 years from first registration | S03 |

## A10. Open items and gaps

| ID | Item | Type | Status | Source |
| --- | --- | --- | --- | --- |
| O1 | Front brake pads worn to about 4 mm; replacement expected at the next service | [OPEN] | Not replaced yet | S05 |
| G1 | Service 3 (2022-06-02) is in the paper booklet but missing in the digital service record | [GAP] | Workshop asked on 2024-10-05; answer pending | S03, S04 |
| G2 | Winter tires: purchase date and invoice not available (`[UNVERIFIED]`); brand and size confirmed from tire photos (`S07`). | [UNVERIFIED] | Receipt not found | S07 |

## A11. Source register (buyer-safe sources only)

| Source ID | Document | Date of document | Filed as |
| --- | --- | --- | --- |
| S01 | Registration certificate [EXAMPLE] | 2019-04-12 | sources/2019-04-12_registration.pdf |
| S02 | Vehicle data sticker and tire pressure label, photo [EXAMPLE] | 2024-09-20 | sources/2024-09-20_data-sticker.jpg |
| S03 | Paper service booklet, pages 2–4, photos [EXAMPLE] | 2024-06-21 | sources/2024-06-21_service-booklet_p2-4.jpg |
| S04 | Digital service record, printout [EXAMPLE] | 2024-09-20 | sources/2024-09-20_digital-service-record.pdf |
| S05 | Periodic inspection reports [EXAMPLE] | 2024-04-19 | sources/2024-04-19_inspection-report.pdf |
| S06 | Recall completion confirmation [EXAMPLE] | 2021-05-14 | sources/2021-05-14_recall-confirmation.pdf |
| S07 | Tire photos with tread gauge [EXAMPLE] | 2024-09-20 | sources/2024-09-20_tires.jpg |
| S08 | Parts receipts [EXAMPLE] | 2023-11-10 | sources/2023-11-10_parts-receipts.pdf |
| S09 | Photo of the old key fob battery [EXAMPLE] | 2024-02-03 | sources/2024-02-03_key-battery.jpg |
| S10 | Odometer photo showing 62,480 km [EXAMPLE] | 2024-09-20 | sources/2024-09-20_odometer.jpg |

## A12. Version changelog

| Version | Date | Changes | Caused by |
| --- | --- | --- | --- |
| v1 | 2024-09-22 | Initial dossier from registration certificate, paper service booklet, digital service record and inspection reports. Mileage of service 2 first read as 30,150 km. | S01, S03, S04, S05 |
| v2 | 2024-10-05 | Paper vs. digital cross-check added: service 3 marked "Paper only" and listed as gap G1. Mileage of service 2 corrected from 30,150 km to 30,105 km after re-reading the booklet photo. Key fob battery CR2016 added from photo. Open item O1 (front brake pads) added. Current mileage of 62,480 km on 2024-09-20 recorded from odometer photo. | S03, S05, S09, S10 |

---

# Part B: Private Owner Chapters [PRIVATE — STRIP BEFORE SALE]

> Remove this entire part, including B6, before exporting a buyer version.

## B1. Insurance and breakdown cover [PRIVATE — STRIP BEFORE SALE]

| Item | Value | Source |
| --- | --- | --- |
| Insurer | Example Insurance [EXAMPLE] | P01 |
| Policy number | EX-POL-000000 [EXAMPLE] | P01 |
| Cover type / deductible | Comprehensive, deductible 300 / 150 [EXAMPLE] | P01 |
| Breakdown cover | Example Mobility Club, membership EX-CLUB-0000 [EXAMPLE] | P02 |

## B2. Purchase contract and seller [PRIVATE — STRIP BEFORE SALE]

| Item | Value | Source |
| --- | --- | --- |
| Purchase date | 2022-02-18 | P03 |
| Seller | Example Dealer [EXAMPLE] | P03 |
| Purchase price | 00,000 [EXAMPLE] | P03 |
| Mileage at handover | 39,200 km | P03 |

## B3. Warranty and goodwill notes [PRIVATE — STRIP BEFORE SALE]

| Item | Value | Source |
| --- | --- | --- |
| Seller warranty | 12 months from 2022-02-18, ended 2023-02-18 [EXAMPLE] | P03 |
| Manufacturer warranty | Ended 2021-04-12 [EXAMPLE] | P04 |

## B4. Personal codes and accounts [PRIVATE — STRIP BEFORE SALE]

| Item | Value | Source |
| --- | --- | --- |
| Online account reference | EX-ACCOUNT-0000 [EXAMPLE], password stored elsewhere | Owner note |

## B5. Owner details, value and price notes [PRIVATE — STRIP BEFORE SALE]

| Item | Value | Source |
| --- | --- | --- |
| Owner name and address | Example Owner, Example Street 0, 00000 Exampletown [EXAMPLE] | Owner note |
| Market value estimate | Not estimated | Not applicable |

## B6. Private source register [PRIVATE — STRIP BEFORE SALE]

| Source ID | Document | Date of document | Filed as |
| --- | --- | --- | --- |
| P01 | Insurance policy [EXAMPLE] | 2024-01-02 | private/2024-01-02_insurance.pdf |
| P02 | Breakdown cover membership [EXAMPLE] | 2024-01-02 | private/2024-01-02_breakdown-cover.pdf |
| P03 | Purchase contract [EXAMPLE] | 2022-02-18 | private/2022-02-18_purchase-contract.pdf |
| P04 | Warranty terms [EXAMPLE] | 2019-04-12 | private/2019-04-12_warranty-terms.pdf |
