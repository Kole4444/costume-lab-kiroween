---
inclusion: always
---

# Tech Stack: Costume Lab

- Frontend: vanilla HTML, CSS and JavaScript in a single `index.html` (no framework, no build step)
- Data: in-page costume dataset (array of objects), localStorage for favourites
- Testing: manual checklist in `tasks.md`; optional `node --check` on extracted JS
- Deployment: static files only; preview with `python3 -m http.server 8000` or by opening `index.html`
- Kiro surfaces: CLI (primary) and IDE; Web is not used (paid Pro only)
- License: MIT

Constraints:
- No network calls, no analytics, no API keys in code
- Must work on a basic laptop browser without Node installed
