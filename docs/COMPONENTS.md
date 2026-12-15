# Components tracker

The full list of components to build from FormMgmt, in build order. **Claim a row before you start** (set Owner + `in progress`, commit, push), so nobody builds the same thing twice. Follow `docs/COMPONENT_RECIPE.md` for every row.

Status: `todo` / `in progress` / `review` (built, waiting for Abdul) / `done` (Abdul approved).
Lanes: **A = Abdul** (⭐Navigation + ⭐Data Display), **B = Salma** (⭐Form Elements). Patterns at the end, together.
**All buttons belong to Abdul (Abdul, 2026-12-15):** Button, Icon Button and Link (#1, #2, #11) and any new button-like component. Lane B uses their instances and never builds or edits a button.
Code paths are under `MEM.Extra.UI/`: views `Views/FM/...`, scripts and CSS `wwwroot/StaticFiles/MEM/Shared/Modules/FM/...`.

Total: **47** = 17 Atoms, 20 Molecules, 8 Organisms, 2 Patterns. Lane A: 24 (6 shared atoms first). Lane B: 21. Patterns: 2, together.

## Phase 0: shared atoms first (others depend on them)
| # | Component (Figma name) | Tier | Lane | Depends on | Figma page | Code source | Status | Owner |
|---|---|---|---|---|---|---|---|---|
| 1 | Navigation / Button | Atom | A | Icon | ⭐Navigation ➜ Buttons | PM: Bootstrap `.btn-primary`, `.btn-light` (map: `docs/maps/button.md`) | review | Salma (for Abdul, OK 2026-12-15) |
| 2 | Navigation / Icon Button | Atom | A | Icon | ⭐Navigation ➜ Buttons | PM: `.topbar .nav-icon` (48, radius 20%), sort `.btn.bg-light.rounded-3` (46) | review | Salma (for Abdul) |
| 3 | Data Display / Count Badge | Atom | A | - | ⭐Data Display ➜ Badges & Chips | PM: filter count `.badge.rounded-pill.text-black` bg #CFB1FF | review | Salma (for Abdul) |
| 4 | Data Display / Spinner | Atom | A | - | ⭐Data Display ➜ Loading | PM: Bootstrap `.spinner-border-sm` (16, ring 2.5 currentColor) | review | Salma (for Abdul) |
| 5 | Data Display / Divider | Atom | A | - | ⭐Data Display ➜ Divider | PM: 1 px `var(--bs-border-color)` (table rows, borders) | review | Salma (for Abdul) |
| 6 | Data Display / Tooltip | Atom | A | - | ⭐Data Display ➜ Tooltips | PM: Bootstrap `.tooltip-inner` (inverted, 12 / 18, 6 x 12, 90 %) | review | Salma (for Abdul) |
| 7 | Form Elements / Checkbox | Atom | - | ➜ Checkbox | PM filter lists: Bootstrap `.form-check-input` | review | Salma |
| 8 | Form Elements / Radio | Atom | - | ➜ Radio | Bootstrap radio with the PM CSS (FM uses native radios) | review | Salma |
| 9 | Form Elements / Switch | Atom | - | ➜ Switch | Bootstrap `.form-switch` with the PM CSS (on no staging page) | review | Salma |
| 10 | Form Elements / Chip | Atom | B | Icon | ⭐Form Elements ➜ Chips | PM: applied filter `.badge.rounded-pill.bg-light` + × | review | Salma |

## Lane A: ⭐Navigation + ⭐Data Display
| # | Component (Figma name) | Tier | Depends on | Figma page | Code source | Status | Owner |
|---|---|---|---|---|---|---|---|
| 11 | Navigation / Link | Atom | Icon | ➜ Buttons | PM: table link `.fw-semibold` #848CC4, Reset `.btn-link` | review | Salma (for Abdul) |
| 12 | Navigation / Tab | Atom | - (own count pill) | ➜ Tabs | FM `Components/_Tabs.cshtml`, `js/tabs.js`; visuals from NERA "Tab · Count" (not on staging yet) | review | Salma (for Abdul) |
| 13 | Navigation / Pagination Item | Atom | - | ➜ Pagination | PM: `.page-item .page-link` (6 x 12, border, joined) | review | Salma (for Abdul) |
| 14 | Navigation / Breadcrumb Item | Atom | - | ➜ Breadcrumb | FM Create page: `a.!text-description` / `span.text-primary.font-medium` (14 / 20) | review | Salma (for Abdul) |
| 15 | Navigation / Stepper Step | Atom | Icon | ➜ Stepper | `Components/_Stepper.cshtml`, `css/stepper.css` | todo | |
| 16 | Data Display / Status Chip | Atom | Icon | ➜ Badges & Chips | PM: `.badge.bg-light-subtle.fs-11.rounded-pill` (23 high) | review | Salma (for Abdul) |
| 17b | Navigation / Side Bar Item (new, PM) | Atom | Icon | ➜ Side Bar | PM: `.startbar .nav-link` (42, radius 10, 13 / 20 500) | review | Salma (for Abdul) |
| 17c | Navigation / Side Bar | Organism | Side Bar Item, Icon | ➜ Side Bar | PM layout `.startbar` (logo, tagline, active module, menu) | review | Salma |
| 17 | Data Display / Skeleton | Atom | - | ➜ Loading | PM: `.placeholder.rounded` in `.custom-table.style-skeleton` | review | Salma (for Abdul) |
| 18 | Navigation / Tabs | Molecule | Tab | ➜ Tabs | FM `Components/_Tabs.cshtml` (row + 1 px bottom line) | review | Salma (for Abdul) |
| 19 | Navigation / Pagination | Molecule | Pagination Item | ➜ Pagination | PM: `.real-table-pagination` (info + ul.pagination) | review | Salma (for Abdul) |
| 20 | Navigation / Breadcrumb | Molecule | Breadcrumb Item, Icon | ➜ Breadcrumb | FM: `nav.flex.items-center` gap 4 + `fa-chevron-right text-xs` | review | Salma (for Abdul) |
| 21 | Navigation / Stepper | Molecule | Stepper Step | ➜ Stepper | `Components/_Stepper.cshtml`, `js/stepper.js` | todo | |
| 22 | Data Display / Stat Card | Molecule | Icon | ➜ Cards | PM dashboard: `.card.rounded-3.bg-light > .card-body.p-2` | review | Salma (for Abdul) |
| 23 | Data Display / Empty State | Molecule | Illustration | ➜ Empty States | PM: "No Data available" row + `empty-ic.png` | review | Salma (for Abdul) |
| 24 | Data Display / Dropdown Menu (+ Dropdown Item) | Molecule | - | ➜ Menus | PM: Bootstrap `.dropdown-menu` / `.dropdown-item` | review | Salma (for Abdul) |
| 25 | Data Display / Toast | Molecule | Icon | ➜ Toasts | Notyf global `notyf` (success / error / warning / info, top center, 3 s) | review | Salma (for Abdul) |
| 26 | Data Display / Modal | Organism | Icon | ➜ Modals | PM: SweetAlert2 `swal.fire` warning confirm in `ajaxhelper.js` | review | Salma (for Abdul) |
| 27 | Data Display / Data Table (+ Table Header Cell, Table Cell) | Organism | Status Chip, Pagination | ➜ Tables | PM: `table.custom-table` + `.real-table-pagination` | review | Salma (for Abdul) |
| 28 | Navigation / Page Header | Organism | Breadcrumb, Button | ➜ Page Header | PM title row (h4 20 / 24 500, margin 24 0 12); FM Create adds breadcrumb + actions | review | Salma (for Abdul) |
| 28b | Navigation / Top Bar (new, PM) | Organism | Icon Button | ➜ Top Bar | PM: `.topbar` (fixed, 100 high) | review | Salma (for Abdul) |

## Lane B: ⭐Form Elements
| # | Component (Figma name) | Tier | Depends on | Figma page | Code source | Status | Owner |
|---|---|---|---|---|---|---|---|
| 29 | Form Elements / Text Input | Atom | - | ➜ Inputs | Bootstrap `.form-label` + `.form-control` (PM CSS) | review | Salma |
| 30 | Form Elements / Select Input | Atom | Icon | ➜ Inputs | Bootstrap `.form-select` (PM CSS) | review | Salma |
| 31 | Form Elements / Multi Select | Molecule | Checkbox, Chip, Select Input | ➜ Selects | `js/SelectCheckboxInput.js`, `js/ChipsSelectCheckboxInput.js` | todo | |
| 32 | Form Elements / Radio Select | Molecule | Radio | ➜ Selects | FM `.js-setting-option` radio cards (Form settings) | review | Salma |
| 33 | Form Elements / Date Input | Atom | Icon | ➜ Inputs | PM `input.form-control[type=date]` (Schedule Date drawer) | review | Salma |
| 34 | Form Elements / Date Picker (+ Date Picker Day) | Molecule | Icon | ➜ Date Picker | FM `.dp-popup` (PM uses the native picker) | review | Salma |
| 35 | Form Elements / Range Input | Molecule | Select Input | ➜ Inputs | FM linear-scale From / To; `js/RangeInput.js` | review | Salma |
| 36 | Form Elements / Tab Group Input | Molecule | - | ➜ Inputs | `Components/Form/_TabGroupInput.cshtml` | todo | |
| 37 | Form Elements / Search Input | Atom | Icon | ➜ Inputs | PM `.input-group.bg-light.rounded-3` (toolbar 46, drawers 38) | review | Salma |
| 38 | Form Elements / Search Autosuggest | Molecule | Search Input, Dropdown Menu (A) | ➜ Search | `Components/_SearchAutosuggestInput.cshtml`, `_SearchFilterHint.cshtml` | todo | |
| 39 | Form Elements / Upload Field | Molecule | Icon | ➜ Upload | FM file-upload preview (dashed box + hint) | review | Salma |
| 40 | Form Elements / Field Type Item | Molecule | Icon | ➜ Form Builder | `js-field-type` in `_FormFieldsBuilder.cshtml` | review | Salma |
| 41 | Form Elements / Filter Drawer (+ Filter Drawer Row) | Organism | Button, Icon | ➜ Filter Drawer | PM `#pmSharedFilter_offcanvas` | review | Salma |
| 42 | Form Elements / Nested Filter Drawer | Organism | Search Input, Checkbox, Date Input, Button | ➜ Filter Drawer | PM `#pmSharedFilter_field_*` offcanvas | review | Salma |
| 43 | Form Elements / Inline Filter | Organism | Search Input, Icon Button (A), Chip | ➜ Filters | `Components/_InlineFilter.cshtml`, `js/inline-filter.js` | todo | |
| 44 | Form Elements / Form Settings Modal | Organism | Radio Select | ➜ Form Builder | FM `#form-settings-modal` | review | Salma |
| 45 | Form Elements / Form Fields Builder | Organism | Field Type Item, Field Card, Checkbox | ➜ Form Builder | FM `_FormFieldsBuilder.cshtml` | review | Salma |
| 45b | Form Elements / Field Card | Molecule | Checkbox, Icon | ➜ Form Builder | FM field card (`.js-field-title`, `.js-collapse-chevron`) | review | Salma |

## Patterns (together, after both lanes)
| # | Component | Tier | Depends on | Figma page | Code source | Status | Owner |
|---|---|---|---|---|---|---|---|
| 46 | Patterns / Form Templates List | Pattern | Page Header, Inline Filter, Data Table, Empty State | ⭐Patterns | `FmFormTemplates/Index.cshtml`, `_FilterView.cshtml` | todo | |
| 47 | Patterns / Create Form Template | Pattern | Page Header, Stepper, inputs, Form Fields Builder | ⭐Patterns | `FmFormTemplates/Create.cshtml`, `_FormTemplateForm.cshtml` | todo | |

## Cross-lane waits
- Lane B needs from A: Button, Icon Button, Count Badge (phase 0, built first), Dropdown Menu (#24, before Select Input), Modal (#26, before Form Settings Modal).
- Lane A needs from B: Checkbox (#7, before Data Table).
- Until a dependency is `done`, build something else in your lane; never build a private copy.
