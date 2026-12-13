# Direct a picture for motion

Start with the frame someone would save. Sketch two possible crops in words.
Pick one by saying **what draws the eye first, where the copy fits, and what
changes when time starts**. If the answer depends on a glow, a zoom or a long
explanation, fix the layout first. This is a design decision, not an instruction
to spend credits.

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

Use only available, authorized tools. Respect the workspace budget and permission
to upload references. If generation is unavailable, use supplied assets or
draw the graphic. See [authoring scripts](authoring-scripts.md) for pricing.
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
