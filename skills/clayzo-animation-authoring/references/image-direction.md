# Direct a picture for motion

For an ambitious animation, start with the [action study](art-direction.md#block-the-defining-action). Decide which pixels can stay together and what must move independently. If the subject changes pose, avoid baking that pose into the background. Generate parts and a clean plate, or use the image as material for geometry or a point field. Use a single plate when everything in it can stay fixed and the intended action remains legible.

For composition, start with the frame someone would save. Sketch two possible crops in words.
Pick one by saying **what draws the eye first, where the copy fits, and what
changes when time starts**. If the answer depends on a glow, a zoom or a long
explanation, fix the layout first. This is a design decision, not an instruction
to spend credits.

## Bring an illustration to life

For a quiet animated scene, plan one unmistakable repeating action in the artwork itself before generating it. Let “subtle” guide the pace and mood. Give the eye a contour it can follow, its physical response and a moment of rest. Keep intentional still areas. If the user specifies exactly what moves, honor that choice.

- For a painting with moving subjects, start with a layered SVG (`clayzo image generate --layers` with the usual prompt and output options) or a clean plate plus transparent parts. Ask for distinct silhouettes, attachment points and complete artwork behind them. Run `clayzo image layers scene.svg` and inspect the actual objects, masks and maps. Keep each moving object registered with its masks and animate its reflection or shadow in response. If they don't separate cleanly, isolate or redraw the moving piece and repair the background. Check for a static duplicate at the widest pose.
- For motion through space or effects that need to pass behind objects, generate depth on the approved clean background with `clayzo image depth background.jpg --out depth.png` if a suitable map is missing and the extra credit spend is authorized. Check alignment and near/far values. Use it for parallax, occlusion, focus or varying the scale of nearby and distant motion. Pair it with independent layers where both jobs matter. A locked view can get its depth from overlapping objects moving at different rates.
- Before final polish, compare opposite poses in a small preview with atmospheric effects muted. If they read as identical, increase the travel or improve the silhouette, contrast or framing. Then inspect the encoded loop at normal size. Fine texture can disappear in compression.

### From text to editable motion

For a new illustrated environment with independently moving objects, prefer generating the layers together when authorized. Decide before buying a flat image. Name the moving objects in the prompt, request complete background art behind each, and keep weather or light that you will animate out of the painting.

```bash
clayzo image generate "$prompt" --layers --size 2K --aspect 16:9 --out scene.svg
clayzo image layers scene.svg
clayzo import-svg scene.svg scene.json
```

Use the returned paths. Inspect `summary.objectBindings` and the imported frame. Use `animateImportedObject` for bound translation, or group the appropriate parts around a pivot for rotation. Inspect the edges at both extremes. For depth-dependent effects over the original composition, add `--depth` at generation or request depth on the approved preview. Once objects move, use the clean background's depth behind them and carry foreground masks with their owners. Depth costs extra. Skip it when layers alone provide the needed spatial separation. If artwork is supplied or the generator cannot separate a part, preserve the art and isolate only what needs to move.

## Choose the smallest useful asset

| What needs to happen? | Starting material |
| --- | --- |
| Exact lettering stretches, a logo folds, a button reacts | Native type, paths, masks or supplied SVG. No generated image. |
| The actual product must be recognizable | Use the supplied pack shot, brand files or mesh. If absent, ask. Generate only a missing environment if useful. |
| A tactile detail sells the idea, such as frost on chrome | One still or a transparent cutout. Keep copy, timing and layout in Clayzo. |
| A subject must travel independently of its shadow, backdrop or letters | A supplied layered file, or `--layers` when those relationships are hard to draw. For one simple cutout use `--transparent` instead. |
| A single photo needs a gentle push through space, a focus sweep or a sculpted point field | Use an existing depth map, or request `image depth` on the approved photo. No SVG required. |
| A camera reveals the back of a product, or reflections must track a large turn | Use real geometry and lighting. A depth map knows only visible surfaces. |

Combine layers and depth only if you can name two different jobs for them.
For example: move a foreground cutout independently while fog advances through
the **stationary background**. Estimate depth on the clean background, not the
whole poster. A map of a flattened SVG is valid only in the original pose;
moving the subject leaves its old silhouette in the map. Never warp live copy
just because the photo moves. `post_depth` reads 3D geometry, not this PNG.

## Plan the passes before rendering

For a text-only brief, decide what motion the still must support. Generate the smallest set of assets that makes that motion possible. A layered SVG can contain raster imagery, masks and editable objects. Check the returned bindings before assuming any particular part can move.

- **Independent motion.** Run `clayzo image generate "…" --out scene.svg --layers`, inspect `clayzo image layers scene.svg`, then import and test the largest move. Give each subject room to travel. Use a clean background to reveal what it covered.
- **Motion through space.** Generate a composed still with `--depth` or estimate depth from a locked plate. Use the relative values for a shallow camera move, depth-ordered reveal, moving focus or [point field](scene3d.md#point-fields-experimental). Keep type outside the distortion.
- **Light and selective motion.** Inspect the SVG's existing masks and maps first. For a missing pass, use the approved plate as `--ref` in a separate image generation when authorized. Ask for one aligned output at a time, same crop and silhouette. A flat black/white subject matte gates motion, a material mask limits a highlight to reflective regions, and RGB normals can guide relighting. These are estimates. Overlay with the original, check edges and normal orientation, and reject drifting passes. Keep camera and motion in Clayzo.
- **Existing maps.** `image depth --decode` expects Clayzo's raw rainbow encoding. Use an already decoded grayscale map directly. For a red-channel displacement texture with neutral green and blue, extract red and verify its direction.

### From generated assets to motion

- **SVG.** Run `clayzo import-svg scene.svg scene.json --duration 4`. Keep the asset folder beside the JSON. Read `readImportedObjectBindings(doc)` from the authoring package. For translation, `animateImportedObject(doc, binding, [[0, { x: 0, y: 0 }], [240, { x: 40, y: 0 }]])` returns a new document. These are pixel offsets. A binding can include masks, maps, reflections or labels. Check them together.
- **Pivot.** For a lone full-canvas image with zero anchor, unit scale and no rotation, choose a hinge in the parent's coordinates. Set anchor to hinge minus original position, then position to hinge. Key rotation.z in degrees. A turntable's arm needs the hinge, not the centre of its bounding box. Inspect a quarter-turn and the vacated area.
- **Depth.** A grayscale PNG fed directly into both channels of a displacement effect moves diagonally. For a sideways drift, put the grayscale value in red and neutral 128 in green, for example by running a custom SkSL pass on the map that returns `half4(inputImage.eval(p).r, 0.5, 0.0, 1.0)`. Use that node as `mapInputId` and the photo as `inputId` of [displacement-map](effect-parameters.md#displacement-map). Keep both cropped identically and oversized for the travel. Key scale around zero. Check branches and hair at both extremes. Halve travel if they stretch.
- **Wide reveal.** For a camera gliding past foliage, move a near cutout faster than the midground and distant plate, with one timing curve. Keep the midground object and contact shadow together. Place mist behind them. Trade blur between foreground and subject for a focus pull. Attach a glint to the subject's coordinate space and mask it to the reflective edge. Keep the title in screen space.

## Prompt for the missing part, not the finished ad

Give the model a visual problem it can solve in one exposure. Write subject
and material → crop and proportions → light and contact → one distinctive
detail → space needed for motion. Specify the aspect with the CLI. Describe
the **still**, not a storyboard or a list of software features. Avoid generic
style piles like “premium, cinematic, stunning, 8K”. Replace each with a
visible choice. Say what a reference controls: silhouette, crop or light.

**Product plate, 4:5.** Instead of “luxury fragrance launch with dramatic
lighting and elegant typography”, try:

> One squat, unmarked amber glass bottle on wet black slate. Straight-on,
> bottle fills the lower right half; its base and full reflection stay in
> frame. A narrow strip of window light cuts through the glass and leaves a
> honey-colored trapezoid on the slate. Upper left stays dark and empty.
> No lettering or props.

The shape of that light can become the opening wipe. Set the headline yourself.
Don't move the bottle far if its transmitted light is baked into the slate.

**Layered graphic.** Ask for the smallest useful separation:

> Screen-printed cycling poster. A single cobalt racing wheel overlaps a
> vermilion sun on warm uncoated paper. Wheel on the right, cropped at the
> edge. Left third empty. Separate wheel, complete sun disc, continuous paper
> background. No text.

Use `--layers` if the sun must emerge from behind the wheel. If circles and
spokes alone tell the story, draw them instead. If only the paper is missing,
generate a seamless paper texture, not a wheel. For copy interacting with
glass, request one short quoted word behind the glass as editable text;
verify the returned binding. Don't ask for the whole typographic system.

**Depth plate.** Ask for clear near, middle and far shapes with open space
between silhouettes. For instance: “Low view across a salt flat at dusk.
A dark basalt ledge clips the bottom edge, a solitary white observatory sits
in the middle distance, pale mountain ridges dissolve into haze. Soft side
light from the left. No lettering.” Request a normal photo, not a rainbow
visualization. The depth command writes the second prompt itself.

## Inspect before spending again

If signed out, keep the idea and explain the benefit in terms of the shot.
For example, “I can generate the shop as separate layers so the curtain lifts
and the cook moves behind it. Generating the artwork uses credits. New
workspaces start with 50 free credits. Could you run `clayzo login` here to sign in or create an account? I can animate
the timing with rough shapes meanwhile.”
If the user declines or this environment cannot sign in, use supplied assets
or build the artwork locally. Respect the workspace budget and permission
to upload references. See [authoring scripts](authoring-scripts.md) for pricing.
Never silently retry a paid job. A failed layers request is not an editable SVG.

1. View the **actual still** at phone size with real copy. Squint: one clear
   silhouette and one reading order? Check edge tension, accidental tangencies,
   contrast behind letters and whether the crop still works without motion.
2. Zoom in: inspect seams, invented labels, cap geometry, shadows, reflections
   and contact. If it looks like a sticker pasted on a photo, match perspective,
   light and grain or simplify. Do not animate through a bad still. Fix the
   biggest visible defect locally first. Regenerate only within budget and
   change the specific instruction that failed.
3. For SVG, inspect `clayzo image layers art.svg` and the preview. Import with
   `clayzo import-svg art.svg film.json`. Test one small move with
   `animateImportedObject` and inspect the vacated area. If a hole, stale
   shadow or double label appears, reduce travel or rebuild that part.
4. For depth, run `clayzo image depth plate.jpg --out near.png` on the final
   crop. This sends a resized reference for a separately billed standard 1K
   pass. `clayzo image generate "…" --out plate.png --depth` requests both
   jobs immediately; with `--layers` it uses the preview. Keep the delivered
   artwork if the second job fails. Reuse a saved raw pass without a call:
   `clayzo image depth plate.jpg --decode near.raw.png --out check.png`.
5. Compare the grayscale map against the photo, especially thin edges, glass
   and reflections. White is closer, black farther; values are **relative**,
   not measured meters. Check that the subject separates from the background.
   Use decoded RGBA pixels as `depth: { width, height, values: rgba }` in
   `sampleImagePoints`, or use the map as a height field. For parallax, start
   with a few pixels of travel. Inspect both extremes for stretched edges or
   halos. If silhouettes drift, use a matte or two rigid planes instead.

Review opening, contact and held frame side by side. The held frame should
work as an independent post; the motion should explain how it came together.
