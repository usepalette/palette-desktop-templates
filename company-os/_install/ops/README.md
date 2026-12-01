---
type: index
owner: "[Owner] (CEO)"
status: draft
last_updated: YYYY-MM-DD
last_updated_by: "[Owner]"
edit_policy: owner-only
---

# Ops

Company operations: finance, investors, legal, admin, and company hiring.

> Sensitive folder (finance, investors, legal). `edit_policy: owner-only`, and access is intended to be founders-only. This file can't enforce that: only the permissions on where `ops/` is stored can.

---

## What's here

| For | Go to |
|---|---|
| Cap table, forecasts, financial model | `finance/` |
| Investor decks, update history, round terms, dataroom | `investors/` |
| Agreements, legal, office, day-to-day admin | `admin/` |
| Company hiring — job posts, pipeline | `hiring/` |

Each subfolder has its own `README.md` — start there.

---

## Access

Everything under `ops/` is founders-only. Treat this `edit_policy` field as a soft reminder, not a lock. Anyone who can open the workspace can read `ops/`, so if people other than the founders can open it, keep `ops/` somewhere only the founders can open. Don't surface ops details in other spaces or external drafts unless explicitly asked.

---

## What lives elsewhere

- **How to work with a teammate** (profiles, preferences) → root `people/`
- **GTM hiring** (roles GTM is filling, candidate pipeline for GTM roles) → `gtm/`; **company-wide hiring** (job posts across the company) → `ops/hiring/`
- **Product roadmap and specs** → `product/`
- **Engineering decisions** → `engineering/`
