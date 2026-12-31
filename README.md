# Easy Prime

An independent, TallyPrime-inspired accounting, inventory and GST billing web app — in a single HTML file.
All data stays in your browser (localStorage). No server, no sign-up, no tracking.

**Live site:** https://easyprime-kerala.github.io/easy-prime-/

## What it does

- **Masters** — accounting groups, ledgers, stock groups, units of measure, godowns and stock items
- **Vouchers** — Contra, Payment, Receipt, Journal, Sales, Purchase, Credit Note, Debit Note (accounting or item invoices), plus Sales Order and Purchase Order
- **Create on the fly** — from an item invoice or a ledger line pick **＋ Create new item…** / **＋ Create new ledger…** to add the master without leaving the voucher
- **GST** — CGST/SGST for intra-state and IGST for inter-state parties, per-item tax rates, HSN/SAC, GSTIN
- **Inventory** — stock summary at weighted average cost, closing stock value feeding the P&L and Balance Sheet
- **Reports** — Balance Sheet, Profit & Loss A/c, Trial Balance, Day Book, Cash / Bank Book, Ledger Account Statement, Sales & Purchase Registers, Stock Summary, GST Summary (with tax-rate wise split), Outstanding Receivables & Payables with ageing, Cash Flow, Ratio Analysis, Order Books
- **Print** — clean tax invoice with amount in words and a printable layout for every report
- **Utilities** — Alter Hub (search and alter anything), Go To (Alt+G), Backup & Restore (.json), demo company with ready-made data
- **Multiple companies** — create as many as you like (Gateway → "+ New Company" or Masters → Companies); each keeps its own ledgers, items and vouchers
- **Custom voucher types** — create your own type (e.g. "Sales Return") on top of a standard type, with its own numbering prefix

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `F4` | Contra voucher |
| `F5` | Payment voucher |
| `F6` | Receipt voucher |
| `F7` | Journal voucher |
| `F8` | Sales voucher |
| `F9` | Purchase voucher |
| `Alt+F5` | Debit Note |
| `Alt+F6` | Credit Note |
| `Alt+G` | Go To (jump to any report, voucher, ledger or item) |
| `Ctrl+Enter` | Save the voucher form |
| `Esc` | Close a dialog / go back one screen |

## Data and privacy

Everything is stored in the browser's `localStorage` under the key `easyprime.v1`. Nothing is uploaded anywhere.
Clearing the browser's site data removes it, so use **Backup & Restore → Export Backup** to keep a `.json` copy.
The same file restores your companies on any other device or browser.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app — markup, styles and script in one file |
| `manifest.webmanifest`, `icon.svg` | Installable app metadata and icon |
| `robots.txt`, `sitemap.xml` | Search-engine files for the published site |
| `404.html` | Sends unknown paths back to the app |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Run locally

Open `index.html` in any modern browser. No build step, no dependencies.

## Deploy

The site is served by GitHub Pages from the `main` branch root — pushing to `main` publishes the change within a minute or two.
After deploying, hard-refresh the page (Ctrl+Shift+R) and check the build stamp at the bottom-right of the footer to confirm the new version is live.

## Notes

- Reports are computed from vouchers dated inside the company's financial year for the period shown; change the From/To dates in a report to widen the period.
- Opening balances must tally: total opening Debit should equal total opening Credit (e.g. set Capital A/c opening to match Opening Stock), otherwise the Balance Sheet shows a difference line.
- This is a bookkeeping aid, not a substitute for a qualified accountant for statutory filing.
