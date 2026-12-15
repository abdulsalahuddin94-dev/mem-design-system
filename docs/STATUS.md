# Where we are and what is next

Update this file at the end of every step (and add an entry to `SESSIONS.md`). Newest state only; history goes in `SESSIONS.md` and `CHANGELOG.md`.

Last update: 2026-12-15, Salma (Claude Code).

> ## 👋 Abdul, read this first: what Salma finished on 2026-12-15 (sessions 18-19)
> You OK'd Salma to do the Foundation write and to build lane A. Everything below is in Figma and pushed.
>
> **1. PM Foundation is complete** (all on the PM source, checked against staging computed styles, Dark and Light):
> - Primitives: Table 1 + Table 1b + renames; all `legacy-fm/*` deleted except 10 on the status icons (go with the Remix swap).
> - Semantic: Table 2 (28) + 11 added while building components (button, badge, nav icon, focus ring, menu-active bg). Old FM Semantic deleted after a rebind of 1,390 paints (map in `docs/variable-map-pm.md`).
> - Tables 3-7 written: Spacing unchanged, Radius 8 / 8 / 10 / 12 / 16 / full, Size 38 / 46 / 42 / 48 / 23, Typography (PM role styles: `topbar-title`, `page-title`, `subtitle`, `nav/medium`, `body/*`, `label`, `small/semibold`, `pill`, `badge`), Effects (Bootstrap shadows, card, dropdown, side bar glow).
> - Doc pages updated: ➜ Colors (rebuilt), ➜ Typography, ➜ Shadows, ➜ Corner Radius & spacings.
>
> **2. Two rule changes you should know** (Salma decided, please confirm):
> - **Decimals rounded to the 8-point grid** (line heights and radius to x4, font sizes to whole numbers): radius 6.4 -> 8, body 12.992 / 19.488 -> 13 / 20, badge 9.744 -> 10 / 12, small 11.368 / 17.052 -> 11 / 16. Rule updated in `CLAUDE.md`; exact values kept as findings.
> - **Focus ring = primary at 50 %** (`border/focus-ring`), not the Bootstrap green the code uses (finding).
>
> **3. Lane A components #1-5, built by Salma for you, status `review`** (`docs/COMPONENTS.md`):
> - #1 Navigation / Button (➜ Buttons): rebuilt. Primary / Light x Default 38 / Large 44 x 5 states = 20 variants (Outline, Neutral, Small dropped: not used on PM pages). Map: `docs/maps/button.md`.
> - #2 Navigation / Icon Button (➜ Buttons): Top Bar 48 / Control 46 x Default / Focus.
> - #3 Data Display / Count Badge (new page ➜ Badges & Chips).
> - #4 Data Display / Spinner (➜ Loading): kept, rebound, description updated.
> - #5 Data Display / Divider (new page ➜ Divider).
> - Session 20: #6 Tooltip, #11 Link, #16 Status Chip, Side Bar Item (new, PM), and lane B #10 Chip, all `review`.
> - Session 21: #13 + #19 Pagination, #17 Skeleton, #22 Stat Card, #23 Empty State, #24 Dropdown Menu, all `review`. Tabs and Breadcrumb skipped (not on PM pages).
> - Session 22: #14 + #20 Breadcrumb (from the FM Create page), #25 Toast, #26 Modal, #12 + #18 Tabs (from the FM Figma design), all `review`.
> - Session 23: lane A done: #27 Data Table, #28 Page Header, Top Bar (new), all `review`. Section backgrounds now #484853.
> - Session 24: lane B started: #7 Checkbox, #8 Radio, #9 Switch, #29 Text Input, #30 Select Input, all `review`. Label style now 12 / 18 (measured).
> - Session 26: Field Type Item, Radio Select, Range Input, Upload Field, Field Card, Form Fields Builder, Form Settings Modal, all `review`. Side Bar (full) added as todo.
> - Session 25: #37 Search Input, #33 Date Input, #34 Date Picker, #41 Filter Drawer, #42 Nested Filter Drawer, all `review`.
>
> **4. Your next steps**
> 1. Review and approve the 4 decisions in "Waiting for Abdul" below (or tell Salma what to change).
> 2. Review components #1-5 in Figma -> set them `done` in `docs/COMPONENTS.md`.
> 3. Then, in order: Remix icons (replaces ➜ Icons, removes the last `legacy-fm`), rewrite `docs/COMPONENTS.md` from the PM pages (still the FM list), lane A is done; next: lane B Form Elements (Checkbox, Radio, Switch, inputs ...), Stepper, Patterns, rewrite ➜ Code Findings, add the new component tokens to ➜ Colors.
>
> Not measured yet: form label line height (Add PM Jobs page), kept 12 / 16.

## Current phase
Components (lane A #1-5 in review). PM Foundation complete, waiting for Abdul's re-approval (below). Lane B (Salma, ⭐Form Elements) starts after the component list is rewritten from the PM pages.

## Standing rules
- **Dark is the default mode (Abdul, 2026-12-15).** In the Semantic collection Dark is the first (default) mode and Light the second. Every component is designed, built and previewed in Dark; Light is only a mode switch inside the design. Doc pages show Dark first (left), Light next to it when useful.

## Done
- [x] Tokens extracted from FormMgmt `staging` @ `ca135b7`: `tokens/source-inventory.md` (each value with file and line), `tokens/tokens.json`.
- [x] Variable map with 7 tables: `docs/variable-map.md`.
- [x] Figma file "MEM Design System" checked: only a Cover page, 0 variables.
- [x] GitHub repo (public), Salma invited with write access.
- [x] D1 naming = A (code names), D2 Table 1 approved (Abdul).
- [x] Figma collection `Primitives` (mode `Value`): 92 variables (81 colors + 11 alpha), scopes hidden, Web code syntax `rgb(var(--x))`, read back 92/92 exact.
- [x] D3: match the code exactly for now; every difference is listed in `docs/code-findings.md` for the developers (Abdul).
- [x] D4 Table 2 approved. Figma collection `Semantic` (Light / Dark): 70 aliases, scopes by group, read back 70/70.
- [x] D5 Table 3 approved. Figma collection `Spacing` (mode `Value`): 15 FLOAT variables `space/*`, scope Gap (gap and padding), code syntax = Tailwind step.
- [x] D6 Table 4 approved. Figma collection `Radius`: 7 scale steps + 5 role aliases (`radius/role/inner, element, container, page, full`), scope Corner radius.
- [x] D7 Table 5 approved. Figma collection `Size`: `size/control/xs 32, sm 36, base 40`, `size/icon/sm 16, base 20, lg 24`, scope Width/Height.
- [x] D8 Table 6 approved. Figma collection `Typography`: `font-family/sans` Be Vietnam Pro, `font-weight/light, normal, medium, semibold`, `font-size/*` + `line-height/*` for xs, sm, base, lg, xl, 2xl. No bold (not loaded). Added `font-size/body` 13 + `line-height/body` 19.5 (Bootstrap body default, Abdul: stay with the code; easy to remove later).
- [x] D9 Table 7 approved. 12 text styles (`text-2xl/semibold` ... `text-xs/normal`, `body/normal`), each with family, weight, size and line height bound to Typography variables; 4 effect styles (`shadow/default, md, lg, topbar-dropdown`) with colors bound to alpha Primitives.
- [x] ⭐Setup pages: ➜ Typography, ➜ Colors (Semantic Light / Dark + Primitives, 232 bound swatches), ➜ Shadows, ➜ Corner Radius & spacings, ➜ Code Findings (14 items). Audit: `audits/2026-12-15-foundation-audit.md`.
- [x] ➜ Icons (Abdul chose the code's icons): 80 `Icon / <Name>` (77 from `Views/FM/Shared/Icons` + Font Awesome Xmark, Chevron Down, Chevron Up, Plus), color bound to `text/main-titles` (currentColor in code); 7 `Status Icon / <Name>` bound to Primitives (fixed colors in code); 8 `Illustration / <Name>` empty-state artwork with its own colors (not tokens, by design). Unmatched colors: Pause #3559E9, Activate #1A7F4B / #E6F9F0 (findings #15).
- [x] Dark made the default mode: Semantic modes are now Dark, Light (values swapped and read back 70/70, doc frames re-pinned, Dark boards first).

## Waiting for Abdul (decisions)
| # | Decision | Options | Status |
|---|---|---|---|
| W1 | Re-approve the PM Foundation (lifts the component hold) | approve / change | open (Salma 2026-12-15) |
| W2 | Decimals rounded to the 8-point grid | keep / back to exact code values | open, applied |
| W3 | Focus ring primary @50 % instead of Bootstrap green | keep / use the green | open, applied |
| W4 | Button: only Primary + Light, Default 38 + Large 44 (Outline, Neutral, Small removed) | keep / add back | open, applied |

## Next steps (in order; one table approved at a time before it is written)
| # | Step | Who |
|---|---|---|
| 1 | ~~Table 1 Primitives~~ done | - |
| 2 | ~~Table 2 Semantic~~ done | - |
| 3 | ~~Table 3 Spacing~~ done | - |
| 4 | ~~Table 4 Radius~~ done | - |
| 5 | ~~Table 5 Size~~ done | - |
| 6 | ~~Table 6 Typography~~ done | - |
| 7 | ~~Table 7 styles~~ done | - |
| 8 | ~~⭐Setup pages~~ done |: ➜ Colors (swatches bound, Light / Dark frames), ➜ Typography (samples on text styles) | anyone |
| 8b | ~~Code Findings page~~ done | in ⭐Setup: one frame listing every item of `docs/code-findings.md` (Abdul asked, for the developers); after Table 7 so its text uses text styles | anyone |
| 9 | ~~Audit~~ done; Foundation checkpoint with Abdul | (0 raw values, 0 unbound) + Light / Dark screenshots | anyone |
| 10 | ~~Foundation checkpoint~~ approved | - |
| 11 | ~~Icons~~ done; components per `docs/COMPONENTS.md` (lanes A / B) (Atoms, Molecules, Organisms, Patterns), one approval per component | after 10 |
| 12 | Storybook, only after Abdul agrees the DS | later |

## How to work on it
- **Figma file:** "MEM Design System", key `EOMftMoaAlWuwktbaulLdF` (https://www.figma.com/design/EOMftMoaAlWuwktbaulLdF). Pages: Cover, ⭐Setup (foundations and docs), ⭐Form Elements, ⭐Navigation, ⭐Data Display.
- **Figma tools:** any of FigCli in Yolo mode (`FIGMA_FILE="MEM Design System"`), the Figma Desktop Bridge (figma-console-mcp), or Figma's official MCP. Check the file name / key before the first write.
- **Source code:** FormMgmt (Azure DevOps repo, branch `staging`). On Abdul's machine: `My Projects/MEM Portal/FormMgmt`. Read only, never edited. Token files: `MEM.Extra.UI/wwwroot/StaticFiles/MEM/Shared/Modules/FM/lib/tailwind-css/css/colors.css` and `.../js/tailwind.config.js`. You do not need the code to continue the Foundation: every value is already in `tokens/`.
- **Staging (look only):** https://nera-mem-mvc-staging.runasp.net/MEMPortal/Pm?statusId=1
- **Workflow:** Atomica Studio (https://github.com/abdulsalahuddin94-dev/atomica-design-to-app). Its rules that matter here are copied in `CLAUDE.md`.
