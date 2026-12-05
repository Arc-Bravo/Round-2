# Zero Leak Budget Audit Radar

A single-file web app for the Prompt & Build Round 2 expense-audit challenge. The title decodes the brief's jumbled letters as **ZERO LEAK BUDGET AUDIT RADAR**.

## Run it

Open `index.html` in a current desktop or mobile browser. No installation, account, server, or network connection is required. The demo ledger and later changes are saved in that browser on that device.

Use **Reset demo** to restore the sample data. This erases the saved changes for this app in the current browser.

## What it does

- Records a transaction reference, date, merchant or purpose, category, and exact amount.
- Checks reference IDs without regard to letter case. A reused ID on another date is marked as a date mismatch; a reused ID on the same date is marked as a duplicate.
- Holds claims that exceed their category budget in the Disputed / Review vault.
- Keeps held and rejected claims out of approved spend. Pending claims also leave the balance untouched until approved.
- Rechecks the rules when a pending claim is approved. Reviewers must add a note to approve an exception or reject a held claim. A category over-limit claim cannot be approved until the cap allows it.
- Shows category spend, remaining limits, approved totals, open review amounts, and the overall remaining budget.
- Adds a gentle radar sweep, pulsing live indicator, card entrance motion, and animated total changes. Interface motion is reduced when the device requests reduced motion.
- Imports transaction CSVs, downloads a CSV template, and exports the ledger including status and review notes.

## CSV format

The header row must contain `reference_id,date,description,category,amount`. Dates use `YYYY-MM-DD`; amounts are in rupees. The app accepts quoted CSV values and commas inside quoted descriptions. An unconfigured category imported from CSV is given a starter limit of ₹10,000; change it by adding that same category name with a different limit.

## Sample data

The initial ledger includes four approved claims, a same-reference/different-date case, and a category-limit breach. These make the audit and quarantine flows visible immediately. Sample budgets are editable examples, not values from the brief.

## Implementation notes

All interface, style, deterministic audit rules, CSV handling, and browser storage live in `index.html`. The prototype runs locally and stores data in browser `localStorage`; it does not upload or share transactions.

For the challenge submission, the brief separately asks for a public GitHub repository link and one screen-recorded MP4 showing code and the working app, uploaded to the assigned Drive folder before 4:00 p.m. Those are external submission steps; this saved project is ready to review and upload.
