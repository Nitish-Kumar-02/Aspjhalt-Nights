# Asphalt Nights

An original top-down open-world driving game, built as a single self-contained HTML page.

Drive around a neon-lit city grid, pick up glowing delivery jobs, and rush them across town for cash before the beat cops catch on. Bump too many pedestrians or stay on the cops' radar too long and your heat meter climbs — get boxed in and it's game over.

## Play it

Open `index.html` in any modern browser, or enable GitHub Pages on this repo (Settings → Pages) to get a live link.

## Controls

| Action | Keys |
|---|---|
| Drive | `W` `A` `S` `D` or arrow keys |
| Handbrake | `Space` |
| Touch controls | On-screen d-pad and brake button appear automatically on mobile |

## How it works

- **Jobs**: follow the teal pulse to the pickup, then the pink pulse to the dropoff, to earn cash.
- **Heat**: shown as stars in the top-right HUD. Rises when you hit pedestrians or linger near cops; cools down on its own if you stay clear of them for a while.
- **Cops**: patrol randomly until your heat is up, then actively chase. Getting cornered ends the run.

## Tech

Pure HTML, CSS, and vanilla JavaScript (canvas 2D rendering) — no build step, no dependencies, no external assets.
