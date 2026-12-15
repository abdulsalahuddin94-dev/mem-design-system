# Where we are and what is next

Update this file at the end of every step (and add an entry to `SESSIONS.md`). Newest state only; history goes in `SESSIONS.md` and `CHANGELOG.md`.

Last update: 2026-12-15, Salma (Claude Code).

> **SOURCE CHANGED (Abdul, 2026-12-15 12:54):** the design system source is every PM page in the left sidebar (SyntroTheme CSS + `_PmStyles.cshtml` + staging). Forms Management pages are excluded and become findings. Components (lanes A and B) are **on hold** until the PM Foundation is approved again.
>
> **Where we are (2026-12-15 13:13):**
> - Staging was read (read only, dev user MEM_Admin, no password) on all PM pages, Dark and Light: `audits/staging-capture/`.
> - Table 1 Primitives (PM) approved and in Figma (30). Table 1b (14 Light primitives), the 2 renames and Table 2 Semantic approved 13:13: see `docs/variable-map-pm.md`.
> - **Done (Salma, 2026-12-15):** Table 1b (14) + 2 renames + Table 2 Semantic (28) written to Figma, read back exact. Old FM Semantic (67) and `legacy-fm/*` still there.
> - **Done (Salma, 2026-12-15):** rebind map approved and applied on every page (incl. ➜ Buttons, ➜ Loading with OK), ➜ Colors rebuilt, 147 old variables deleted. Audit: 0 raw colors on doc pages (Icons 4 raw = known findings #15, Cover 7 raw). Kept: 13 `legacy-fm/*` (status icons, effect styles).
> - **Done:** Table 3 (no change) and Table 4 Radius written.
> - **Done (Salma, 2026-12-15):** Tables 5 Size, 6 Typography, 7 Effects written; ➜ Colors, ➜ Typography, ➜ Shadows, ➜ Corner Radius pages updated. PM Foundation tokens complete and checked against staging computed styles (see Staging check in `docs/variable-map-pm.md`).
> - **Components (Salma for Abdul, OK 2026-12-15):** lane A #1 Button, #2 Icon Button, #3 Count Badge, #4 Spinner, #5 Divider built on PM tokens, in `review`.
> - **Next step:** Abdul reviews #1-5; continue lane A (Tooltip, Link, Status Chip, side bar item); replace the icons with Remix Icon (Abdul 12:57), rebuild Button and Spinner on the new tokens, rewrite the component tracker from the PM pages, rewrite ➜ Code Findings (FM pages must be fixed + Bootstrap leftovers + Calendar).

## Current phase
Foundation. **Foundation approved (Abdul, 2026-12-15).** Icons done (➜ Icons). Next: components, in two lanes (`docs/COMPONENTS.md`, 47 components; recipe `docs/COMPONENT_RECIPE.md`). Lane A Abdul, lane B Salma. First: Button (map sent to Abdul). Open: 3 icon colors not in the palette (findings #15).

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
