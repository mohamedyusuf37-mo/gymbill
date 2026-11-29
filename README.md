# GymBill — Gym Management System
*Ivory Editorial theme · v2.0*

A complete gym management app for one gym with **two roles**: an **Administrator/Staff** back office
and a **Member (subscriber)** portal. Everything lives in **one file**: `index.html`
(HTML + CSS + JavaScript, no frameworks, no build step, no server).

## Open it

Double-click `index.html`, or drag it into any modern browser (Chrome, Edge, Firefox, Safari).
That is the whole installation.

## Sign in (demo accounts)

| Role | Email | Password | Sees |
| --- | --- | --- | --- |
| Administrator | `admin@gymbill.app` | `gymbill123` | Everything: dashboard, members, plans, invoices, payments, reports, settings |
| Staff | `staff@gymbill.app` | `gymbill123` | Members, invoices, payments, reports (no settings, no deleting members) |
| Member | `amara.okafor@example.com` | `gymbill123` | Only her own membership, invoices, receipts, account |

The login page leads with three **one-click entry cards** — Administrator, Member, Staff — and a manual
form below them (the demo password is printed next to it). Type the email **exactly** as shown —
`you@gymbill.app` and other made-up addresses are not accounts. You can also email in as **any member
from the Members list** — every seeded member uses the same demo password.

> ⚠️ This is a **prototype**. Sign-in is a local demo: there is no server and no real authentication.
> Never type a password you use anywhere else. Data lives in *this browser only*.

## The look — "Ivory Editorial" (v2.0)

A quiet, editorial design language rather than a colourful SaaS template:

| Element | Choice |
| --- | --- |
| Surfaces | Warm ivory paper `#F4F0E7`; cards in off-white `#FFFDF8`; hairline `#E1D9C9` rules, **zero rounded corners** |
| Type | Serif display face (Iowan Old Style → Palatino → Georgia) for headings, money and names; clean system sans for UI text; monospace for invoice/member codes |
| Colour | Forest green `#1F4034` as the single strong brand colour; antique gold `#A8843F` for accents and rules; semantic green/ochre/russet only where they carry meaning |
| Details | A 36 px gold rule above every page title, letter-spaced uppercase labels, framed login cover with an inner hairline, restrained 4 px progress bars |
| Dark mode | "Ink & gold": near-black warm charcoal, gold as the accent, re-tuned chart colours — designed, not inverted |
| Print | The invoice prints as a letterpress-style document: no chrome, serif headings, thin rules |

Try the sun/moon button in the header (or press `T`) for the dark edition.

## What you can do

**Admin / staff**
- Dashboard: 6 key figures (active members, MRR, collected 30 days, outstanding, overdue, new members),
  a collected-vs-billed area chart, revenue by plan, outstanding by age, invoices needing attention,
  recent payments and activity.
- Members: search, filter by status/plan, sort, paginate, CSV export. Add a member and their
  **first invoice is created automatically**. Member page shows plan, balance, next billing date,
  invoices, payment history, pause/reactivate, delete.
- Plans: monthly / quarterly / annual cards with features, MRR contribution, archive & restore.
- Invoices: status is always **derived** (paid / partly paid / overdue / open), filters by status,
  detail sheet with print-to-PDF, record payment.
- Payments: ledger with method filter, void a payment (returns the amount to the invoice balance).
- Reports: 3/6/12-month range, revenue trend, aging, revenue by plan, collections by method, top balances.
- Settings: gym details, currency/locale/invoice prefix/payment terms/tax/late fee, team & roles,
  JSON backup & restore, CSV exports, reset demo data, delete all records.

**Member**
- Membership card (plan, price, member since, next payment, renewal countdown), balance banner,
  key figures, recent invoices, payment history, "Pay" (demo checkout), print receipts, account page.

**Everywhere**: light/dark theme (remembered), command palette (`Ctrl/⌘ + K`), keyboard shortcuts
(`T` theme, `?` shortcuts, `Esc` close), hash-routed URLs that hold filters/sort/page so views can be
bookmarked, responsive layout at ~360 / 768 / 1440 px, accessible dialogs with focus trapping, and
empty / no-results / error / saving / no-permission states.

## Your data

- Stored in `localStorage` under the key `gymbill:db`, first run seeds realistic demo data
  (42 members, 7 plans, ~9 months of invoices and payments, every status represented).
- **Back up**: Settings → Data → *Download backup (JSON)*.
- **Restore**: Settings → Data → *Restore from backup* (previews the counts, then asks to confirm).
- **Start over**: Settings → Data → *Reset demo data*.
- If the file is opened inside a sandboxed preview where browser storage is blocked, the app still
  works but says clearly that changes will not survive a reload.

## Self-tests

Open `#/__tests` (or click *self-tests* in the footer of Settings / on the login page).
25 checks cover money parsing, date maths, MRR, invoice status, outstanding, aging, sorting,
filtering, every schema, escaping and permissions. They never touch your stored data.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | The whole application, organised in labelled sections (CONFIG → UTILS → SCHEMAS → SERVICE → SEED → STORE → SESSION → UI → VIEWS → ROUTER → TESTS → APP) |
| `docs/APP.md` | Brief, routes, data model, formulas, decisions, changelog |
| `README.md` | This file |
| `screenshots/` | Reference screenshots of the finished screens |

## Before real use

This is Level 1 (prototype): demo sign-in, data in one browser. To use it with real people and money,
it needs (1) real authentication and a hosted database with access rules, (2) a real payment provider,
and (3) an audit of your local billing/tax requirements. See `docs/APP.md` → *Feedback and open questions*.
