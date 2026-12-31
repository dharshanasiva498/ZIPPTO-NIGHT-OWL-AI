# Product requirements — ZIPPTO NIGHT OWL AI

## Purpose and audience
Build a responsive enterprise SaaS app for food-delivery operators and finance/operations managers to clean order datasets, understand late-night profitability, investigate operational issues and create management reports.

## Platform decision
Owner confirmed proceeding on the initialized managed Webdev stack: React, TypeScript, Tailwind, Express/tRPC, Drizzle and managed MySQL. This replaces the originally named FastAPI/Python and SQLite/PostgreSQL implementation details, while preserving the product capabilities. Use the provided secure account/session integration; do not roll a home-grown password or JWT system. Gemini credentials, if used, must be provided via project secrets, not source code or browser bundles.

## Core workflow
1. Open dashboard and choose clearly labelled sample data or import CSV, XLSX, JSON, or ZIP.
2. Validate and normalize input, report duplicate/test/missing rows, preserve separate negative refund records, and convert legacy UTC timestamps to IST.
3. Compute all metrics from the selected cleaned dataset. Show formulas/definitions beside answers, treat 00:00–03:59 IST as night and other hours as day, show weeks 1–16 when present, and include zero-order store-nights for cost analysis when relevant data is available.
4. Explore night/day, city, customer, delivery, refunds, contribution margin, free-delivery experiments, and all 12 business questions.
5. Use What-If scenarios as labeled estimates, AI chat/recommendations only when supported by actual metrics, and ML/anomaly results only when data/quality supports them. Never claim invented data/model accuracy.
6. Create downloadable CSV and cleaned-data exports; create spreadsheet/PDF output where implementable; keep analysis/report history clear about storage scope.

## Required business logic
- Launch reference: 2026-09-28 00:00 IST; night delivery launched in week 9.
- Delivered order denominator excludes duplicates, tests, and non-delivered orders. Refunds are separate negative records linked by order_id, not delivered orders.
- Business answers: cleaned delivered orders; net GMV by city/ranking; night share; day/night AOV; on-time percentages; contribution margin/order; worst city night margin; night repeat rate; day/night refunds; duplicate rows removed; raw UTC-row count; treatment/control night orders per assigned user and relative lift.
- Avoid guessing when required columns, costs, assignment, timing or experiment data are absent; surface “not available in this dataset” and the missing fields.

## Simulator and store-night cost requirements
- The What-If Simulator must let users adjust delivery fee, discount, rider cost, night-order volume, and fixed store operating cost per night. Recalculate revenue, contribution margin, and profit deltas immediately; show before/after values and an interactive comparison chart. Label every result as a simulation, disclose formulas and assumptions, and state whether the scenario improves or reduces profitability. Do not describe scenario responses as causal or forecast outcomes.
- Baseline simulator values must be derived only from available active-dataset evidence. Missing baseline inputs remain explicitly unavailable until the user supplies an assumption; never silently substitute zero or a fabricated metric.
- Zero-order store nights count toward fixed store-night operating costs. Accept a separate store-night roster with one row per scheduled store-night (`store_id`, `city`, IST-local `night_date`, and non-negative `fixed_operating_cost`), including nights with no orders. Order rows must identify `store_id` to attribute orders to roster entries. Validate duplicate/malformed roster rows, date/timezone, currency units, and unmatched orders; disclose all exclusions and missing fields.
- Keep per-order variable store costs distinct from rostered fixed store-night costs. Include rostered fixed costs once for every rostered night, including zero-order nights. Expose city and overall night contribution after fixed overhead only when matching evidence is complete; do not double count a cost component.

## Product/security
- Responsive enterprise dashboard with dark navy navigation, white work surfaces, blue accents, green/red status, readable density, keyboard-friendly controls and mobile navigation.
- Safe file size/type handling, avoid displaying raw secrets, clear errors, client-side validation, and backend-only Gemini access.
- Clearly distinguish sample/demo data, uploaded-data calculations, machine-learning estimates, and what-if simulations.
- No sample-data result may be presented as a real business fact.

## Acceptance
- App runs in managed Preview and has stable screen navigation.
- A user can switch demo/upload modes, import supported files, see cleaning results and computed metrics, inspect formulas, and export cleaned rows/reports without reloads losing current state.
- All 12 business question cards show the question, dynamically calculated answer or unavailable status, formula, explanation, and supporting evidence from the active dataset.
- Test the simulator, all 12 question outputs, zero-order roster costs, dashboard summaries, and downloaded reports with explicitly labeled fixture files through the real import path; compare exported and on-screen values to deterministic calculation results. Never present fixtures as business data.
- Calculation logic is deterministic and has regression tests. Build/typecheck and core route smoke checks pass.
- State clearly documents missing datasets/API keys, prediction sufficiency and storage limitations rather than overclaiming.
