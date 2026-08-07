# Ore Reconciliation Dashboard — Report Build Spec

Canvas 1280 × 720, 16:9. Theme: `OreRecon_Dark.json` (*View → Themes → Browse for themes*).

Import the theme **first**. Every visual below assumes theme defaults are already applied, so the only formatting you set by hand is what's listed.

---

## Design decisions changed from the original brief

**1. The mine colour list didn't match the model.** Brucejack, Cadia, Detour Lake, Kainantu, Turquoise Ridge and Island Gold aren't in this report — the model has Rainy River and New Afton. Fixed assignment, used on every page without exception:

| Entity | Colour | Hex |
|---|---|---|
| Rainy River | Blue | `#59A5F5` |
| New Afton | Teal | `#3AC7B7` |
| Plan / target | Gold, dashed | `#F2B233` |
| Reserve model | Grey | `#9CA6B4` |
| Simulated (Layer B) | Purple | `#A46BE5` |

**2. Gold is never a data colour.** The brief used gold for titles, active nav, KPI icons, highlights, totals *and* as a series colour. Overloaded, it stops meaning anything. Rule: **gold marks attention — selection, plan/target reference, waterfall totals. Nothing else.** That's why neither mine is gold.

**3. The F-factor colour bands were wrong, and this one matters.** The brief coded `>1.10` as purple "overperformance". In reconciliation there is no such thing. A model that under-calls the orebody by 10% has failed exactly as badly as one that over-calls it by 10% — you've mis-sized equipment, mis-scheduled the mill, and misled the market. The bands must be **symmetric around 1.00**:

| Range | Meaning | Colour |
|---|---|---|
| 0.98 – 1.02 | Within tolerance | `#57C84D` green |
| 0.95–0.98 or 1.02–1.05 | Watch | `#E9C84F` yellow |
| 0.90–0.95 or 1.05–1.10 | Investigate | `#F4A261` orange |
| < 0.90 or > 1.10 | Material model failure | `#E45757` red |

Being asked "why is +12% red?" is a gift of a question. The answer — that reconciliation error is two-tailed — is exactly the thing that separates someone who has done this work from someone who has read about it.

**4. Red/green alone fails for ~8% of men.** Given mining's demographics your reviewer may well be colour-blind. Every red/green signal is paired with a second encoding: an arrow glyph (▲▼), a sign, or position. Never colour on its own.

**5. Dropped the mine map.** Two mines, both in Canada. A map would be decoration pretending to be analysis, and a sharp reviewer will read it as padding.

**6. Eight pages became six.** Guidance folds into the executive page; metallurgy folds into mine-to-mill. Six dense pages beat eight thin ones — especially since several pages would otherwise be showing four annual data points.

---

## Global furniture (build once, copy to every page)

**Header band** — rectangle, `#162534`, full width, height 56, at y=0.
- Title textbox, left x=24: `ORE RECONCILIATION` in Segoe UI Semibold 20 `#FFFFFF`, with `DASHBOARD` in `#F2B233`.
- Right side, x=980: card with `[Last Refresh]`, 10pt `#6D7682`.

**Footer band** — rectangle `#162534`, height 28, at y=692.
- Textbox 9pt `#6D7682`: *"Public disclosure only — NI 43-101 technical reports and quarterly releases. Layer B is simulated and labelled. Sources: Data Quality page."*

**Left nav** — rectangle `#162534`, width 150, y=56 to 692. Six blank buttons, height 40:
- Inactive: text `#9CA6B4`, no fill. Hover: fill `#252A31`. Active page: fill `#252A31`, left border 3px `#F2B233`, text `#FFFFFF`.
- Set *Action → Page navigation* on each.

**Integrity strip** — every page except Data Quality. Card with `[Model Integrity Status]`, full width, height 32, directly under the header, background `#252A31`, text 10pt.
- Conditional format the font colour: `#E45757` when it contains "WARNING", `#6D7682` otherwise.
- This is a deliberate feature, not debug output. It tells a reviewer the model knows when it's being misused — and it's the single most distinctive thing on the canvas.

**Standard slicer rail** — right edge, x=1150, width 120. `Dim_Mine[Mine]`, `Dim_Date[Year]`, `Dim_PeriodType[Period Type]`.
- On every page: *Filters pane → page level →* `Dim_Mine[Is Operation] = True` and `Actuals_KPI[Vintage] = "As first reported"`.
- Without those two, the Consolidated row and the restated rows leak into totals.

---

## Page 1 — Executive Summary

Six KPI cards across the top, y=140, each 180×110, gutter 16.

| # | Measure | Label | Note |
|---|---|---|---|
| 1 | `[Au Produced (oz)]` | GOLD PRODUCED | |
| 2 | `[Tonnes Milled (t)]` | TONNES MILLED | |
| 3 | `[Weighted Head Grade (g/t)]` | HEAD GRADE | tonnage-weighted |
| 4 | `[Weighted Recovery (%)]` | RECOVERY | metal-weighted |
| 5 | `[Plan Attainment Metal]` | PLAN ATTAINMENT | F-factor colour bands |
| 6 | `[Verification Rate]` | SOURCES VERIFIED | |

Card 5 carries the band colours above. Card 6 in `#F2B233` — it's the lineage claim, and it should catch the eye.

**Production trend** — line and clustered column, x=170 y=270, 620×250.
- Shared axis `Dim_Date[Year]`, column `[Au Produced (oz)]` by `Dim_Mine[Mine]` (stacked), line `[Plan Recovered (Matched Years)]` gold dashed 3px.
- Title: *"Gold production vs life-of-mine plan"*.

**Guidance vs actual** — clustered bar, x=810 y=270, 330×250.
- Axis `Guidance[Metric]`, values `[Guidance Low]`, `[Guidance High]`, `[Guidance Actual]`.
- Actual in `#59A5F5`; low/high in `#9CA6B4` at 60% transparency so the range reads as a band.
- Title: *"Guidance range vs outcome"*.

**Reconciliation summary table** — x=170 y=540, 970×140. Columns:
`Dim_Mine[Mine]` · `Dim_Date[Year]` · `[Tonnes Milled (t)]` · `[Weighted Head Grade (g/t)]` · `[Weighted Recovery (%)]` · `[Au Produced (oz)]` · `[Plan Attainment Metal]`
- Filter to `Dim_PeriodType[Period Type] = "Year"`.
- Conditional format the last column with the F-factor bands.

---

## Page 2 — Plan vs Actual

**Stage chain** — the mine-to-mill funnel. Clustered column, x=170 y=190, 480×260.
- Axis `Dim_Source[Source]` (already sorts by `Stage`), values `[Stage Tonnes]`.
- Data colours by category: Reserve Model `#9CA6B4`, LOM Plan `#F2B233`, Mill Receipt `#59A5F5`.
- Title: *"Tonnes by reconciliation stage"*. Subtitle textbox beneath, 9pt `#9CA6B4`: *"Reserve and plan sit at a mill-feed reference point — already diluted, with mining recovery applied."*

**Attainment matrix** — x=670 y=190, 470×260. Matrix visual.
- Rows `Dim_Date[Year]`, columns `Dim_Mine[Mine]`, values `[Plan Attainment Tonnes]`, `[Plan Attainment Grade]`, `[Plan Attainment Metal]`.
- Background colour by the F-factor bands.

**Grade: plan vs actual** — line chart, x=170 y=470, 480×200.
- Axis `Dim_Date[Year]`, lines `[Actual Grade (Annual)]` blue solid, `[Plan Grade (Matched Years)]` gold dashed.

**Reference-point note** — card with `[Reference Point Check]`, x=670 y=470, 470×90, `#E45757`.

**F3 note** — card with `[F3 Interpretation Note]`, x=670 y=570, 470×100, 9pt `#9CA6B4`.
- Do not skip this one. A reviewer who knows the field will look for F3 and its absence needs explaining. The measure explains that annual F3 is meaningless without disclosed reserve depletion — pre-empting the question is stronger than answering it.

---

## Page 3 — Variance Bridge ★

The page that carries a real finding. Give it room.

**Waterfall** — x=170 y=190, 700×340.
- Category: create a disconnected table for the bridge steps, or use the five measures on a waterfall with *Breakdown* empty and each step as a separate value. Simplest reliable route: a small calculated table
  ```dax
  Bridge_Steps =
  DATATABLE( "Step", STRING, "Order", INTEGER,
    { {"Plan", 1}, {"Tonnage", 2}, {"Grade", 3}, {"Recovery", 4}, {"Actual", 5} } )
  ```
  then a measure that switches on `SELECTEDVALUE(Bridge_Steps[Step])` returning the matching bridge measure. Sort `Step` by `Order`.
- Increase `#57C84D`, decrease `#E45757`, total `#F2B233`.
- Title: *"What moved gold production against plan"*.

**Bridge detail table** — x=890 y=190, 250×340. `[Bridge Base (oz)]`, `[Tonnage Effect (oz)]`, `[Grade Effect (oz)]`, `[Recovery Effect (oz)]`, `[Au Produced (Annual)]`, `[Bridge Residual (oz)]`.

**Commentary textbox** — x=170 y=550, 970×110, background `#252A31`, 11pt.

> Rainy River, FY2025. Plan called for 9,147 kt at 1.06 g/t and 91% recovery — 283,672 oz. Actual delivery was 9,232 kt at 1.05 g/t and 93% recovery — 290,236 oz.
> The 6,564 oz beat came from **metallurgical recovery (+6,233 oz)**, not from grade, which came in fractionally *below* plan (−2,701 oz). Throughput added +2,646 oz. Residual 386 oz (0.13%), which is rounding in the published grade and recovery plus gold-in-circuit timing.

Write it out. The number alone doesn't make the point; the sentence does.

**Method note**, 9pt `#6D7682`: *"Effects are additive only in this sequence — later variables held at plan while earlier ones move to actual. Reordering breaks closure."*

---

## Page 4 — Mine to Mill

**Throughput vs nameplate** — line and column, x=170 y=190, 620×230.
- Axis `Dim_Date[Year]`, column `[Tonnes Milled (t)]` by mine, line `[Mill Utilisation (%)]` on secondary axis, gold.
- If `[Mill Utilisation (%)]` isn't in the model yet, add:
  ```dax
  Mill Utilisation (%) =
  DIVIDE( AVERAGE( Actuals_KPI[Milled tpd] ), SELECTEDVALUE( Dim_Mine[Nameplate tpd] ) )
  ```

**Ore mined vs milled** — x=810 y=190, 330×230. `[Ore Mined (t)]`, `[Tonnes Milled (t)]`, `[Stockpile Movement (t)]`.
- Title: *"Stockpile balance"*. Note beneath: *"Residual never closes perfectly in a real operation."*

**Strip ratio** — column, x=170 y=440, 480×230. `Dim_Date[Year]` × `[Weighted Strip Ratio]`, Rainy River only.
- Note: *"Recomputed from tonnes, not averaged from the reported ratio."*

**Recovery vs head grade** — scatter, x=670 y=440, 470×230.
- X `[Weighted Head Grade (g/t)]`, Y `[Weighted Recovery (%)]`, details `Actuals_KPI[Period]`, legend `Dim_Mine[Mine]`.
- Add a trend line, white, and set `Dim_PeriodType[Period Type] = "Quarter"` so there are enough points to mean anything.

---

## Page 5 — Support Effect (SIMULATED)

**Watermark first.** Before any visual: a rectangle over the whole canvas body, no fill, 2px border `#A46BE5`, and a textbox top-right, 14pt `#A46BE5`, semibold: **SIMULATED DATA**. It must be impossible to screenshot a chart from this page without the label.

**Caption card** — `[Data Layer Caption]`, x=170 y=190, 970×40, `#A46BE5`.

**Grade–tonnage curves** — line, x=170 y=250, 620×260.
- Axis `LayerB_Simulated[Cut-off g/t]`, lines `[Sim Resource Tonnes (Mt)]` and `[Sim GC Tonnes (Mt)]`.
- Title: *"Grade–tonnage curve: smoothed 20×20×10 m model vs 5 m grade control"*.

**F1 vs cut-off** — line, x=810 y=250, 330×260.
- `[Sim F1 Tonnes]`, `[Sim F1 Grade]`, `[Sim F1 Metal]` against cut-off. Constant line at 1.00, white dashed.
- This chart is the argument: **F1 crosses 1.00 and flips sign as cut-off rises.** A single F1 quoted without its cut-off is close to meaningless, and this shows why.

**Comparison table** — x=170 y=530, 480×130. `[Published F1 Tonnes/Grade/Metal]` against `[Sim F1 Tonnes/Grade/Metal]` at 0.30 g/t.

**The callout** — x=670 y=530, 470×130, background `#252A31`, 11pt, gold heading:

> **Simulation reproduces a disclosed result.** Rainy River's 2025 technical report states the reserve model differs from grade control by **+4% tonnes, −3% grade, +1% metal** (S1.7, p.21). At a 0.30 g/t cut-off this independently generated model gives **+7% tonnes, −6% grade, metal within 1%** — same direction, same shape, no tuning toward the published figure.
> The 2018 feasibility study put a price on the same effect: LOM open-pit gold fell **391,000 oz** purely from modelling at 10 m blocks instead of 5 m.

---

## Page 6 — Data Quality & Lineage

No integrity strip here — this page *is* the integrity page.

**Cards**, y=140, 180×100: `[Sources Cited]`, `[Sources Verified]`, `[Verification Rate]`, `[Restatement Delta (oz)]`.

**Source register table** — x=170 y=270, 970×250.
- `Source_Register[Ref]` · `[Document]` · `[Table or Section]` · `[Page]` · `[Verified]` · `[URL]` (set *Data category → Web URL*).
- Conditional format `Verified`: `YES` green, `NOT READ` orange.
- Title: *"Every figure traces to a document, table and page"*.

**Restatement comparison** — x=170 y=540, 480×130.
- Rows `Actuals_KPI[Period Base]`, values `[Au Produced (as first reported)]`, `[Au Produced (restated)]`, `[Restatement Delta (oz)]`, `[Restatement Delta (%)]`.
- Remove the page-level `Vintage` filter **on this visual only** — this is the one place both vintages belong together.

**Known issues textbox** — x=670 y=540, 470×130, 10pt:

> **New Afton FY2022** — recomputing ounces from tonnes × grade × recovery gives 42,183 against 37,788 reported, an 11.6% gap where every other row is under 1%. The FY2022 milled rate of 9,105 tpd reads higher than Q4's 6,938 tpd, which cannot be right. Back-solving suggests ≈8,160 tpd. Flagged, not silently corrected.
> **Table 14-14, p.139** — the detailed reserve-vs-grade-control table. Headline figures captured from S1.7; underlying tonnes and grades not yet read.

Listing your own open defects is not a weakness. Every technical report has a limitations section, and a reviewer who finds a problem you already documented reads it as rigour.

---

## Build order

1. Import the theme.
2. Build global furniture on page 1, then duplicate the page five times and strip out the body.
3. Page 3 first — it's the one with a finding, and if the waterfall gives trouble you want to know early.
4. Pages 1, 2, 4, 6.
5. Page 5 last: the watermark treatment is fiddly and it's the page most likely to tempt scope creep.

## Before recording the walkthrough

- Every grade visual sliced to a single mine. A blended Rainy River / New Afton grade is arithmetically correct and physically meaningless.
- Every page carries the integrity strip and shows the clean-context message.
- No page shows a raw column where a measure exists.
- Tab order set on each page for keyboard navigation.
- Alt text on every visual.
