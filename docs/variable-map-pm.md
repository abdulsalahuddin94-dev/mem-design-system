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

**Status:** Table 1 approved by Abdul 2026-12-15 13:00 and written to Figma (30 colors, read back 30/30). Renames gray/950 -> gray/550 and indigo/200 -> purple/200 approved 13:13. The 92 old FM primitives are renamed `legacy-fm/*` until Semantic is re-pointed, then deleted.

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

## Next tables (to propose, one at a time)
- Table 3 Spacing: keep `space/*`; control padding 8.27 x 15.2 is off-scale (finding).
- Table 4 Radius: default 6.4 (`0.4rem`) for buttons and inputs, 8 for search / filter / sort groups, 10 for side bar items, 12 for table corners and rounded-4 cards (staging check), pill.
- Table 5 Size: button and input 38, search / filter / sort 46, side bar item 42, top bar icon button 48, status pill 23.
- Table 6 Typography: Be Vietnam Pro, body 13 / 19.5, page title 20 / 24 700, subtitle 14, label 12 / 500, pill 11 / 700, chip and badge 9.7 / 700, nav 13 / 20 500.
- Table 7 Effects: Bootstrap shadows, card 0 3 16 rgba(142,134,171,.05), side bar inset yellow glow rgba(245,239,28,.49).
