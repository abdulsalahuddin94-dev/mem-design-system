# MEM Design System (Forms management)

Design system for MEM (Forms management), the parent of the Cost Module. Close to the Nera DS, but with its own colors, radius, spacing and font sizes. Web only, LTR, English UI, Light and Dark.

Team: Abdul (owner) and Salma. Any AI tool or person picking this up reads this file, then `SESSIONS.md` (newest first), then `status.json`.

## Source of truth
- The only source is the FormMgmt code (local repo `My Projects/MEM Portal/FormMgmt`, branch `staging`). It is read only: never edit it.
- Token files there: `MEM.Extra.UI/wwwroot/StaticFiles/MEM/Shared/Modules/FM/lib/tailwind-css/css/colors.css` and `.../js/tailwind.config.js`; font from `SyntroTheme/css/bootstrap.min.css`.
- Staging (visual reference only, never a source): https://nera-mem-mvc-staging.runasp.net/MEMPortal/Pm?statusId=1
- Values are copied exactly. A value that does not fit a scale is listed in `docs/variable-map.md`, never snapped.

## Files
- `tokens/source-inventory.md`: every value with its file and line in FormMgmt, usage counts, findings.
- `tokens/tokens.json`: the same values as data.
- `docs/variable-map.md`: how the values become Figma variables (Primitives, Semantic Light/Dark, Spacing, Radius, Size, Typography, text and effect styles).
- `status.json`: Figma file key, phase, checkpoints. `CHANGELOG.md`: dated changes with tokens and time per phase.

## Rules (from the Atomica Studio workflow)
- Tokens: Primitives + Semantic only. No component-specific tier.
- Build order: Primitives, Semantic (Light/Dark), Spacing / Radius / Size / Typography, text and effect styles, icons, components (Atoms, Molecules, Organisms, Patterns), linked docs pages, audit.
- Each token table and each component is approved by Abdul before it is written to Figma. Checkpoints: Foundation, Components, then Storybook (only after Abdul agrees the DS).
- Figma: every color bound to a variable, every text on a text style, Auto Layout everywhere, meaningful layer names, no detached instances.
- Pages: Cover, ⭐Setup (foundations and docs: ➜ Colors, ➜ Typography ...), ⭐Form Elements, ⭐Navigation, ⭐Data Display.

## Team flow
- Push to `main` directly; no pull request waiting. Pull before you start (`git pull --rebase`), push when a step is done.
- Every working session adds an entry at the top of `SESSIONS.md`: date, who (and which tool), what was done, what is next, open questions.
- Before editing a Figma component someone else is working on, say so in `SESSIONS.md` (or `status.json > team.locks`).
