# <Project> - Decisions

Why each decision was made (intake answers, fix-on-create results, recolor log). Newest first.
Token, property and breaking changes, deprecations and trade-offs get a numbered decision record: format and when to write one in `Workflow_References/governance/decision-record.md`.

## 2026-12-15: Source = PM pages, not Forms Management (Abdul)
The Forms Management pages do not follow the MEM design system. The source of truth is every PM page in the left sidebar (SyntroTheme + `_PmStyles` + staging). Structure, names, Dark first and the recipe stay; values are replaced table by table with Abdul's approval. FM differences become developer findings.

## 2026-12-15: Icons = Remix Icon (Abdul, 12:57)
The PM pages use Remix Icon most (plus a few Line Awesome and Font Awesome). The DS icon set is Remix Icon; the 91 Forms Management icons are replaced.

## 2026-12-15: Dark is the default mode (Abdul, 12:18), unchanged by the source change.

- 2026-12-15 (Salma): decimal token values are rounded to the 8-point grid (line heights and radius to multiples of 4, font sizes to whole numbers). Exact code values listed in `docs/variable-map-pm.md` as findings.
