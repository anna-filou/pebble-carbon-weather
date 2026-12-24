# Carbon Ion: notes for Claude

## Design rules (from the owner)

- **No dark reds.** On a real Pebble screen dark reds are hard to see. Use light reds: Melon (#FFAAAA) for warnings/highlights, Sunset Orange (#FF5555) at most for lines. Avoid Red (#FF0000) on black for anything thin, and never use DarkCandyAppleRed, Folly or similar.
- Colours must come from the Pebble 64-colour palette (each channel 00/55/AA/FF).

## Mockups

- `tools/mockup/*.html` render 1-bit-style mockups of the face at 200×228 (emery). Render with Playwright and save the PNG at the repo root.

## Releases

- `.github/workflows/release.yml` (the same file as in the PET Projects apps) releases the app with its `.pbw`. Bump `version` in package.json first, then either run it (Actions > Release > Run workflow: it makes the tag `vX.Y.Z` and the release) or publish a release on github.com with that tag (it builds the tag and attaches the `.pbw`). The notes come from `CHANGELOG-X.Y.Z.md` if it exists.
- A session can start the Release action: `gh api -X POST repos/anna-filou/pebble-carbon-weather/actions/workflows/release.yml/dispatches -f ref=master`. Run it when the owner asks. After a batch of requested changes is done (on master, with a new `version` and a `CHANGELOG-<version>.md`), propose running it. Afterwards check the run (`actions/runs`), its warnings (the job's annotations and log), and that the release has the `.pbw`.

## Store submission

Before submitting to the Pebble store or releasing an update, work through `STORE-CHECKLIST.md` and tick what is done.
