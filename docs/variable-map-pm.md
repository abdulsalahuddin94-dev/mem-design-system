# Variable map, PM source (draft for approval, table by table)

Values come from the PM pages' CSS (Bootstrap `:root` / `[data-bs-theme=dark]` in `SyntroTheme/css/bootstrap.min.css`, `app.min.css`, `PurpleTheme.css`, `darkTheme.css`, `_PmStyles.cshtml`) and are confirmed against pixels of Abdul's staging screenshots (PM Schedules, PM Classifications, Dark). The PM code has no primitive names (only hex), so primitives are named by hue and step; the semantic names follow the Bootstrap variable each value comes from.

## Table 1: Primitives (proposed)
| Name | Hex | From (code) | Seen on staging (Dark) |
|---|---|---|---|
| indigo/200 | #CFB1FF | `_PmStyles`, filter text and count badge | Filter label and badge |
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
| gray/950 | #2B2D3B | `--bs-body-color` (light), `--bs-dark` | |
| gray/1000 | #000000 | `--bs-black` | |
| green/400 | #22C5AD | `--bs-success` | |
| cyan/400 | #41CBD8 | `--bs-info` | |
| orange/400 | #FF9F43 | `--bs-warning` | |
| red/400 | #EF4D56 | `--bs-danger` | |
| yellow/400 | #F5EF1C | brand accent (logo, side bar glow) | logo corner |
| alpha/white-6 | #FFFFFF0F | `.card`, `.bg-light`, top bar buttons (dark) | menu button |
| alpha/black-15 | rgba(0,0,0,.15) | `--bs-box-shadow`, `_PmStyles` | shadows |

Findings (not primitives): near-duplicates of the primary (`#7E89BF`, `#7D88C1`, `#848CC4`, `#868EC7`), the Bootstrap green leftovers (`--bs-link-color` dark `#7ADC9E` makes the Reset link green, focus ring `rgba(34,197,94,.25)`), `.form-control` dark `#373747` while staging shows `#29292F`, the Bootstrap greys `#212529`, `#6C757D`, `#DEE2E6`, `#0D6EFD` from leftover default classes.
