# Structure map: Navigation / Button (lane A #1, built by Salma for Abdul, 2026-12-15)

Source: staging computed styles and Bootstrap `--bs-btn-*` variables (PM pages, Dark and Light). Decimals rounded to the 8-point grid (decision 2026-12-15).
Classes used on PM pages: `btn-primary`, `btn-light` (`btn-link` = Link #11, `bg-light border-secondary text-primary` = filter button, part of the filter bar). `btn-outline-primary`, `btn-secondary`, `btn-sm` are not used on PM pages: not built.

- Tier: Atom. Depends on: `Icon / *` (done), Spinner (built inside as now).
- **Variant:** Primary (`btn-primary`) / Light (`btn-light`).
- **Size:** Default (`.btn`: 38 high, padding 8 x 16 from 8.272 x 15.2, text `body/medium` 13 / 20 500, radius `radius/role/inner` 8 from 6.4) / Large (modal and drawer buttons `py-2 fw-semibold rounded-3`: 44 high from 45.1, padding 12 x 16, text `body/semibold`, radius 8).
- **State:** Default / Hover / Focus / Disabled (opacity 65%, as the code) / Loading (spinner + label).
- **Properties:** Label, Show Leading Icon, Leading Icon, Show Trailing Icon, Trailing Icon (unchanged).
- Count: 2 x 2 x 5 = **20 variants** (was 30).

| Part | Primary | Light |
|---|---|---|
| bg | primary/default #7E89C1 | **surface/button-light-bg** Dark #303231, Light #F4F6F9 |
| border | primary/default | **border/button-light** Dark #2B2D3B, Light #F4F6F9 |
| text, icon | primary/on-primary #FFFFFF | **text/button-light** Dark #F4F6F9, Light #000000 |
| hover bg / border | **primary/hover** #8088C0 @75% | **surface/button-light-hover** Dark #343635, Light #E8EAED; **border/button-light-hover** Dark #313341, Light #DCDDE0 |
| focus | 4px ring **border/focus-ring** | same |

New tokens needed (approval):
- Primitives: `alpha/indigo-hover-75` #8088C0BF, `alpha/indigo-50` #7E89C180, `gray/570` #303231, `gray/575` #343635, `gray/565` #313341, `gray/60` #E8EAED, `gray/70` #DCDDE0.
- Semantic (Dark | Light): `primary/hover`, `surface/button-light-bg`, `surface/button-light-hover`, `border/button-light`, `border/button-light-hover`, `text/button-light`, `border/focus-ring` (alpha/indigo-50 both).

Findings (code): focus ring is Bootstrap green rgba(67,206,118,.5) on Primary (leftover); proposed ring uses the primary color at 50%. Dark Light-button ring rgba(75,77,88,.5), Light rgba(207,209,212,.5). Primary active border #1DA750 (green leftover). White on #7E89C1 is 3.4:1 (fails 4.5:1 for 13px text).
