# Motion lab: choose a mechanism from the viewer's experience

Start with the feature the eye must follow. Try a second treatment **in
words** when the brief is open. Pick one; don't stack every technique.

## Same distance, different weight

Move a drawer 96 px to a stop. At 240 ticks/s, 30 fps, one visible frame
is 8 ticks. These scalar tracks can drive an x offset. `keyed` applies each
ease to the segment **leaving** that key. Use the document's own clock.

```ts
import { keyed } from "@clayzo/animation/authoring";

const glide = { x1: 0.18, y1: 0.8, x2: 0.28, y2: 1 };
const push = { x1: 0.55, y1: 0, x2: 0.82, y2: 0.42 };
const light = keyed("drawer.light", [[0, -96, glide], [48, 0]]);
const heavy = keyed("drawer.heavy", [
  [0, -96, push], [80, 0], [88, -2, glide], [104, 0],
]);
```

Light covers most of the distance early and brakes. Heavy spends time
building speed, hits the stop at tick 80, recoils **away** from the stop
and seats. Compare 72, 80, 88 and 104. If it looks rubbery, remove the
recoil and let the handle react instead. On a real drag, follow the input
during contact and use a settle only on release. Test a reversal halfway.

## Pick the cheapest mechanism that preserves the defining cue

| What the viewer sees | Start here | Change technique when… |
|---|---|---|
| Ink uncovers a fixed word | Animate a mask over the finished type (`reveals-and-masks.md`) | Letter contours themselves bend: deform a path instead. |
| Paper layers slide at different rates | 2.5D orbit (`orbit-camera-25d.md`) | A turn exposes thickness, a hidden face or real self-shadow: use a mesh. |
| A highlight rolls across chrome | 3D light or material; `surface` for a custom response | The silhouette sags: `displace` on a sufficiently subdivided mesh. |
| A photograph blows away and returns | Stable image samples and a point field, not respawning sparks | Each piece has visible sides or casts a shaped shadow: instance a simple mesh. |
| A wave crosses a crowd | `instanceShader` with phase delayed by distance | Flat repeated marks need no perspective: `pattern-systems.md` and staggered tracks. |
| A lens bends an image | SkSL on the drawn layer (`custom-shaders.md`) | It must act before 3D tone mapping: `postShader` on that scene. |

For meshes, shaders, instances or points read the corresponding section of
`scene3d.md`. Check target renderer support before committing to an effect.

## One source, two treatments: a word catches a wave

**Printed fabric.** Preserve the outline and counters. Starting from a
parsed path `mark`, generate poses at authoring time, not a runtime callback:

```ts
import { deformPath, keyed } from "@clayzo/animation/authoring";

const poses = keyed("word.wave", Array.from({ length: 13 }, (_, step) => {
  const phase = (step % 12) * Math.PI / 6;
  return [step * 20, deformPath(mark, ({ x, y }) => ({
    x, y: y + 18 * Math.sin(x / 70 - phase),
  }), { subdivisions: 1 })] as const;
}));
```

Assign `poses` to the path node's `path`. At 60 ticks/s this is one 4 s
cycle. Every pose uses the **original** path and identical subdivisions.
Inspect the holes and corners at the crest. Add subdivisions for angular
edges, more poses for choppy travel. Each costs document bytes. For a loop
inspect the last visible frame into the first, not just the matching keys.

**Metal type.** Extrude the same outline. Keep a light grazing the bevel;
send the wave through the geometry only if the outline must move. Hold the
camera still for the first test. If the highlight travels but the letter
should bend, inspect the mesh density rather than increasing bloom.

## Direct the handoff between dimensions

For a title threading a ring, sketch three frames: free of the rim, crossing
the near rim, clear again. A transparent 3D node is a flat picture to the
outer composition. Layer order alone cannot put the same word between two
sides. For a fixed shot a drawn foreground matte may suffice. For a moving
camera use a depth slice or put the geometry in one scene. Inspect the
crossing frame at both camera extremes. Keep unrelated captions outside the
3D effects so their edges stay sharp.

For a photo becoming a logo, keep the starting image readable, let one
front of motion break the silhouette, then settle the points into sampled
logo contours. Match the final contour to a crisp 2D overlay **before**
crossfading. Scrub backward: stray points should return to the same places.
If the switch pops, compare scale, origin, alpha and colour at the handoff.
