# Changelog

## 2026-12-15: DONE (build), NERA Forms Components rebuilt in MEM styling (Salma)
- Request (user): rebuild the NERA "📋 Forms Components" page (NERA file 5YCtOyCea8XhyiMbst0YKa, node 2625:21925) in MEM DS with MEM styling. Decision: keep the staging-built MEM versions where they overlap (Field Card, Field Type Item, Field Types Panel, Drop Zone, Setting Option, Form Settings Dialog, Tab · Count, MEM Sidebar / Nav Item / Header, Tooltip, Data Table Row); rebuild only the rest. NERA is read only.
- Method: each NERA library component is cloned into MEM (keeps its properties), NERA Checkbox / RadioButton / Button / Link / Tooltip are swapped to MEM components, other NERA parts detached, then every color is re-bound to MEM tokens, text to MEM text styles (Be Vietnam Pro), spacing / radius to MEM variables. Converter code is saved in the file's root plugin data `nera-conv`; rebuilt components carry plugin data `nera` = NERA name.
- Done (15): Option Row, Drop Indicator, Number Field, Linear Scale, Choice Button, Answer, Question, Field Config, Follow-up Group, Follow-up Field Card (➜ Form Fields); Days Input (➜ Form Settings); Frequency Badge, Maintenance Option, Maintenance Menu, Maintenance Select (➜ Linked Maintenance); Info Item (➜ Cards).
- Also done (7): Field Config Follow-up, Add Field Bar (➜ Form Fields); Duration Settings, Form Settings Summary (➜ Form Settings); Jobs Table Row, PM Form Row (➜ Tables); Navigation / Footer (➜ Footer). All 22 built.
- NOT done yet (usage limit): screenshot review of the last 7, full audit (converter reported 1 raw color #9647FF in Duration Settings), COMPONENTS.md rows for the 22, NERA Light values check. Next person: run the audit, add the rows as `review`.
- Tokens: 22 Semantic `fm/*` (NERA FM palette, Dark | Light), primitives in orange / blue / teal / amber / red/600 / gray/30 etc., text style text-2xs/normal.
- Also today: Side Bar (full) review (cff0d6c); batch 8 form builder (51f594b).
- Storybook synced: no

## 2026-12-15: Components batch 8, form builder (Salma)
- Phase: Components, status review. Field Type Item, Field Card, Form Fields Builder, Form Settings Modal (➜ Form Builder), Radio Select (➜ Selects), Range Input (➜ Inputs), Upload Field (➜ Upload).
- Navigation / Side Bar (full, ➜ Side Bar) + 8 menu icons, sidebar tokens.
- Tokens: builder set (15 Semantic, 3 primitives), text style text-xs/normal-upper. Builder Light values not measured yet.
- Storybook synced: no

## 2026-12-15: Components batch 7, lane B (Salma)
- Phase: Components, status review. Search Input, Date Input (➜ Inputs), Date Picker + Day (➜ Date Picker), Filter Drawer + Row, Nested Filter Drawer (➜ Filter Drawer). Icons Chevron Left, Search.
- Tokens: 12 Semantic, 5 primitives, font-size/picker, 3 text styles, shadow/popover.
- Figma canvas: every variant set has the standard dashed purple stroke (#9747FF, dash 10 / 5, radius 5).
- Storybook synced: no

## 2026-12-15: Components batch 6, lane B (Salma)
- Phase: Components, status review. Checkbox, Radio, Switch, Text Input, Select Input (pages ➜ Checkbox, ➜ Radio, ➜ Switch, ➜ Inputs).
- Tokens: 5 Semantic, 3 primitives, line-height/label 18; text style label 12/16 -> 12/18 (measured on staging).
- Storybook synced: no

## 2026-12-15: Components batch 5, lane A done (Salma for Abdul)
- Phase: Components, status review. Data Table + Table Header Cell + Table Cell (➜ Tables), Page Header (➜ Page Header), Top Bar (➜ Top Bar, new). Icons Menu + Moon.
- Tokens: surface/table-header-bg Light and surface/topbar-bg Light corrected to staging; new surface/table-row-hover, small/medium. Sections #484853; Buttons page and Spinner wrapped in sections.
- Storybook synced: no

## 2026-12-15: Components batch 4 (Salma for Abdul)
- Phase: Components, status review. Breadcrumb Item + Breadcrumb (➜ Breadcrumb), Toast (➜ Toasts), Modal (➜ Modals), Tab + Tabs (➜ Tabs, from the FM Figma design: not on staging). Icons Chevron Right + Close. Tokens: 14 Semantic, 12 primitives, 3 radius, shadow/toast, modal/text.
- Storybook synced: no

## 2026-12-15: Components batch 3 (Salma for Abdul)
- Phase: Components, status review. Pagination Item + Pagination (➜ Pagination), Skeleton (➜ Loading), Stat Card (➜ Cards), Empty State (➜ Empty States), Dropdown Menu + Item (➜ Menus). Tabs / Breadcrumb skipped (not on PM pages). Tokens: 9 Semantic, 9 primitives, 4 text styles.
- Storybook synced: no

## 2026-12-15: Components batch 2 (Salma; lane A for Abdul + lane B Chip)
- Phase: Components, status review. Data Display / Status Chip, Form Elements / Chip (new page ➜ Chips), Data Display / Tooltip (new page ➜ Tooltips), Navigation / Link, Navigation / Side Bar Item (new page ➜ Side Bar). Tokens: `surface/tooltip-bg`, `text/tooltip`, `text/menu-icon`, `gray/990`, `indigo/650`, `line-height/tooltip`, text style `tooltip`.
- Storybook synced: no

## 2026-12-15: Lane A components #1-5 on PM tokens (Salma for Abdul)
- Phase: Components. Tool: Claude Code (Figma Desktop Bridge, Claude in Chrome read only on staging), Salma for Abdul (OK 2026-12-15). Status: review.
- Navigation / Button: rebuilt, Primary / Light x Default 38 / Large 44 x Default, Hover, Focus, Disabled, Loading = 20 variants (was 30). Focus uses the hover colors + 4 px ring `border/focus-ring`; icon gap 6. Map: `docs/maps/button.md`.
- Navigation / Icon Button: new, Top Bar 48 / Control 46 x Default, Focus = 4 variants, Icon swap.
- Data Display / Count Badge: new page ➜ Badges & Chips; pill 16, 10 / 700 black on #CFB1FF, Count property.
- Data Display / Spinner: kept (16, 2 px ring), arc bound to `text/body-color`, description updated.
- Data Display / Divider: new page ➜ Divider; Horizontal / Vertical, 1 px `border/border-color`.
- Tokens added: Semantic `primary/hover`, `surface/button-light-bg`, `surface/button-light-hover`, `border/button-light`, `border/button-light-hover`, `text/button-light`, `border/focus-ring`, `text/nav-icon`, `surface/badge-bg`, `text/on-badge`; 7 primitives (`alpha/indigo-hover-75`, `alpha/indigo-50`, `gray/570`, `gray/575`, `gray/565`, `gray/60`, `gray/70`).
- Findings: green Bootstrap focus ring, white on primary 3.4:1, decimal button sizes, top bar radius 20 %, no hover on icon buttons (`docs/code-findings.md`).
- Storybook synced: no

## 2026-12-15: Decimals rounded to the 8-point grid (Salma)
- Phase: Foundation. radius/default 6.4 -> 8, body 12.992 / 19.488 -> 13 / 20, badge 9.744 -> 10 / 12, small 11.368 / 17.052 -> 11 / 16, subtitle line height 16.8 -> 16. Rule in `CLAUDE.md`, decision in `docs/decisions.md`.
- Storybook synced: no

## 2026-12-15: Foundation checked against staging computed styles (Salma)
- Phase: Foundation. Title styles split (`topbar-title` 700, `page-title` 500), `nav/medium` 13 / 20, `body/medium`, `small/semibold`, badge line height, `surface/menu-active-bg`, `shadow/sidebar-glow`. Details: Staging check in `docs/variable-map-pm.md`.
- Storybook synced: no

## 2026-12-15: PM Tables 3-7
- Phase: Foundation (rework). Tool: Claude Code (Figma Desktop Bridge), Salma. Radius 6.4 / 8 / 10, Size +4 / -2, Typography +9 variables +7 text styles, Effects 5 PM shadows, docs pages updated.
- Storybook synced: no

## 2026-12-15: PM Table 1b, renames, Table 2 Semantic
- Phase: Foundation (rework). Tool: Claude Code (Figma Desktop Bridge), Salma. Figma: +14 primitives, 2 renames, Semantic +25 new / 3 re-pointed.
- Storybook synced: no

## 2026-12-15: Source changed to the PM pages; PM Primitives
- Phase: Foundation (rework). Tool: Claude Code (FigCli Yolo, Claude in Chrome read only). Figma: 30 PM primitives added, 92 FM primitives renamed `legacy-fm/*` (to delete after the Semantic re-point).
- Storybook synced: no

## 2026-12-15 Icons
- Phase: Components (icons)
- Tool: Claude Code (FigCli Yolo)
- Figma: page ➜ Icons: 80 Icon, 7 Status Icon, 8 Illustration components from the code's SVGs and Font Awesome 6.
- Storybook synced: no.

## 2026-12-15 Foundation checkpoint approved
- Phase: Foundation
- Tool: Claude Code
- Abdul approved the Foundation (Dark default).
- Storybook synced: no.

## 2026-12-15 Dark is the default mode
- Phase: Foundation
- Tool: Claude Code (FigCli Yolo)
- Figma: Semantic modes reordered by value swap to Dark (default), Light; doc frames re-pinned, Dark boards placed first.
- Storybook synced: no.

## 2026-12-15 Foundation docs pages and audit
- Phase: Foundation
- Tool: Claude Code (FigCli Yolo)
- Figma: pages ➜ Typography, ➜ Colors, ➜ Shadows, ➜ Corner Radius & spacings, ➜ Code Findings under ⭐Setup; all values bound.
- Audit: 0 raw values, 769/769 texts on styles, 232 bound swatches (audits/2026-12-15-foundation-audit.md).
- Tokens: 30.3M (whole session: intake, extraction, Foundation). Time: 43m active.
- Storybook synced: no.

## 2026-12-15 Text and effect styles in Figma
- Phase: Foundation
- Tool: Claude Code (FigCli Yolo)
- Figma: 12 text styles bound to Typography variables; 4 effect styles with colors bound to alpha Primitives.
- Storybook synced: no.

## 2026-12-15 Body text size
- Phase: Foundation
- Tool: Claude Code (FigCli Yolo)
- Figma: `font-size/body` 13 and `line-height/body` 19.5 added to Typography (Bootstrap body default).
- Storybook synced: no.

## 2026-12-15 Typography variables in Figma
- Phase: Foundation
- Tool: Claude Code (FigCli Yolo)
- Figma: collection `Typography` (mode `Value`): font family, 4 weights, 6 sizes with line heights.
- Storybook synced: no.

## 2026-12-15 Size in Figma
- Phase: Foundation
- Tool: Claude Code (FigCli Yolo)
- Figma: collection `Size` (mode `Value`): control xs 32, sm 36, base 40; icon sm 16, base 20, lg 24.
- Storybook synced: no.

## 2026-12-15 Radius in Figma
- Phase: Foundation
- Tool: Claude Code (FigCli Yolo)
- Figma: collection `Radius` (mode `Value`): none 0, default 4, md 6, lg 8, xl 12, 2xl 16, full 9999 + role aliases inner, element, container, page, full.
- Storybook synced: no.

## 2026-12-15 Spacing in Figma
- Phase: Foundation
- Tool: Claude Code (FigCli Yolo)
- Figma: collection `Spacing` (mode `Value`), 15 FLOAT variables `space/0` to `space/16`, scope Gap.
- Storybook synced: no.

## 2026-12-15 Semantic in Figma
- Phase: Foundation
- Tool: Claude Code (FigCli Yolo)
- Figma: collection `Semantic` (Light, Dark), 70 color variables aliasing Primitives, scopes by group, Web code syntax.
- Storybook synced: no (no Storybook yet).

## 2026-12-15 Primitives in Figma
- Phase: Foundation
- Tool: Claude Code (FigCli Yolo)
- Figma: collection `Primitives` (mode `Value`), 92 color variables, scopes hidden, Web code syntax. Naming A (code names).
- Storybook synced: no (no Storybook yet).

## 2026-12-15 Intake + token extraction
- Phase: Intake / Foundation (extraction only, no Figma writes)
- Tool: Claude Code
- Source: FormMgmt `staging` @ `ca135b7` (read only)
- Added `tokens/source-inventory.md`, `tokens/tokens.json`, `docs/variable-map.md`.
- Figma: none. Storybook synced: no (no Storybook yet).
- Tokens / Time: recorded at the end of the Foundation phase.
