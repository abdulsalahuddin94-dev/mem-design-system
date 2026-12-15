# Variable map, PM source (draft for approval, table by table)

Values come from the PM pages' CSS (Bootstrap `:root` / `[data-bs-theme=dark]` in `SyntroTheme/css/bootstrap.min.css`, `app.min.css`, `PurpleTheme.css`, `darkTheme.css`, `_PmStyles.cshtml`) and are confirmed against pixels of Abdul's staging screenshots (PM Schedules, PM Classifications, Dark). The PM code has no primitive names (only hex), so primitives are named by hue and step; the semantic names follow the Bootstrap variable each value comes from.

## Table 1: Primitives (proposed)
| Name | Hex | From (code) | Seen on staging (Dark) |
|---|---|---|---|
| purple/200 | #CFB1FF | `_PmStyles`, filter text and count badge | Filter label and badge |
| indigo/300 | #878FC7 | `_PmStyles` (10 uses), date picker `#868EC7` | accents |
| indigo/400 | #7E89C1 | `--bs-primary`, `.btn-primary` | New PM button, active menu item |
| indigo/700 | #555B7E | `--bs-light-bg-subtle` (dark) | status pill (Active) |
| gray/0 | #FFFFFF | `--bs-white` | |
| gray/25 | #F5F5F5 | `--bs-secondary-bg` (light) | |
| gray/50 | #F4F6F9 | `--bs-light` | |
| gray/75 | #F0F0F0 | `--bs-body-bg` (light) | |
| gray/100 | #E2E7F1 | `--bs-border-color` (light) | |
| gray/150 | #EFF2F6 | | page title |
| gray/200 | #D9E1EC | `--bs-body-color` (dark) | table text, header text |
| gray/300 | #AAB0B9 | `--bs-secondary-color` (dark) | subtitle, placeholder |
| gray/350 | #A1A8BD | sidebar menu text | menu items |
| gray/400 | #96A0B5 | `--bs-secondary-color` (light) | |
| gray/500 | #333547 | `--bs-border-color` (dark) | input and filter borders |
| gray/600 | #29292F | `.bg-light` (dark) | table header, search, filter, sort |
| gray/700 | #1F1F25 | `body` (dark, last rule) | page background, row gaps |
| gray/750 | #191A1C | | sidebar |
| gray/800 | #121319 | `.card` (dark) | cards |
| gray/850 | #12131A | `.topbar`, `.startbar` (dark) | top bar |
| gray/900 | #121115 | `.custom-table tbody tr` | table rows |
| gray/550 | #2B2D3B | `--bs-body-color` (light), `--bs-dark` | |
| gray/1000 | #000000 | `--bs-black` | |
| green/400 | #22C5AD | `--bs-success` | |
| cyan/400 | #41CBD8 | `--bs-info` | |
| orange/400 | #FF9F43 | `--bs-warning` | |
| red/400 | #EF4D56 | `--bs-danger` | |
| yellow/400 | #F5EF1C | brand accent (logo, side bar glow) | logo corner |
| alpha/white-6 | #FFFFFF0F | `.card`, `.bg-light`, top bar buttons (dark) | menu button |
| alpha/black-15 | rgba(0,0,0,.15) | `--bs-box-shadow`, `_PmStyles` | shadows |

Findings (not primitives): near-duplicates of the primary (`#7E89BF`, `#7D88C1`, `#848CC4`, `#868EC7`), the Bootstrap green leftovers (`--bs-link-color` dark `#7ADC9E` makes the Reset link green, focus ring `rgba(34,197,94,.25)`), `.form-control` dark `#373747` while staging shows `#29292F`, the Bootstrap greys `#212529`, `#6C757D`, `#DEE2E6`, `#0D6EFD` from leftover default classes.

**Status:** Table 1 approved by Abdul 2026-12-15 13:00 and written to Figma (30 colors, read back 30/30). Renames gray/950 -> gray/550 and indigo/200 -> purple/200 approved 13:13, done in Figma 2026-12-15 (Salma). Table 1b written 2026-12-15 (Salma): 14 variables, read back 14/14. The 92 old FM primitives are renamed `legacy-fm/*` until Semantic is re-pointed, then deleted.

### Table 1b: Light primitives added after the staging capture (approved 13:13)
| Name | Hex | Used for (measured on staging) |
|---|---|---|
| indigo/600 | #383C5D | side bar, Light |
| indigo/350 | #848CC4 | links (PM No), both modes |
| indigo/250 | #95A0C5 | filter button border, Light (`--bs-secondary`) |
| indigo/500 | #656D9A | form label, Light |
| gray/30 | #F7F7F7 | top bar, Light |
| gray/40 | #F8F8F8 | table rows, Light |
| gray/10 | #FAFBFC | status pill, Light (`--bs-light-bg-subtle`) |
| gray/90 | #EEEEEE | top bar icon buttons, Light |
| gray/120 | #EAEFF5 | progress track, Light |
| gray/380 | #94A3B8 | sort label, both modes |
| gray/450 | #9797A5 | form label, Dark |
| gray/560 | #2C2E3C | top bar text, page title, Light |
| gray/620 | #2B2E3F | progress track, Dark |
| gray/640 | #25262A | inputs and Select2, Dark |

## Table 2: Semantic (approved 13:13), Dark (default) | Light

**Written to Figma 2026-12-15 (Salma):** 25 new + 3 re-pointed in place (`primary/default`, `surface/input-bg`, `surface/table-header-bg`), read back 28/28. Rebind done (1,390 paints on 8 pages), ➜ Colors rebuilt (28 Semantic Dark + Light, 43 Primitives), then 147 old variables deleted (42 FM Semantic, 104 legacy-fm, gray/750). Kept until later: 13 `legacy-fm/*` (10 on status icons until the Remix swap, 3 alphas on the effect styles until Table 7).
Names follow the Bootstrap variable or the role on the PM pages. Every value measured on staging (`audits/staging-capture/`).
| Semantic | Dark | Light |
|---|---|---|
| primary/default | indigo/400 #7E89C1 | indigo/400 |
| primary/on-primary | gray/0 #FFFFFF | gray/0 (contrast 3.4:1, finding) |
| primary/accent | indigo/300 #878FC7 | indigo/300 |
| primary/subtle (status pill bg) | indigo/700 #555B7E | gray/10 #FAFBFC |
| text/body-color | gray/200 #D9E1EC | gray/550 #2B2D3B |
| text/emphasis-color (titles) | gray/150 #EFF2F6 | gray/560 #2C2E3C |
| text/secondary-color | gray/300 #AAB0B9 | gray/380 #94A3B8 |
| text/link-color | indigo/350 #848CC4 | indigo/350 |
| text/label-color | gray/450 #9797A5 | indigo/500 #656D9A |
| text/menu-color | gray/350 #A1A8BD | gray/0 #FFFFFF |
| text/menu-active | indigo/400 | indigo/400 |
| text/filter-accent | purple/200 #CFB1FF | purple/200 (finding: FM filter in PM pages) |
| surface/body-bg | gray/700 #1F1F25 | gray/75 #F0F0F0 |
| surface/topbar-bg | gray/850 #12131A | gray/30 #F7F7F7 |
| surface/sidebar-bg | gray/850 #12131A | indigo/600 #383C5D |
| surface/card-bg | gray/800 #121319 | gray/25 #F5F5F5 |
| surface/control-bg (search, filter, sort, chips) | gray/600 #29292F | gray/50 #F4F6F9 |
| surface/input-bg | gray/640 #25262A | gray/25 #F5F5F5 |
| surface/table-header-bg | gray/600 #29292F | gray/50 #F4F6F9 |
| surface/table-row-bg | gray/900 #121115 | gray/40 #F8F8F8 |
| surface/nav-icon-bg | alpha/white-6 | gray/90 #EEEEEE |
| surface/progress-bg | gray/620 #2B2E3F | gray/120 #EAEFF5 |
| border/border-color | gray/500 #333547 | gray/100 #E2E7F1 |
| status/success | green/400 #22C5AD | green/400 |
| status/info | cyan/400 #41CBD8 | cyan/400 |
| status/warning | orange/400 #FF9F43 | orange/400 |
| status/danger | red/400 #EF4D56 | red/400 |
| brand/accent | yellow/400 #F5EF1C | yellow/400 |

Note: `gray/750 #191A1C` (first guess for the side bar from a screenshot pixel) is not used: the computed side bar is #12131A. It is removed with the legacy cleanup.

## Rebind map, old FM Semantic -> PM Semantic (approved and done 2026-12-15, Salma)
Before the old Semantic and `legacy-fm/*` variables are deleted, every binding on them is moved. Counts = bound properties found 2026-12-15.
| Old | New | Where |
|---|---|---|
| text/main-titles | text/emphasis-color | all doc pages (~1100), Icons (306, replaced by Remix later anyway), Loading |
| text/sub-titles | text/body-color | Code Findings, Colors |
| text/description | text/secondary-color | all doc pages (~700) |
| text/placeholder | text/secondary-color | Colors |
| border/default | border/border-color | Typography, Colors, Code Findings |
| border/darker | border/border-color | Buttons (16) |
| surface/page-bg | surface/body-bg | every doc page frame, Buttons |
| surface/main-section-bg | surface/card-bg | Shadows, Code Findings |
| primary/lighter | primary/subtle | Radius & spacings, Code Findings |
| primary/light | primary/accent | Radius & spacings |
| neutral/0 | primary/on-primary | Buttons (80) |
| neutral/600 | text/body-color | Buttons (80) |
| info, success, warning, danger, caution `/dark` | status/info, success, warning, danger, warning | Code Findings tags |
| info, success, warning, danger, caution `/lighter` | surface/control-bg (no subtle status bg in PM) | Code Findings tags |
| everything else (neutral/*, color-bg/*, other/*, static/*, the rest of the ramps) | none: only on the ➜ Colors swatches, which are rebuilt | Colors |

Not covered here: the 4 effect styles are bound to `legacy-fm/alpha/black-10`, `gray-4f-30`, `gray-d1-15`; they move with Table 7 Effects, so those 3 legacy alphas stay until then. Icons bound to `legacy-fm/*` (status icons) stay until the Remix swap. ➜ Buttons and ➜ Loading are lane A (Abdul): rebind only with his OK.

## Table 3: Spacing (approved 2026-12-15, no Figma change)
Keep the 15 `space/*` as they are (0, 2, 4, 6, 8, 10, 12, 14, 16, 20, 24, 28, 32, 40, 64). The PM paddings measured on staging fit them (table header 16 x 12, card and page gaps 16 / 24). Off-scale, listed as a finding, not snapped: control padding 8.27 x 15.2 (`.btn`, `.form-control`, Bootstrap 0.47rem x 0.95rem).

## Table 4: Radius (approved and written 2026-12-15, Salma)
Values changed in place, so every bound node follows. Code syntax now Bootstrap (`var(--bs-border-radius)`, `-xl`, `-pill`). ➜ Corner Radius labels updated.
| Variable | Now | Proposed | Used on staging |
|---|---|---|---|
| radius/none | 0 | 0 | |
| radius/default | 4 | **6.4** (`var(--bs-border-radius)`, 0.4rem) | buttons, inputs, Select2, filter button |
| radius/md | 6 | **8** | search group, sort select, btn-light |
| radius/lg | 8 | **10** | side bar items |
| radius/xl | 12 | 12 | table outer corners |
| radius/2xl | 16 | 16 (`rounded-4`, 1rem) | form cards |
| radius/full | 9999 | 9999 | status pill, badges |
| radius/role/inner | -> default | -> default 6.4 | controls |
| radius/role/element | -> lg | -> md 8 | control groups |
| radius/role/container | -> xl | -> xl 12 | tables, cards |
| radius/role/page | -> 2xl | -> 2xl 16 | form cards |
| radius/role/full | -> full | -> full | pills |
Finding: top bar icon button uses 20% (9.6 on 48), not a fixed value.

## Table 5: Size (approved and written 2026-12-15, Salma; 32 bindings moved from sm / xs to base)
| Variable | Now | Proposed | Used on staging |
|---|---|---|---|
| size/control/base | 40 | **38** | buttons, inputs, Select2 (13 x 1.5 + 2 x 0.517rem + 2 border) |
| size/control/lg | - | **46** (new) | search group, filter button, sort select |
| size/control/sm | 36 | delete (FM `h-9`); bound nodes -> base | |
| size/control/xs | 32 | delete (FM `h-8`); bound nodes -> base | |
| size/nav/item | - | **42** (new) | side bar item |
| size/nav/icon-button | - | **48** (new) | top bar icon buttons |
| size/pill | - | **23** (new) | status pill |
| size/icon/sm, base, lg | 16, 20, 24 | keep | Remix icons |
`btn-sm` (~31) not measured yet: add when a component needs it.

## Table 6: Typography (approved and written 2026-12-15, Salma; 9 variables, 7 text styles, all 4 properties bound)
Font Be Vietnam Pro and body 13 / 19.5 stay. Added, from staging (computed) and `_PmStyles`:
| Variable | Value | Used for |
|---|---|---|
| font-weight/bold | 700 (new) | page title, status pill, badges. Finding stays: the app loads 300-600, so 700 is synthesized |
| font-size/2xs + line-height/2xs | 9.7 / 12 | filter chip, count badge |
| font-size/pill + line-height/pill | 11 / 11 | status pill |
| font-size/title + line-height/title | 20 / 24 | page title |
| line-height/nav | 20 | side bar item, buttons (13 / 20) |
| line-height/subtitle | 16.8 | subtitle 14 / 16.8 |

New text styles (role names, PM): `page-title` 20/24 bold, `subtitle` 14/16.8 normal, `body/normal` 13/19.5 (exists), `body/medium` 13/20 medium (nav, buttons), `body/semibold` 13/19.5 semibold (table links), `label` 12/16 medium (form labels, sort label), `pill` 11/11 bold, `badge` 9.7/12 bold.
The 11 Tailwind-step styles (`text-2xl/semibold` ... `text-xs/normal`) stay for the docs pages for now; delete them when the components are rebuilt and nothing uses them.

## Table 7: Effects (approved and written 2026-12-15, Salma; `shadow/sidebar-glow` NOT created yet: offsets to measure on staging)
New alpha primitives: `alpha/black-7-5` rgba(0,0,0,.075), `alpha/black-17-5` rgba(0,0,0,.175), `alpha/card-5` rgba(142,134,171,.05), `alpha/yellow-49` rgba(245,239,28,.49) (`alpha/black-15` exists).
| Effect style | Now (FM) | Proposed (PM) |
|---|---|---|
| shadow/sm | shadow/md renamed | 0 2 4 black-7-5 (`--bs-box-shadow-sm`) |
| shadow/default | 0 1 3 + 0 1 2 black-10 | 0 8 16 black-15 (`--bs-box-shadow`) |
| shadow/lg | 0 10 15 + 0 4 6 black-10 | 0 16 48 black-17-5 (`--bs-box-shadow-lg`) |
| shadow/card | - | 0 3 16 card-5 (`.card`) |
| shadow/dropdown | shadow/topbar-dropdown renamed | 0 4 12 black-15 (`_PmStyles`) |
| shadow/sidebar-glow | - | inner shadow, yellow-49 (side bar, offsets to measure) |
Done: the last 3 `legacy-fm/alpha/*` deleted. To measure on staging: side bar glow offsets, pill and badge line heights (11 and 12 are estimates).

## Staging check (2026-12-15, Salma, computed styles, Dark and Light)
Corrections made after measuring PM Schedules on staging:
- Body is 12.992 / 19.488 (0.812rem), not 13 / 19.5: `font-size/body`, `line-height/body` set exactly.
- Two title styles: `topbar-title` 20 / 24 700 (H3 in the top bar) and `page-title` 20 / 24 **500** (H4 page heading).
- `nav/medium` 13 / 20 500 (side bar items, new `font-size/nav` 13); `body/medium` 12.992 / 19.488 500 (buttons, th, sort label).
- `badge` 9.744 / 9.744 700 (line height = size). `pill` 11 / 11 700 confirmed.
- New `small/semibold` 11.368 / 17.052 600 (filter "Status:" label, Bootstrap `.small`).
- New `alpha/yellow-3` + `surface/menu-active-bg` (active side bar item, both modes).
- `shadow/sidebar-glow` inset 0 0 2 yellow-49 (Dark only). `shadow/card` is Light only (Dark: none).
- Findings: Light page heading stays #D9E1EC (Dark color) on staging; Light subtitle is #000000; Reset link green #7ADC9E (Bootstrap leftover).
- Not measured: form label line height (Add PM Jobs page not reached); label stays 12 / 16 500.

## Decision: round decimals to the 8-point grid (Salma, 2026-12-15)
Replaces "values copied exactly, never snapped" for decimal values only. Line heights and radius -> nearest multiple of 4; font sizes -> nearest whole number; a line height is never below its font size. Whole numbers (10, 23, 38, 42, 46) are unchanged.
| Variable | Code / staging | Figma now |
|---|---|---|
| radius/default | 6.4 (0.4rem) | 8 (same as radius/md) |
| font-size/body / line-height/body | 12.992 / 19.488 | 13 / 20 |
| font-size/2xs / line-height/2xs | 9.744 / 9.744 | 10 / 12 |
| font-size/small / line-height/small | 11.368 / 17.052 | 11 / 16 |
| line-height/subtitle | 16.8 | 16 |
The code values stay as findings for the developers (use the rounded values in code).

## Next
- Table 3 Spacing: keep `space/*`; control padding 8.27 x 15.2 is off-scale (finding).
- Table 4 Radius: default 6.4 (`0.4rem`) for buttons and inputs, 8 for search / filter / sort groups, 10 for side bar items, 12 for table corners and rounded-4 cards (staging check), pill.
- Table 5 Size: button and input 38, search / filter / sort 46, side bar item 42, top bar icon button 48, status pill 23.
- Table 6 Typography: Be Vietnam Pro, body 13 / 19.5, page title 20 / 24 700, subtitle 14, label 12 / 500, pill 11 / 700, chip and badge 9.7 / 700, nav 13 / 20 500.
- Table 7 Effects: Bootstrap shadows, card 0 3 16 rgba(142,134,171,.05), side bar inset yellow glow rgba(245,239,28,.49).
