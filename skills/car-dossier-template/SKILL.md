---
name: car-dossier-template
description: Turn phone photos of service records, inspection reports, receipts and small parts into a versioned, source-backed Markdown car dossier. Every fact carries its source, unverified items are flagged, the paper service booklet is cross-checked against the digital service record, and private owner chapters stay separated from buyer-facing chapters so a clean buyer PDF can be exported at resale time.
version: 1.0.0
license: MIT
---

# Car Dossier Template

A workflow for keeping one structured Markdown dossier for a car, built from phone photos of its paperwork. While the car is driven, the dossier answers maintenance, recall and warranty questions quickly. When the car is sold, the same file becomes a buyer dossier that a buyer can check, because private chapters are kept apart from the start.

Files in this folder:

| File | Purpose |
| --- | --- |
| `SKILL.md` | This workflow and its rules. |
| `TEMPLATE.md` | Blank dossier skeleton to copy for your own car. |
| `EXAMPLE_DOSSIER.md` | A filled-in example with a fictional vehicle and synthetic entries. |

## 1. When to use

- The owner sends phone photos of service booklet pages, digital service records, inspection reports, workshop invoices, receipts, tire slips, parts or batteries.
- A new document changes a fact in the dossier (mileage, service, recall status, due date).
- The owner wants to prepare the car for sale and needs a buyer version of the dossier.

## 2. Setup

Keep the dossier in a private folder of the owner's choice, for example `<dossier-dir>/`:

```text
<dossier-dir>/
  car-dossier.md          # master dossier (private, all parts)
  sources/                # buyer-safe photos and documents, named by date and type
  private/                # private owner documents, never shared with a buyer
  exports/                # buyer versions, created only at sale time
```

Start from `TEMPLATE.md`. Never store the real dossier inside a folder that is shared or published.

## 3. Intake: from photo to filed source

1. Save each buyer-safe photo or document into `sources/` with a descriptive name, for example `sources/YYYY-MM-DD_service-booklet_page-03.jpg` or `sources/YYYY-MM-DD_inspection-report.pdf`. Save private documents, such as insurance policies, purchase contracts and warranty terms, into `private/`, for example `private/YYYY-MM-DD_insurance.pdf`. Never mix private documents into `sources/`. If a document contains both kinds of information, keep the original in `private/` and file only a redacted copy in `sources/`.
2. Read the document carefully. Transcribe numbers (dates, mileages, part numbers) digit by digit and re-read them against the image.
3. If a value is hard to read, do not guess. Record it with `[UNVERIFIED]` and ask the owner for a clearer photo if it matters.
4. Strip location metadata (EXIF GPS) from photos before they are copied anywhere outside the private folder.

## 4. Evidence-first rule

- **Every fact carries a source.** Use a source ID from the source register (for example `S03`) in the `Source` column of the table where the fact appears.
- **Unverified stays visible.** Anything that comes from memory, a verbal statement, a listing or a guess is tagged `[UNVERIFIED]` until a document confirms it.
- **Statements are not documents.** If the owner or a seller says something and no document shows it, write it as a statement and tag it `[UNVERIFIED]`.
- **Gaps and open items stay visible.** A missing service stamp, a lost receipt or a known defect is written into "Open Items & Gaps" instead of being smoothed over. An honest gap is more credible than a silent one.
- **Corrections are recorded.** If a later document corrects an earlier value, change the value, keep the old value in the changelog, and name the source of the correction.

## 5. Cross-check: paper service booklet vs. digital service record

Many cars have both a paper service booklet and a digital service record kept by the manufacturer or dealer network. They do not always agree.

1. List every service entry from the paper booklet and every entry from the digital record, each with its own source.
2. Match entries by date, mileage and service type.
3. For each service, record the result in the `Paper vs. digital` column:
   - `Match`: both records show the same service.
   - `Paper only`: in the paper booklet, missing in the digital record.
   - `Digital only`: in the digital record, missing in the paper booklet.
   - `Mismatch`: both show the service, but date, mileage or scope differ.
   - `Not checked`: one of the two records was not available.
4. Do not delete or "fix" an entry because the other record disagrees. Keep both, describe the difference, and add it to "Open Items & Gaps" if it cannot be resolved.
5. If a mismatch turns out to be a reading error (for example a misread mileage), correct it and note the correction in the changelog.

## 6. Structure: one master, two views

The master dossier has two parts.

**Part A: Buyer-Facing Chapters.** Facts a buyer may see and check:

- Vehicle identification and basic data
- Factory equipment
- Technical data and maintenance intervals
- Service history (with the paper vs. digital check)
- Recalls and service campaigns
- Inspection reports
- Accident and damage history
- Tires and wheels
- Consumables and small parts
- Upcoming due dates
- Open items and gaps
- Source register (buyer-safe sources only)
- Version changelog

**Part B: Private Owner Chapters.** Never shown to a buyer:

- Insurance and breakdown cover (policy numbers, premiums, contacts)
- Purchase contract and seller details
- Warranty and goodwill notes
- Personal codes, app logins, club or membership numbers
- Owner contact details and addresses
- Market value estimates and price notes

Rules:

- Put every new fact into the right part when it arrives, not later.
- If a buyer-facing chapter needs to mention a private document, refer to it only as "see private chapter", without its content.
- The source register in Part A lists only sources that a buyer may see. Private sources get their own register inside Part B.

## 7. Versioning and changelog

- Give every saved state a version number (`v1`, `v2`, ...) and a date.
- Keep the previous version as a file (for example `car-dossier_v1.md`) instead of overwriting it without a copy.
- Add a changelog entry for every new version: what was added, what was corrected, which source caused the change.
- Increase the version when facts change, not for pure formatting edits.

## 8. Buyer export at resale time

1. Copy the master dossier to `exports/buyer-dossier_v<X>.md`. Never edit the master for the export.
2. Remove all of **Part B: Private Owner Chapters**, including the private source register. Update the top metadata header (remove the `Owner` row and change `Status` to `Buyer export`).
3. Add a few current photos of the car if the owner provides them.
4. Run the redaction checklist below on the export.
5. Export the checked Markdown to PDF and give the PDF, not the Markdown master, to the buyer.

**Warning:** When sharing a buyer package (PDF or ZIP), never bundle linked original files from `private/`, either as embedded attachments or as separate files.

### Redaction and pre-export checklist

- [ ] All Part B chapters are removed.
- [ ] The `Owner` row is removed from the top metadata header, and `Status` is `Buyer export`.
- [ ] No insurance, breakdown cover, membership or contract numbers remain.
- [ ] No personal addresses, phone numbers, e-mail addresses or owner names remain (decide deliberately whether the VIN and plate stay in; many owners remove them from public listings and show them only to serious buyers).
- [ ] No third-party names remain, such as sellers, previous owners or private contacts. Workshop names on service stamps can stay if the owner agrees.
- [ ] No prices, market value estimates or negotiation notes remain.
- [ ] No personal codes, app logins, passwords or QR codes remain.
- [ ] Photos contain no people, house numbers, other license plates or location metadata.
- [ ] Open items, gaps and `[UNVERIFIED]` tags are still visible. Do not remove them to make the file look better.
- [ ] Search the export for the owner's name, address, policy numbers and the private source IDs, and confirm 0 hits.

## 9. Limits

- The dossier records what the documents show. It is not a technical inspection, a valuation or legal advice.
- Recall status should be confirmed with the manufacturer or an authorized workshop for the specific vehicle.
- Warranty and consumer rights depend on the contract and the country.

## Changelog

- **1.0.0 (2026-12-27):** Initial public release: evidence-first intake, paper vs. digital cross-check, Part A / Part B split, versioning rules, buyer export and redaction checklist, plus `TEMPLATE.md` and a synthetic `EXAMPLE_DOSSIER.md`.
