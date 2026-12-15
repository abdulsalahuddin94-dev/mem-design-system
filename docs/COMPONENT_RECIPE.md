# Component recipe (every component, every person, every AI tool)

Same steps for every row of `docs/COMPONENTS.md`, so the two lanes look like one person built them. Worked example at the end: Button.

## Before you start
1. `git pull --rebase` (in this repo and in the Atomica Studio repo).
2. Pick the next `todo` row of **your lane** whose dependencies are `done`. Set Owner = your name, Status = `in progress`, commit `claim: <Component>`, push. A row someone else claimed is theirs.
3. Read the code source listed in the row (FormMgmt, read only). The code is the only source: copy its classes, sizes, states and texts. Staging is a visual check only.
4. Never change variables, text or effect styles, the ⭐Setup pages or another lane's components. Need a new token or a change to someone else's component? Write it in `SESSIONS.md` and ask Abdul.

## Plan (post it to Abdul, wait for "approved")
5. State the **tier** (Atom / Molecule / Organism / Pattern) and check every lower-tier dependency is `done` in Figma. Missing -> build it first (if it is in your lane) or wait (other lane). Never a private copy.
6. Post the **structure map**: Figma name, variants (anatomy and state only), sizes, states, properties, the tokens it binds, the code classes each part comes from, the variant count. One component per approval.

## Build in Figma (file "MEM Design System", key EOMftMoaAlWuwktbaulLdF)
7. Check the file name / key before the first write. Load the Atomica rules first: `.claude/skills/figma-plugin-api-rules/` and `tools/figma_helpers.figma.js` (`DS.*`).
8. Page: the row's `⭐Group ➜ Page`. Create the page in its group if missing (order: ⭐Form Elements, ⭐Navigation, ⭐Data Display, ⭐Patterns, each followed by its ➜ pages).
9. **Names:** component `Category / Component` (e.g. `Navigation / Button`), no abbreviations. Variant properties: `Variant`, `Size`, `State` (values in Title Case: `Primary`, `Default`, `Hover`, `Focus`, `Disabled`, `Loading`). Other properties: `Label` (text), `Show Leading Icon` / `Show Trailing Icon` (boolean), `Leading Icon` / `Trailing Icon` (instance swap, preferred values = `Icon / ...`). Layers: meaningful (`Button Label`, `Leading Icon`), never `Frame 12`.
10. **Values:** only variables and styles. Colors = Semantic tokens (never Primitives, never hex). Padding / gap = `space/*`. Radius = `radius/role/*`. Heights = `size/*` where the code uses a scale height. Text = text styles. Shadows = effect styles. An off-scale code value (e.g. `h-[26px]`) is used only if the code has it, bound to the nearest existing variable is NOT allowed: write it in `docs/code-findings.md` and ask Abdul.
11. **Auto Layout** on every frame. Icons are instances of `Icon / ...` with an instance-swap property, colored with a Semantic token.
12. **Dark first:** build and preview in Dark (the default mode). Check Light only with the mode switch.
13. **No hover-only meaning:** Web has Hover, Focus and Disabled states; Focus shows a visible ring.
14. **Description** (Figma component description), 4 lines: `Purpose:`, `Usage rules:`, `Accessibility:` (min size, contrast, keyboard), `Code:` (partial or JS file + main classes).
15. Molecules and organisms nest lower-tier **instances** and expose their properties (`Expose properties from nested instances`).

## Check (before saying done)
16. End every write script with `return await DS.readBack([...])`: `rawCount` must be 0.
17. Screenshot **every variant** in Dark and in Light and look at them (disabled opacity, borders, focus ring, icon color).
18. Audit: 0 raw colors or sizes, every text on a text style, 0 detached instances, every property wired, contrast >= 4.5:1 for text (3:1 for icons and borders) in Dark and Light; failures that come from the code go to `docs/code-findings.md`.

## Finish
19. Set the row to `review`, update `docs/STATUS.md`, add a `SESSIONS.md` entry (component, variants, findings), add a `CHANGELOG.md` line, commit, push. Abdul approves -> `done`.

## Worked example: Navigation / Button (lane A, #1)
- Tier: Atom. Depends on: `Icon / *` (done).
- Variant: Primary (`bg-primary text-neutral-0 border-primary`) / Outline (`border-primary bg-transparent text-primary`) / Neutral (`bg-input-bg border-border-darker text-neutral-600`).
- Size: Default 36 (`h-9 px-6`, `size/control/sm`, `space/6`) / Small 32 (`h-8 px-1.5`, `size/control/xs`).
- State: Default / Hover / Focus / Disabled / Loading (`js-btn-spinner`).
- Properties: Label, Show Leading Icon, Leading Icon, Show Trailing Icon, Trailing Icon.
- Tokens: radius `radius/role/element` (8, `rounded-lg`), gap `space/2`, text `text-sm/medium`.
- Count: 3 x 2 x 5 = 30 variants.
