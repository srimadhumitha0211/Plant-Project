# Plant Project

Small static landing page for a plant shop. Single-page site with layout/styles in `index.html` and `css/style.css`.

Quick preview (PowerShell):

```powershell
# from project root
python -m http.server 8000
# then open http://localhost:8000 in your browser
```

Files of interest
- `index.html` — single-page HTML entrypoint (uses Bootstrap CDN)
- `css/style.css` — site stylesheet
- `css/img/body/` — image assets (note: some filenames contain spaces and parentheses)
- `.github/copilot-instructions.md` — AI agent guidance added to the repo

Notes for contributors
- No build step or package manager present. Edit `index.html` or `css/style.css` and refresh the browser to see changes.
- When adding or renaming images, prefer simple filenames (dashes or underscores) to avoid URL encoding issues.

If you'd like, I can also:
- standardize image filenames and update references, or
- add a tiny `js/` scaffold for interactive behavior.
