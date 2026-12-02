# Orrery — marketing site

A one-page marketing site for **Orrery**, a fictional visibility tool for shipping networks, piloted (fictionally) with the Tidewell Carriers Co-op. Designed in Figma and built as part of a portfolio sprint on making complex systems feel clear.

> Orrery and the Tidewell Carriers Co-op are fictional. Port names are real; all operations data is invented.

## What's in it

- **The route.** A route line runs down the page and draws as you scroll; each section is a stop that fills as you reach it, and the page ends at a terminus.
- **A working demo.** The "Try it" section pins while you scroll and steps through the real flow: Network → Route → Trip → Container. Tabs, the amber route, and the buttons inside each step also work by click and keyboard (arrow keys between tabs, Enter on a route, Esc to go back a level).
- **Status that never relies on colour alone.** Every status has a shape and a word: on time (dot), late (triangle), disrupted (diamond), no recent data (dashed ring).
- **Custom icon set.** 16 interface icons and 4 status glyphs, drawn on a 24 grid with a 1.5 stroke, inlined as an SVG sprite.
- **Reduced motion.** With `prefers-reduced-motion`, nothing pins or types in; the route is fully drawn and the demo is a plain click-through.

## Stack

A single self-contained `index.html` (HTML, CSS and JS inline). Fonts from Google Fonts: Instrument Sans, Instrument Serif, IBM Plex Sans and IBM Plex Mono. No build step, no dependencies.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy

Import the repository in Vercel. No framework preset or build command is needed; Vercel serves `index.html` as a static site.
