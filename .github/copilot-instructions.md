# Copilot instructions — Quiz Game (small static SPA)

Purpose
- Help AI coding agents be productive in this small, static Quiz Game project.

Big picture
- This is a single-page, client-side quiz app: `index.html` (markup + container), `script.js` (app logic), `style.css` (styles).
- The app injects/manipulates DOM inside the `.container` element in `index.html` using vanilla JavaScript. There is no bundler, framework, or backend.

What to change and where
- UI/markup: edit `index.html` (root container markup). Prefer minimal changes — keep `link rel="stylesheet"` and the script include at the bottom unless converting to modules.
- Behavior: put all runtime logic in `script.js`. Example pattern used here: target `document.querySelector('.container')` and populate it with generated DOM.
- Styling: edit `style.css`. Keep global resets at top and extend classes rather than relying on inline styles.

Common tasks & examples
- Serve locally: open `index.html` in a browser or run a static server. Examples (run from project root):
  - Python: `python -m http.server 8000`
  - Node: `npx http-server -p 8000`
  - VS Code: use Live Server extension to serve and auto-reload.
- Add a questions file: create `data/questions.json` and load via `fetch('/data/questions.json')` from `script.js`.
  Example snippet to start from:
  ```js
  const container = document.querySelector('.container');
  fetch('/data/questions.json').then(r => r.json()).then(questions => {
    // render quiz UI into container
  });
  ```

Conventions and patterns
- Keep the global entrypoint as `script.js` (not `type="module"`) unless you intentionally refactor to modules — if refactoring, update `index.html` to `<script type="module" src="script.js"></script>`.
- Prefer DOM creation (createElement/textContent) and event listeners over heavy innerHTML templates to reduce injection mistakes.
- Project assumes no build step; avoid introducing toolchains unless you add a `README` describing them.

Debugging and tests
- No test harness exists. Use browser DevTools, `console.log`, and `debugger` statements. For iteration, serve via the commands above and open the console.

Integration points
- There are currently no external integrations. If you add remote data, use CORS-friendly endpoints and prefer `fetch` in `script.js`.

Commit / PR guidance
- Keep commits small and descriptive: `feat: add question loader` or `fix: render choices correctly`.
- When adding folders (e.g., `data/` or `src/`), update this file with where new logic lives.

If unclear
- Look at these files for the canonical patterns: [index.html](index.html), [script.js](script.js), [style.css](style.css).
- Ask: should a module system, test runner, or build step be introduced? If yes, note expected target browsers and CI preferences.

— End of instructions —
