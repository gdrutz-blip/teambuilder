# Gym Team Maker: notes for Claude

Glen Drutz ("Mr. Drutz") is a grade 8 teacher. He wants plain-language answers, subtle UI with fewer items by default, and results checked on the live site. He presents from a laptop trackpad (no pen or stylus).

## The site
- Live: https://gdrutz-blip.github.io/teambuilder/ (repo `gdrutz-blip/teambuilder`). The default branch is `claude/great-dijkstra-60ixz1` (not `main`); pushing there publishes.
- **Still in development and not shared.** Don't link to it from other sites until Glen says it is ready. When he does, add it to `tools.json` in the `random` repo and to each sister site's list (its footer already matches).
- One file, `index.html`. A Content-Security-Policy blocks all network requests; keep it that way. Student data stays in the browser's localStorage. `README.md` describes the features; `FORM.md` is the Google Form for gathering student info.
- No real student names in the repo (use the built-in fake sample data).

## Working here
- Pull before editing and before pushing; other sessions also edit this repo. If a push is rejected, `git pull --rebase`, then push.
- Commit identity (a privacy check blocks Glen's real email): `git -c user.name="gdrutz-blip" -c user.email="gdrutz-blip@users.noreply.github.com" commit ...`
- Test with Playwright (`require('playwright')`), then confirm on the live site after publishing.
- Publish only when Glen says to.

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

## Open ideas
- Button to even out level-group sizes by moving the closest players.
- Template Google Form link (`FORM_TEMPLATE_URL`) is untested for colleagues; adjust Help wording if needed.
- 8B data still to be imported; expect small fixes from real use.
