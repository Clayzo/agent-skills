# Fluid simulation

Use this for smoke, ink, dye or a picture stirred into liquid: motion that rolls
up, meets walls and mixes. Shader hooks and particles compute each frame from the
time alone, so curl noise in them drifts but never does this.

The simulation runs once, while you author, and is baked. For ripples, dissolves
or drift, or anything that must react to the viewer, use a shader or a point field.

## Recipe

A recipe is JSON. Positions are 0–1 across and down, sizes are shares of the
height, and pushes are heights per second², right and down.

```json
{
  "width": 240, "height": 136, "fps": 30, "frames": 120,
  "swirl": 4, "drag": 0.2, "fade": 0.1,
  "emitters": [
    { "at": [0.12, 0.5], "radius": 0.14, "force": [14, 0], "color": [1, 0.42, 0.12, 1], "to": 2.5, "fade": 0.3 },
    { "at": [[0, 0.88, 0.3], [2.5, 0.88, 0.7]], "radius": 0.14, "force": [-14, 0], "color": [0.1, 0.45, 1, 1], "to": 2.5, "fade": 0.3 }
  ]
}
```

- `at` is a point, or `[seconds, x, y]` points it moves between.
- `color` is r, g, b, a from 0 to 1; leave it out to push without adding dye.
  `rate` is how fast the dye takes the colour (default 8).
- `from`, `to` and an emitter's `fade` are seconds.
- `swirl` sharpens small eddies: 2–8 looks lively, more looks noisy.
- `buoyancy` lifts dye, for smoke. The recipe's own `fade` thins dye over time.
- `image` starts from a PNG beside the recipe, stretched over the grid
  (`clayzo fluid` only; in TypeScript pass `createFluid(spec, { image })`).
- Rough motion out at 120 pixels wide. Changing the grid changes the detail, so
  look again at the final size.

## Bake

**Video**, for most work. It prints the asset for `document.assets`:

```sh
clayzo fluid ink.json ink.mp4 --size 1920x1088 --document film.json
```

Play it with a `video` node (see `authoring-scripts.md`), and grade or mask it
like any footage. An MP4 has no transparency: match `--background` to the scene,
or blend it with `screen` over a dark ground.

**Atlas**, for short, small pieces that need transparency or a player without
video. One PNG, one image node, no ffmpeg:

```ts
import { writeFileSync } from "node:fs";
import { bakeFluidAtlas, createFluid } from "@clayzo/animation/authoring";

const fluid = createFluid({ width: 160, height: 90, frames: 90, emitters: [/* … */] });
const ink = await bakeFluidAtlas("ink", fluid, { x: 960, y: 540, width: 1920, height: 1080, outTick: 720 });
writeFileSync("ink.png", ink.png);
// assets: { ink: ink.asset }, nodes: { [ink.node.id]: ink.node }, and list it in rootNodeIds
```

Then run `clayzo render-frame film.json sheet.png --samples 8` and look.

To inspect one moment, `fluid.frame(75)` returns its pixels and `fluid.stats(75)`
its energy, curl and leftover divergence. Frames can be asked for in any order
and are always the same. Seeking back replays from the nearest checkpoint, held
within `maxCheckpointBytes` (32 MB by default).

## Limits

- 2D, on the CPU, up to 512 × 512 cells. No obstacles inside the box, no liquid
  surface and no two-way coupling with other nodes.
- Baked: the fluid cannot answer a pointer or a changed input at play time.
- It does not loop by itself. Fade the dye out, or crossfade the ends.
- The atlas must fit 4096 × 4096 pixels: about 120 frames of 240 × 135.
