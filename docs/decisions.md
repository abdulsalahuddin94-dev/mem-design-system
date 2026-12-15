# <Project> - Decisions

Why each decision was made (intake answers, fix-on-create results, recolor log). Newest first.
Token, property and breaking changes, deprecations and trade-offs get a numbered decision record: format and when to write one in `Workflow_References/governance/decision-record.md`.

## 2026-12-15: Source = PM pages, not Forms Management (Abdul)
The Forms Management pages do not follow the MEM design system. The source of truth is every PM page in the left sidebar (SyntroTheme + `_PmStyles` + staging). Structure, names, Dark first and the recipe stay; values are replaced table by table with Abdul's approval. FM differences become developer findings.
