# Build notes — Ore Reconciliation Dashboard

This report was built programmatically against `REPORT_BUILD_SPEC.md` using
[pbi-cli](https://github.com/MinaSaad1/pbi-cli)'s PBIR backend (pages, visuals,
bindings, conditional formatting and filters were created through the tool's
tested read/write functions; JSON was validated after every page).

## What's done

- Theme `OreRecon_Dark.json` imported and applied as the report's custom theme.
- All 6 pages built: Executive Summary, Plan vs Actual, Variance Bridge,
  Mine to Mill, Support Effect (simulated, watermarked), Data Quality & Lineage.
- Global furniture (header, footer, left nav, integrity strip, slicer rail)
  replicated on every page per the spec.
- `Bridge_Steps` calculated table + `Bridge Step Value` switch measure added
  to the semantic model for the page 3 waterfall.
- Symmetric F-factor colour-band measures added (`Plan Attainment Tonnes/Grade/Metal
  Color`, `Integrity Strip Color`) and wired up via measure-driven conditional
  formatting, matching the spec's non-gold, colour-blind-safe rules.
- Page-level filters (`Dim_Mine[Is Operation] = TRUE`, `Actuals_KPI[Vintage] =
  "As first reported"`) applied on every page.
- All 140 visual field bindings were validated against the TMDL model (no typos).
- `pbi report validate` passes: 149/149 JSON files valid.

## Needs a quick pass in Power BI Desktop

A few things are inherently Desktop-UI operations that raw PBIR editing can't
express reliably, or are worth eyeballing once the file is open:

1. **Nav button page navigation** (`nav_btn_1..6` on every page) — the
   navigation target is written via `visualLinkTarget`, which is my best
   reconstruction of the schema. Click each button once in Desktop's Action
   pane to confirm it points at the right page; re-set if not.
2. **Waterfall "total" bars** (Variance Bridge page) — Category/Y are bound
   correctly, but marking "Plan" and "Actual" as total columns (grey/gold, not
   increase/decrease) is a Format pane toggle in Desktop, not something raw
   JSON can safely express. Set it once and it'll stick.
3. **Data Quality → Restatement comparison table** — the spec asks for the
   page-level Vintage filter to be removed for this one visual only. Desktop
   doesn't expose a reliable JSON-level "exempt this visual from a page
   filter" — set it via the Filters pane's visual-scope option once.
4. **Guidance vs actual chart** (Executive Summary) — if `Guidance` only has
   `Consolidated`-level rows in the source data, the page-level
   `Is Operation = TRUE` filter will empty this chart. Check it renders; if
   it's blank, either add Consolidated-level Guidance rows or scope the Mine
   filter to visual-level everywhere except this chart.
5. Cosmetic polish (exact font-weight, corner radius, icon glyphs on nav
   buttons) — built from the theme + spec but not click-tested in Desktop, so
   worth a once-over against the spec's furniture description.
