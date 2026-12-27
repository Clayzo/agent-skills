# Plate tracking and compositing

Put graphics into footage so they stay on something that moves, pass behind a
person or object and come back in front. Everything is worked out when the
script runs and written as ordinary keyframes, mattes and groups, so the shot
stays editable and a player needs nothing new.

| Step | Helper | Gives |
| --- | --- | --- |
| Find a point in every picture | `trackPlate` | positions with a confidence, or `lost` with a reason |
| Put it on the timeline | `bakeTrack` | `position` and `opacity` keys where the footage is drawn |
| Layer around the subject | `composePlate` | `nodes`, `rootNodeIds` and `assets` to merge |

## Put a light around a speaker

On macOS 12+ with Swift, start with `clayzo isolate-person shot.mov cut --quality accurate --fps 24`.
Use a new folder and up to ten seconds of SDR footage per shot. Keep the
two silent clips beside `cut/person.json`. Add sound separately. Check
`cut/track.json` for missing or ambiguous faces. The matte covers all people.

This example loads the cutout and lights its edge. Supply a local 2D or 3D
node called `orb` with its origin at the face. Animate it across the frame
so it clears the silhouette halfway through the shot. Use unique node ids.

```ts
import { readFileSync, writeFileSync } from "node:fs";
import { assertValidAnimationDocument, finishForeground, hex, keyed,
  withComputedRevision, type AnimationDocument, type SceneNode } from "@clayzo/animation/authoring";
import { composePlate } from "@clayzo/animation/plate";

function aroundSpeaker(orb: SceneNode) {
  const doc: AnimationDocument = JSON.parse(readFileSync("cut/person.json", "utf8"));
  assertValidAnimationDocument(doc);
  const main = doc.compositions[doc.rootCompositionId]!;
  const { face, person, plate } = main.nodes;
  const { plate: asset, mask } = doc.assets;
  if (face?.type !== "group") throw new Error("Check for a single face in cut/track.json");
  if (person?.type !== "matte" || plate?.type !== "video" ||
      asset?.type !== "video" || mask?.type !== "video") throw new Error("Expected an isolated shot");
  const end = main.durationTicks, turn = Math.round(end / 2);
  const shot = composePlate("orbit", {
    plate, asset, matte: { asset: mask },
    layers: [{ id: "lamp", nodes: [orb], depth: [[0, "behind"], [turn, "front"]],
      follow: { position: face.transform.position, opacity: face.opacity, gaps: [] } }],
  });
  const rim = finishForeground("edge", person, { feather: 0.5,
    light: { color: hex("#5DEBFF"), strength: 0.55, width: 10,
      angle: keyed("direction", [[0, -15], [turn, -165], [end, -15]]) },
  });
  const result = withComputedRevision({ ...doc, compositions: { ...doc.compositions,
    [main.id]: { ...main, nodes: { ...main.nodes, ...shot.nodes, ...rim.nodes },
      rootNodeIds: [plate.id, rim.rootId, ...shot.rootNodeIds.slice(1)] } } });
  assertValidAnimationDocument(result);
  writeFileSync("cut/orbit.json", JSON.stringify(result));
}
```

Run `aroundSpeaker(orb)` after building the node. Review both sides of the
turn and check the face, hair and hands at full size. Match the light angle
to the orb. Use `despill: { channel: "green", amount: 0.4 }` only for green
spill. `gain`, `grain` and `shadow` let the cutout match a new background.
When a single face disappears, the follow opacity hides the orb. Key the
light strength down too if the light should disappear with it.

## Track a point in another shot

For non-human subjects or an existing matte, supply a matching white-on-black
clip with the same framing, cadence and picture count. A front-only layer
needs no matte.

1. Run `clayzo import-video plate.mp4`, and the same for the matte. Use the
   files it names.
2. Look at one picture at full size and read off a point. Pick a corner, logo
   or eye with detail on every side. A straight edge, a plain wall or one brick
   among many is refused with the reason.
3. Track, print the gaps, bake, compose.

```ts
import { readFileSync, writeFileSync } from "node:fs";
import { video, videoAsset } from "@clayzo/animation/authoring";
import { bakeTrack, composePlate, trackPlate } from "@clayzo/animation/plate";

const plateAsset = videoAsset("plate", "plate.mp4", readFileSync("plate.mp4"));
const matteAsset = videoAsset("matte", "matte.mp4", readFileSync("matte.mp4"));

// Source pixels, from the top left. Keep the result: it is plain JSON.
const track = await trackPlate(plateAsset, [{ id: "badge", anchors: { frame: 0, x: 812, y: 430 } }]);
writeFileSync("track.json", JSON.stringify(track));
console.log(track.points.map(({ id, gaps, minConfidence }) => ({ id, gaps, minConfidence })));

const plate = video("plate", { asset: plateAsset, x: 960, y: 540, width: 1920, height: 1080, outTick: END });
const follow = bakeTrack(track, "badge", { plate, asset: plateAsset });

const shot = composePlate("shot", {
  plate, asset: plateAsset, matte: { asset: matteAsset },
  layers: [ // back to front; (0, 0) is the tracked point
    { id: "ring-far", nodes: [farHalf], follow, depth: "behind" },
    { id: "ring-near", nodes: [nearHalf], follow },
    { id: "craft", nodes: [satellite], support: satelliteParts, follow, depth: [[0, "behind"], [400, "front"]] },
  ],
});
// document.assets: shot.assets; composition: nodes: shot.nodes, rootNodeIds: [...shot.rootNodeIds]
```

4. Check the track before the artwork: add a small cross at (0, 0) as a
   `follow` layer and run `clayzo review`. It should sit on the same spot in
   every picture, most of all just before and after each gap.
5. Check a frame behind, a frame in front and the frames on either side of each
   depth change.

`nodes` in a layer are the ones drawn. Anything they refer to (a group's
children, an effect's input) goes in `support`. A `scene3d` node works as a
layer. A layer without `follow` stays where it is put.

## When the point is lost

A lost picture has no position, and `bakeTrack` throws until you choose:

- **Add an anchor.** `anchors` takes a list. Each picture is matched to its
  nearest anchor, forward and backward, so one more anchor after a turn or an
  occlusion usually fixes a shot. Do this first.
- `lost: "interpolate"` moves evenly across the gap and `"hold"` waits. Both
  are guesses, limited to `maxGap` pictures (12).
- `lost: "hide"` hides the layer for the gap. Right when the thing it is stuck
  to is covered or has left the picture.

| Reason | Try |
| --- | --- |
| `low-confidence` | An anchor nearer in time, a point that turns less, or `searchRadius` for a fast move. `adapt: true` follows a slow turn but can drift |
| `ambiguous` | A larger `patchRadius` so the square takes in something unique, or a smaller `searchRadius` |
| `out-of-frame` | Another point; the square must fit inside the picture |

Confidence is how well the square matched, 0–1, not a promise that the point is
right. Lowering `minConfidence` accepts worse matches. It does not improve them.

## Depth changes

Change depth while the layer is clear of the subject, at the ends of an orbit
for example. A change while they overlap pops. `depthFade` softens it over some
ticks but shows the layer through the subject meanwhile.

Constant `"behind"` layers next to each other share one matte. Each layer that
changes depth has its own, and decodes the matte clip again.

To push in on the whole shot, animate a group holding `shot.rootNodeIds`. The
plate's own transform must stay constant so the track can be placed on it.

## Limits

- One point gives position only. For a calibrated lens and measured screen
  corners or spatial landmarks, see [camera matching](scene3d.md#match-a-moving-camera-to-a-plate).
  Check held-out points. Automatic lens and room reconstruction are unavailable.
- A keyframed `playbackRate` on the plate is refused. `loop`, in points and a
  constant rate work.
- Use matching player versions. On Apple, package upright constant-rate
  SDR H.264 and supply audio nodes separately. For web, keep the companion
  `.3d/` folder for devices without WebGPU. Measure decoding and 3D on the
  target device because the review estimates omit those costs.
- `motion.shake` in a review of a tracked layer reports the camera's own shake.
- Tracking runs in Node and needs ffmpeg, which comes with `clayzo`. Pictures
  are held in memory; use `fromFrame` and `toFrame` on a long clip.

A track from another tool works too: `bakeTrack` takes any object of the
`PlateTrack` type.
