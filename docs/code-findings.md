# Code findings for the developers (FormMgmt)

Decision (Abdul, 2026-12-15): the design system matches the code exactly for now. These differences and conflicts are listed for the developers to review. Each one is also shown in Figma on the page `➜ Code Findings` (in ⭐Setup) once the text styles exist.

| # | Area | Finding | Where in FormMgmt | Suggestion |
|---|---|---|---|---|
| 1 | Color | `--map-pin-fill` in Light is a raw `81 91 146`, equal to `--indigo-300`; Dark uses `var(--purple-200)` | `colors.css` line 110 | write `var(--indigo-300)` |
| 2 | Color | `--overlay-backdrop` is raw `rgba(17,24,39,.4)` / `rgba(3,7,18,.72)`, not from the palette | `colors.css` lines 185, 277 | add primitives or use a gray step |
| 3 | Color | `GeneralStyle.css` wraps `--overlay-backdrop` in `rgb(var(...))`, which is invalid CSS because the variable holds `rgba()` | `Shared/css/GeneralStyle.css` line 706 | use `var(--overlay-backdrop)` |
| 4 | Color | Near duplicates: `--blue-300` 97 191 255 vs `--blue-400` 97 192 255; `--red-300` 255 154 143 vs `--red-400` 255 144 144 | `colors.css` primitives | merge or separate them clearly |
| 5 | Color | `--orange-100` is 255 232 119 (yellow), between orange-0 and orange-200 (255 208 183): looks like a typo | `colors.css` primitives | check the intended value |
| 6 | Color | Ramps out of lightness order: `--purple-200` (200 181 230) is darker than `--purple-300` (207 177 255) | `colors.css` primitives | reorder or rename |
| 7 | Color | Dark `--primary` uses purple-100 while `--primary-medium` / `--primary-dark` use purple-200 / 300, so the order differs from Light | `colors.css` lines 196-201 | confirm the order |
| 8 | Contrast | On white (Light), small text fails WCAG AA 4.5:1: success 3.16, info 2.88, warning 2.34, caution 2.34, placeholder 2.61; description 4.49 | Semantic Light | use the `-dark` step for text on white |
| 9 | Type | `font-bold` (700) is used 4 times but the app loads Be Vietnam Pro 300-600 only, so 700 is synthesized | `bootstrap.min.css` @import | load 700 or use semibold |
| 10 | Type | Off-scale font sizes: 8, 10, 11, 13, 15 px (`text-[10px]`, `text-[11px]`, date-picker 15px, toast 13px) | Views/FM, `date-picker.css`, `fm-page.css` | snap to the scale or add steps |
| 11 | Radius | Off-scale radius: 14px (data-table mobile card), 20px (date-range ends) | `data-table.css`, `date-picker.css` | use 16 / full |
| 12 | Size | Off-scale heights: `h-[26px]` (7 uses), `h-[30px]` (3) | Views/FM | use h-6 / h-8 |
| 13 | Shell | Inside the shared filter, `.text-primary` is hardcoded `#7E89C1`, not a token | `fm-page.css` last rule | map to a token |
| 14 | Shadow | One-off shadows: date-picker `0 10px 32px rgba(0,0,0,.18)`, table avatar `0 1px 4px rgba(16,30,54,.12)` | `date-picker.css`, `data-table.css` | use shadow-lg / shadow |
| 15 | Icon color | `_PauseIcon` uses #3559E9; `_ActivateIcon` uses #1A7F4B / #E6F9F0: not in the palette | `Views/FM/Shared/Icons` | map to blue/info and green/success tokens |
| 16 | Icon color | Status icons (Activate, Deactivate, DeleteModal, Information, WarningModal, Error, Success) and #F6F6F6 cut-outs use fixed hex, so they do not follow Dark mode | `Views/FM/Shared/Icons` | use `currentColor` or CSS variables |

---

# PM source findings (2026-12-15, after the source changed to the PM pages)
The DS now follows the PM pages. Findings 1-17 above describe the Forms Management code; **the Forms Management pages as a whole must be fixed to follow the PM-based DS** (colors, radius, sizes, icons).

| # | Area | Finding | Where |
|---|---|---|---|
| 18 | Contrast | White text on `#7E89C1` (primary buttons) is 3.4:1, fails WCAG AA for 13px text | `.btn-primary`, all PM pages |
| 19 | Color | `Reset` (`btn-link`) is green `#7ADC9E` in Dark: Bootstrap's leftover `--bs-link-color` | `_DynamicFilter.cshtml` |
| 20 | Color | Focus ring and `.btn-primary` shadow are Bootstrap green `rgba(34,197,94,…)`; `--bs-primary-rgb` is still 34,197,94; `link-hover-color #1B9E4B`; active border `#1DA750` | `SyntroTheme/css/bootstrap.min.css`, `app.min.css` |
| 21 | Component | The Filter button and its count badge (`#CFB1FF`) come from the Forms Management filter, inside PM pages | PM Schedules and list pages |
| 22 | Type | Form labels use `font-family: sans-serif !important`, not Be Vietnam Pro | `PurpleTheme.css` `.form-label` |
| 23 | Color | Dashboard up / down numbers use `#2ECC71` / `#E74C3C`, not the status colors | PM Dashboard |
| 24 | Color | Calendar uses FullCalendar and Bootstrap defaults (`#3498DB`, `#0D6EFD`, `#FD7E14`, `#3A4A5A`, `#E4E6EB`, `#212529`), not the DS | PM Calendar, `_PmStyles.cshtml` |
| 25 | Color | Near-duplicates of the primary: `#7E89BF`, `#7D88C1`, `#848CC4` (links), `#868EC7`, `#878FC7` | `_PmStyles.cshtml`, `PurpleTheme.css` |
| 26 | Color | `.form-control` Dark is `#373747` in `PurpleTheme.css`, but staging renders inputs `#25262A` and search groups `#29292F` | `PurpleTheme.css`, `darkTheme.css` |
| 27 | Color | `body` background set three times (`#1E1E2F`, `#12131A`, `rgb(31,31,37)`); only the last wins | `PurpleTheme.css`, `darkTheme.css` |
| 28 | Color | Leftover Bootstrap greys and blue in PM views (`#212529`, `#6C757D`, `#DEE2E6`, `#0D6EFD`) | PM views |

## PM Button (2026-12-15, Salma, from staging)
- `.btn-primary` focus ring is Bootstrap green `rgba(67,206,118,.5)` and the active border `#1DA750`: leftovers from the default theme. DS uses `border/focus-ring` (primary at 50%).
- White text on `#7E89C1` is 3.4:1, below 4.5:1 for 13px text.
- Button sizes are decimals (37.7 / 45.1 high, padding 8.272 x 15.2, radius 6.4); DS rounds them to 38 / 44, 8 x 16, radius 8.
- Top bar icon buttons use radius 20% (9.6 on 48); DS rounds to 8 (radius/role/inner). No hover style on .nav-icon or the sort button.
- Status pills: every status (Active, Postponed, Canceled ...) uses the same `.bg-light-subtle` style; no color per status.
- Reset link and the applied-filter × are Bootstrap green `#7ADC9E` in Dark (`--bs-link-color` leftover); Light is `#7E89C1`. DS uses primary in both.
- Applied filter chip text stays `#D9E1EC` in Light on `#F4F6F9` (low contrast) when the theme is switched.
- Pagination: Disabled links (First / Previous on page 1) look the same as enabled ones.
- Dashboard Active tile: success-green circle with a primary icon and number (other tiles match circle and icon).
- Stat label Light color is #000000 while the table subtitle uses #94A3B8: two muted text colors.
- Decimal sizes rounded: stat number line height 19.2 -> 20, empty title 15.59 -> 16, skeleton 1em -> 12, page link 33.1 -> 32.
- Toast (Notyf): white text on success #28A745 is 3.1:1 and on info #17A2B8 3.0:1 (below 4.5). Toast greens/reds differ from the app's status colors (#22C5AD / #EF4D56).
- Toast padding 17 x 15 and radius 2 are off the 4-grid (built 16 x 16, radius 2 kept).
- Modal (SweetAlert2): Confirm is green and Cancel red on a delete question, so red means "keep". Popup bg equals the page bg (#1F1F25) in Dark, with only the 40 % backdrop to separate it. Default SweetAlert warning colors (#F8BB86) are outside the palette.
- Breadcrumb exists only in FM (Tailwind classes, #A0A0A0 / #DEC9FF), not in the Bootstrap PM pages.
- Tabs: in FM code (_Tabs.cshtml) but on no staging page yet; Figma follows the NERA "Tab · Count" design. Count pill padding 1 x 5 is off the 4-grid.
- Table: header cells pad 12 left, body cells 16, so column text does not line up. Light rows add a 5 px bottom border on top of the 8 px gap. Light header bg is a 2 % violet, unlike other Light surfaces.
- Page title is an h4 (should be the page's main heading). Top bar side padding 27 (built 28).
- Light title color #2E303E differs from the emphasis token #2C2E3C (W5).
- Inputs and selects: no focus style (border and shadow unchanged) and no disabled style. Light input border stays #333547 (dark). Checked checkbox in Dark keeps the dark box with only an indigo border.
- Radios: FM Form settings use native radios (accent-color #DEC9FF) instead of the Bootstrap .form-check-input used by PM checkboxes. No switch on any staging page.
- Filter drawers: back chevron is green (#7ADC9E / #7CBAAC, .btn-link), outside the indigo theme. Search input borders differ: icon part #333547, input #7A7D8C. Drawer radius 15 (built 16).
- Date fields: PM uses native type=date (shows "dd-----yyyy" on staging, native popup); FM uses a custom .dp-popup picker. Two date pickers in one product.
- FM builder: inputs are 40 high on #1D1D1F (PM inputs 38 on #25262A); FM modal buttons (outlined Cancel, lilac Save, 36 high) differ from the PM Button; icon boxes radius 6 (built 8). FM radios are border-only #9797A5 (built with the PM Radio).
- Side bar: tagline and glow line are CSS gradients (kept raw in Figma); Light sidebar measured #363A5A vs token #383C5D.
