# blue.

A browser-based ambient instrument. Slow sound, drifting light, a tactile XY pad for live modulation. No build step, no dependencies to install — just open `index.html`.

## Live demo

https://drugaddictface.github.io/blue./

## Features

- **Four generative voices** — Drone, Pad, Bells, Texture — each with a selectable sound.
- **Smooth XY pad** — controls filter cutoff, drone pitch, LFO rate and LFO depth at the same time. Values follow the cursor with inertia.
- **Starfield visuals** — the background reacts to each voice:
  - Drone → breathing stars
  - Pad → constellations
  - Bells → flashes with a soft halo
  - Texture → twinkling stars and drop rings
- **Click waves** — click anywhere on the starfield and a wave ripples outward; nearby particles brighten, grow and drift away.
- **Play / Stop** — full stop (silences master, LFO and all voices) and full restore.
- **Freeze** — freezes the filter LFO.
- **Randomize / Reset** — randomize all controls or return to defaults.
- **Record** — captures live output to `.webm` in real time.
- **Blur / soft UI** — everything is soft-edged: blurred canvas, `backdrop-filter` panels, no hard borders.
- **Responsive** — works on desktop, tablet and mobile.

## Run locally

Open `index.html` in a modern browser (Chrome, Edge, Firefox, Safari).

The first click on `blue.` creates an `AudioContext` — required by browser autoplay policies.
