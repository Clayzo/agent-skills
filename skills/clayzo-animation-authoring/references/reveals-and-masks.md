# Reveals and masks

Colour or content that arrives by being uncovered rather than moved. The
engine has two tools for it — a group's `clipPathId` and a `matte` node — and
one that is usually better than either: layering something opaque on top.

## The clip contract

- `clipPathId` names a `rect`, `ellipse`, `arc`, `polystar` or `path` node.
  Any other kind warns `clip.unsupported_node` and the group draws unclipped.
- The clip node is **not** in the group's `children` and **not** in
  `rootNodeIds`. It is reachable only through the clip; listing it anywhere
  draws it as a solid shape.
- The clip node's transform applies in the group's coordinate space, so
  position it where the reveal starts, in the same units as the children.
- Animate the clip's `size`. A zero-size clip draws nothing, so the revealed
  shape can exist from tick 0 and appear only as the clip opens. Never animate
  a clip's `scale` to 0: a singular transform crashes the renderer with an
  error that names no node. Use `size`, or a scale of 0.001 pinned just
  outside the frame, for a clip that grows from one edge.
- One level of clipping is fine for the WebGL player; nested clips and mattes
  need CanvasKit, and `checkCoverage` will say so. Prefer a clip over a matte
  whenever an outline is all you need.

## Recipes

**Image alpha matte.** Put the artwork and a transparent PNG in the same parent coordinate space. Put only the matte wrapper in the root list. With both inputs already positioned, give the wrapper an identity transform.

```ts
const masked = { ...base("masked", { x: 0, y: 0, outTick: end }),
  type: "matte" as const, contentId: "ink", matteId: "cutout", mode: "alpha" as const };
```

Verify with a full-frame solid as ink before trying a thin glint. If the silhouette works, check the glint and mask overlap at the same tick. If the whole rectangle draws, check that the PNG has varying alpha. An opaque black and white map needs luminance copied to alpha first.

**Subject matte on footage.** To pass graphics behind a person in a clip, or
keep them on something that moves, use `composePlate` and `trackPlate` from
[plate tracking](plate-tracking.md). They turn a black and white matte clip
into alpha and leave the layers editable.

**Corner flood.** A grey copy of the shape underneath; the coloured copy
inside a group whose clip is a circle centred on the corner the flood starts
from. Diameter track `0 → 2 × reach`, where reach is the farthest point of the
shape from that corner plus about 2 %, so the flood lands exactly as the front
clears the far edge. For a unit cell with a semicircular end, reach is
`(√2/2 + 1/2) × cell`. Reverse the track to drain. Fronts jump: a third of the
travel happens in the first frame or two, so the ease is a steep ease-out
`{ 0.2, 0.45, 0.45, 1 }`; drains accelerate, `{ 0.5, 0, 0.7, 0.7 }`.

**Sequential hand-off.** Each flood starts on the tick the previous lands
(56, 40, 44, 44, 52 ticks at 240 tps in the reference mark), and the drain
runs in reverse with a 36-tick stagger and a ~30-tick collapse. A landing
that starts the next element reads as one motion; an even stagger reads as a
machine.

**Band opening under a title.** A background-coloured rect widening about its
centre while the title fades in above it. No clip is involved — the band
reveals what the hero behind it hides. Its width as a fraction of full width,
one value per 1/60 s from the start: 0.10, 0.21, 0.38, 0.51, 0.60, 0.68,
0.73, 0.76, then a slow creep to 1.0 over another 0.25 s. Trace it as nine
keys — eight linear segments and one eased creep to 1.0 — at your frame
rate; no single bezier has that tail.

**Draw-on.** A stroke that draws along its path: for arcs animate `endAngle`
from `startAngle` to its final value; for any path use the `trim` operator with
`end` 0 → 1. Sequence several segments with durations proportional to their
lengths so the pen moves at one speed across the joins — ease-in on the
first, linear in the middle, ease-out on the last — and use round caps.
Arc angles are degrees, 0° along +x, increasing clockwise on screen (y down).
Write arcs with `clockwise: true` and `endAngle` above `startAngle` by up to
360°: export and the players draw other combinations differently.

**Wipe from an edge.** A rect draws centred on its position, so growing
`size.width` opens from the middle. For an edge wipe put the clip rect's
`anchor` on its leading edge (`x = −width/2`), its `position` on that edge,
and animate `scale.x` from 0.001 to 1 (never 0 — see the clip contract).
It works the same on y: anchor at `y = ±height/2` and animate `scale.y`.
Pair with a settle on the content (scale 1.12 → 1.0) so it lands rather than
stops.

**Pour.** A clip rect anchored on its bottom edge with `scale.y`
0.001 → 1 on the flood ease, tilted ±4° so the front reads as liquid rather
than a wipe; alternate the tilt on successive pours. Anything the pour
carries (a new field colour, recoloured units, a numeral) simply exists inside
the clipped group, and the previous state is dropped a few frames after the
front clears it. Over a lattice, a band that opens from its centre shows the
outer units as crescents during its creep tail; align the band to lattice
rows or accept the 0.4 s.

**Trim, honestly.** While `trim.end` is partial the drawn portion is straight
chords between the path's vertices — a five-vertex circle draws as a pentagon
until the last frame. Subdivide arcs to 7.5° or finer (a circle is 48
vertices) for any path that will be drawn on; `{ polyline: true }` on
`arcVertices`, `pen` and `monolineWordmark` gives those steps. A trim whose
`end` is at or before its `start` draws nothing; a very short one with round
caps draws a dot, so a stroke starting from `end` 0 shows a dot one frame in —
the pen touching down. `trim` cuts every contour of a node by the same
fraction of its own length at once, so give each stroke its own node when
strokes must draw in sequence. A closed contour's closing edge is left out
until `end` reaches 1, so a ring that draws on is an open contour ending where
it starts, like `arcVertices(c, r, -90, 270, { polyline: true })`. Offsets
clamp at 0 and 1; they do not wrap. A path node's stroke width scales with the
node's transform like a group's does.

**Path morph.** A keyframed `path` interpolates vertex by vertex when the
contour and vertex counts match, and a stroke `width` keyframes with it: an
ellipse drawn with `trim` can lift off a page and become a circle mark over
0.5 s with one track. `trim` takes `start`/`end` as 0–1.

**Occlusion instead of a mask.** If a foreground element covers the seam — a
starburst over stripe ends, a band over the middle of numerals — do not mask.
Keep the background continuous and let the layering do the work; it is
cheaper and it survives the WebGL player.

## Anti-patterns

- Putting the clip node in `children`: it draws as a solid.
- Clipping the grey base as well as the coloured layer.
- A reach equal to the geometry exactly: the last antialiased pixels finish a
  frame late and the landing looks soft.
- A clip that stops exactly on a content edge: it leaves an antialiased
  hairline there. Overshoot the clip under same-coloured content drawn above
  it as its own node.
- A `matte` where a `clipPathId` would do. Mattes cost a layer per node and
  lock the document to CanvasKit.
- Revealing by fading. A flood, wipe or band has a front; a fade has none, and
  the reference pieces never fade a fill in.
