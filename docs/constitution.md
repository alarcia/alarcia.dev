# Constitution

Every spec, plan, and task must comply with these principles; changing any of them requires amending this document first.

1. **Stack:** Build a static portfolio with TypeScript 5.9.3+, Node.js 26+, and Astro 6.2+; serve generated `dist/` with Nginx. Justify new dependencies in the active spec and prefer existing tools.
2. **Spec first:** Implement only the active spec; update it before changing scope. Bugs and small changes (they fit in one session and touch no persisted data or public contracts) need no spec. Ask before costly-to-reverse decisions involving persisted data, public contracts, security, deletions, or dependencies. Resolve minor decisions simply and record assumptions.
3. **Logic boundaries:** Keep card-specific data preparation in Astro frontmatter and client interactions in component scripts, separate from markup. Extract shared logic to plain TypeScript modules; they must not import Astro components or manipulate the DOM.
4. **Verification:** `npm run build` must pass to close every task. Run focused tests when a test runner exists; do not add test tooling without an active spec.
5. **Persistence:** Keep editable portfolio content in version-controlled JSON under `src/data/`; do not add visitor-data storage without an active spec. When a JSON shape changes, update every consumer and pass the build.
6. **Language:** Keep code, identifiers, and comments in English. The interface defaults to English; Spanish is selectable when localization is implemented.
