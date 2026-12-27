# Car Dossier Template

Turn phone photos of service records, inspection reports, receipts and small parts into one versioned, source-backed Markdown dossier for a car.

- While the car is driven, the dossier answers maintenance, recall and warranty questions from documents instead of memory.
- When the car is sold, the same dossier becomes a buyer version: remove the private owner chapters, add current photos, export a PDF.

## Files

| File | Purpose |
| --- | --- |
| [`SKILL.md`](SKILL.md) | The workflow: intake, evidence-first rules, paper vs. digital cross-check, Part A / Part B split, versioning, buyer export and redaction checklist. |
| [`TEMPLATE.md`](TEMPLATE.md) | Blank dossier skeleton to copy for your own car. |
| [`EXAMPLE_DOSSIER.md`](EXAMPLE_DOSSIER.md) | Filled-in example with a fictional vehicle and synthetic entries. |

## How to use

1. Copy this folder into the skills directory your agent uses.
2. Copy `TEMPLATE.md` to a private folder as `car-dossier.md`.
3. Send photos of your car documents to the agent and ask it to follow `car-dossier-template`.
4. Before a sale, follow the buyer export and redaction checklist in `SKILL.md`.

Keep the VIN, the license plate and private contract numbers out of anything you share publicly.

When exporting a buyer PDF or ZIP, never bundle files from `private/`; share only the checked buyer export and any buyer-safe attachments you deliberately selected.

## License

MIT, see the [repository license](../../LICENSE).
