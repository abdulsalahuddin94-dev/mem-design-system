# MEM Design System: source inventory

Read only from the local FormMgmt repo (branch `staging`, commit `ca135b7`, 2026-12-13). Nothing in FormMgmt was changed.
All paths below are relative to `FormMgmt/MEM.Extra.UI/wwwroot/StaticFiles/MEM/` unless they start with `Views/`.

## 1. Where the tokens live

| What | File | Notes |
|---|---|---|
| Color palette (Primitives + Semantic, Light / Dark) | `Shared/Modules/FM/lib/tailwind-css/css/colors.css` | Already split into "1. PRIMITIVES", "2. SEMANTIC LIGHT", "3. SEMANTIC DARK". Values are space-separated RGB channels used as `rgb(var(--x) / alpha)`. |
| Tailwind theme | `Shared/Modules/FM/lib/tailwind-css/js/tailwind.config.js` | Maps the semantic CSS variables to Tailwind color names. `darkMode: ['selector','[data-bs-theme="dark"]']`. Spacing, radius, font size, line height are NOT extended, so they are Tailwind defaults (4px spacing step, root 16px). One custom shadow `topbar-dropdown`. |
| Font family | `SyntroTheme/css/bootstrap.min.css` | `--bs-font-sans-serif: "Be Vietnam Pro"`, loaded from Google Fonts weights 300;400;500;600. Body size `0.812rem` (13px), line height 1.5. |
| FM page base + toasts | `Shared/Modules/FM/Shared/css/fm-page.css` | Toast: radius 12px, padding 10x20, title 16/600/1.3, message 13/400/1.4. |
| Tables | `Shared/Modules/FM/Shared/css/data-table.css` | Header 14/600 padding 14x16 on `table-header-bg`; container radius 16px; mobile card radius 14px. |
| Date picker | `Shared/Modules/FM/Shared/css/date-picker.css` | Popover radius 12, padding 12, shadow `0 10px 32px rgba(0,0,0,.18)`; month title 15px; range ends radius 20px. |
| Filter drawer, stepper | `Shared/Modules/FM/Shared/css/filter-drawer.css`, `stepper.css` | Only token colors. Checkbox radius 4px, border 2px `neutral-300`. |
| Components (markup) | `Views/FM/Shared/Components/*.cshtml`, `Views/FM/Shared/Components/Form/*.cshtml` | Tailwind classes only, no hardcoded hex (0 found outside icon SVGs). |

Other theme files (`SyntroTheme/css/PurpleTheme.css`, `darkTheme.css`, `app.min.css`) belong to the PM shell around the FM pages (Bootstrap), not to this DS. Two shell values leak into FM: `.text-primary { color:#7E89C1 }` inside the shared filter (`fm-page.css` last rule) and the dark `.modal-content` `rgb(31,31,37)` that FM overrides.

## 2. Usage counts in FM markup and scripts (Views/FM + Modules/FM, icons excluded)

- **Font size:** `text-sm` 122, `text-xs` 81, `text-lg` 14, `text-base` 14, `text-xl` 1, `text-2xl` 1; off-scale: `text-[10px]` 4, `text-[11px]` 2, `text-[14px]` 2, `text-[18px]` 1, `text-[8px]` 1, `text-[0.78rem]` 1.
- **Weight:** `font-medium` 76, `font-normal` 42, `font-semibold` 18, `font-bold` 4 (700 is not loaded from Google Fonts: the browser fakes it).
- **Size + weight pairs:** sm/inherit 53, xs/inherit 49, sm/medium 44, xs/normal 15, sm/normal 11, base/medium 7, lg/semibold 7, lg/inherit 6, xs/medium 6, base/inherit 3, xl/semibold 1, base/semibold 1, sm/semibold 1.
- **Radius:** `rounded-lg` 58, `rounded-full` 27, `rounded-xl` 14, `rounded-2xl` 9, `rounded` 9, `rounded-md` 8, `rounded-[4px]` 1; CSS: 12px, 16px (1rem), 14px (0.875rem), 6px, 8px, 20px, 50%.
- **Gap:** `gap-2` 66, `gap-3` 31, `gap-1` 31, `gap-4` 16, `gap-1.5` 15, `gap-2.5` 8, `gap-0.5` 4, `gap-5/6/8` 1 each.
- **Padding:** `px-6` 19, `px-3` 16, `px-4` 13, `px-3.5` 11, `px-2` 10, `px-5` 7, `p-4` 6, `py-2` 6, `px-8` 5, `px-10` 4, `py-2.5` 4, `pb-10` 4, `py-16` 2 ...
- **Control heights:** `h-10` (40) 10 (text input), `h-9` (36) 13, `h-8` (32) 4; off-scale `h-[26px]` 7, `h-[30px]` 3.
- **Shadow:** `shadow-none` 13, `shadow-lg` 9, `shadow` 3, `shadow-md` 1, one arbitrary white glow (dark mode).
- **Color classes (top):** main-titles 96, primary 63, border 54, danger 51, sub-titles 50, description 49, input-bg 28, placeholder 27, border-darker 23, main-section-bg 22, tags-bg 17, neutral-0 14 ...

## 3. Colors as written in colors.css (hex computed from the RGB channels)

| Primitive | Hex | colors.css line |
|---|---|---|
| `purple-0` | `#F1EDF9` | 6 |
| `purple-50` | `#EFE4FF` | 7 |
| `purple-100` | `#DEC9FF` | 8 |
| `purple-200` | `#C8B5E6` | 9 |
| `purple-300` | `#CFB1FF` | 10 |
| `purple-400` | `#9747FF` | 11 |
| `purple-500` | `#38304C` | 12 |
| `indigo-0` | `#FBF8FF` | 14 |
| `indigo-50` | `#F0EFFF` | 15 |
| `indigo-100` | `#DEE4FF` | 16 |
| `indigo-200` | `#A2A9CF` | 17 |
| `indigo-300` | `#515B92` | 18 |
| `indigo-400` | `#0B154B` | 19 |
| `gray-0` | `#FFFFFF` | 21 |
| `gray-50` | `#F6F6F6` | 22 |
| `gray-100` | `#E5E7EB` | 23 |
| `gray-200` | `#E0E0E0` | 24 |
| `gray-300` | `#D4D4D4` | 25 |
| `gray-400` | `#A0A0A0` | 26 |
| `gray-500` | `#767680` | 27 |
| `gray-600` | `#46464F` | 28 |
| `gray-700` | `#292931` | 29 |
| `gray-800` | `#1D1D1F` | 30 |
| `gray-900` | `#121319` | 31 |
| `gray-950` | `#000000` | 32 |
| `red-0` | `#FFF1F1` | 34 |
| `red-50` | `#FFE7E7` | 35 |
| `red-100` | `#FFC8C2` | 36 |
| `red-200` | `#FFBBBB` | 37 |
| `red-300` | `#FF9A8F` | 38 |
| `red-400` | `#FF9090` | 39 |
| `red-500` | `#FF6767` | 40 |
| `red-600` | `#DC2626` | 41 |
| `red-700` | `#C7222E` | 42 |
| `red-800` | `#9E0000` | 43 |
| `red-900` | `#310303` | 44 |
| `blue-0` | `#E2F4FF` | 46 |
| `blue-50` | `#DAEAFF` | 47 |
| `blue-100` | `#A6DDFF` | 48 |
| `blue-200` | `#9FD8FF` | 49 |
| `blue-300` | `#61BFFF` | 50 |
| `blue-400` | `#61C0FF` | 51 |
| `blue-500` | `#18A1FF` | 52 |
| `blue-600` | `#0E9DFF` | 53 |
| `blue-700` | `#006BB3` | 54 |
| `blue-800` | `#0060A2` | 55 |
| `blue-900` | `#151E2F` | 56 |
| `light-blue-400` | `#94E2FF` | 58 |
| `green-0` | `#E3FFFA` | 60 |
| `green-50` | `#D7FFF7` | 61 |
| `green-100` | `#C4F7EE` | 62 |
| `green-200` | `#B2FFF0` | 63 |
| `green-300` | `#7CFFE5` | 64 |
| `green-400` | `#7FD6C8` | 65 |
| `green-500` | `#03D5AB` | 66 |
| `green-600` | `#00A483` | 67 |
| `green-700` | `#007D6C` | 68 |
| `green-800` | `#00584C` | 69 |
| `green-900` | `#001D17` | 70 |
| `yellow-0` | `#FFF6E1` | 72 |
| `yellow-50` | `#FFF2E6` | 73 |
| `yellow-100` | `#FFEBA9` | 74 |
| `yellow-200` | `#FFE0B3` | 75 |
| `yellow-300` | `#FFDE70` | 76 |
| `yellow-400` | `#FAC775` | 77 |
| `yellow-500` | `#FFBC1C` | 78 |
| `yellow-600` | `#E99800` | 79 |
| `yellow-700` | `#B28800` | 80 |
| `yellow-800` | `#A75302` | 81 |
| `yellow-900` | `#442614` | 82 |
| `orange-0` | `#FFF8F5` | 84 |
| `orange-50` | `#FFF3ED` | 85 |
| `orange-100` | `#FFE877` | 86 |
| `orange-200` | `#FFD0B7` | 87 |
| `orange-300` | `#FFB994` | 88 |
| `orange-400` | `#FFA170` | 89 |
| `orange-500` | `#FF8A4C` | 90 |
| `orange-600` | `#D3713D` | 91 |
| `orange-700` | `#A7582E` | 92 |
| `orange-800` | `#7B3E1E` | 93 |
| `orange-900` | `#4F250F` | 94 |

| Semantic | Light | Dark | lines (L / D) |
|---|---|---|---|
| `primary-lighter` | `indigo-0` #FBF8FF | `purple-0` #F1EDF9 | 103 / 196 |
| `primary-light` | `indigo-50` #F0EFFF | `purple-50` #EFE4FF | 104 / 197 |
| `primary-medium` | `indigo-100` #DEE4FF | `purple-200` #C8B5E6 | 105 / 199 |
| `primary-dark` | `indigo-200` #A2A9CF | `purple-300` #CFB1FF | 106 / 200 |
| `primary` | `indigo-300` #515B92 | `purple-100` #DEC9FF | 107 / 198 |
| `primary-darker` | `indigo-400` #0B154B | `purple-400` #9747FF | 108 / 201 |
| `map-pin-fill` | raw #515B92 | `purple-200` #C8B5E6 | 110 / 203 |
| `danger-lighter` | `red-0` #FFF1F1 | `red-50` #FFE7E7 | 112 / 205 |
| `danger-light` | `red-100` #FFC8C2 | `red-200` #FFBBBB | 113 / 206 |
| `danger-medium` | `red-300` #FF9A8F | `red-400` #FF9090 | 114 / 207 |
| `danger` | `red-600` #DC2626 | `red-500` #FF6767 | 115 / 208 |
| `danger-dark` | `red-800` #9E0000 | `red-700` #C7222E | 116 / 209 |
| `info-lighter` | `blue-0` #E2F4FF | `blue-50` #DAEAFF | 118 / 211 |
| `info-light` | `blue-100` #A6DDFF | `blue-200` #9FD8FF | 119 / 212 |
| `info-medium` | `blue-400` #61C0FF | `blue-300` #61BFFF | 120 / 213 |
| `info` | `blue-600` #0E9DFF | `blue-500` #18A1FF | 121 / 214 |
| `info-dark` | `blue-700` #006BB3 | `blue-800` #0060A2 | 122 / 215 |
| `light-blue` | `light-blue-400` #94E2FF | `light-blue-400` #94E2FF | 125 / 218 |
| `success-lighter` | `green-0` #E3FFFA | `green-50` #D7FFF7 | 127 / 220 |
| `success-light` | `green-100` #C4F7EE | `green-200` #B2FFF0 | 128 / 221 |
| `success-medium` | `green-400` #7FD6C8 | `green-300` #7CFFE5 | 129 / 222 |
| `success` | `green-600` #00A483 | `green-500` #03D5AB | 130 / 223 |
| `success-dark` | `green-800` #00584C | `green-700` #007D6C | 131 / 224 |
| `warning-lighter` | `yellow-50` #FFF2E6 | `yellow-50` #FFF2E6 | 133 / 226 |
| `warning-light` | `yellow-200` #FFE0B3 | `yellow-100` #FFEBA9 | 134 / 227 |
| `warning-medium` | `yellow-400` #FAC775 | `yellow-300` #FFDE70 | 135 / 228 |
| `warning` | `yellow-600` #E99800 | `yellow-500` #FFBC1C | 136 / 229 |
| `warning-dark` | `yellow-800` #A75302 | `yellow-700` #B28800 | 137 / 230 |
| `caution-lighter` | `orange-0` #FFF8F5 | `orange-0` #FFF8F5 | 139 / 232 |
| `caution-light` | `orange-100` #FFE877 | `orange-100` #FFE877 | 140 / 233 |
| `caution-medium` | `orange-300` #FFB994 | `orange-300` #FFB994 | 141 / 234 |
| `caution` | `orange-500` #FF8A4C | `orange-500` #FF8A4C | 142 / 235 |
| `caution-dark` | `orange-700` #A7582E | `orange-700` #A7582E | 143 / 236 |
| `neutral-0` | `gray-0` #FFFFFF | `gray-900` #121319 | 145 / 238 |
| `neutral-50` | `gray-50` #F6F6F6 | `gray-800` #1D1D1F | 146 / 239 |
| `neutral-100` | `gray-100` #E5E7EB | `gray-700` #292931 | 147 / 240 |
| `neutral-200` | `gray-200` #E0E0E0 | `gray-600` #46464F | 148 / 241 |
| `neutral-300` | `gray-300` #D4D4D4 | `gray-500` #767680 | 149 / 242 |
| `neutral-400` | `gray-400` #A0A0A0 | `gray-400` #A0A0A0 | 150 / 243 |
| `neutral-500` | `gray-500` #767680 | `gray-300` #D4D4D4 | 151 / 244 |
| `neutral-600` | `gray-600` #46464F | `gray-200` #E0E0E0 | 152 / 245 |
| `neutral-700` | `gray-700` #292931 | `gray-100` #E5E7EB | 153 / 246 |
| `neutral-800` | `gray-800` #1D1D1F | `gray-50` #F6F6F6 | 154 / 247 |
| `neutral-900` | `gray-900` #121319 | `gray-0` #FFFFFF | 155 / 248 |
| `neutral-950` | `gray-950` #000000 | `gray-950` #000000 | 156 / 249 |
| `red-bg` | `red-0` #FFF1F1 | `red-900` #310303 | 158 / 251 |
| `blue-bg` | `blue-0` #E2F4FF | `blue-900` #151E2F | 159 / 252 |
| `green-bg` | `green-0` #E3FFFA | `green-900` #001D17 | 160 / 253 |
| `yellow-bg` | `yellow-50` #FFF2E6 | `yellow-900` #442614 | 161 / 254 |
| `caution-bg` | `orange-50` #FFF3ED | `orange-900` #4F250F | 162 / 255 |
| `purple-bg` | `purple-0` #F1EDF9 | `purple-500` #38304C | 163 / 256 |
| `green-30-bg` | `green-100` #C4F7EE @ 30% | `green-800` #00584C @ 30% | 164 / 257 |
| `neutral-70-bg` | `gray-500` #767680 @ 70% | `gray-900` #121319 @ 70% | 165 / 258 |
| `purple-50-bg` | `purple-0` #F1EDF9 @ 50% | `purple-500` #38304C @ 50% | 166 / 259 |
| `border` | `gray-300` #D4D4D4 | `gray-600` #46464F | 169 / 261 |
| `border-darker` | `gray-400` #A0A0A0 | `gray-500` #767680 | 170 / 262 |
| `main-titles` | `gray-900` #121319 | `gray-0` #FFFFFF | 172 / 264 |
| `sub-titles` | `gray-600` #46464F | `gray-300` #D4D4D4 | 173 / 265 |
| `description` | `gray-500` #767680 | `gray-400` #A0A0A0 | 174 / 266 |
| `placeholder` | `gray-400` #A0A0A0 | `gray-500` #767680 | 175 / 267 |
| `page-bg` | `gray-50` #F6F6F6 | `gray-800` #1D1D1F | 177 / 269 |
| `main-section-bg` | `gray-0` #FFFFFF | `gray-900` #121319 | 178 / 270 |
| `input-bg` | `gray-0` #FFFFFF | `gray-800` #1D1D1F | 179 / 271 |
| `tags-bg` | `gray-50` #F6F6F6 | `gray-700` #292931 | 180 / 272 |
| `row-hover` | `indigo-0` #FBF8FF | `gray-600` #46464F | 181 / 273 |
| `avatar-bg` | `gray-100` #E5E7EB | `gray-600` #46464F | 182 / 274 |
| `table-header-bg` | `gray-100` #E5E7EB | `gray-700` #292931 | 183 / 275 |
| `overlay-backdrop` | raw #111827 @ 40% | raw #030712 @ 72% | 185 / 277 |
| `static-white` | `gray-0` #FFFFFF | `gray-0` #FFFFFF | 186 / 278 |
| `static-black` | `gray-950` #000000 | `gray-950` #000000 | 187 / 279 |

## 4. Findings (reported, nothing changed)

1. `map-pin-fill` Light is a raw `81 91 146` (line 110) that equals `indigo-300`; Dark aliases `purple-200`.
2. `overlay-backdrop` is raw `rgba()` in both modes (lines 185 / 277), not from a primitive (#111827 / #030712 are not in the palette). `GeneralStyle.css:706` wraps it in `rgb(var(...))`, which is invalid CSS (that file is not loaded by the FM layout).
3. Near duplicates: `blue-300` #61BFFF vs `blue-400` #61C0FF (1 unit apart); `red-300` #FF9A8F vs `red-400` #FF9090.
4. Ramps that are not in lightness order: `purple-200` #C8B5E6 is darker than `purple-300` #CFB1FF; `orange-100` #FFE877 is yellow, not orange (looks like a typo next to `orange-200` #FFD0B7); `gray-100` #E5E7EB is cool-tinted while the rest of the gray ramp is pure gray.
5. Dark primary order: `primary` = purple-100, `primary-medium` = purple-200, `primary-dark` = purple-300; in Light the order is lighter < light < medium < dark < primary < darker.
6. `caution-*` and `warning-lighter` are the same in both modes.
7. Contrast on white (Light): `success` 3.16, `info` 2.88, `warning` 2.34, `caution` 2.34, `placeholder` 2.61 (below 4.5 for small text); `description` 4.49. Dark mode passes for all status colors. Borders 1.48 (Light) / 1.99 (Dark) are decorative.
8. Font weight 700 (`font-bold`, 4 uses) is not among the loaded weights (300-600).
9. Off-scale values used once or twice: font 8, 10, 11, 13, 15 px; radius 14, 20 px; heights 26, 30 px.
