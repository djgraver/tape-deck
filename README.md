# Ferrite TD-15 tape deck

A vintage cassette deck in the browser. Pick a tape from the rack, load it, and record from your mic onto a continuous 15-minute side, with tape hiss, crackle, wow and flutter, and the clunk of the record head going on and off. Fast forward and rewind run at real deck speed, about 75 seconds per side.

It's a static site with no build step at runtime: `index.html`, `sw.js`, `manifest.webmanifest`, `fonts/` and `icons/`. Tapes are kept in your browser's IndexedDB.

## Offline

- `sw.js` precaches every file in a versioned cache (`ferrite-v9`) on install. Navigations always get the cached `index.html`; other files are cache-first with a 3 s network fallback. The app makes no other network requests, and fonts are self-hosted.
- A new version waits until you tap the "new version" prompt.
- All paths are relative, so it works from a subfolder such as GitHub Pages' `/tape-deck/`.
- To ship a change, bump the cache name in `sw.js` (for example `ferrite-v10`) so browsers pick up the new files.

## Screens

Hash routes: `#/` (deck), `#/label/<tape>/<side>`, `#/discard/<tape>`, `#/about`. Each dialog adds one history entry, so the browser's Back button closes it, and every dialog also has an on-screen Back button.

Fonts: Barlow Condensed, IBM Plex Mono and Reenie Beanie, under the SIL Open Font License.

## Finishes

The cog at the bottom of the page opens Options (`#/options`, owner's notes included): five finishes, each with its own meter, (Heirloom 1966, Space Age 1971, Studio 1976, Midnight 1982, Digital 1988) and a switch for the wear and scratches. Choices are kept in localStorage.

## Tape files

Export (on a rack tape) and Back up all tapes (in Options) save a plain `.zip`: `tape.json` (labels, look, position) plus `side-A.wav` / `side-B.wav` (22.05 kHz mono 16-bit, from the start of the side to the end of the last recording). A backup holds one folder per tape. Import tape takes either kind, including copies re-zipped by other tools.
