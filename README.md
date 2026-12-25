# Mahal

This project was made with inference engine that I am working using Nvidia Nemotron 0.6B opensource model with Hermes agent. The specs on which it this inference engine being used is `M1 macbook pro with 8GB RAM and 512 SSD`. Though its not the one shot prompt but seems quite promising with the low end machine and some this much smaller model. The motivation to create this is to have llms running on local low end machines which solves bigger problems for devs and others.

The project uses vanilla HTML, CSS, and JavaScript. No npm packages, build step, or external runtime libraries are required.

## Run it

1. Keep `index.html` in the project folder.
2. Open `index.html` in a modern browser (Chrome, Firefox, Safari, or Edge).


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
