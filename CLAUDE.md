# MEM Design System (Forms management)

Design system for MEM (Forms management), the parent of the Cost Module. Close to the Nera DS, but with its own colors, radius, spacing and font sizes. Web only, LTR, English UI, Light and Dark.

Team: Abdul (owner) and Salma.

## Dark first
**Dark is the default mode (Abdul, 2026-12-15).** In the Semantic collection Dark is the first (default) mode and Light the second. Every component is designed, built and previewed in Dark; Light is only a mode switch inside the design. Doc pages show Dark first (left), Light next to it when useful.

## Start here (every session, any person or AI tool)
1. `git pull --rebase`.
2. Read `docs/STATUS.md`: where we are, open decisions, the ordered next steps and who does each.
3. Read the newest entry in `SESSIONS.md`.
4. Components: read `docs/COMPONENTS.md` (the list, lanes, owners, status) and follow `docs/COMPONENT_RECIPE.md` for every component. Work only in your lane; claim a row (push) before you start.
5. Tell the user in 2-3 lines what is done and what is next, then continue from the first open step. Never redo a step marked done.
6. When you finish a step: update `docs/STATUS.md`, add a `SESSIONS.md` entry, commit and push to `main`.

## Source of truth
- **Source = the PM pages on staging (Abdul, 2026-12-15):** https://nera-mem-mvc-staging.runasp.net/MEMPortal/Pm?statusId=1 and every page in its left side bar, Dark and Light. Measured values: `audits/staging-capture/` and `docs/variable-map-pm.md`. Forms Management pages are not the DS (they must be fixed to follow it).
- **You do not need the FormMgmt code or Azure DevOps.** FormMgmt is the developers' app repo (on Azure DevOps); it was the first source and is only on Abdul's machine, read only. Never ask for it or a clone link to continue.
- Values are copied exactly, except decimals: rounded to the 8-point grid (Salma 2026-12-15; line heights and radius to multiples of 4, font sizes to whole numbers). Other off-scale values are listed as findings, never snapped.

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
- Lanes (Abdul, 2026-12-15): A = Abdul (⭐Navigation + ⭐Data Display, plus the shared atoms first), B = Salma (⭐Form Elements). Patterns together at the end. All buttons (Button, Icon Button, Link, any button-like component) are Abdul's only.
- Push to `main` directly; no pull request waiting. Pull before you start (`git pull --rebase`), push when a step is done.
- Every working session adds an entry at the top of `SESSIONS.md`: date, who (and which tool), what was done, what is next, open questions.
- Before editing a Figma component someone else is working on, say so in `SESSIONS.md` (or `status.json > team.locks`).
