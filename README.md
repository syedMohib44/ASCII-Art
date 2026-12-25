# ASCII Living Landscape

A self-contained, interactive colored ASCII landscape built with vanilla HTML, CSS, JavaScript and Canvas. No npm install, build step, external images, or network connection is required.

## Run it

1. Extract the ZIP.
2. Open `index.html` in a modern browser (Chrome, Firefox, Safari, or Edge).

For a local development server, from this folder run:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Controls

- **Pointer movement:** subtle camera parallax.
- **Click/tap the scene:** release a burst of sparks.
- **Time of day:** daylight, golden dusk, midnight, aurora night, or automatic cycle.
- **Weather:** clear, mist, rain, or snow.
- **Animation speed / character density:** adjust motion and ASCII resolution.
- **Feature toggles:** clouds, birds, wildlife, castle, fireflies, aurora.
- **Pause, reset, fullscreen:** playback and view controls.

## Implementation notes

The landscape is procedurally drawn at runtime. The castle is a detailed embedded vector illustration that is rasterized in-browser and sampled into colored ASCII glyphs. The foreground campfire uses layered orange/yellow flame glyphs and animated sparks; green/turquoise waving bands are the aurora. The renderer maps scene elements to colored text glyphs on an HTML Canvas. Mountains use layered trigonometric terrain functions; water, clouds, birds, aurora, weather and particles are animated from elapsed time. The scene is responsive and uses device-pixel-ratio-aware canvas sizing.

## Customize

All code is in `index.html`. Search for `drawMountains`, `drawForest`, `drawRiver`, `drawClouds`, `drawWeather`, and `drawSky` to modify the environment. Palette values are grouped in the `palettes` object.
