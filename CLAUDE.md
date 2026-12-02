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
