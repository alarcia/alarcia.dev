# AGENTS.md

## Project
- `alarcia.dev` is a static portfolio; read `docs/product.md` and `docs/constitution.md` before planning changes.
- `src/pages/index.astro` assembles the page; `src/components/cards/` contains cards; `src/data/` contains portfolio data.
- `src/styles/global.css` contains global styles; `public/` contains static assets. Do not edit generated `dist/`.

## Commands
- Install dependencies: `npm ci`
- Start development: `npm run dev`
- Preview a production build: `npm run preview`
- Build: `npm run build`
- Tests, lint, and formatting are not configured; do not invent commands for them.

## Workflow
- Read `docs/backlog.md` before starting; flag entries that must precede the task or are costly to defer.
- Read `specs/NNN-name/spec.md` and `plan.md` before coding. The active spec is the highest-numbered folder unless the user names another.
- Work on one task per session. Implement only the active spec; update it before changing scope.
- Bugs and small changes (they fit in one session and touch no persisted data or public contracts) need no spec.
- When a task is complete, mark its checkbox, add 3–5 lines to its `plan.md` log, and remove its completed backlog entry.
- Write repository documentation in English.

## Rules
- Do not change `docs/constitution.md`, approved or closed specs (except checkboxes and plan logs), dependencies, applied migrations, or `.env` without an explicit request.
- Ask before changing persisted data, public contracts, security, deleting files, or adding dependencies. For minor decisions, choose the simplest option and record the assumption.

## Completion
- Run `npm run build`; run focused tests if a test runner is introduced. Report each check and its result.
- If a change makes the README, these instructions, or `docs/product.md` outdated, update them in the same change.
