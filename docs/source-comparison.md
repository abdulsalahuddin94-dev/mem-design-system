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
