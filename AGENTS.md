# Carbon Ion: notes for agents

## Design rules (from the owner)

- **No dark reds.** On a real Pebble screen dark reds are hard to see. Use light reds: Melon (#FFAAAA) for warnings/highlights, Sunset Orange (#FF5555) at most for lines. Avoid Red (#FF0000) on black for anything thin, and never use DarkCandyAppleRed, Folly or similar.
- Colours must come from the Pebble 64-colour palette (each channel 00/55/AA/FF).

## Mockups

- `tools/mockup/*.html` render 1-bit-style mockups of the face at 200×228 (emery). Render with Playwright and save the PNG at the repo root.

## Store submission

Before submitting to the Pebble store or releasing an update, work through `STORE-CHECKLIST.md` and tick what is done.

## Lessons from all PET Projects apps

This section is the same in every PET Projects Pebble repo (3 Tasks, Dial
Timer, Notes++, 7 Min Workout and Work It, Carbon Weather). When you learn
something that applies to every app, add it here and copy the section to the
other repos.

### Releasing

- Give every build you send to the owner a new `version` in package.json
  (and package-lock.json). The Pebble app keeps an installed app whose
  version hasn't changed, so the owner goes on testing the old build.
- The Release action (`.github/workflows/release.yml`, the same in every
  PET Projects app) builds the .pbw and publishes the GitHub release
  v<version> with it. A session can start it:
  `gh api -X POST repos/anna-filou/<repo>/actions/workflows/release.yml/dispatches -f ref=<default branch>`
  (main; master in Carbon Weather).
  (In a repo with several apps, add `-f "inputs[app]=<folder in apps>"`;
  the release is then <folder>-v<version>.)
  Run it when the owner asks. After a batch of requested changes is done
  (on the default branch, with a new `version` and a `CHANGELOG-<version>.md`, which
  becomes the release notes), propose running it. It stops if v<version>
  is already released. Afterwards check the run (`actions/runs`), its
  warnings (the job's annotations and log), and that the release has the
  .pbw.

### App names

- An app installed from the Pebble store shows the store listing's "App
  name" in the watch's launcher, not `displayName` from package.json. The
  Pebble app builds the watch's entry for the app from the store's locker
  (`appName = title` in libpebble3 `database/entity/LockerEntry.kt`, in
  github.com/coredevices/mobileapp). `displayName` is used only for a
  sideloaded .pbw (the emulator, `pebble install --phone`, a .pbw opened on
  the phone), so the emulator never shows the store name.
- So the two names are not independent: make the store App name the name
  you want on the watch (short, as `displayName`), and put search words in
  the short description and description. Notes++ was first listed as
  "Notes++: Dictated Notes & Reminders", and the launcher showed all of it.

### Permissions (Pebble app on the phone)

- SDK 4.44 builds every app with `manifestVersion` 2, so the Pebble app
  checks permissions. Declare each one the app uses in `usesPermissions` in
  the `pebble` block of package.json, with a `reason` (a short sentence
  about what the app does with it). Then the Pebble app asks when the app is
  installed. An undeclared permission is only asked about when the app
  first uses it, and that first use fails, often silently: Notes++ lost its
  first timeline pin this way while the watch said "Reminder set".
- Check the built app with `unzip -p build/*.pbw appinfo.json`.
- The rules are in the SDK docs' plugins guide:
  https://developer.repebble.com/guides/plugins/preview.md, "Permissions".
  `Pebble.permissions.query(name)` (a Promise of "granted", "denied" or
  "prompt") tells the phone side where it stands.
- The Pebble app's source is public: github.com/coredevices/mobileapp
  (permissions in `libpebble3/.../permissions/`).

### Timeline

- There is no timeline web API any more. The phone side adds pins with
  `Pebble.insertTimelinePin(pin)` (local pins; needs the `Timeline`
  permission) and removes them with `Pebble.deleteTimelinePin(id)`.
  https://developer.repebble.com/guides/pebble-timeline/timeline-local-pins.md

### Official icons and animations

- Action bar icons: the "App Assets" page (see notes/preferences.md).
- System animations (the smiling star on "Done", sent, deleted, alarm...):
  the `pdc-sequence` example, github.com/pebble-examples/pdc-sequence (MIT).
  They are the same files as the watch's own (PebbleOS
  `pebble/resources/normal/snowy/images/animated_pdcs/`): vector frames, not
  GIFs. Add a `.pdc` as a `raw` resource and play it with
  `gdraw_command_sequence_*`. They are black lines with a white fill.
- To look like the watch's own result screens ("Alarm Deleted", "Snooze
  delay set"): show the animation on a coloured background (the system uses
  green for confirmations; Notes++ uses the lighter `GColorScreaminGreen` for
  contrast; white on black-and-white watches), with the text in
  `FONT_KEY_GOTHIC_28` on emery and gabbro and `FONT_KEY_GOTHIC_24_BOLD`
  elsewhere, and the 80x80 box 42 px from the top on emery. The sparkles fly
  up to 15 px above and 26 px right of the 80x80 box, so draw the frames in a
  layer larger than the box, or they are cut off. Time the frames with an
  `Animation` (duration `gdraw_command_sequence_get_total_duration`, frame
  from `gdraw_command_sequence_get_frame_by_elapsed`), not by counting
  timer calls, which runs slow, nor with `time_ms`, which jumps in the
  emulator. The system closes the screen when the animation ends (at least
  1 s), so about 1.5 s for the star. The system's layout is in
  PebbleOS `pebble/src/ui/dialogs/simple_dialog.c` and
  `pebble/src/shell/system_theme_style.c`; its screens are in
  `pebble/tests/unit/support/test_images/test_simple_dialog__*`.
- The watch's own icons (bell, alarm clock, timeline icons) are SVGs in
  github.com/coredevices/PebbleOS, `pebble/resources/normal/base/images/`
  (Apache 2.0). The 25x25 ones are drawn on a pixel grid: rendered 1:1 in a
  browser and made black on transparent, they become clean PNGs. Credit them
  in the README.

### Clock bar

- The strip at the top with the time in bold and the date in regular: large
  type (Gothic 24, 28 pixels high) on emery only. Smaller type on every other
  platform (Gothic 18; 22 pixels high on basalt, diorite and flint, 26 on
  round screens), or it is as large as the text under it. The code is
  `clock_strip.c` in 7 Min Workout's `shared/c`, and `STRIP_*` in Notes++'s
  `main.c`. 3 Tasks has the large one and runs on emery only.

### Settings page (Clay)

- Start every Clay settings page from `src/pkjs/page-style.js` in 3 Tasks or
  Dial Timer (in Notes++ the same rules are part 1 and 3 of
  `page-script.js`). Pass it to Clay as the custom function:
  `new Clay(clayConfig, pageStyle)`. It is a template: copy it whole.
- What it fixes: Clay pads every item in a section 0.75rem on each side, and
  each component's own style removes that padding again (selects, toggles,
  inputs, colours, sliders) with a rule of the same strength. In the Pebble
  app on the phone, Clay's main stylesheet can end up after those rules, so
  they lose and the items look nested twice, with tap highlights that stop
  short of the section's edges (Carbon Weather has the same fault). The
  template's rules are one class (or the form's id) stronger, so they win in
  any order. It also gives primary buttons (Save) black text on a lighter
  orange, for contrast.
- A custom component (such as `textarea.js`) that should span its section
  needs the same strength: `.section > .component.component-<name>
  { padding: 0; }`.
- Desktop browsers show the page correctly either way, so test the phone's
  order: dump the page (see "The emulator in a headless cloud session"),
  open it with Playwright, move the longest `<style>` to the end of `<head>`
  and check that `getComputedStyle` gives each `.section > .component` the
  padding it had before.

### The emulator in a headless cloud session

- If `pebble install` ends with `[Errno 111] Connection refused`, pypkjs
  could not listen on IPv6. Change `pywsgi.WSGIServer(("", self.port)` to
  `("127.0.0.1", self.port)` in the installed `pypkjs/runner/websocket.py`.
  A tooling problem, not an app problem.
- If an install fails with "Failed to find an available port", an old
  `qemu-pebble` is still running that `pebble kill` didn't stop: stop it by
  its process id.
- Touches arrive at (0, 0) whatever is tapped, so touch layouts can't be
  tapped in the emulator.
- Fake dictation: run `pebble transcribe --emulator emery --vnc "some text"`
  in the background, then start dictation in the app. Stop any earlier
  `pebble transcribe` first, or the next dictation hangs.
- The settings page can be driven with Playwright: set `BROWSER` to a script
  that receives the page's URL, then run `pebble emu-app-config`. The
  emulator wraps Clay pages in an iframe; the page itself is the URL's `#`
  part, with `$$RETURN_TO$$` replaced by the `return_to` parameter.
- The emulator's phone (pypkjs) makes timeline pins (DOWN from the watchface
  shows them) but has no permissions: everything is allowed.
- `pebble emu-app-config` gives `BROWSER` a local file whose refresh address
  holds the page; undo its HTML escapes (`&#x27;`, `&amp;`) before using it.
- If an install on diorite fails, try again: the emulator's transfer fails about every
  second time, whatever the version of the app.
- Only one emulator can run with `--vnc` at a time: `pebble kill` before the
  next platform.
- `pebble emu-bt-connection --connected no` does not cut the app off from
  the emulator's phone. Killing pypkjs stops buttons and screenshots too.
  To test "no answer from the phone", use a temporary build whose phone
  side doesn't answer.
