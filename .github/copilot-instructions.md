## Quick orientation

This is a small static website (single-page) served from `index.html` with styles in `css/style.css` and image assets in `css/img/body/`.

Key files/directories to inspect first:
- `index.html` — the single HTML entry point. Uses Bootstrap via CDN and links `./css/style.css`.
- `css/style.css` — project stylesheet. Keep layout and visual changes here.
- `css/img/body/` — contains all image assets (note: several filenames include spaces and parentheses, e.g. `logo (1).svg`).

Big-picture architecture
- No JavaScript frameworks or build system detected. This is a plain HTML/CSS site that expects to be opened in a browser or served by any static file server.
- External dependency: Bootstrap CSS loaded from jsdelivr CDN in `index.html`. No other external assets or package manifests (no package.json, no bundlers).

Developer workflows / useful commands
- To preview: open `index.html` in a browser, or run a local static server. Example quick dev servers (run in project root):
  - Python: `python -m http.server 8000`
  - Node: `npx serve .` (if Node is available)
- There is no build/test step in the repo. Edits are immediate — change `css/style.css` or `index.html` and refresh the browser.

Project-specific conventions & gotchas
- Relative paths: HTML references use relative links like `./css/style.css` and `./css/img/body/plant.png`. Keep new files under the `css/` subtree to match existing patterns.
- Asset filenames contain spaces and parentheses (e.g., `logo (1).svg`). Prefer adding assets with simple names (dash/underscore) to avoid URL encoding issues when possible. If you must rename, update all references in `index.html`.
- Text content is inline in `index.html`; there is no template engine. When adding pages, link them from the header nav manually.

Integration points and extension notes
- To add small interactive behavior, create a `js/` folder and include a script tag in `index.html`. Keep it minimal — there are no existing JS conventions to follow.
- If converting to a multi-page site or single-page app, introduce a basic build chain (npm + bundler) and add a `package.json` so future automation is explicit.

What an AI agent should do first
1. Open `index.html` and `css/style.css` to understand layout rules and repeated classes.
2. Check `css/img/body/` for image naming issues before renaming or moving assets.
3. When adding files, follow the existing relative referencing style (start with `./`).

Examples from this repo
- Header nav links are plain anchors in `index.html` (no routing):
  - `<a href="#">HOME</a>` — add new pages by creating an HTML file and updating these anchors.
- Images referenced like: `<img src="./css/img/body/plant.png" alt="">` — keep the same relative style.

If anything here is unclear or you want the agent to follow stricter conventions (naming, assets, or adding a dev-server script), tell me what to enforce and I will update this file.
