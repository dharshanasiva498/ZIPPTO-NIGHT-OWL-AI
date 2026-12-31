# Architecture and design — ZIPPTO NIGHT OWL AI

## Platform and structure
Use the initialized React 19 + TypeScript + Tailwind + Vite client, Express/tRPC server, Drizzle ORM and managed MySQL. Preserve the template's project authentication and session boundary; protected customer analysis must never rely on client-supplied roles. Use Recharts and Lucide for visualizations/icons. Client-side parsers and pure TypeScript analytics modules normalize uploaded files and compute deterministic metrics. Keep provider calls (Gemini) behind server routes and require `GEMINI_API_KEY` through protected project secrets. Keep sample rows visibly isolated from real uploaded data. Current request supports the managed platform stack, not FastAPI/Python or PostgreSQL/SQLite.

## Visual direction

### Core design principles
- **Movement:** Contemporary finance operations console: restrained editorial typography and precise data surfaces, not a generic marketing dashboard.
- **Core principles:** clarity over decoration; traceable numbers; night-shift identity; calm hierarchy for finance decisions.
- **Color philosophy:** Ink navy navigation gives an operational command-center anchor, cloud-white canvas preserves long-session comfort, sharp blue marks navigation/action, emerald signals positive performance, and warm red is reserved for risk.
- **Layout paradigm:** Fixed, narrow command rail at desktop; expanding, left-aligned work area with a clear page header and asymmetric insight panel; collapsible, horizontal nav on mobile. Prioritize a KPI strip above broad chart/table surfaces.
- **Signature elements:** A tiny owl/moon mark in the product rail; luminous blue “night window” timeline accent; consistently labeled demo/provenance pill beside dataset and charts.
- **Interaction:** Every button has an observable action or disabled explanation; chart tooltips reveal actual values; active nav preserves current analysis state; imports show progress and actionable validation.
- **Animation:** Short 120–180ms opacity/position transitions, subtle hover emphasis, no animated charts that obscure values, honor reduced-motion.
- **Typography:** Inter-like sans (system fallback) for navigation/body and a tightly tracked semibold display face for KPI numerals, consistent 12/14/16/22/30 hierarchy.
- **Brand essence:** “The margin cockpit for every shift.” For delivery finance and operations teams; precise, nocturnal, candid.
- **Voice:** Direct, calm, metric-specific. Example: “Night economics, without guesswork.” and “No experiment data? We’ll say so.”
- **Wordmark/logo:** Compact custom typographic Z + crescent/eye accent; use the provided Lucide moon/stars and avoid external placeholder imagery.
- **Signature brand color:** Clear cobalt blue, used sparingly for action and selected-state cues.

## Data flow
Local file selection → size/type checks → parse into row objects → alias normalization and UTC/IST conversion → duplicate/test/missing inspection → cleaned delivered orders plus separate refunds → analytics functions → UI charts/tables → CSV/print exports. Maintain field-presence evidence so unavailable metrics remain unavailable rather than fabricated. Demo data is only a clearly marked pre-seeded example. Backend AI, if configured, receives summarized computed context (never an unbounded raw file) and must be instructed not to invent figures.

Store-night roster intake is a separate, local browser file (`store_id`, city, IST-local night date, and fixed operating cost per scheduled night). Order rows must carry a matching store identifier. A pure cost reconciliation module validates one roster row per store-night, includes rostered zero-order nights exactly once, keeps fixed night overhead separate from per-order variable store cost, and reports unmatched/missing evidence instead of attributing costs by guess. Simulator baselines are derived from active cleaned data when available; editable user assumptions are distinct, and the pure scenario calculator returns explicit before/after revenue, contribution margin, and profit with formulas for the UI.

## Key modules
- `client/src/lib/analytics.ts`: data model, normalization, cleaning report, formulas and business questions.
- `client/src/lib/store-night-costs.ts`: roster validation and fixed-cost reconciliation across all scheduled store-nights, including zero-order nights.
- `client/src/lib/what-if.ts`: deterministic simulation calculations and evidence-aware scenario inputs.
- `client/src/pages/Home.tsx`: responsive app shell, upload/demo controls, navigation, overview and analytics views.
- `client/src/index.css`: brand palette, desktop/mobile shell, chart/card/table styles.
- `server/*`: existing managed OAuth/tRPC/health setup; optional Gemini server proxy.
- `requirements.md`: authoritative functional rules and acceptance criteria.

## Verification
Run formatter, `pnpm check`, unit tests on actual pure analytics functions using fixture rows, production build, health/API HTTP smoke tests and Preview screenshot(s). Use the provided isolated test mechanism for any managed-MySQL DDL or write tests.
