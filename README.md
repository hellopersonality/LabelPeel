# Label Peel

A phone-first browser game about peeling labels off jars, bottles and boxes. Pull in the smooth range to earn points, spend them in the shop on workspaces, bottles and label editions, and collect the designs. Jobs mix bottles and boxes with eleven other scenes, from a sealed parcel and a fruit bowl to a rare record. Every 5 jobs there is a timed bonus round on a car window. The in-game title is "Clean Peel".

Everything is in `index.html`, with no build step. Fonts load from Google Fonts. Progress is saved in the browser's local storage.

## Play

Served by GitHub Pages from the root of `main`: https://hellopersonality.github.io/LabelPeel/

Add `?unlock` to the address to open every job.

## Releasing

Run `node bump-version.js` before committing. It stamps a new build number into `index.html` and `version.json`. Open copies of the game compare their own build to the deployed `version.json` and show a "Tap to reload" button when a newer one is live. If you commit without bumping, players are not notified.

## Run locally

    python3 -m http.server

Then open http://localhost:8000.
