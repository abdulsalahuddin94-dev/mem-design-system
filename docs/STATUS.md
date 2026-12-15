# Where we are and what is next

Update this file at the end of every step (and add an entry to `SESSIONS.md`). Newest state only; history goes in `SESSIONS.md` and `CHANGELOG.md`.

Last update: 2026-12-15, Abdul (Claude Code).

## Current phase
Foundation. Table 1 (Primitives) is in Figma; Table 2 (Semantic) waits for Abdul's approval.

## Done
- [x] Tokens extracted from FormMgmt `staging` @ `ca135b7`: `tokens/source-inventory.md` (each value with file and line), `tokens/tokens.json`.
- [x] Variable map with 7 tables: `docs/variable-map.md`.
- [x] Figma file "MEM Design System" checked: only a Cover page, 0 variables.
- [x] GitHub repo (public), Salma invited with write access.
- [x] D1 naming = A (code names), D2 Table 1 approved (Abdul).
- [x] Figma collection `Primitives` (mode `Value`): 92 variables (81 colors + 11 alpha), scopes hidden, Web code syntax `rgb(var(--x))`, read back 92/92 exact.

## Waiting for Abdul (decisions)
| # | Decision | Options | Status |
|---|---|---|---|
| D4 | Table 2 Semantic (70, Light / Dark) and its scopes | approve / change | open |
| D3 | Code findings (map-pin-fill raw, orange-100 is yellow, near-duplicate blues and reds, low contrast on white, font-bold not loaded) | match the code exactly and report to the developers (recommended) / fix in the DS | open |

## Next steps (in order; one table approved at a time before it is written)
| # | Step | Who |
|---|---|---|
| 1 | ~~Table 1 Primitives~~ done | - |
| 2 | Table 2 Semantic, Light / Dark, aliases only | approval, then anyone |
| 3 | Table 3 Spacing | approval, then anyone |
| 4 | Table 4 Radius + role aliases | approval, then anyone |
| 5 | Table 5 Size | approval, then anyone |
| 6 | Table 6 Typography variables (Be Vietnam Pro) | approval, then anyone |
| 7 | Table 7 Text styles + effect styles | approval, then anyone |
| 8 | ⭐Setup pages: ➜ Colors (swatches bound, Light / Dark frames), ➜ Typography (samples on text styles) | anyone |
| 9 | Audit (0 raw values, 0 unbound) + Light / Dark screenshots | anyone |
| 10 | **Foundation checkpoint**: Abdul approves | Abdul |
| 11 | Icons, then components from the FM partials (Atoms, Molecules, Organisms, Patterns), one approval per component | after 10 |
| 12 | Storybook, only after Abdul agrees the DS | later |

## How to work on it
- **Figma file:** "MEM Design System", key `EOMftMoaAlWuwktbaulLdF` (https://www.figma.com/design/EOMftMoaAlWuwktbaulLdF). Pages: Cover, ⭐Setup (foundations and docs), ⭐Form Elements, ⭐Navigation, ⭐Data Display.
- **Figma tools:** any of FigCli in Yolo mode (`FIGMA_FILE="MEM Design System"`), the Figma Desktop Bridge (figma-console-mcp), or Figma's official MCP. Check the file name / key before the first write.
- **Source code:** FormMgmt (Azure DevOps repo, branch `staging`). On Abdul's machine: `My Projects/MEM Portal/FormMgmt`. Read only, never edited. Token files: `MEM.Extra.UI/wwwroot/StaticFiles/MEM/Shared/Modules/FM/lib/tailwind-css/css/colors.css` and `.../js/tailwind.config.js`. You do not need the code to continue the Foundation: every value is already in `tokens/`.
- **Staging (look only):** https://nera-mem-mvc-staging.runasp.net/MEMPortal/Pm?statusId=1
- **Workflow:** Atomica Studio (https://github.com/abdulsalahuddin94-dev/atomica-design-to-app). Its rules that matter here are copied in `CLAUDE.md`.
