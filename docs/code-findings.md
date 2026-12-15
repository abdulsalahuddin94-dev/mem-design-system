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
