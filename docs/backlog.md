### Align the Docker build with Node 26
- What: Update the Docker build image from Node 22 to Node 26 to match the constitution's minimum. Verify dependency installation and the production build in that image.
- Size: small change.
- Defer: cheap, because this can be updated independently; complete it before Node 22 reaches end of support on 2027-04-30.

### Add Spanish interface localization
- What: Let visitors switch the interface between English and Spanish, including its user-facing text.
- Size: slice.
- Defer: expensive, because adding more interface text before localization means revisiting more components later.
- Notes: The current README roadmap proposes this; confirm it is still wanted.

### Add a dark mode toggle
- What: Let visitors switch between light and dark themes without changing the portfolio content.
- Size: slice.
- Defer: cheap, because this can be added independently; no content or data contract depends on it.
