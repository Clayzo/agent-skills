# 3D scenes

A `scene3d` node draws real 3D (meshes, lights, shadows, particles) into a box. It moves, fades, masks and blends with the 2D layers around it like any other node. Use it for 3D logos and wordmarks, product shots from a `.glb`, objects that turn, and sparks, dust or magic. For flat layers at different depths, use [orbit camera](orbit-camera-25d.md).

```ts
import { scene3d, modelAsset, materials3d, keyed } from "@clayzo/animation/authoring";

const hero = scene3d("hero", {
  x: 960, y: 540, width: 1920, height: 1080, outTick: END,
  camera: { target: { x: 0, y: 0.8, z: 0 }, fov: 30, orbit: { azimuth: keyed("hero.az", [[0, -20], [END, 340]]), elevation: 12, distance: 6 } },
  environment: { preset: "studio" },
  lights: [{ id: "key", type: "directional", direction: { x: -0.4, y: -1, z: -0.5 }, intensity: 2.5, castShadow: true }],
  objects: [
    { id: "floor", geometry: { type: "plane", width: 20, height: 20 }, material: { shadowCatcher: true } },
    { id: "logo", geometry: { type: "extrude", path: logoPath, depth: 0.35, size: 2, bevel: 0.03 },
      transform: { position: { x: 0, y: 1, z: 0 } }, material: { color: "#f2c14e", metalness: 1, roughness: 0.22 } },
  ],
  effects: { bloom: { intensity: 0.5 } },
});
```

## Space and values
- Units are metres, y points up, angles are degrees. A 2 m object at 6 m with `fov` 30 fills about half the box's height.
- Colours are `{ r, g, b, a }` (0–1) or `"#rrggbb"`.
- Any value may be a plain value or a keyframed track (`keyed`), with the same easing and springs as 2D. Geometry is fixed: animate an object's `transform` and `material`, and a blob's bones and shapes (see Characters).
- `transform.rotation` is degrees `{ x, y, z }`, turned as R = Rx·Ry·Rz: about z first, then y, then x, each about the parent's fixed axes (the same turn as x first, then the object's own turned y, then its own turned z). So `{ x: 90, y: 30 }` turns 30° about up and then tips about the parent's x: it tilts rather than turning. To tip an object and then turn it about the world's up, put the turn on a parent group. `aim` returns rotations in this order. `scale` may be one number. `squash` (0.7 squashed, 1.3 stretched) changes the length along y about the object's origin and keeps its volume; `{ amount, axis }` takes another axis (`"x"`, `"z"` or a vector, such as along a leap). A positive `y` turn swings an object's front (+z) toward +x, anticlockwise seen from above.
- `aim(from, to)` is the rotation that turns an object's front (+z) toward a point, top kept level; `aim(from, to, "y")` stands it along the line. `{ id: "leg", ...rod(from, to, 0.03) }` is a cylinder from one point to another. Both come from the authoring package.
- The camera at `azimuth: 0` stands on +z looking toward −z, so objects face it with their +z side; `azimuth: 90` stands on +x.
- 3D values key like any other, vectors included: `keyed("ball.pos", [[0, { x: 0, y: 1, z: 0 }], [END, { x: 2, y: 1, z: 0 }, ease]])`. Colours in 3D may be `"#rrggbb"`; 2D fields (the canvas, fills) take `hex("#rrggbb")`.
- `lookAt: { object: "ball" }` (or `point`, keyable) keeps an object's front (+z) turned toward another object or a point, top level; its own `rotation` still applies on top and `amount` (0–1, keyable) eases it in and out. Eyes, heads, lamps, cameras on a rig. Key `object` to look from one thing to the next: it turns with the keys' easing, and a hold key snaps. An object can't turn to face something it carries, so while it carries what it looks at it keeps the aim it had toward it when it picked it up or when its keys began turning to it, whichever came later.
- `jiggle: { frequency, damping, amount, swing }` makes an object lag and spring back as its parent moves: tufts, ears, antennae, tails, charms. `frequency` is swings a second (default 3), `damping` 0 rings on to 1 settles (default 0.25). With `swing` (metres up its y), it pivots about its origin instead of sliding. It only moves when something carrying it moves.
- Objects with a `parentId` move, turn, scale and hide with their parent. `parentBone: "RightHand"` beside a `parentId` that is a model rides that bone (or any named node; `mixamorig:` prefixes are optional): a lantern in a hand, a hat on a head. Key `parentId` (and `parentBone`) to pick things up, hand them over and drop them: `keyed("cup.parent", [[0, "table", "hold"], [90, "hero", "hold"], [200, null, "hold"]])`, with `parentBone: "RightHand"`. At each key it stays exactly where it was and moves with its new parent from there, so bring the hand to it first. `null` is the world. `visible` takes keys (`keyed("lid.on", [[0, true], [90, false]])`) and switches at each one. A `group` (`geometry: { type: "group" }`) draws nothing: use one as a pivot, such as a character's root at its feet, or as a blob's bone.
- Every object takes `castShadow` (keyable: hold keys switch it per shot) and `receiveShadow` (`unlit` objects, planes and particles cast none unless asked: a sky dome or sun disc would black out its own light); every field is typed (`Scene3DObject`, `Scene3DMaterial`, `Scene3DLight`, `Scene3DEffects`), and a misspelt one fails validation with its name. An object or light built inside `.map` or a function loses its literal `type`: wrap it in `object3d({ ... })` or `light3d({ ... })`.
- Faces at the same place flicker: lift one a few millimetres.

## Geometry
- `box` (`width`, `height`, `depth`; `radius` rounds the edges), `sphere` (`detail`: segments round it, default 48, up to 1024), `plane` (flat, facing up: a floor; turn it 90° about x for a wall; it draws from below too unless `material.doubleSided` is false), `cylinder` (`radiusTop` and `radiusBottom` for a cup or pot), `cone`, `torus` (a ring facing the camera's default view), `capsule` (`radius` and `length`, one radius; a blob's capsule part tapers).
- `lathe`: `points` (`x` radius, `y` height) turned about y: mugs, pots, vases, lampshades. The side to the right of the profile faces out: for a mug, go out along the base, up the outside, over the rim and back down the inside, starting and ending at `x: 0`. It curves through the points (`smooth: false` for straight runs); corners sharper than 40° stay sharp.
- `tube`: a `radius` (or `[start, end]` to taper) swept along `points` in a smooth curve through them (`smooth: false` for straight runs, `closed: true` for a loop, which tapers to the second radius halfway round and back): cables, stems, wires, pipes, handles. `profile` (a closed outline of `{ x, y }`, x across and y up) sweeps that flat section instead, kept upright along the path and sized by `radius` (default 1): ramps, rails, ribbons, mouldings. A helix is points round a circle that rise as they go:

```ts
// A spiral ramp: one turn 4 m across rising 3 m, its deck 1.2 m wide. A round `radius` instead makes a spring.
const turn = Array.from({ length: 49 }, (_, i) => ({ x: 4 * Math.cos((i / 48) * 2 * Math.PI), y: (i / 48) * 3, z: 4 * Math.sin((i / 48) * 2 * Math.PI) }));
{ id: "ramp", geometry: { type: "tube", points: turn, profile: [{ x: -0.6, y: -0.15 }, { x: 0.6, y: -0.15 }, { x: 0.6, y: 0 }, { x: -0.6, y: 0 }] } }
```
- `blob`: up to 64 `parts` melted into one smooth surface, in order: characters and creatures, food, soft furniture, rocks, clouds. Each part has a `shape` (`sphere` with `radius`; `ellipsoid` with `radius: { x, y, z }`; `capsule` with `radius` (or `[start, end]` for a round cone) and `length` along y, or `to` an end point; `box` with `size` and `radius` rounding), a `position` and `rotation` in the blob's space, and `blend`: metres over which it melts into the parts before it (default a fifth of its smallest radius, 0 a crisp join). `mode: "subtract"` carves it out (eye sockets, mouths, dents); `mode: "paint"` only colours where it reaches (a belly patch, cheeks, markings), softened over `blend`. A part's `color` blends across its join; parts without one take the material's colour. `resolution` (default 96) is cells across the longest side; the shape is built once when the scene loads (a 10-part character takes a few tens of milliseconds). Parts move with `bone` and change with `shapes` (see Characters). Maps and patterns are projected from its three sides, with no seam or pole: `scale` and `uv.repeat` count across its largest side (a shader's `s.uv` still wraps around y, as on a lathe). A part's `fuzz` (0–1) sets how much of the material's fibres grow where it reaches, blended like its colour: a `paint` part with `fuzz: 0` keeps fur off a face or a beak. Fibres keep out of `subtract` hollows by themselves; `fuzz: 1` on one keeps them.
- `terrain`: ground `width` × `depth` metres in a grid of `resolution` cells a side (default 128; 256–512 for a landscape). Noise hills rise and fall `amplitude` metres about 0, the largest `scale` metres across (`{ x, z }` stretches them into dunes or drifts), with `octaves` of finer detail; `ridged: true` makes crests (mountains, dunes). `image` (an image asset) raises white `amplitude` metres instead. `flatten: [{ x, z, radius }]` levels a spot where something stands (at the ground's height there, or `height`); `craters: [{ x, z, radius, depth, rim }]` digs bowls. `terrainHeight(geometry, x, z)` from the authoring package gives the height at a point (add the terrain's position): stand characters and props on it. For an `image` terrain, pass its heights too: `terrainHeight(ground, x, z, await readHeightImage(pngBytes))`. A 16-bit greyscale PNG gives smooth heights; an 8-bit image steps in 1/255ths of `amplitude`. Terrains are made once: animate their transform and material, not their shape.
- `rock`: a stone about `size` metres across, flatter underneath, the same for the same `seed`. `cuts` (flat faces, default 9), `roughness` (lumps, 0–1), `faceted: false` for river stones, `detail` 1–5 (use 1–2 for hundreds of small copies).
- `extrude`: a Clayzo path extruded `depth` along z, its larger side scaled to `size`. Use it to make 3D versions of 2D logos and wordmarks. Holes are inner contours, as in 2D. `bevel` rounds the edges; keep it under about 2% of `size`.
- `model`: a `.glb` asset (`modelAsset("car", "models/car.glb")`) with its textures embedded. `fit` scales its largest side to that many units and centres it. The object's material colour tints the model and its emissive adds. `animation: { clip: "Walk", speed: 1 }` plays one of its own clips, skinned characters included; `clip` is a name or an index (`clip: 0` is the first); `time` (animatable, seconds) scrubs or holds a clip instead of the scene clock. To switch clips, key `animation` itself: `keyed("hero.clips", [[0, { clip: "Walk" }, "hold"], [120, { clip: "Idle", blend: 0.4 }, "hold"], [200, { clip: "Run" }, "hold"]])`. Each key plays its clip from its `time` (default 0) at its `speed` and crossfades in from the one before over `blend` seconds (default 0.25; 0 cuts). Clips play shape keys (morph targets) too; `morph: { smile: 1 }` sets one by name or index, over the clip, and animates like any value, on a skinned character too (a smile over a walk). Each skin supports up to 256 joints. For larger rigs, split the skin or bake the motion into morph targets. Packaging checks clip, bone and morph names against the supplied models, even with 3D fallbacks disabled. A player warns about an unreadable model, an unknown name or a clip that moves nothing. Exports fail on frames that draw the affected object. Only `.glb` loads: export an FBX or other rig to `.glb` with its animations baked and retargeted to the model's own rest pose. `clayzo inspect model.glb` lists its clips with their lengths, bones, shape keys, bounds, which way it faces, a walk's stride per cycle (move the object that far each loop so its feet do not slide) and the offset and scale `fit` applies. To pose bones or mix clips, see Pose and mix a model's clips. Copies of a model (`instances`) each take its pose and shape keys.
- `particles`: closed-form in time, so every frame is the same wherever playback starts. `count` is how many are alive at once. `lifetime` is in seconds. `emitter.shape` is `point`, `sphere`, `box`, `disc` or `ring`. `blending: "additive"` gives light (sparks, fire, magic) and `"normal"` gives cover (dust, confetti). `shape: "streak"` or `"spark"` stretches along the motion. `prewarm: true` fills the stream from the first frame. `burstAt` (seconds) fires every particle at once a single time instead: impacts, pops, confetti. `emitter.size` is one number (the radius of a `sphere`, `disc` or `ring`, the full width of a `box`) or `{ x, y, z }` per axis. `emitting` starts and stops a stream: `keyed("tap", [[0, false], [60, true], [180, false]])`; those already out fly on. A number 0–1 thins it; it eases only into another number, and holds up to a `true`/`false` key. Key `material.opacity` to fade it. On a moving or turning parent (water from a tilting can), each particle leaves from where the emitter was and the way it faced when it was born, at `speed` metres a second whatever the parent's scale. `size` and the emitter's size grow and shrink with the object's scale. Other fields: `direction`, `spread` (0–1), `speed` and `size` (one number or `[birth, death]`), `color` (`[birth, death]`; alpha fades), `gravity`, `drag`, `intensity`, `turbulence: { strength, scale }`, `local`. Steam and smoke: `normal` blending, sizes growing from 0.05 to 0.3 m, a pale colour fading to alpha 0, slow upward speed and some turbulence. Driving snow or rain: a wide `box` emitter above the scene, a slanted `direction`, `speed` 4–7, tiny `size`, no turbulence, with `motionBlur` for streaks. Above 50,000, check the playback cost. Particles that pass the lens are drawn no larger than it holds in focus and fade, so snow can fly past the camera.

## Point fields (experimental)
A `particles` object with `points` draws a point set (a `.czpts` file, asset type `points`) instead of emitting: tens or hundreds of thousands of points sampled from an image, a path or wordmark, or a mesh, that form a photo, scatter, swirl and re-form as something else. Each point moves as a closed-form function of time, so seeking, looping and export stay exact. Build the set at authoring time with the seeded samplers (`sampleImagePoints`, `samplePathPoints`, `sampleTextPoints`, `sampleMeshPoints`), pair two shapes with `matchPoints(from, to)` (the second becomes target 0, ordered for short, uncrossed paths), write it with `encodePointSet`, and add `pointsAsset(id, uri, set)`. Then `geometry: pointField({ assetId, size: 0.004, blending: "additive", preset: "morph", params: { progress: keyed(...) } })`.
- Presets (`pointPresets` lists each parameter's default): `morph` (`progress`, `arc`, `target`: origin → target), `scatter` (`amount`, `radius`, `turbulence`: → a seeded cloud), `vortex` (`amount`, `radius`, `turns`, `arms`, `phase`: → a spiral disc about +y; key `phase` to spin), `restore` (`progress`, `radius`, `turbulence`: a cloud assembling). All take `stagger` (0–1, default 0.3) so the field moves as a wave. Every parameter is keyable.
- Your own effect needs no engine change: `code` (not with `preset`) defines `fn point(p: Point3D) -> PointOut3D`, run for every point each frame, and `params` gives it up to 8 keyable values it reads as `params().<name>`. A shockwave that lifts and tints the points a ring passes, as a starting point:

```ts
geometry: pointField({
  assetId: "mark", size: 0.012, blending: "additive",
  code: `
fn point(p: Point3D) -> PointOut3D {
  var out = point_rest(p);                       // where it lies, its colour, size 1
  let from_center = p.origin.xy - p.center.xy;
  let d = length(from_center);
  let x = (d - params().front) / params().width;
  let pulse = exp(-x * x) * (0.6 + 0.4 * p.random.x);
  out.position = p.origin + (p.normal * params().lift + vec3f(from_center / max(d, 1e-4), 0.0) * params().lift * 0.4) * pulse;
  out.color = mix(p.color, params().glow, pulse);
  out.size = 1.0 + pulse;
  return out;
}`,
  params: { front: keyed("front", [[0, -0.3], [180, 1.6]]), width: 0.12, lift: 0.4, glow: "#ff7a1a" },
}),
```

  Inputs on `p`: `index` and `id` (u32, the id stable across frames), `origin`, `target` (target 0, else the origin) and `point_target(p, i)` for targets 0–2, `weight` (0–1), `color` (linear RGBA, white when the set has none), `normal` ((0,0,1) when none: flat sets from images, paths and text), `attributes` (vec4f 0–1, named on the asset: images give depth, mask, light, edge; paths give u, v, outline), `random` (four fixed numbers 0–1 per point and `seed`), `time` (seconds since the layer began), `center` and `extent` (the origins' bounds). Return `position` (object space, metres), `color` (linear; multiplied by the geometry's `color` × `intensity`) and `size` (× the geometry's `size`; 0 hides it). Parameters are numbers (`f32`), colours (`"#rrggbb"` or `{ r, g, b, a }`, read as linear `vec4f`), `{ x, y }` (`vec2f`) and `{ x, y, z }` (`vec3f`), each constant or keyed; a `scene3d-parameter` binding drives them live. Helpers to build on: `point_rest`, `point_window(t, p, stagger)` (an eased, per-point staggered 0–1), `point_morph`, `point_scatter`, `point_vortex` (the presets, composable: each takes and returns a `PointOut3D`), `point_twist(position, angle, axis)`, `point_rotate(q, v)`, `point_noise(v)`. The engine runs `point` a 60th of a second earlier too, so `streak` shapes and motion blur follow your motion; keep it a function of `p` and `params()` alone (no state between frames), and seeking stays exact.
  Errors, and what to do: `scene3d.points_shader` is caught when the document is checked, before anything draws: no `fn point(` (start from `var out = point_rest(p); return out;`), a declaration a hook may not make (`@group`, `@binding`, `var<storage>`, `texture_…`, `sampler`, `atomic`, barriers, entry points: read everything from `p` and `params()`), code over 32 KB (put per-point data in the set's attributes or targets), a `preset` with `code`, or more than 8 parameters. WGSL that does not compile is `scene3d.shader_error`, with the compiler's message and line numbers counted in your code; the points then draw at rest, and exports fail rather than ship them so. Misspelt names (`params().fornt`, `p.colour`) and type mismatches (`f32` against `vec3f`: write `vec3f(x)` or `x * vec3f(1.0)`) are the usual causes.
- `count` (at most the set's; fewer draws an even subset), `seed`, `size`, `color` (multiplies), `intensity`, `blending` and `shape` apply; emitter fields are ignored with a warning. The 200,000 limit applies to each emitter. A point field can draw its entire set (up to 1,000,000 points). Emitters and point fields share a scene budget of 2,000,000 particles (`scene3d.particle_budget`). A set that is missing or refused draws nothing for that object and says why (`scene3d.points_asset`).
- A pointer binding can drive a parameter: `target: { kind: "scene3d-parameter", nodeId, objectId, parameter: "progress" }` (`axis` for one component of a vector); `add` and `multiply` compose with the keyed value.
- The full contract (the file format, the hook's inputs and helpers, budgets, fallbacks) is the point fields guide, `docs/scene3d-point-fields.md` in the Clayzo repository.

### Reuse a matched field

1. Bake once. For mesh inputs, supply flat XYZ triangle arrays (or XYZ vertices plus triangle indices). Save both the bytes and the asset record, including any attribute names.
   ```ts
   import { writeFile } from "node:fs/promises";
   import { sampleMeshPoints, matchPoints, encodePointSet, pointsAsset } from "@clayzo/animation/authoring";

   const count = 300_000;
   const a = sampleMeshPoints({ positions: startTriangles, count, seed: 42 });
   const b = sampleMeshPoints({ positions: endTriangles, count, seed: 43 });
   const set = matchPoints(a, b);
   const asset = pointsAsset("field", "field.czpts", set);
   await writeFile(asset.uri, encodePointSet(set));
   await writeFile("field.asset.json", JSON.stringify(asset));
   ```
2. For timing, camera, size or WGSL edits, load the saved record into `assets.field` and keep its relative file beside the document. Check `validatePointSetBytes` against the saved count and target count. Reuse the original bytes directly. A smaller `pointField({ assetId: "field", count: 10_000 })` previews an even subset.
3. Rebuild both files if input content, sampler options (including seeds and sample count), target order, matching options or engine version change. Include these in your cache key. If your installed authoring package exports `createPointMatcher`, call `createPointMatcher()` once per job. Reuse the returned function across variants, passing the source and target point sets as its two arguments. Unchanged positions reuse their ranks. Release the matcher when the job ends.

### Photograph → particles → lettering → photograph

Start with one approved photo. A depth pass gives visible pixels relief. For a shallow orbit, sample it directly. For a large turn, bring in a mesh. Use [image direction](image-direction.md) for depth generation and decoding.

1. Decode the photo to straight RGBA8. Align a near-white depth image (0 far, 1 near) to the same crop. Inspect edges against the source. A separate object mask controls where to spend points. Extract the alpha channel of a transparent cutout explicitly because RGB(A) channels are read as luminance.
2. Call `sampleImagePoints({ rgba, width, height, count, seed: 42, depth, mask, plane: { width: 4, depth: 0.6 } })`. Start small. To keep a faint background, supply a custom `density(x,y)` with a low floor and more weight on the subject and edges. It **replaces** alpha × mask, so multiply by source alpha yourself when needed. Optional aligned `normalMap` adds normals. A material mask can replace one of the four attributes for selective glints. Default attributes are depth, mask, light and edge. Generate only missing passes that visibly help.
3. Sample the filled word outline at the same count with `sampleTextPoints({ path, count, seed: 42, plane: { width: 4 } })`, or supply text, CanvasKit and font bytes. Run `matchPoints(photo, letters)` once, save `encodePointSet(set)` bytes as a relative .czpts asset and register `pointsAsset("field", "field.czpts", set)`. Keep the same point indices across all poses.
4. Key morph progress 0 → 1 → 0. For a spiral, use the point hook above and rotate the interpolated position around the centre with a keyed twist that vanishes at both endpoints. Use stable per-point randomness. Hold the word still, then reverse. For scrubbing derive the pose from progress, never previous frames. Check silhouette, mid-flight, lettering, return and a backwards seek. The point hook runs inside Clayzo's rendering pipeline and does not expose arbitrary compute dispatch.

#### Sample a photo and a font in Node

Use the project's `canvaskit-wasm` package (add it locally if needed). This .mts fragment takes a JPEG, a **grayscale** near-white map and a font you may use. Use an outlined SVG path instead for exact art-directed lettering.

```ts
import { readFileSync, writeFileSync } from "node:fs";
import CanvasKitInit from "canvaskit-wasm";
import { sampleImagePoints, sampleTextPoints, matchPoints, encodePointSet, pointsAsset } from "@clayzo/animation/authoring";

const kit = await CanvasKitInit();
function pixels(file: string) {
  const image = kit.MakeImageFromEncoded(readFileSync(file));
  if (!image) throw new Error("Cannot decode " + file);
  try {
    const width = image.width(), height = image.height();
    const values = image.readPixels(0, 0, { width, height, colorType: kit.ColorType.RGBA_8888,
      alphaType: kit.AlphaType.Unpremul, colorSpace: kit.ColorSpace.SRGB });
    if (!(values instanceof Uint8Array)) throw new Error("Expected RGBA8");
    return { width, height, values: values.slice() };
  } finally { image.delete(); }
}
const { width, height, values: rgba } = pixels("photo.jpg");
const depth = pixels("near.png");
const shared = { count: 40000, seed: 42 };
const photo = sampleImagePoints({ ...shared, rgba, width, height, depth, plane: { width: 4, depth: 0.4 } });
const letters = sampleTextPoints({ ...shared, text: "TITLE", canvasKit: kit,
  fontBytes: readFileSync("brand.ttf"), letterSpacing: 0.18, plane: { width: 3 } });
const set = matchPoints(photo, letters);
writeFileSync("field.czpts", encodePointSet(set));
const field = pointsAsset("field", "field.czpts", set); // document assets: { field }
```

- Inspect channels before sampling. For a displacement PNG with nearness in red and green/blue fixed at 128, use `{ ...depth, values: depth.values.filter((_, i) => i % 4 === 0) }` as the depth input. Verify which end is near. Grayscale conversion flattens the range. Only use `clayzo image depth --decode` on the original rainbow pass from that command.
- If points must register with a flat photo at rest, perspective shifts pixels with Z. For a camera at (0,0,d) facing the origin, multiply each origin's x and y by (d − z) / d before matching. Check silhouette edges before adding orbit. Feather density at the crop to hide a hard rectangle.
- Test the densest word first. Additive points pile up to white. Reduce size or multiply the hook's RGB by a keyed gain as the word forms. Geometry intensity is static. Keep **at most eight named parameters** in the hook. Put fixed values in WGSL. On validation failure print the error's diagnostics.
- In a custom hook start with `var out = point_rest(p);` and use `point_morph(p, out, params().progress, 0.25, 0.1, 0.0)` to update out before returning out. Last three arguments are stagger, arc in metres and target index as f32. Other helpers are `point_scatter(p, out, amount, stagger, radius, turbulence)` and `point_vortex(p, out, amount, stagger, radius, turns, arms, phase)`. Scalar arguments are f32. `point_window(t, p, stagger)` delays by stagger × (60% stable randomness + 40% left-to-right position). For a strict directional wipe compute the delay yourself.

## Many copies
`instances` draws one object many times in one go (up to 100,000): crowds, forests, confetti, debris, studs. Give `count` and an `area` (`box`, `disc`, `ring`, `sphere`, `grid`, `line`, with `size`), or exact `positions`, with `rotations` (degrees, as `transform.rotation`) and `scales` (one number each) giving each placed copy its own turn and size: a school milling in a ring. `timeOffset` sets each copy's clock apart, for deforms that move on their own and a displacing shader's `time` (a model's clip plays in step): a number spreads them over that many seconds, a list (with `positions`) gives each its own, so fish swim and crowds sway out of step. `rotate` (degrees per axis), `scale` (`[min, max]`), `colors` (each copy picks one) and `brightness` (one number, 0–1: how far each copy's brightness strays from the material's) vary them, all from `seed`. The copies stay put inside the object: move, turn or scale the object to move them all. For copies that each fly or fall, use particles. `terrain: "ground"` stands each copy on that terrain object's ground, image-shaped ones included; `sink` (metres at scale 1) beds them in, about a third of a rock's size.

```ts
{ id: "stones", geometry: { type: "rock", size: 0.4, seed: 7, detail: 2 }, material: { color: "#5a6170" },
  instances: { count: 2000, area: { size: { x: 60, y: 0, z: 60 } }, rotate: { x: 30, y: 360, z: 30 }, scale: [0.3, 1.2], terrain: "ground", sink: 0.1 } }
```

## Physics
Run it once while you write the document and bake it to a model: players never simulate. Do not fake collisions with eased keys, and do not write your own `.glb` exporter.

```ts
import { bakedGeometry, modelAsset } from "@clayzo/animation/authoring";
import { bakeRigidClip, simulateRigidBodies } from "@clayzo/animation/simulation";

const track = simulateRigidBodies({ seconds: 3, floor: 0, bodies: [
  { id: "box", shape: { type: "box", width: 0.5, height: 0.5, depth: 0.5 }, position: { x: 0, y: 0.25, z: 0 } },
  { id: "ball", shape: { type: "sphere", radius: 0.3 }, position: { x: -3, y: 1, z: 0 }, velocity: { x: 7, y: 1, z: 0 }, density: 4 },
] });
const baked = bakeRigidClip({ track, parts: [{ id: "box", material: { color: "#f3a712" } }, { id: "ball", material: { color: "#30343b" } }] });
writeFileSync("crash.glb", baked.bytes);
// assets: { crash: modelAsset("crash", "crash.glb") }
// objects: [{ id: "crash", geometry: bakedGeometry("crash", baked), material: { color: "#ffffff" }, castShadow: true }]
```
- Bodies are spheres and boxes, with density, bounciness, friction, velocity and spin (degrees a second); a fixed one is a wall, a ramp or, with a velocity, a pusher. For other shapes or joints, run any simulator and pass its poses to `bakeRigidClip`: per sample and body, a position and an x, y, z, w quaternion.
- From the same simulation entry, `simulateCloth({ seconds, width, depth, position, colliders, floor, pinned, wind })` drops, drapes and hangs a sheet; `bakeMeshClip({ track })` bakes it, or any mesh whose vertices move. Give it the same spheres and boxes the scene draws. Cloth pushes nothing back, so keep it clear of a rigid simulation beside it.
- For slow motion at an impact, key the clip's clock: `bakedGeometry("crash", baked, { time: keyed("clock", [[0, 0], [100, 0.42], [460, 0.87], [1072, 3]]) })`. Nothing is simulated again.
- `review` cannot see contacts inside a model: print the track's deepestOverlap (or a cloth's maxStretch) and raise stepsPerSecond if it would show. Print the size of `baked.bytes` too: a cloth key is a whole mesh, so for the web use fewer points or a wider positionTolerance.
- One baked model is one object. Bake a body that needs its own material keys to its own file.

## Materials
- `materials3d` has presets: `felt`, `velvet`, `fur`, `down`, `snow`, `ice`, `eye`, `fabric`, `plastic`, `rubber`, `clay`, `ceramic`, `metal`, `gold`, `chrome`, `glass`, `wood`, `marble`, `neon`. Spread one and override: `{ ...materials3d.felt("#86aee6"), sheen: 1 }`.
- `metalness` 0 or 1 (almost nothing is in between), `roughness` 0 (mirror) to 1 (matte), `clearcoat` for lacquer and car paint, `emissive` with `emissiveIntensity` above 1 for things that glow (with `effects.bloom`), and `opacity`. Glow reads on a dark ground; on a light sky a strong emissive washes toward white, so keep it near 1 there and let the colour carry it. `unlit: true` draws the colour as it is, under `agx` and `aces` too: a window, a screen, a sky card.
- `blending: "additive"` adds an object's light to what is behind instead of covering it: glows, light shafts, holograms, energy shells. Pair it with `unlit` and a dark `color` or an `emissive`, and set its strength with `opacity`. Additive objects cast no shadow and do not hide what is behind them. `softEdge` (0–1, keyable) fades the glow, and a blended or additive object's cover, toward its rim: a glow ball with no hard edge.
- Image maps take an image asset id: `map` (colour), `normalMap` (with `normalScale`), `roughnessMap`, `metalnessMap`, `aoMap`, `emissiveMap`. `uv: { repeat, offset, rotation }` tiles and moves them; animate `offset` to scroll. `alphaTest` cuts out by the map's alpha; `transparent` blends by it.
- `pattern` draws without an image: `checker`, `stripes`, `dots`, `grid`, `noise`, `marble`, `wood`, `weave` or `hexagons`, with its own `color`, `scale`, `bump` (relief) and `angle`. `scale` is repeats across each face, not per metre: raise it with the object's size (wood on a 6 m table wants about 50, on a 0.3 m box about 5).
- Fabric: `sheen` (0–1) with `sheenColor` gives the soft rim of felt and velvet. `fuzz: { length, density, thickness }` grows fibres: felt is about 0.01 m long at density 300, fur 0.05–0.2 m at 40–120. `length` is metres whatever the object's size, and keyable: from 0, a coat grows; lower `density` gives fewer, thicker fibres and reads as hair. The felt and velvet presets tint their sheen with the colour; on a saturated colour keep `sheen` at 0.5 or below so it does not wash out. Fibres cost a draw per layer (`shells`, default 24); keep fuzzy objects few and not huge on screen.
- Grooming fibres (fur, down, hair, grass, carpet): `comb` (`{ x, y, z }` in the object's space; its tangent along the surface is where fibres lean, length 1 lies flat), `clump` (0–1) with `clumpSize` (metres), `tousle` (0–1, a random lean), `lengthVariation` (0–1) with `variationSize` (metres), `patternLength` (0–1, length where the material's `pattern` shows: stripes, bald patches, mown grass), `softTips` (0–1), `scatter` (0–1, a glowing fringe against the light), `selfShadow` (0–1, a coat darker deep down) and `rootColor`. Fibres run from `rootColor` to the fuzz `color` at their tips, each shown as given and the surface colour when left out; painted blob patches shift by the same amount. `materials3d.down(color, tip)` is fluffy down to start from. Grooming costs about three times plain fibres: on a laptop GPU at 1080p, a groomed character a third of the frame tall takes about 5 ms at 32 shells and 1.5 ms at 16, and filling the frame about 14 ms at 32. Use 32–40 shells for video; for live pieces keep 16 and the character small.
- Soft translucency: `subsurface` (0–1) lets light wrap past the shadow line and makes thin edges glow against the light, tinted by `subsurfaceColor` (default the material's colour): felt, skin (a warm red), wax, fruit, snow (a pale blue). It costs almost nothing.
- `materials3d.eye(iris, { irisSize, pupilSize, depth, catchlight })` on a `sphere`: an iris under a curved cornea, a pupil and a crisp catchlight that follows the key light. It looks along the sphere's +z, so aim it with `rotation` or `lookAt`; key `pupilSize` to dilate. Cartoon eyes take `irisSize` 0.75–0.85.
- Glass, water and gems: `transmission` (0–1) shows what is behind, bent by `ior` (1.33 water, 1.5 glass, 2.4 diamond) over `thickness` metres, blurred by `roughness` (frosted glass at 0.3) and tinted by `color`. `materials3d.glass()` is clear glass. Glows and particles behind or inside it show through it. To judge refraction, place a striped card behind the glass and check the actual camera angle. A high camera may see the floor through a low object instead of the card. Compare two thicknesses at the object's scale before adjusting the lighting. Glass casts a full shadow; set `castShadow: false` on clear panes.
- `sparkle` adds glints that flash as the view or a light moves: snow, frost, sand, glitter, metal flake. A number is the `amount` (about 20–40 with bloom); `size` is metres between glints (default 0.02) and `density` the share that glint (0–1). Glints are fixed to the object, so a still view holds still.
- `relief: { depth, size }` (metres) roughens a surface with fine noise, no map: snow, plaster, stone, sand. Depth about a tenth of size.
- `shadowCatcher: true` on a floor draws only the shadows falling on it. With the default transparent background, the 3D sits on top of the 2D design with a real shadow.
- Metal shows only what it reflects: the environment's soft boxes. When metal looks flat or dark, turn the object or the `environment.rotation`, or add `environment.panels`. Do not raise light intensity to fix it.

## Your own shaders
`material.shader` runs WGSL you write on one object, lit by the scene's lights and shadows. Write `fn surface(s: Surface3D) -> Material3D`, `fn displace(v: Vertex3D) -> vec3f`, `fn instance(c: Instance3D) -> InstanceOut3D` (below), or any of them together.

```ts
material: { roughness: 0.3, shader: {
  params: { tint: "#ff4fa0", bands: keyed("orb.bands", [[0, 6], [END, 14]]) },
  code: `fn surface(s: Surface3D) -> Material3D {
    var m = s.material;
    let t = 0.5 + 0.5 * sin(s.local.y * s.params.bands + s.time * 3.0);
    m.color = mix(vec3f(0.05, 0.08, 0.2), s.params.tint.rgb, t);
    m.emissive = s.params.tint.rgb * pow(t, 8.0) * 3.0;
    return m;
  }`,
} }
```

What you cannot guess:
- `Surface3D`: `position` (world), `local` (object space, before deforms), `normal` (world), `uv`, `view` (toward the camera), `time` (seconds since the node's start), `params`, and `material`: what the object's fields, maps and pattern already give. Start from `s.material` and change what you need.
- `Material3D`: `color` (vec3f, linear), `alpha` (blends only with `transparent: true` on the material; validation warns without it), `roughness`, `metalness`, `emissive` (vec3f; above 1 glows with bloom) and `normal` (world; bend it for relief).
- `Vertex3D`: `position` and `normal` in object space, `uv`, `time`, `params`. Return the new position; normals, shadows and fibres (`fuzz`) follow it. Displacement needs vertices: spheres, capsules and models have them; boxes and planes are given more when deformed.
- `params` are yours, up to 8, read as `s.params.name`: a number is f32, a colour vec4f (linear), `{ x, y }` vec2f, `{ x, y, z }` vec3f. They animate like any value. A shader that reads `time` moves on its own and the scene redraws every frame.
- `to_object(d)` turns a world direction into the object's own space; `object_min()` and `object_max()` are its own box.
- Provided helpers, all taking a `vec3f`: `hash31(p) -> f32` and `hash33(p) -> vec3f` (random, 0–1), `value_noise3(p) -> f32` and `fbm3(p) -> f32` (smooth, 0–1). Name your own functions distinctly.
- The key light (the one casting the shadow, else the first directional): `key_light_direction(s.position) -> vec3f`, toward the light, and `key_light_color() -> vec3f`, its colour times intensity. A rim and a warm terminator that follow it:

```wgsl
fn surface(s: Surface3D) -> Material3D {
  var m = s.material;
  let l = key_light_direction(s.position);
  let facing = dot(s.normal, l);
  let terminator = 1.0 - smoothstep(0.0, 0.2, abs(facing));
  let rim = pow(1.0 - max(dot(s.normal, s.view), 0.0), 4.0) * max(facing, 0.0);
  m.emissive += key_light_color() * s.params.glow.rgb * (terminator * 0.3 + rim);
  return m;
}
```

- Relief: take the height's slope in the pattern's own space by finite differences, then carry it to the screen. Do not take `dpdx`/`dpdy` of the height itself: GPUs share those across 2×2 pixel blocks, and fine relief turns into a grid.

```wgsl
fn height(p: vec3f) -> f32 { return fbm3(p * 6.0); }

fn surface(s: Surface3D) -> Material3D {
  var m = s.material;
  let e = 0.002;
  let h = height(s.local);
  let g = vec3f(height(s.local + vec3f(e, 0.0, 0.0)) - h,
                height(s.local + vec3f(0.0, e, 0.0)) - h,
                height(s.local + vec3f(0.0, 0.0, e)) - h) / e;
  let px = dpdx(s.position);
  let py = dpdy(s.position);
  let r1 = cross(py, m.normal);
  let r2 = cross(m.normal, px);
  let det = dot(px, r1);
  let slope = dot(g, dpdx(s.local)) * r1 + dot(g, dpdy(s.local)) * r2;
  m.normal = normalize(abs(det) * m.normal - sign(det) * s.params.bump * slope);  // bump: relief depth in metres, ~0.02–0.05
  return m;
}
```
- A shader that does not compile draws the plain material in players, which log the error with your line number; `render-frame`, `review` and exports stop with that error and exit 1.

### Placing copies yourself
On an object with `instances`, `fn instance(c: Instance3D) -> InstanceOut3D` places and colours every copy each frame, on the GPU: swarms, ripples across a grid, flocks on paths, equalisers, crowds that turn to look. `instanceShader({ code, params })` builds the shader and says what to write if `fn instance` is missing. `Instance3D` has `index` (u32, from 0), `matrix` (the placement `instances` gave it, object space), `color` (its colour, multiplying the material's), `time` (seconds, plus its `timeOffset`), `random` (vec4f 0–1, fixed per copy) and `params`; return `InstanceOut3D(matrix, color)`. Build matrices with `instance_place(position, rotation, scale)` (rotation in degrees as `transform.rotation`, scale a vec3f), `instance_turn(axis, degrees)` and `instance_position(m)`; `InstanceOut3D(c.matrix, c.color)` leaves a copy as placed. Shadows follow, normals stay right under any scale, and `surface`/`displace` in the same code still apply to each copy. Keep it a function of `c` and `params()` so seeking stays exact; for a loop, make `time` turn whole cycles over its length (`c.time * 3.14159265` is two waves in 4 s).

```ts
material: { color: "#ffffff", shader: instanceShader({
  params: { height: keyed("height", [[0, 0.1], [120, 0.5], [240, 0.1]]), low: "#2440c8", high: "#ff8a2a" },
  code: `fn instance(c: Instance3D) -> InstanceOut3D {
    let p = instance_position(c.matrix);
    let phase = c.time * 3.14159265 - length(p.xz) * 2.2;
    let crest = 0.5 + 0.5 * sin(phase);
    let m = instance_place(p + vec3f(0.0, sin(phase) * params().height, 0.0), vec3f(0.0, degrees(phase) * 0.25, 0.0), vec3f(1.0, 0.6 + 2.4 * crest, 1.0));
    return InstanceOut3D(m, mix(params().low, params().high, crest));
  }`,
}) },
instances: { count: 2500, area: { shape: "grid", size: { x: 6, y: 0, z: 6 } } },
```
- A hook on an object without `instances` never runs (`scene3d.shader_instance`). Copies the hook moves stay out of `review`'s overlap and placement checks, and the shadow map is fitted to where `instances` placed them: keep moves within a few metres of that.

### Post-processing
`effects.shader` is your own pass over the finished picture: `fn post(p: Post3D) -> vec4f` returns the light at a pixel, before exposure, tone mapping and grading, so your colour work is graded like the rest. `p.uv` is 0–1 from the top left, `p.pixel` and `p.size` are in pixels, `p.time` is seconds; `post_scene(uv)` reads the picture with its bloom (linear, premultiplied: keep its alpha), `post_luminance(c)` its brightness, and `params()` your up to 8 keyable values. Distortions, colour splits, duotones, scan lines, glitches, pixelation, edge glows. It runs inside the composite pass the frame draws anyway, so it costs only its own arithmetic. `postShader({ code, params })` builds one.

```ts
effects: { bloom: { intensity: 0.35 }, shader: postShader({
  params: { split: keyed("split", [[0, 0.004], [120, 0.016], [240, 0.004]]), vignette: 0.6 },
  code: `fn post(p: Post3D) -> vec4f {
    let d = (p.uv - 0.5) * params().split;
    let c = post_scene(p.uv);
    let edge = 1.0 - smoothstep(0.3, 0.8, length(p.uv - 0.5));
    return vec4f(vec3f(post_scene(p.uv + d).r, c.g, post_scene(p.uv - d).b) * mix(1.0, edge, params().vignette), c.a);
  }`,
}) },
```
- For a continuous pullback from a shader into geometry, pick a feature that survives the change in scale. Drive both from one keyed screen position and one visible height in scene units. For a perspective camera looking straight at that plane, its distance is `height / (2 * Math.tan(fov * Math.PI / 360))` with vertical FOV in degrees. Animate the logarithm of height for very large zooms, then exponentiate before computing distance. If the near plane clips the close-up, let the shader cover it until both views agree. Check the landmark on either side of the reveal at full size.
- Read colour through `post_scene`: declaring bindings, textures or samplers is refused (`scene3d.post_shader`), as is code over 32 KB or no `fn post`. Errors in it are reported under `effects` with your line numbers; until it compiles, or if it fails, the picture composites as if it had none (exports stop with the error).

### Thread a 2D layer through a 3D object

Draw the whole scene, the 2D title, then a near slice. For a ring centred
at the origin with the camera six metres away looking at it, reuse the
same options for both scenes. Keep their transforms and clocks identical:

```ts
const back = scene3d("back", shot);
const front = scene3d("front", {
  ...shot, effects: { ...shot.effects, shader: depthMask({ distance: 6 }) },
});
const rootNodeIds = [back.id, title.id, front.id];
```

The near copy hides letters where the visible surface is closer than the
cutoff. This renders twice; prefer one layer for ordinary overlays. Use
`output: "mask"` for an alpha matte. For a custom post, `post_depth(uv)`
gives forward camera distance, far plane on empty pixels. `post_normal(uv)`
estimates a world normal from neighbouring depths, not the material normal.
Only depth-writing surfaces count; avoid relying on glass, glow or particles
for occlusion. Inspect the frame where the near edge crosses the letters.

### Put animated graphics on a screen

Use `textureFromComposition` when a short 2D sequence should turn with a
tablet. Supply the source document and a callback that renders each requested
tick as PNG bytes or straight RGBA. For example, with a function that renders
the card at its authored resolution:

```ts
const screen = await textureFromComposition({
  id: "screen", document: card, renderFrame: ({ tick }) => renderCardPng(tick),
});
const material = { ...screen.material, color: "#ffffff", unlit: true };
```

Write `screen.png` bytes to the path in `screen.asset.uri`, add the asset
under its id, and use the material on a UV-mapped face. The helper bakes
frames into one atlas, not live UI. Use a smaller source or fewer samples
if the atlas exceeds 4096 pixels per side. Test at the steepest angle and
increase the gutter if neighbouring frames leak. Keep interactive controls
outside the bake.

### Match a moving camera to a plate

Use `solveMatchmove` for a shot with a known fixed lens and measured landmarks.
Start with undistorted square pixels, principal point at the image centre,
origin top left, x right and y down. Vertical FOV in degrees is
`360 / Math.PI * Math.atan(height / (2 * focalLengthPx))`. Keep the scene
box centred at plate size above the footage. Apply any crop to both together.

For a rectangular screen, measure its width and height in metres. Follow
the **same physical corners** in top-left, top-right, bottom-right,
bottom-left order from the front, even during a bank. Here a 3.2 × 1.8 m
screen moves 60 pixels right over one second at 240 ticks per second.
Replace the two measurements with your own tracks and the colour with
`material: { map: "chart" }` for a registered image asset or the atlas
material above.

```ts
import { matchmoveScreen, scene3d, solveMatchmove } from "@clayzo/animation/authoring";

const board = matchmoveScreen("board", {
  widthMeters: 3.2, heightMeters: 1.8, material: { color: "#164356" },
});
const { camera, samples } = solveMatchmove("take", {
  width: 1920, height: 1080, fovYDegrees: 90, maxErrorPx: 2,
  frames: [
    { tick: 0, points: board.points([{ x: 672, y: 378 }, { x: 1248, y: 378 },
      { x: 1248, y: 702 }, { x: 672, y: 702 }]) },
    { tick: 240, points: board.points([{ x: 732, y: 378 }, { x: 1308, y: 378 },
      { x: 1308, y: 702 }, { x: 732, y: 702 }]) },
  ],
});
const overlay = scene3d("overlay", {
  width: 1920, height: 1080, x: 960, y: 540, outTick: 241, camera, objects: [board.object],
});
console.table(samples.map(({ tick, rmsPx, maxErrorPx }) => ({ tick, rmsPx, maxErrorPx })));
```

The board centre is the world origin, +Y up, +Z out of the screen. Add
native objects there. A moving board gives camera motion relative to that
board. For a static set, supply each frame's points directly as pairs like
`{ world: { x: 1, y: 0, z: -2 }, pixel: { x: 842, y: 518 } }`. Use four
or more well-spaced coplanar points or at least six spread across different
depths. Avoid lines and edge-on views. Supply increasing document ticks,
sample fast moves every frame and split at cuts. Each pose is independent.
Position, target and unwrapped roll interpolate linearly between samples.

Inspect `samples[i].errorsPx` in input order. A miss over the limit
(default 3 px) fails that tick. Recheck bad pairs and lens settings.
Hold back a landmark at another depth and compare with `projectToScreen`
at several ticks. A small flat or distant screen can fit its corners yet
give uncertain depth. The solve needs measured pairs. It does no feature
tracking, automatic scene reconstruction or lens estimation.

## Characters
Build a character as one blob whose parts ride bones, with its root at its feet:
- A part's `bone` names a `group` inside the blob (its child, or another bone's). A bone rests at its first position, unturned (or at its `transform.rest`, when its first key is already posed); turning, moving or squashing it from there bends its parts, blended smoothly across the joins, on one surface with its coat and shadow. Parts without one stay with the blob; carves and paint follow what they are cut into. `lookAt` and `jiggle` work on bones, and anything parented to a bone (eyes, lids, a hat) rides it.
- `shapes` are named poses that change parts by their `id`: `shapes: { smile: { parts: { mouthL: { to: ... } } } }`. The blob's `morph: { smile: 0.8 }` mixes them (keyable, up to eight at once; fewer on a device too small for a dense blob's eight, which warns), colour included: a mouth's dark inside, a blush. The surface is carried onto each shape along its normals, so keep a shape's change about the size of the part it moves.
- `faceKit({ head: { position, radius }, bone })` gives a mouth and brows: `parts` to add after the head and `shapes` `smile`, `frown`, `open`, `browsUp`, `browsDown` and `browsSad`. Give a face `resolution` 128–160, and keep `ambientOcclusion.radius` at 0.02–0.03 so it does not grain the creases.
- Eyes are spheres with `materials3d.eye` on the head's bone, with `lookAt`. `eyelid(id, { eye: { position, radius }, parentId, open })` is a lid over one, `open` 1 to 0 shut: key it to blink. `lower: true` makes the lower lid, which rises to meet the upper one: key it for a squint or a smile in the eyes.
- `walk(rig, { path, start, end })` and `hop(rig, { path, start, end, hops })` write keys for the root, body, feet and arms: feet planted on `rig.ground` (such as `terrainHeight`; give `rig.scale` when the root is scaled), a bob and sway, squash on landing, a crouch before each hop and a stretch leaving it. Each starts and ends standing at rest. `travel` moves only the root along a path. `motionTracks(...)` merges them, later ones winning, into each object's `transform`, turning the short way between them; add your own keys the same way.
- Sell weight with the root's `squash`: gather before a move, stretch into it, squash on landing and settle. Ears, sprouts and bellies on `jiggle` follow through.

```ts
import { eyelid, faceKit, hop, keyed, materials3d, motionTracks, terrainHeight, walk } from "@clayzo/animation/authoring";

const rig = { root: "kid", ticksPerSecond: 60, ground: (x, z) => terrainHeight(meadow, x, z),
  body: { bone: "hips", at: { x: 0, y: 0.3, z: 0 } }, arms: ["armL", "armR"],
  feet: [{ bone: "footL", at: { x: 0.12, y: 0.05, z: 0 } }, { bone: "footR", at: { x: -0.12, y: 0.05, z: 0 } }] };
const moves = motionTracks(
  walk(rig, { path: [{ x: -2.4, z: -0.9 }, { x: -0.4, z: 0.1 }], start: 0, end: 200 }),
  hop(rig, { path: [{ x: -0.4, z: 0.1 }, { x: 0.8, z: 0.3 }], start: 380, end: 520, hops: 2 }),
);
const face = faceKit({ head: { position: { x: 0, y: 0.66, z: 0 }, radius: 0.25 }, bone: "head" });
const blink = keyed("blink", [[0, 1], [296, 1], [300, 0], [307, 1]]);
objects: [
  { id: "kid", transform: moves.kid, material: skin, geometry: { type: "blob", resolution: 144,
    parts: [
      { shape: "ellipsoid", radius: { x: 0.3, y: 0.27, z: 0.27 }, position: { x: 0, y: 0.33, z: 0 }, bone: "hips" },
      { shape: "sphere", radius: 0.25, position: { x: 0, y: 0.66, z: 0 }, blend: 0.14, bone: "head" },
      { shape: "capsule", radius: [0.06, 0.045], position: { x: 0.25, y: 0.42, z: 0 }, to: { x: 0.38, y: 0.27, z: 0.06 }, blend: 0.05, bone: "armL" },
      // ...the other arm, feet (bone: "footL"/"footR"), eye sockets on the head's bone
      ...face.parts,
    ],
    shapes: face.shapes, morph: { smile: keyed("smile", [[300, 0], [340, 1]]), browsUp: keyed("brows", [[270, 0], [282, 1]]) } } },
  { id: "hips", parentId: "kid", geometry: { type: "group" }, transform: moves.hips },
  { id: "head", parentId: "hips", geometry: { type: "group" }, transform: { position: { x: 0, y: 0.36, z: 0 } }, lookAt: { object: "firefly", amount: 0.4 } },
  { id: "armL", parentId: "hips", geometry: { type: "group" }, transform: { position: { x: 0.25, y: 0.12, z: 0 }, ...moves.armL } },
  { id: "footL", parentId: "kid", geometry: { type: "group" }, transform: moves.footL },
  // ...armR, footR; eyes on "head" with lookAt
  eyelid("lidL", { parentId: "head", eye: { position: { x: 0.085, y: 0.09, z: 0.195 }, radius: 0.062 }, open: blink, material: skin }),
]
```

## Pose and mix a model's clips
A scene plays one clip of a `.glb` at a time and cannot turn its bones. To raise an arm over a walk, or reach for something no clip reaches for, add a clip to the file first with `clayzo pose robot.glb robot.posed.glb --recipe clips.json`, then play it like any other. (In TypeScript, `poseModel(bytes, recipe)` returns `{ glb, clips, warnings }`.) Keep the source file and the recipe, and run it again to change something.

```json
{
  "poses": {
    "Ready": { "Shoulder": { "turn": [0, 0, 20] }, "Elbow": { "turn": [0, 0, -50] } },
    "Touch": { "Shoulder": { "turn": [0, 0, -35] }, "Elbow": { "turn": [0, 0, -15] }, "Wrist": { "turn": [0, 0, 50] } }
  },
  "clips": [
    { "name": "Approach", "layers": [{ "keys": [[0, "Ready", "ease-in-out"], [1.2, "Touch", "hold"], [2, "Touch"]] }] },
    { "name": "WalkWave", "base": "Walk", "layers": [{ "clip": "Wave", "under": ["RightArm"] }] },
    { "name": "IdleNod", "base": "Idle", "layers": [{ "clip": "Nod", "mode": "add", "weight": [[0, 0], [0.4, 1]] }] }
  ]
}
```

- A clip starts from its `base` clip, or the rest pose, and applies `layers` in order. Times are seconds. `seconds` sets the length; otherwise it is the longest clip or last key.
- **Poses.** A layer has one `pose` or `keys: [seconds, pose, ease]`. The ease (`linear`, `hold`, `ease-in`, `ease-out`, `ease-in-out` or `{ x1, y1, x2, y2 }`) is how a key moves on to the next. A bone a pose does not name goes back to what is underneath, so `{}` eases in from or out to the base.
- **Bones.** `turn` (degrees) adds to what is underneath, about the bone's own axes; add `axes: "model"` for the model's x, y and z when a rig's bones point every way. `rotation` sets it outright. `move` and `position` do the same for place, in the parent's units, and `scale` sets it. Between two keys a bone takes the short way round, so split a turn of 180° or more.
- **Clips.** `under` names bones to take with everything below them, `bones` names single ones, and `except` leaves a branch out. `replace` takes those bones over (one the clip does not move goes to rest); `add` puts the clip's difference from the rest pose on top. `weight`, 0 to 1 or keyed, fades any layer. `speed`, `start` and `loop: false` time it. A clip that does not fit a whole number of cycles is warned about, with the speed that would.
- **Reaching something.** There is no solver: turn the joints yourself and check with `--track Wrist,Fingertip`, which prints where those bones are at every key in the model's own units. With `fit`, a scene point is `(point + offset) * scale` from `clayzo inspect`, then the object's transform. Lead with the shoulder, let the elbow and wrist follow a few frames later in layers of their own, and slow into the contact. Render the contact frame before building on it.
- Nodes, names, indexes, meshes and existing clips are untouched, so `parentBone`, `morph` and the old clips work as before, and the file plays in other glTF viewers. Joint limits, contact and physics are not applied. Only a self-contained `.glb` is read.

## Deforms
`deform` changes one object's shape (up to two, in order), not its children's. Animate `amount` for jelly, bending and swishing cloth; for a character, `squash` its root or bones instead.
- `bend` (degrees, top against bottom), `twist` (degrees), `taper` (top scale), `squash` (stretch along the axis, volume kept), along `axis` (default `y`).
- `wave` (`amount` metres, `wavelength`, `speed` waves a second) ripples along the normals: flags, cloth, water. For thin rods and strands, use `bend` instead. `noise` (`amount`, `scale`, `speed`) makes lumps and wobble. `inflate` pushes the surface out.

## Light and look
- Let lighting reveal the form. Carry the palette through the materials and the background.
- `environment.sky` (`zenith`, `horizon`, `ground`) sets the gradient; the horizon meets the ground in a hard line, so keep `ground` near `horizon` when the horizon shows.
- `environment.preset` gives the soft light all around and the reflections: `studio` (default), `sunset`, `dawn`, `night`, `overcast` or `neutral`. `background` is `transparent` (default: 2D shows through), `environment` or `color`.
- `environment.shader` draws a sky you write: `fn sky(dir: vec3f, time: f32, params: SkyParams) -> vec3f`, linear light toward `dir` (y up). It stands behind the scene and lights it, reflections included, in place of the preset or map; `lighting: false` keeps the preset's light, and a number (keyable) sets how strongly it lights apart from how bright it shows: a vivid aurora behind a scene lit at 0.3. `params` work as in material shaders (`params.name`), as do the noise helpers; one that reads `time` moves on its own. Night, aurora and stars:

```wgsl
// A curtain's foot: a wavy line across the sky's sheet.
fn aurora_wave(x: f32, t: f32, back: f32) -> f32 {
  return sin(x * 0.2 + t * 0.1 + back) * 1.4 + sin(x * 0.53 - t * 0.17) * 0.45 + (value_noise3(vec3f(x * 0.3, back, t * 0.06)) - 0.5) * 1.6;
}

// The curtain at distance d from its foot, `width` across, with fine rays
// along it (at `ray`) that smooth out where they change faster than one
// pixel or one sheet can show (`ray_step`).
fn aurora_curtain(d: f32, ray: f32, t: f32, back: f32, width: f32, ray_step: f32) -> f32 {
  let rays = 0.25 + 0.75 * pow(value_noise3(vec3f(ray, back, t * 0.5)), 2.0);
  let e = d / width;
  return exp(-0.5 * e * e) * (0.3 / width) * mix(rays, 0.5, smoothstep(0.2, 0.7, ray_step));
}

fn sky(dir: vec3f, time: f32, params: SkyParams) -> vec3f {
  // What one pixel spans, taken before any branch: nothing is drawn finer.
  let px = length(fwidth(dir));
  let sheet = dir.xz / max(dir.y, 0.01);
  let sheet_px = length(fwidth(sheet));
  let up = clamp(dir.y, 0.0, 1.0);
  var c = mix(params.horizon.rgb, params.zenith.rgb, pow(up, 0.45));
  // Stars: one in about thirty cells of a grid on the sky, soft dots at least
  // a pixel across (dimmer as they widen, so each gives the same light), twinkling slowly.
  let g = dir * 120.0;
  let cell = floor(g);
  let pick = hash31(cell);
  if (pick > 0.968) {
    let centre = cell + 0.3 + 0.4 * hash33(cell + 4.1);
    let size = max(px * 120.0 * 0.6, 0.06);
    let r = length(g - centre) / size;
    let twinkle = 0.65 + 0.35 * sin(time * (1.0 + pick * 3.0) + pick * 90.0);
    let bright = min(0.0045 / (size * size), 1.5) * (0.4 + 0.6 * fract(pick * 31.0));
    c += vec3f(0.9, 0.95, 1.0) * exp(-0.5 * r * r) * bright * twinkle * params.stars * smoothstep(0.0, 0.25, dir.y);
  }
  // Aurora: two curtains hanging from sheets stacked upward, brightest at
  // their foot. Each sheet is drawn as wide as the step to the one below, so
  // they blend into one smooth curtain.
  if (dir.y > 0.01) {
    var glow = vec3f(0.0);
    let backs = vec2f(6.0, 9.5);
    let step = 2.5 / 24.0;
    var below = vec2f(0.0);
    var below_ray = vec2f(0.0);
    for (var i = -1; i < 24; i++) {
      let k = (f32(i) + 0.5) / 24.0;
      let lift = 1.0 + k * 2.5;
      let q = sheet * lift;
      let wave = vec2f(aurora_wave(q.x, time, backs.x), aurora_wave(q.x, time, backs.y));
      let d = q.y + backs - wave;
      let ray = q.x * 7.0 + wave * 4.0;
      if (i >= 0) {
        let width = max(abs(d - below), vec2f(max(sheet_px * lift * 1.5, 0.3)));
        let ray_step = max(abs(ray - below_ray), vec2f(sheet_px * lift * 7.0));
        let tone = mix(params.low.rgb, params.high.rgb, smoothstep(0.2, 0.95, k));
        let fade = pow(1.0 - k, 1.6) * exp(-length(q) * 0.04);
        glow += tone * fade * (aurora_curtain(d.x, ray.x, time, backs.x, width.x, ray_step.x) + 0.5 * aurora_curtain(d.y, ray.y, time, backs.y, width.y, ray_step.y));
      }
      below = d;
      below_ray = ray;
    }
    c += glow * params.strength * 0.105 * smoothstep(0.01, 0.12, dir.y);
  }
  return c;
}
```
With `params: { zenith: "#03050d", horizon: "#16233f", low: "#2dffa0", high: "#9b4dff", strength: 1.3, stars: 1.2 }`. The curtains cost about as much as the rest of a simple scene; fewer layers are cheaper. Sunsets, space and underwater are a gradient and a few glows in the same shape.
- `environment.map` takes an image asset holding an equirectangular panorama (`.hdr` with `mimeType: "image/vnd.radiance"`, or `.jpg`/`.png`): it lights, shows in every reflection and, with `background: "environment"`, stands behind the scene. `rotation` turns it, `intensity` scales it. A 1k–2k `.hdr` is plenty: maps are reduced to 2048 wide. For an outdoor `.hdr`, `sun: true` takes its sun out as a shadow-casting light, so objects cast crisp shadows that match the sky.
- `area` lights are glowing rectangles (`width`, `height`, facing `target`): soft boxes and windows whose highlights take their shape. They cost a little more than a point light; for product shots, one large area key plus a thin strip rim reads as a studio. The light itself is invisible: add an `unlit` plane where it should show.
- Use one `directional` key light with `castShadow: true` (`shadowSoftness` 0–8). Add `point` and `spot` lights (`range` limits their reach) for accents and rims, at most 8. Only one light casts a shadow. A directional one keeps a second, sharper shadow round what the camera looks at, so a small figure beside a huge structure keeps a crisp shadow. `backgroundColor` sets the colour for `background: "color"`.
- `effects`:
  - `exposure`: a multiplier on the light (1 unchanged, 2 one stop brighter, 0.5 one stop darker), not stops
  - `toneMapping`: `neutral` (default) keeps brand colours true; `aces` and `agx` are filmic. `agx` rolls bright saturated colours toward white, as film does: where a vivid colour must stay vivid, use `neutral` or raise `grade.saturation`
  - `bloom` (`intensity` 0.3–0.8). `tint` colours the glow (a warm one reads as film halation), `streak` (0.2–0.4) draws thin horizontal lines through bright points and along the tops and bottoms of bright shapes, like an anamorphic lens (`streakColor`, default cool blue), and `dirt` (0.2–0.5) lights smudges on the lens near bright light
  - `chromaticAberration` (0.2–0.4): colour fringes toward the picture's edges
  - `fog`: additive objects and particles dim in it rather than taking its colour
  - `volumetrics`: light in the air (haze, dust, mist, smoke, underwater). The shadow-casting light throws shafts past whatever blocks it, and point, spot and area lights glow within their `range`. `density` (scattering per metre; default the fog's), `anisotropy` (0–0.9: higher is brighter looking toward a light; default 0.5), `color`, `intensity` (default 1), `distance` (metres of air, default 40). It follows the fog's `heightFalloff`. Shafts show where the light is partly blocked (a canopy, a window, broken cloud) and the camera looks across or toward it
  - `vignette`
  - `grain` (0–1; 0.05–0.15 reads as film): fresh noise every frame, so a still scene with grain redraws every frame and its `package` fallback is a video, not a picture
  - `grade`: `temperature` (kelvin; lower warms, 6500 neutral), `tint`, `contrast`, `saturation`, or a `look` (`punchy`, `soft`, `film`, `vivid`, `muted`) to start from
  - `bounce: true`: light bounced off the ground (snow, sand, a floor) onto everything above it, each light's pool on the ground spilling onto what stands near, and emissive objects lighting what is round them, so characters in cold or dim scenes keep their form. `{ intensity, ground, color }`: `ground` names the floor or terrain (default the largest one drawn), `color` what it reflects (default its material's). At 1080p on a laptop GPU it costs about 1 ms in a simple scene and 3–6 ms in a large one (a terrain, hundreds of rocks); with `detail: "high"` the ground's shadows dim it, for about 10 ms more there.
  - `ambientOcclusion`: darkens creases and where objects meet the floor, so they sit on it instead of floating. `radius` is how far a surface looks for others in world units (about a quarter of the main object's size; default 0.5), `intensity` 1 natural, 2 strong. Worth it for any scene with a floor; on the web it costs one extra pass, cheaper than a second shadow
  - `depthOfField`: `focusObject` (an object id, followed as it moves; for a group or model, everything it draws stays sharp), `focusPoint` (a spot in the scene, such as a character's eyes; one at or behind the camera warns, and focus holds at half its distance) or `focusDistance` (metres from the camera), and `aperture` (f-number: 1.4 strong, 2.8 default, 8 subtle), `maxBlur` (share of the picture's height, default 0.025). Blur follows distance from focus relative to the camera's distance: with the camera 2–3 m away, f/2.8 already softens things 0.5 m behind. `focusRange` (metres either side of focus) keeps a band sharp, such as a whole group of characters. For a rack focus, key `focusObject` from one id to the next: focus moves with the keys' easing, and a hold key cuts. Prefer these to computing `focusDistance` yourself, which drifts as things move.
- Camera: `orbit` (`azimuth`, `elevation`, `distance` around `target`; animate `azimuth` for a turntable) or `position` and `target`. `fov` is vertical (20–40 for products, wider for drama). `orthographicHeight` gives an isometric look. Under it, depth of field blurs by metres from focus, not by distance from the camera: f/2.8 smears everything a metre off focus to `maxBlur`, so use `aperture` 8–16 or a `focusRange` that covers the subject. Volumetrics still march from the camera's `position`, no further than `volumetrics.distance` (default 40 m): keep an orthographic camera within that of what should glow, or raise `distance`. For glowing orbs, an `emissive` sphere with bloom reads the same under any camera.
- Camera roll turns the picture around the viewing axis. With the camera and target fixed, positive `roll` rotates the image clockwise in degrees. At +90 the top of a tower points right. For a continuous bank through 180°, key 170 → 190 instead of 170 → −170 to avoid a long spin. Render the approach, the bank and the exit with a visible landmark before adding blur.
- Cuts: give `cameras: [{ id: "wide", ...camera }, { id: "close", ..., depthOfField }]` and `activeCamera: keyed("cut", [[0, "wide"], [240, "close"]])`. Each key cuts at once, motion blur never blends across a cut, and a camera's `depthOfField` replaces the scene's while it draws. Cut inside one scene rather than copying the world into a scene per shot. Motion blur also never crosses a hold key that jumps the camera, nor a hold key, on/off switch or light change within a tenth of a second of a cut, so set changes at a cut never smear. Still cut with `cameras`: review reports a camera's jump as motion.
- A hit area can be one 3D object: `{ id: "over-orb", nodeId: "hero", object: "orb", shape: "circle" }`. It is where that object (or a group's parts) is on screen each frame, so hover, press and click follow it as it and the camera move, and drive bindings and state machines like any hit area. Web players only for now.
- To lean the camera toward the cursor, bind the node's `cameraOrbit` (`x` azimuth and `y` elevation in degrees, `z` distance) with `add`, through `map-range` and a `damp` step: 5–10° round and 3–6° up or down.

### Reflect an off-camera card in chrome

Chrome samples the environment. An unlit red box just outside the shot can leave it unchanged. For a turntable, put a probe at the centre of the part that must catch the reflection. Project a rectangle from there with `reflectionSky`. Here the cap sits at y = 2.5 m and the near face of a 5 cm thick flag centred at x = 2.5 m lies at x = 2.475 m.

```ts
import { reflectionSky, type ReflectionCard, type Scene3DEnvironment } from "@clayzo/animation/authoring";

const flag: ReflectionCard = {
  center: { x: 2.475, y: 1.5, z: 1 }, normal: { x: -1, y: 0, z: 0 },
  width: 3, height: 4, color: "#ff0000", intensity: 3,
};
const rotation = 26;
const environment: Scene3DEnvironment = {
  rotation, intensity: 0.72, background: "transparent",
  shader: reflectionSky({
    origin: { x: 0, y: 2.5, z: 0 }, rotation, cards: [flag],
    // To retain authored strip lights, pass base: existingEnvironment.shader.
  }),
};
```

Pass this environment to `scene3d`. Match the two rotations for world placement. Keying only the environment rotation turns the whole rig. Width and height are metres. Set the card's up vector to roll it. The nearest card along each ray replaces the sky, so black flags cut highlights too. Compare with an empty card list at the same tick, then check the side view and the floor for colour spill.

The helper generates ordinary WGSL with a neutral gradient unless given a base sky. It replaces preset or panorama lighting. A static sky reuses its lighting probe as the product turns. Keep the card count small, especially with a visible sky or animated base. The cards also tint diffuse light and can appear behind the scene with `background: "environment"`.

All parts share one viewpoint. Close cards can line up on the cap and miss on the heel. Meshes cannot block these rays, cards cast no shadows, and glass still uses the renderer's transmission approximation. For exact object reflections, multiple internal glass paths or caustics, trace the product layer offline.

## Track a 2D label

Keep the caption and scene under the same parent; draw the caption later.
For a product turn, anchor the label to a local point on the product, then
offset it in screen pixels so type does not shrink with distance:

```ts
const pin = { objectId: "logo", ticksPerSecond: 60,
  point: { x: 0, y: 0.5, z: 0 }, offset: { x: 0, y: -12 } };
const sample = projectToScreen(hero, { ...pin, tick: 60 });
const caption = base("caption", bakeScreenTrack("caption", hero, pin));
```

Use the actual document clock. Spread the base into a 2D node and re-bake
after a camera or object edit. The track follows authored transforms and
camera cuts, **not** live pointer input or deforming vertices. A point in
frame can still be behind another object. Check the crossing, not only the
endpoints. For a live hit target use an object hit area instead.

## Films
- Light for the picture to read on a phone: the subject's lit side near mid-grey or brighter. Keep the directional key at its default 2.5 or above and add a fill light or `bounce`; for night, darken the sky and background, not the subject, and raise `exposure` (1.5–2) before cutting lights; `review` notes a scene whose mean brightness is under 10%.
- Words have no 3D object: a `text` node's runs stay 2D. Put the `text` node above the `scene3d` node and it composites over the scene. For letters that sit in the world (turning, lit, casting shadows), `extrude` a filled outline path: a word outlined in a design tool, or `cellWordmark(...).path`.
- Vertical reels: make the `scene3d` node 1080 × 1920. `fov` is vertical, so a tall frame shows less width than a wide one at the same `fov`: frame the subject by its width (pull the camera back or lower `fov`) and keep it in the band the app leaves clear (see Platform safe zones in text-and-fonts.md). Captions go in that band over calm parts of the frame (sky, floor, a shallow-focus background); `review` reports text over busy 3D.

## Video or live
- For a video with fast motion, `quality: { motionBlur: true }` streaks moving things across a half-frame shutter (`{ shutter }`: 0–1 of a frame, default 0.5) for little more than a frame's cost. `samples` (2–64) averages that many moments instead, each costing a frame: only for a shot that must be exact. Exports and rendered frames only; live playback stays sharp.
- For a video, set `quality: { detail: "high" }`: rough metal keeps its brightness, small highlights stop shimmering and shadows are smoother. It costs more per frame, so leave it off for pieces played live on the web.
- For a video, `ambientOcclusion` and area lights are cheap next to export time; on the web, keep to one shadow, no `detail: "high"`, and add ambient occlusion only where objects rest on a floor. `volumetrics` and the lens effects each cost 1–2 ms at 1080p on a laptop GPU, fine live.

## Where it plays
- Web players draw 3D with WebGPU, loaded only for a document with a `scene3d` node. For browsers without WebGPU, `clayzo package` draws each scene into `<name>.3d/` beside the bundle: deploy that folder with the `.clayzo` and those browsers play the scene as a video, without pointer camera turns or interaction changes. Without it, they leave the scene's box empty.
- Exports, frames and reviews draw 3D natively on the GPU when clayzo's native renderer is installed, otherwise in a headless browser: `--backend cpu` refuses a document with a scene. `review` checks a 3D scene only for black, dark or empty frames, objects out of frame or cut by the near plane, solid objects passing into each other, and text over busy 3D (its `scene3d` section lists what it checked and what it cannot judge). Treat `scene3d.objects_overlap` as an error to fix; where one object is meant to be inside another (a key in a lock), list the other's id in its `overlaps: [...]`, or give a ghost `solid: false`. Review cannot see motion or poses inside the scene, so check those in frames you render (`render-frame --samples`); its playback verdicts leave 3D out: for a web piece, look at it on a phone.
- The iOS and macOS players draw 3D with Metal. Pass a model's `.glb` bytes to the player (or ship them in the `.clayzo` bundle); image maps come from the document's image assets like any image.

## Anti-patterns
- Keyframing geometry, or rebuilding a shape per frame. Animate transforms instead.
- Metal on a dark `color` background with no panels in view: it renders black.
- A huge floor that casts shadows. Planes do not cast by default; keep it that way.
- Using a scene for flat cards that only slide in depth. That is 2.5D.
