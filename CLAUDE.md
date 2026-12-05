# Pip Player – release notes for Claude

## Release workflow (agreed 5 Dec 2026, used for v1.11.5)
1. Test builds go on a `fix-X.Y.Z` branch, one commit per build: "Pip Player vX.Y.Z (test build N): <summary>", with `BUILD = 'test N'` in `dist/pip-player-card.js`.
2. To release: fast-forward `main` to the fix branch (keep the test build commits).
3. In `dist/pip-player-card.js` set `BUILD` to `''` and set the X.Y.Z date in the `CHANGES` version history to the release date (e.g. '5 Dec 2026'). Change nothing else. Run `node --check dist/pip-player-card.js`.
4. Commit as "Pip Player vX.Y.Z", author and committer `0xwilko <0xwilko@users.noreply.github.com>`, then push `main`.
5. Delete the fix branch. Cloud sessions get HTTP 403 when they try to delete a branch, so ask Tim to delete it on GitHub (Branches → bin icon).
6. GitHub release – how to hand it over (Tim publishes from his iPhone):
   - Give the short link: `https://github.com/0xwilko/pip-player-card/releases/new?tag=vX.Y.Z&target=main`
   - Give the **Release title** (`Pip Player vX.Y.Z`) and the **Release notes** as two separate copy-paste code blocks. The notes use the heading `## What's new in X.Y.Z`, then one bullet for each item in the X.Y.Z version history, in plain English.
   - Do NOT rely on a link that pre-fills the title and notes: on mobile, GitHub ignored them and showed an empty form.
   - Remind him to leave the label on Latest, skip "Generate release notes", then press Publish release.
7. After he says it's published, check the tag with `git ls-remote origin refs/tags/vX.Y.Z`. Then in Home Assistant, update Pip Player in HACS, and remove the test dashboard resource that loads it from cdn.jsdelivr.net.
