# Jal Mahal — Halftone Palace Scene

A self-contained, interactive palace scene rendered as colored halftone dots on an HTML Canvas. The scene features a large central onion dome, four corner pillars topped with miniature chhatri domes, drifting mist, birds, a moving boat, and switchable sunrise/day and night scenery.

The project uses vanilla HTML, CSS, and JavaScript. No npm packages, build step, or external runtime libraries are required.

## Run it

1. Keep `index.html` in the project folder.
2. Open `index.html` in a modern browser (Chrome, Firefox, Safari, or Edge).

Alternatively, start a local development server from the project folder:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Controls

- **Speed:** Adjust the animation speed. Set it to `0` to stop scene movement without using the Pause button.
- **Mist:** Show or hide the drifting mist over the lake.
- **Birds:** Show or hide the animated birds.
- **Boat:** Show or hide the boat moving across the water.
- **Palace:** Show or hide the palace structure.
- **Night mode / Sunrise mode:** Switch between the warm sunrise/day palette and the darker night palette. Night mode adds a cooler blue tint to the sky, landscape, palace, and water; select Sunrise mode to return to the brighter scene.
- **Pause / Resume:** Pause or resume the animation.
- **Reset:** Reset the animation timeline.

## Scene details

- **Palace architecture:** A prominent central onion dome with shaded edges and a finial, a marble building and raised platform, and four corner pillars. Each corner pillar has a small onion-shaped chhatri dome, neck band, and finial so the rooftop silhouette remains readable at the scene's scale.
- **Sunrise/day scenery:** A softly graded sky, atmospheric glow, layered distant hills, and warm reflections over the lake.
- **Night scenery:** A blue-toned night treatment that changes the overall background atmosphere while keeping the palace visible against the darker surroundings.
- **Animated elements:** Mist, birds, and a boat can be toggled independently. Animation speed and playback can also be controlled.
- **Rendering:** The scene is calculated on a low-resolution logical grid, mapped to a curated color palette, and rendered as halftone dot characters on a responsive Canvas.

## Implementation notes

Everything is implemented in `index.html`; there is no framework or build pipeline. The JavaScript maintains the scene state, calculates the sky and terrain, draws the palace and animated elements, applies the night tint, and renders the result to Canvas. Canvas dimensions adapt to the browser window and device pixel ratio.

## Customize

Useful places to start in `index.html`:

- `skyAt()` — sunrise/day sky gradient.
- `ridges` and `fortTop()` — distant landscape silhouettes.
- `drawMazar()` — palace body, central dome, corner pillars, and miniature chhatri domes.
- `nightTint()` — night-time color treatment.
- `draw()` — scene composition and rendering, including water, mist, boat, and birds.
- `PALETTE_HEX` — available scene colors.
- `state` — default animation speed, day/night state, and feature visibility.

You can adjust the palette, dome dimensions, pillar positions, terrain profiles, and animation parameters directly in the JavaScript.
