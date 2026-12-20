# Time tracker

A small installable web app for billable time. Pick a matter, run the timer,
write a narrative, and copy one line to the clipboard:

    TIME 0.6 #185097.0001 12/21 Call with C. Doerr (Ritual) regarding lots.

Hours round up to the next tenth (any part of 6 minutes counts as 0.1).
Today's copied lines stay in a list, each with its own Copy button.

## Install on your phone

1. Open the site's GitHub Pages address in Safari (iPhone) or Chrome (Android).
2. iPhone: Share → **Add to Home Screen**. Android: ⋮ → **Install app** / **Add to Home screen**.
3. Open it from the new icon. It runs full screen and works offline.

## Where your data lives

Everything (matters, the running timer, the list of copied lines) is saved in
the browser on that device only. Nothing is sent anywhere and there is no
sign-in. Each device keeps its own data, and the home-screen app on iPhone keeps
data separate from Safari. Copied lines are kept for 30 days.

## Updating

After changing any file, bump `VERSION` in `sw.js` (e.g. `tt-v2`) so installed
copies pick up the change. Open the app once online, then close and reopen it.

## Files

- `index.html`: the whole app
- `sw.js`: offline support
- `manifest.webmanifest`, `icons/`: home-screen install
- `fonts/`: Inter and Inter Tight (SIL Open Font License, see `fonts/LICENSE-*.txt`)
