# Drift Den

A browser racing game with a pixel-art look that renders at up to 3840×2160, adapting to your screen size and pixel density. Race around the Lantern Cup circuits, drift through corners, and use items to get ahead of the AI racers.

## Running it

Open `index.html` in a browser. If the fonts or images don't load when opened straight from disk, serve the folder with any local web server, for example `python -m http.server` and then visit `http://localhost:8000`.

## Controls

- Enter: start
- Arrow keys or A / D: steer
- W / Up: gas, S / Down: brake
- Space or Shift: drift (hold while turning)
- X: use item
- P or Esc: pause
- M: mute, F: fullscreen
- H: in-game guide

## Project layout

- `index.html`: page and canvas
- `styles.css`: page layout and canvas sizing
- `js/game.js`: game logic, rendering, input, and audio
- `js/drift_art.js`: native HD pixel sprites and props (work in progress, not yet wired into `game.js`)
- `js/drift_bg.js`: native HD pixel circuit backdrops (work in progress, not yet wired into `game.js`)
- `assets/`: fonts and images (`cover.webp`, `scenes.webp`, `faces.webp`, `font-title.woff2`, `font-small.woff2`)
- `tools/`: helper pages — `sprites.html` previews the sprite set, `backdrops.html` previews the twelve circuit backdrops

## Native HD art (work in progress)

`drift_art.js` and `drift_bg.js` are being built as a sharper replacement for the
procedural shapes in `js/game.js`. Both are plain scripts that expose an API on
`window.DD`, and both are currently only used by the preview pages in `tools/`.

- `js/drift_art.js` — karts, flames, items (coin, box, cone, ramp, cut, pad) and
  scenery (tree, pine, pagoda, spire, lighthouse, bamboo, lantern, flag) authored
  pixel-by-pixel at 2× the field grid: a 52×44 logical unit sprite comes from a
  104×88 frame. Exposes `window.DD.Pix` and the `*Canvas()` builders.
- `js/drift_bg.js` — three cached layers per circuit: `sky` 480×120 (dithered
  gradient, stars, sun or moon), plus seamless 512×120 `far` and `mid` layers.
  Horizon row is `HOR = 110`; callers shift the stack by `horizon - HOR`.
  Exposes `window.DD.BG` and `window.DD.bgDraw(ctx, idx, track, turn, horizon)`.

Open `tools/sprites.html` or `tools/backdrops.html` from a local server to
preview them.

## Credits

Pixel font: Press Start 2P, Copyright 2012 The Press Start 2P Project Authors, licensed under the SIL Open Font License 1.1.
