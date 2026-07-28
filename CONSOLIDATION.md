# This build has been consolidated into `xsite-crm-app`

Two Xsite CRM implementations existed:

- **This repo (`xsite-crm`)** — a single self-contained bundle ("Accounts
  Ledger" edition) using a custom template engine. Fast to demo, but
  **in-memory only**: no persistence, and a cosmetic login (shared password).
- **`bluebird0108/xsite-crm-app`** — a modular vanilla-JS SPA backed by
  **Supabase** (real Postgres, Auth, row-level security, RPCs), with CSV export
  and Ejari/DLD contract printing.

To have **one app with all the features**, the unique sections of this build
have been ported into `xsite-crm-app` (the stronger, persistent base):

| Ported feature | Now in `xsite-crm-app` |
|---|---|
| Contacts directory (Buyer/Seller/Tenant/Landlord) | ✅ new Contacts section, auto-synced from contracts |
| Ejari registration status (registered/pending) | ✅ toggle on contracts + dashboard alert |
| Cash-in-hand / bank movements | ✅ new Cash & Bank section with live totals |
| Staff birthdays | ✅ field + dashboard birthday alerts |
| Daily-control dashboard + activity feed | ✅ today's KPIs, dept progress, activity feed |
| Global dashboard search | ✅ across contacts, contracts, and deals |

Everything else in this build (transactions register, agent ledgers, invoices &
receipts, cash position, contract expiry alerts, staff directory, requests) was
already present in `xsite-crm-app`.

➡️ **Active, consolidated app:** `bluebird0108/xsite-crm-app`
(branch `claude/feature-comparison-tzepcs`). See its `FEATURE-COMPARISON.md`
for the full breakdown and `supabase/` for the migration that backs the new
features.

This `index.html` is kept as-is for reference.
