# MEM Design System: variable map (proposal, not in Figma yet)

Source: `tokens/tokens.json` and `tokens/source-inventory.md` (FormMgmt `staging` @ `ca135b7`). Values are copied exactly from the code; nothing is snapped. Each table is approved separately before it is written to Figma.

Naming (proposal A, Recommended): the path follows the code. Color names follow `tailwind.config.js` keys (`primary.lighter` -> `primary/lighter`, `DEFAULT` -> `default`); flat keys keep their exact name inside a folder named after the config comment. Every variable gets Web Code syntax `rgb(var(--<css name>))` and its Tailwind class in the description, so a developer can search by the code name.
Proposal B: Web skill style `color/<group>/<role>` (for example `color/text/main-titles`). Same values, longer paths.

## Table 1: Primitives (collection `Primitives`, 1 mode `Value`, 81 colors + 11 alpha)

Name pattern: `<ramp>/<step>`, for example `indigo/300` = CSS `--indigo-300`.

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

Alpha primitives (Figma cannot add opacity to an alias, so the code's `rgb(var(--x) / a)` and raw `rgba()` become their own primitives; scope: fills and effects only):

| Variable | Value | From |
|---|---|---|
| `alpha/green-100-30` | #C4F7EE @ 30% | `--green-30-bg` Light |
| `alpha/green-800-30` | #00584C @ 30% | `--green-30-bg` Dark |
| `alpha/gray-500-70` | #767680 @ 70% | `--neutral-70-bg` Light |
| `alpha/gray-900-70` | #121319 @ 70% | `--neutral-70-bg` Dark |
| `alpha/purple-0-50` | #F1EDF9 @ 50% | `--purple-50-bg` Light |
| `alpha/purple-500-50` | #38304C @ 50% | `--purple-50-bg` Dark |
| `alpha/backdrop-light-40` | #111827 @ 40% | `--overlay-backdrop` Light (raw rgba in code) |
| `alpha/backdrop-dark-72` | #030712 @ 72% | `--overlay-backdrop` Dark (raw rgba in code) |
| `alpha/black-10` | #000000 @ 10% | Tailwind `shadow`, `shadow-md`, `shadow-lg` |
| `alpha/gray-4f-30` | #4F4F4F @ 30% | `boxShadow.topbar-dropdown` layer 1 |
| `alpha/gray-d1-15` | #D1D1D1 @ 15% | `boxShadow.topbar-dropdown` layer 2 |

## Table 2: Semantic (collection `Semantic`, modes `Light` / `Dark`, 70 colors, every value an alias)

Folders (from the comments in `tailwind.config.js`): `primary/`, `danger/`, `info/`, `success/`, `warning/`, `caution/`, `neutral/`, `color-bg/` (red-bg ... purple-50-bg), `border/`, `text/` (main-titles, sub-titles, description, placeholder), `surface/` (page-bg, main-section-bg, input-bg, tags-bg, row-hover, avatar-bg, table-header-bg), `static/` (static-white, static-black), `other/` (light-blue, map-pin-fill, overlay-backdrop).
Fix on create (same value, nothing visible changes): `map-pin-fill` Light raw 81 91 146 -> alias `indigo/300`; alpha tokens alias the alpha primitives above.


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

## Table 3: Spacing (collection `Spacing`, 1 mode, FLOAT, scope GAP + padding)

Tailwind default steps used in FM. Figma names cannot hold a dot, so `0.5` is written `0-5`; Code syntax keeps the Tailwind step (`p-0.5`).

| Variable | px | Tailwind |
|---|---|---|
| `space/0` | 0 | 0 |
| `space/0-5` | 2 | 0.5 |
| `space/1` | 4 | 1 |
| `space/1-5` | 6 | 1.5 |
| `space/2` | 8 | 2 |
| `space/2-5` | 10 | 2.5 |
| `space/3` | 12 | 3 |
| `space/3-5` | 14 | 3.5 |
| `space/4` | 16 | 4 |
| `space/5` | 20 | 5 |
| `space/6` | 24 | 6 |
| `space/7` | 28 | 7 |
| `space/8` | 32 | 8 |
| `space/10` | 40 | 10 |
| `space/16` | 64 | 16 |

## Table 4: Radius (collection `Radius`, 1 mode, scope CORNER_RADIUS)

| Variable | px | Tailwind | Uses |
|---|---|---|---|
| `radius/none` | 0 | rounded-none | - |
| `radius/default` | 4 | rounded | 9 + checkbox (filter-drawer.css) |
| `radius/md` | 6 | rounded-md | 8 + date-picker cells |
| `radius/lg` | 8 | rounded-lg | 58 (inputs, buttons) |
| `radius/xl` | 12 | rounded-xl | 14 + toast, date-picker popover |
| `radius/2xl` | 16 | rounded-2xl | 9 + table container (1rem), modals |
| `radius/full` | 9999 | rounded-full | 27 |
| `radius/role/inner` | -> default | | checkbox box, chip inside a field |
| `radius/role/element` | -> lg | | buttons, inputs, selects |
| `radius/role/container` | -> xl | | cards, popovers, toasts |
| `radius/role/page` | -> 2xl | | modals, drawers, tables |
| `radius/role/full` | -> full | | pills, avatars |

Not on the scale (listed, not created): 14px (data-table mobile card), 20px (date-range pill ends).

## Table 5: Size (collection `Size`, 1 mode, scope WIDTH_HEIGHT)

| Variable | px | Tailwind | Uses |
|---|---|---|---|
| `size/control/xs` | 32 | h-8 | 4 |
| `size/control/sm` | 36 | h-9 | 13 |
| `size/control/base` | 40 | h-10 | 10 (text input) |
| `size/icon/sm` | 16 | w-4 h-4 | 16 |
| `size/icon/base` | 20 | w-5 h-5 | 6 |
| `size/icon/lg` | 24 | w-6 h-6 | 5 |

Not on the scale: `h-[26px]` (7 uses), `h-[30px]` (3).

## Table 6: Typography variables (collection `Typography`, 1 mode)

| Variable | Value | Source |
|---|---|---|
| `font-family/sans` | Be Vietnam Pro | `--bs-font-sans-serif` |
| `font-weight/light` | 300 (Light) | loaded |
| `font-weight/normal` | 400 (Regular) | loaded, body default |
| `font-weight/medium` | 500 (Medium) | loaded |
| `font-weight/semibold` | 600 (SemiBold) | loaded |
| `font-size/xs` + `line-height/xs` | 12 / 16 | text-xs (81) |
| `font-size/sm` + `line-height/sm` | 14 / 20 | text-sm (122) |
| `font-size/base` + `line-height/base` | 16 / 24 | text-base (14) |
| `font-size/lg` + `line-height/lg` | 18 / 28 | text-lg (14) |
| `font-size/xl` + `line-height/xl` | 20 / 28 | text-xl (1) |
| `font-size/2xl` + `line-height/2xl` | 24 / 32 | text-2xl (1) |

`font-bold` (700, 4 uses) is not loaded by the app (Google Fonts 300-600); proposal: no `bold` variable, report it.
Not on the scale: 8, 10, 11, 13 (body / toast message), 15 px.

## Table 7: Text styles (bound to Table 6) and effect styles

Names follow the Tailwind classes that produce them.

| Text style | Size / line / weight | Where (first use) | Uses |
|---|---|---|---|
| `text-2xl/semibold` | 24 / 32 / 600 | page heading (reserve) | 1 |
| `text-xl/semibold` | 20 / 28 / 600 | `Views/FM/FmFormTemplates/_FormTemplateForm.cshtml:19` | 1 |
| `text-lg/semibold` | 18 / 28 / 600 | modal titles `_FormSettingsModal.cshtml:58`, `_ConfirmModal.cshtml:40` | 7 |
| `text-base/semibold` | 16 / 24 / 600 | `_NestedFilterDrawer.cshtml:39` | 1 |
| `text-base/medium` | 16 / 24 / 500 | `_FormFieldsBuilder.cshtml:23` | 7 |
| `text-base/normal` | 16 / 24 / 400 | `stepper.js:19` | 3 |
| `text-sm/semibold` | 14 / 20 / 600 | table header (`data-table.css:26`) | 1 + CSS |
| `text-sm/medium` | 14 / 20 / 500 | field labels (`_TextInput.cshtml`) | 44 |
| `text-sm/normal` | 14 / 20 / 400 | inputs, body text | 64 |
| `text-xs/medium` | 12 / 16 / 500 | tabs (`_TabGroupInput.cshtml:13`) | 6 |
| `text-xs/normal` | 12 / 16 / 400 | helper and error text | 64 |

| Effect style | Layers | Colors |
|---|---|---|
| `shadow/default` | 0 1 3 0, 0 1 2 -1 | `alpha/black-10` |
| `shadow/md` | 0 4 6 -1, 0 2 4 -2 | `alpha/black-10` |
| `shadow/lg` | 0 10 15 -3, 0 4 6 -4 | `alpha/black-10` |
| `shadow/topbar-dropdown` | 0 4 4 0, 0 8 12 6 | `alpha/gray-4f-30`, `alpha/gray-d1-15` |

Not created (one-off CSS): date-picker popover `0 10px 32px rgba(0,0,0,.18)`, table avatar `0 1px 4px rgba(16,30,54,.12)`.
