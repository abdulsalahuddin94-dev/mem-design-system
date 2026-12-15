# Source comparison: FM (what we built) vs PM / SyntroTheme (the rest of the app)

Abdul (2026-12-15 12:52): the Forms Management pages do not follow the MEM design system and need fixing themselves. The rest of the app (PM pages: Classifications, Types, Doc Types, Jobs, Calendar, Dashboard) uses Bootstrap + `SyntroTheme`. This file compares the two so Abdul can decide the source. **Nothing in Figma or the tokens has been changed yet.**

Sources read (read only): `wwwroot/StaticFiles/MEM/SyntroTheme/css/bootstrap.min.css` (`:root` and `[data-bs-theme=dark]` vars), `app.min.css`, `PurpleTheme.css`, `darkTheme.css`, `Views/PreventiveMaintenance/_PmStyles.cshtml`.

## Key difference: the PM side is not a token system
Bootstrap gives one `--bs-primary` and a few body / border / radius vars; the PM look (dark backgrounds, inputs, cards, select2, date picker) is set by about 150 hard-coded hex values in `_PmStyles.cshtml`, `PurpleTheme.css` and `darkTheme.css`, often overriding each other (`body` is set to `#1E1E2F`, then `#12131A`, then `rgb(31,31,37)`). There is no primary scale (no light / dark steps) and no semantic layer.

## Side by side
| Area | Built from FM (now in Figma) | PM / SyntroTheme | Same? |
|---|---|---|---|
| Font | Be Vietnam Pro 300-600 | Be Vietnam Pro (`--bs-font-sans-serif`) | ✅ same |
| Body size | 13px (0.812rem), line 1.5 | 0.812rem, line 1.5 | ✅ same |
| Form label | `text-sm/medium` 14 | 12px, weight 500, `sans-serif` (!) | ❌ |
| Primary, Light | `#515B92` (indigo-300) | `#7E89C1` | ❌ |
| Primary, Dark | `#DEC9FF` (purple-100), dark text | `#7E89C1` (same as Light), white text; `#868EC7` in date picker | ❌ |
| Primary scale | 6 steps per mode | none | ❌ |
| Secondary | none (neutral) | `#95A0C5` | ❌ |
| Success / Danger / Warning / Info | FM status colors | `#22C5AD` / `#EF4D56` / `#FF9F43` / `#41CBD8` | ❌ (check each) |
| Page bg, Dark | `#1D1D1F` (gray-800) | `rgb(31,31,37)` `#1F1F25` (last rule wins) | close |
| Card / section bg, Dark | `#121319` (gray-900) | `#121319` | ✅ same |
| Top bar / side bar, Dark | (not in FM) | `#12131A` | n/a |
| Input bg, Dark | `#1D1D1F` | `#373747` (`.form-control`) | ❌ |
| Border, Dark | `#46464F` | `#333547` | ❌ |
| Text, Dark | main titles near white | `#D9E1EC` body, `#AAB0B9` secondary | ❌ |
| Page bg, Light | `#F6F6F6` | `#F0F0F0` | close |
| Border, Light | `#D4D4D4` | `#E2E7F1` | ❌ |
| Radius | 4 / 6 / 8 / 12 / 16 | 0.25 / 0.4 / 0.5 / 1 / 2 rem (4 / 6.4 / 8 / 16 / 32) | partly |
| Shadows | FM shadow / md / lg | Bootstrap sm / default / lg | ❌ |
| Focus ring | none in code | 0.25rem, green `rgba(34,197,94,.25)` (Bootstrap leftover) | ❌ |
| Buttons | `h-9 px-6 rounded-lg`, 14 / 500 | Bootstrap `.btn` (~36 high), `#7E89C1` + white | close size, color differs |
| Icons | 91 FM SVG partials | Font Awesome / Remix icons | ❌ |

Bootstrap leftovers to note: `--bs-primary-rgb` and `--bs-focus-ring-color` are still Bootstrap green (34,197,94), and `link-hover-color` is `#1B9E4B` (green).

## Contrast check
- White text on `#7E89C1`: **3.4:1**, fails WCAG AA for normal text (needs 4.5).
- Dark text on `#7E89C1`: about 4.9:1, passes.
- Dark text on `#DEC9FF` (FM dark primary): over 11:1.

## What stays if PM becomes the source
- Collections and their structure (Primitives, Semantic Dark / Light, Spacing, Radius, Size, Typography), Dark first, naming style, text style names, page layout, docs pages (they rebind automatically).
- Font family and body size (same in both).
- Spacing and Size scales (Tailwind / Bootstrap steps are compatible; PM has no own scale).
- Components keep their structure and bindings; only the values they resolve to change.

## What changes
- Primitive colors: add the PM palette (`#7E89C1`, `#95A0C5`, `#868EC7`, the PM dark greys, the Bootstrap status colors); the FM-only palette stays only if PM screens use it.
- Semantic Dark and Light values: re-pointed to the PM primitives (primary, bg, input, border, text, status).
- Radius steps (6.4 vs 6), shadows, form label style, icon set (FA / Remix vs FM SVGs: needs a decision).
- Code Findings page: rewritten so FM becomes the list of "FM pages must be fixed to follow the DS".

## Size of the rework
- Medium: about 1 session for the Foundation values (variables keep their names, so the Button and docs pages update by themselves), plus a decision on icons. The token extraction is slower than FM because the PM values are spread across hard-coded CSS, so staging screenshots are needed to confirm what actually wins on screen.

---

# PM extraction (draft, not written to Figma)

Source = the PM pages in the left sidebar (Dashboard, Calendar, Classifications, Types, Doc Types, Active / Completed / All Jobs, Add PM Jobs). Stylesheets they load (`Shared/SyntroTheme/_ThemeStyles.cshtml`, in order): `bootstrap.min.css`, `icons.min.css`, `app.min.css`, `lexend-mega.css`, `remixicon.css`, fullcalendar, select2, sweetalert2, `select2comp.css`, `purpletheme.css`, `darktheme.css`, plus `PreventiveMaintenance/_PmStyles.cshtml`. Later files win. Values marked (staging) must be confirmed on staging before they are written.

## Draft per table (old FM value -> PM value)
### Table 1: Primitives
- Replace the FM Tailwind palette with the PM palette: primary `#7E89C1`, primary hover `#8088C0` @75%, date-picker accent `#868EC7`, secondary `#95A0C5`, success `#22C5AD`, info `#41CBD8`, warning `#FF9F43`, danger `#EF4D56`, light `#F4F6F9`, dark `#2B2D3B`; dark greys `#121319`, `#12131A`, `#1F1F25`, `#1E1E2F`, `#121115`, `#202221`, `#25282D`, `#29292F`, `#303036`, `#333547`, `#373747`, `#3A3B40`; text `#D9E1EC`, `#AAB0B9`, `#96A0B5`; light greys `#F0F0F0`, `#F5F5F5`, `#E2E7F1`. The PM side has no ramps: each value becomes one primitive (names by hue and step, e.g. `indigo/400 = #7E89C1`), to agree with Abdul.

### Table 2: Semantic (Dark default / Light)
| Role | FM Dark -> PM Dark | FM Light -> PM Light |
|---|---|---|
| primary | `#DEC9FF` -> `#7E89C1` | `#515B92` -> `#7E89C1` |
| on-primary (button text) | `#121319` -> `#FFFFFF` (3.4:1, finding) | `#FFFFFF` -> `#FFFFFF` |
| page-bg | `#1D1D1F` -> `#1F1F25` (staging) | `#F6F6F6` -> `#F0F0F0` |
| main-section-bg / card | `#121319` -> `#121319` | `#FFFFFF` -> `#F5F5F5` (`--bs-secondary-bg`) |
| top bar / side bar | n/a -> `#12131A` | n/a (staging) |
| table row / row hover | -> `#121115` / `#303036` | (staging) |
| input-bg | `#1D1D1F` -> `#373747` | `#FFFFFF` -> `#F5F5F5` (card bg) |
| border | `#46464F` -> `#333547` | `#D4D4D4` -> `#E2E7F1` |
| text main / body | near white -> `#D9E1EC`, emphasis `#FFFFFF` | -> `#2B2D3B`, emphasis `#000000` |
| text secondary | -> `#AAB0B9` | -> `#96A0B5` |
| success / info / warning / danger | FM status -> `#22C5AD` / `#41CBD8` / `#FF9F43` / `#EF4D56` (both modes) | same |

### Table 3: Spacing
Bootstrap spacers (0.25 / 0.5 / 1 / 1.5 / 3 rem = 4 / 8 / 16 / 24 / 48) plus the Tailwind-like steps we have. Keep our `space/*` scale; add none unless a PM value is missing. Control padding `0.517rem x 0.95rem` (8.3 x 15.2) is off-scale (finding).

### Table 4: Radius
`0.25 / 0.4 / 0.5 / 1 / 2 rem` = 4 / 6.4 / 8 / 16 / 32, pill 50rem. Default (buttons, inputs, cards) 6.4 instead of FM 8 (`rounded-lg`). `_PmStyles` also uses 4, 6, 8, 10, 12 px.

### Table 5: Size
Button and input height 38 (13px x 1.5 + 2 x 0.517rem + 2px border) instead of FM 36; small button (`btn-sm`) about 31; `btn-xs` icon button (staging).

### Table 6: Typography
Font Be Vietnam Pro (same). Body 13 / 1.5 (same). Button 13 / 500 (FM 14 / 500). Form label 12 / 500 (FM 14). Headings and `_PmStyles` sizes: 0.7, 0.75, 0.8, 0.875, 1.5 rem; weights 500 / 600 / 700 (700 is not loaded; finding stays). Page title size (staging).

### Table 7: Effects
`--bs-box-shadow-sm` 0 2 4 rgba(0,0,0,.075), default 0 8 16 rgba(0,0,0,.15), lg 0 16 48 rgba(0,0,0,.175); card 0 3 16 rgba(142,134,171,.05); `_PmStyles` 0 4 12 rgba(0,0,0,.15).

### Icons
PM pages use Remix Icon (`ri-*`, most), Line Awesome (`las la-*`), Font Awesome (`fa-*`) and a few Iconoir. The 91 FM SVG icons are not used on PM pages. Decision needed: one icon set for the DS (Remix is the most used).

### Components seen on PM pages (re-check of the 47-item inventory)
Button (`btn-primary`, `btn-outline-primary rounded-pill`, `btn-light border text-* rounded-3` action buttons, `btn-link`, `btn-xs` icon button, `btn-close`), Form control / Select2, Badge (`rounded-pill`, subtle with border), Custom table (row bg, hover, header `#673AB7` @4%), Table skeleton, List pager, No data found, Sort select, Dynamic filter, Change record order (drag rows), Card, Modal, Date range picker, Full calendar, Dashboard stat cards and charts, Side bar, Top bar, Footer. The FM-only items (stepper, form builder, nested filter drawer, tab group input) leave the DS list; PM-only items (calendar, dashboard charts, record order, sort select) join it. A new tracker is written after the Foundation is approved.

### Bootstrap leftovers (findings)
Green focus ring `rgba(34,197,94,.25)`, `--bs-primary-rgb 34,197,94`, `link-hover-color #1B9E4B`, `.btn-primary` active border `#1DA750`, `primary-text-emphasis #0E4F26`, `.btn-primary` shadow `rgba(34,197,94,.35)`.
