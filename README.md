# Lavender Sudoku v1.0
A responsive, dependency-free Sudoku web game built with HTML, CSS and vanilla JavaScript.

## Play locally
Open `index.html` in a browser that permits local HTML and JavaScript. No installation or account is required. Browser storage availability varies for local files. To test the PWA locally, run `python -m http.server 8000` in this folder and open `http://localhost:8000`.

## Publish on GitHub Pages
1. Create a public repository named `lavender-sudoku`.
2. Upload all files from this folder into the repository root, including `.nojekyll` if visible.
3. In Settings > Pages, choose Deploy from a branch, `main`, `/(root)`, and Save.
4. Use the HTTPS URL shown in Pages. On supported mobile browsers, use Install or Add to Home Screen. The service worker caches game assets after the first successful online visit.

## Features
- Exact original screenshot board (17 givens, 3 user entries and 10 note cells).
- Random unique-solution puzzles, five clue-count tiers; logical difficulty is not formally rated.
- Date-seeded daily puzzles; timer, pause, restart, undo, manual and automatic notes.
- Candidate analysis and optional X-Wing detection based on local legal candidates, not manually edited notes. X-Wing never fills cells.
- Check entries on request; no automatic answer reveal.
- Local browser storage of current game and basic stats. No server or accounts.

## Files
- `index.html`: game, styles, generation, analysis and UI.
- `manifest.webmanifest`: web app installation metadata.
- `sw.js`: offline cache.
- `icon-192.png`, `icon-512.png`: app icons.
- `.nojekyll`: static publishing marker.

## Testing and limitations
Chromium DOM tests verified the original board, unique solutions, all five generation tiers (one sample each), entry/undo, pencil mode, auto notes, X-Wing, new game and daily puzzle. Mobile-width layout inspected at 393px. The test environment blocked normal navigation, so actual storage persistence, offline caching and install flow were not verified end to end. Test these on your hosted site before wider release.
