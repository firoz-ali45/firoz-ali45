# Multi-Branch F&B Operations System — Sanitized Case Study

> **For recruiters, GMs and operations leaders:** this repository shows *how I think*, not company data. Every name, branch and amount here is demo data. The live system, its URL and all real figures are intentionally excluded.

## The problem I was asked to solve
An 8-branch cafe group ran purchasing, receiving and sales reporting across disconnected tools. Supplier invoices could be chased for payment before receiving proof existed; branch performance was visible too late to act the same day; discount and void leakage hid inside totals.

## What I designed, specified and validated
- **Invoice control flow:** warehouse goods-receipt (GRN) → POS purchase entry → automated operational sheets → invoice register → payment decision board (PAY / HOLD / PROOF MISSING).
- **Three-way proof gate:** no supplier payment is released without invoice + receiving evidence + entry match. Missing proof is a visible state, not a memory task.
- **Sales command view:** branch, channel (cashier vs delivery), discount, voids, daypart and product mix in one daily view, with a plain-language business brief on top.
- **Menu economics:** product + modifier cost attribution (price sits on the main product, recipe cost on modifier options), so margin per cup is real, not zero.
- **Decision loop:** every recommendation carries a success number and is re-checked next report — did discount fall, did the test product sell, stop or scale?

## My exact role — read this before judging the code
I am a **Digital Operations & Systems Specialist**, not a hand-coding developer. I mapped the as-is flows with warehouse, branch and finance stakeholders, wrote functional requirements, SOPs and entry checklists, defined controls and acceptance tests, and validate every change against live operations. Implementation was built with AI-assisted development tools under my specification and testing. That division is stated openly because the skill on display is operations design, data logic and control thinking.

## Skills this evidences
| Skill | Evidence in this repo |
|---|---|
| Process mapping | `docs/process-map.md` — GRN-to-payment and sales-reporting flows |
| Internal controls | `docs/controls-matrix.md` — proof gate, discount authority, void review |
| Business analysis | `docs/decision-log.md` — problem → options → decision → success number |
| Data modelling | `demo-data/` — invoice, branch-day and product-cost demo schemas |
| Menu engineering | `docs/menu-economics.md` — modifier-cost attribution logic |
| Stakeholder communication | Plain-language brief format: verdict + number + source + next action |

## Demo data
`demo-data/invoices.csv`, `branch_daily.csv`, `product_costs.csv` — fully synthetic. Open `index.html` for a static demo dashboard built only from this data.

## Confidentiality
No live URL, supplier names, branch names, staff names, balances or sales figures appear anywhere in this repository. Scale is described, figures are not.
