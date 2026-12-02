# Gym Team Maker

Single offline HTML file (`index.html`) that makes balanced gym teams for a Grade 8 teacher
(classes 8A and 8B, about 30 students each). Docs: `README.md`, `FORM.md`, and the in-app Help tab.

## Hard rules
- **Offline and private.** No network requests (a Content-Security-Policy blocks them). Student data lives
  only in the browser's localStorage. Never add analytics, fonts, CDNs or fetches.
- **Never commit real student data** (CSV exports, names). `.gitignore` covers `*.csv`. Use the built-in
  fake sample data for tests.
- Everything stays in one `index.html` (no build step, no dependencies).
- Never force-push. The user edits files on GitHub, so pushes may be rejected: `git fetch` then merge.
- Don't rewrite history (an old commit has a personal email; only change that with explicit OK).

## How it works
- **Import**: Google Form CSV with messy headers. Latest duplicate wins, names fuzzy-matched to pasted class
  lists, self-listed friends ignored, stray one-letter sport rows skipped. Classes can be added/renamed/removed
  under Data -> Classes.
- **Teams**: class, sport, 2-6 teams. Absent toggles, shuffle (`generate(only)`), tap/drag swap and move,
  lock students or teams, late arrival/leaving handled live, even boys/girls toggle, friends honoured with
  `LIGHT_P` probability for short lists.
- **Split by level (courts)**: each court plays 2 teams; teacher picks courts (2-6) and how many are
  Competitive. Levels come from the form's Competitive/Casual/Either grid per sport.
  - Overrides are stored in `DB.levelMoves["class|sport"][studentId]` and beat the CSV answer; they survive
    re-import. Set via Students tab buttons (Comp/Casual/Either), tapping names in the level card, or any manual
    move/swap between level groups (`syncLevel`).
  - `generate('c'|'k')` reshuffles only that group; the other group is pinned as-is.
- **Output**: copy as text, one-page print, projector view.
- Key functions: `assignGroups`, `levelPref`, `optimize`, `generate`, `moveStudent`, `swapStudents`,
  `placeStudent`, `renderTeamsTab`, `renderStudentsTab`.

## Testing
No test suite in the repo. Check changes with Playwright (preinstalled in cloud sessions) against
`file:///.../index.html`: click "Load sample data", exercise the feature, assert on `DB` / `teamsState()`
and that there are no page errors. Known harmless quirk: drag tests can fail on timing alone.

## Deploy
GitHub Pages: https://gdrutz-blip.github.io/teambuilder/ (settings -> Pages, deploy from branch, `/ (root)`).

## Open ideas
- Button to even out level-group sizes by moving the closest players.
- Template Google Form link (`FORM_TEMPLATE_URL`) is untested for colleagues; adjust Help wording if needed.
- 8B data still to be imported; expect small fixes from real use.
