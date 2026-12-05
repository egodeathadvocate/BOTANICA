#Botanica

An interactive, single-file WebGL studio that draws flowers and bouquets as glowing clouds of points joined by fine connection lines. Pick a flower, build your own mixed bouquet, wrap it in paper, rotate it, and export a PNG or an animated GIF of it blooming open.

There is **no build step and no dependencies**. Open `botanical-point-lines.html` in a browser and it runs.

## Features

- **7 flower species**, each modelled procedurally (no meshes, no textures): lily, tulip, garden rose, red spider lily, sunflower, lavender and hydrangea.
- **Preset bouquets** for every species, plus a **Mixed Bouquet** of all of them together.
- **My Mix**: choose how many of each flower you want (up to 15) and build a custom bouquet.
- **Wrap toggle**: a kraft-paper wrap with a ribbon bow, sized to fit whatever bouquet is showing.
- **Wireframe** and **connection-line** toggles for the point-line look.
- **Bloom animation** when switching flowers, with **Save PNG** and **Create GIF** export.
- Works on desktop and mobile (touch drag and pinch to zoom).

## Quick start

1. Download or clone the repo.
2. Open `botanical-point-lines.html` in any modern browser with WebGL.

To serve it locally instead:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/botanical-point-lines.html
```

## Controls

| Action | Input |
| --- | --- |
| Rotate | Drag |
| Zoom (0.55x to 2.1x) | Mouse wheel, or two-finger pinch |
| Switch flower | Bottom bar, `←` `→` / `↑` `↓`, or keys `1`-`9` |
| Pause animation | `Space` |
| Wireframe / connection lines | Top-right buttons |
| Wrap the bouquet | **Wrap On/Off** button |
| Save an image / animation | **Save PNG** / **Create GIF** |

Keys `1`-`9` follow the bottom bar order: Lily, Tulip, Rose, Spider Lily, Sunflower, Lavender, Hydrangea, Mixed Bouquet, My Mix.

## How bouquets are built

Every view (the seven single-flower presets, the Mixed Bouquet and My Mix) goes through **one shared engine** (section `2b` in the script). That is what keeps placement, stems, foliage, wrap and framing consistent everywhere. The rules follow how hand-tied bouquets are actually designed: a dome seen from the front, focal heads that are not bunched together, filler around and behind them, stems that converge on a single binding point, and foliage collaring the stems.

1. **Recipe.** Each view is a list of flowers. Presets are defined in `RECIPES`; My Mix builds its list from the quantity steppers.
2. **Sizing from real measurements.** Each species has a measured head radius (`SPECIES[...].r`) and a standard size (`.L`), so the layout knows how much room every flower really needs.
3. **Layout.** Heads start on a golden-angle (phyllotaxis) spiral, then a circle-packing relaxation pushes overlapping heads apart. The largest flower goes in the middle, and flowers are interleaved by species so identical ones are not neighbours. Centre flowers sit slightly higher and further forward than the rim, and tilt outward, which gives the dome.
4. **Filler and accents.** Lavender is treated as filler: a ring behind a mixed bouquet, or a staggered fan when it is the only flower. Lily and tulip presets also get a bud and a wilting bloom just outside the dome.
5. **Stems.** Every stem is a curve from its head to one shared root, bowed slightly inward so stems bunch together.
6. **Foliage.** Leaves collar the stems just under the heads, or emerge from the wrap rim when the wrap is on. Leaf style follows the species (broad for rose and hydrangea, narrow for lavender and spider lily, one mixed style for mixed bouquets).
7. **Wrap.** The wrap is sized from the actual stem spread at its rim, and the stems inside it are hidden, so nothing pokes through the paper.
8. **Camera.** After a scene is built, the camera centres it and frames it using its real on-screen extents (including perspective). Every view fills the screen the same way on any aspect ratio, with no per-flower camera numbers to maintain.
9. **Point density.** Point budgets scale with how large the bouquet appears on screen, so a lone rose and a 15-flower mix both look solid.

## Tuning

All layout constants live in the `BOUQUET` object:

| Constant | What it does |
| --- | --- |
| `stemLength` | Distance from the binding point to the lowest head |
| `wrapHeight` | Height of the wrap rim above the binding point |
| `overlap` | How closely heads may pack (1.0 = touching, lower = more overlap) |
| `maxHalfWidth` | Bouquet half-width at which heads start shrinking to fit |
| `domeDepth` / `domeLift` | How far forward / up the centre sits compared with the rim |
| `spikeLength` | Lavender spike length |
| `refHalfHeight` | Scene height at which point density is 1.0 |

Per-species tuning (head size, point budget, stem thickness, leaf shape, tint) lives in the `SPECIES` table.

## Adding a new flower

1. Write an `addMyFlower(center, axis, L, opts)` generator that draws the head into the `PTS` / `HAIR` / `FIL` buffers.
2. Measure its head radius at `L = 1` and add an entry to `SPECIES`.
3. Add a `case` for it in `emitHead()`.
4. Add a recipe to `RECIPES`, a button in the nav bar, a row in the mix panel, and an entry in `FLOWER_META`.

The layout, stems, foliage, wrap and camera need no changes.

## Project structure

```
botanical-point-lines.html   the whole app: HTML, CSS and JavaScript
README.md                    this file
```

Inside the script, the sections are: WebGL setup and math helpers, stem / leaf / connection helpers, the **bouquet engine (2b)**, one section per species, the vertex shader (bloom unfurl and motion), UI wiring, and PNG/GIF export.

## Browser support

Any modern browser with WebGL 1 (current Chrome, Edge, Firefox and Safari, on desktop and mobile). GIF encoding runs in a Web Worker.

## Performance notes

A full 15-flower mix is roughly 900k points. Building it takes about a second on a typical machine, and drawing it is light on any GPU from the last several years. If a low-end device struggles, lower the per-species `n` (and `ptsPerTepal` for spider lily) in `SPECIES`.

## License

No license has been chosen yet. Add a `LICENSE` file (for example MIT) before publishing.
