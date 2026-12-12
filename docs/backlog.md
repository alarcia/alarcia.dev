### Add Spanish interface localization
- What: Let visitors switch the interface between English and Spanish, including its user-facing text.
- Size: slice.
- Defer: expensive, because adding more interface text before localization means revisiting more components later.
- Notes: The current README roadmap proposes this; confirm it is still wanted.

### Add a dark mode toggle
- What: Let visitors switch between light and dark themes without changing the portfolio content.
- Size: slice.
- Defer: cheap, because this can be added independently; no content or data contract depends on it.
