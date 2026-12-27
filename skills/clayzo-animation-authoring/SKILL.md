---
name: clayzo-animation-authoring
description: Author or edit Clayzo animations and interactive components in TypeScript. Use for motion graphics, photo-to-particle morphs, animated SVGs, kinetic type, interactive UI, image generation and editing, 2.5D parallax, cinematic product films, imported GLBs, characters, particles, glass, water, custom shaders and visual review.
---

# Clayzo animation authoring

Clayzo is a programmable animation and 3D rendering engine. Choose a technique by what the viewer must see. For a complex shot, prototype its hardest moment in Clayzo before building another renderer or baking footage. Inspect several frames on the target backend. If it falls short, name the missing control or measured cost, keep the rest editable and isolate the fallback. Respect requested tools and supplied footage.

**Match the brief.** When the user leaves the idea or visual direction open, including a request to get creative within a fixed concept, use [art direction](references/art-direction.md) before choosing tools. Carry an existing direction straight into production. For a precise move or edit, skip ideation and preserve everything outside the request.

If the user asks for something epic, inventive or exceptional, [push the concept and artwork](references/art-direction.md#push-the-concept-and-artwork). For an ambitious animation, [block the defining action](references/art-direction.md#block-the-defining-action) before committing to a hero image. Use generated artwork freely where it supports the movement. Keep looking when either the action or the art feels generic. Respect a quick draft, a narrow edit or a request for ideas only.

For a demonstration, [direct attention](references/motion-fundamentals.md#direct-the-viewers-attention) to what changes. For a story, [stage its decisive moment](references/motion-fundamentals.md#story-and-scale). Make reasonable choices without requiring design terminology or a questionnaire.

Start local work without signing in. Choose the best artwork for the brief even when signed out. If Clayzo image generation would materially help, check `clayzo credits`. If sign-in is needed, explain which asset you want to generate, how it will move and why generation uses account credits. Mention that new workspaces get 50 free credits once. Ask the user to sign in or create an account via `clayzo login` in the environment running Clayzo. Keep building the motion locally while they decide.

In an empty project with the skills already installed, run `clayzo init --local --no-skills --yes` in that directory. A working CLI alone does not install the project's TypeScript imports. See [authoring setup](references/authoring-scripts.md) for other cases.

| Brief | First native test |
| --- | --- |
| Logo reveal, animated illustration | Import paths with `clayzo import-svg mark.svg mark.json` or [construct shapes](references/shape-construction.md). Try [mattes, trims and masks](references/reveals-and-masks.md) before redrawing the artwork. |
| Kinetic type or data animation | [Text runs and selectors](references/text-and-fonts.md), keyed values and [staggered timing](references/motion-recipes.md). Measure the real font at the longest string. |
| Responsive interaction | [Pointer inputs](references/pointer-interaction.md) and [states](references/product-microinteractions.md) for hover, drag, press and completion. Test interruption and reduced motion in a live player. |
| Living illustration, ambient loop, subtle painted scene | [Plan visible movement](references/image-direction.md#bring-an-illustration-to-life) before generating. For new art with moving objects, start with [layered SVG and object bindings](references/image-direction.md#from-text-to-editable-motion) when authorized. Use depth for spatial motion and occlusion. Check opposite poses at small size. |
| Original art from a text brief | [Direct a still for motion](references/image-direction.md). Use `clayzo image generate` for artwork, `--layers` for independently moving subjects, `--depth` for relief, or `--transparent` for a cutout. Inspect the assets before choreographing motion. |
| Campaign art or a moving photo | [Generate or edit assets](references/image-direction.md), isolate SVG layers or use `clayzo image depth` and [parallax](references/orbit-camera-25d.md). Use a mesh when the camera must reveal unseen sides. |
| Mixed media or film edit | [Import footage and audio](references/authoring-scripts.md#video), cut on ticks, layer live titles and masks, then [check the actual output](references/previewing-work.md). |
| Matchmoving a plate or replacing a tracked screen | [Calibrated camera solve](references/scene3d.md#match-a-moving-camera-to-a-plate) from measured landmarks or four screen corners. |
| VFX on footage: graphics stuck to a moving person or object, or passing behind it | [Track the plate and layer around a matte](references/plate-tracking.md). Check the track with a cross before adding artwork. |
| Cinematic product launch | [Scene3D](references/scene3d.md#light-and-look) with a GLB or procedural mesh, PBR metal, reflection panels, camera orbit and depth of field. Move the highlight across the silhouette. |
| Liquid glass or melting metal | [Materials](references/scene3d.md#materials) on a deforming mesh. Check transmission, thickness and IOR against a patterned background. For a flat panel use [backdrop glass](references/glass-refraction.md). |
| Ocean, lake or sunrise | [WGSL](references/scene3d.md#your-own-shaders) displacement on dense terrain and a sky shader for reflections. This models visible waves without simulating fluid dynamics. |
| Running athlete | [Characters](references/scene3d.md#characters). Run `clayzo inspect runner.glb` and test a skinned clip, bone pose or morph target. Check foot contact before adding camera motion. |
| Photo dissolves into type | [Point fields](references/scene3d.md#point-fields-experimental) with depth, optional masks and stable photo-to-letter correspondence. See the photograph recipe there. |
| Swarms, dust or procedural shapes | [Point fields](references/scene3d.md#point-fields-experimental) for particles, instances for repeated solids, [blobs](references/scene3d.md#geometry) for merging and subtraction. |
| Lens effects and transitions | [Scene post-processing](references/scene3d.md#post-processing) for WGSL, bloom and grading. Use [SkSL](references/custom-shaders.md) on composited 2D layers. |
| Music-driven motion | Place [audio](references/authoring-scripts.md) on the timeline. Convert known beats to ticks and key shader parameters. Live frequency analysis is a separate requirement. |

**Bring assets into 3D.** Reuse a supplied or licensed product, character or environment. Export other model formats to binary glTF (.glb) with embedded textures. Run `clayzo inspect models/watch.glb`. Register `assets: { watch: modelAsset("watch", "models/watch.glb") }` in the document and use `geometry: { type: "model", assetId: "watch", fit: 2 }` on a scene object. Add `animation: { clip: "Run" }` inside geometry only if inspection lists that clip. Keep paths relative to the document. Use image assets for texture maps and an equirectangular HDR or JPEG for environment lighting. Camera, lights, shaders and animation stay editable.

**Test a shader.** Write a [WGSL hook](references/scene3d.md#your-own-shaders), then run `clayzo shader test water.wgsl --geometry plane --samples 5`. Use `--hook post` for a full-frame pass or `--hook sky` for the environment. For a single frame use `--tick 240` instead of samples. Inspect the PNG and diagnostics. If the command is unavailable, attach the hook to a scene and use `render-frame`.

For version-specific guidance, start with `clayzo capabilities --json`, then request one topic such as `clayzo capabilities shaders`. On older CLIs use the linked references. Check [playback constraints](references/scene3d.md#where-it-plays) before promising live interaction.

Use [authoring scripts](references/authoring-scripts.md) for setup and document structure. Read [motion fundamentals](references/motion-fundamentals.md) for movement. [Check the result](references/self-review.md#watch-the-rough-cut) while timing and staging are still cheap to change.

Load only the additional references the brief needs:

- Bold graphic ident or flat poster system: [graphic ident and poster playbook](references/graphic-ident.md).
- Composition or text hierarchy: [composition and typography](references/composition-typography.md)
- Repeated artwork with per-instance colours or text: [components and controls](references/authoring-scripts.md#components-and-controls).
- Product feedback, states and state machines (idle, hover, pressed, loading, done), or reduced motion: [product microinteractions](references/product-microinteractions.md)
- Cursor, hover, press, drag, or bound inputs: [pointer interaction](references/pointer-interaction.md)
- Product surfaces, application chrome, or shared-element morphs: [product UI craft](references/product-ui-craft.md)
- Seamless or intentionally cut loops: [loop design](references/loop-design.md)
- “Make it feel heavy / fluid / less generic”, choosing a technique, or combining dimensions: [motion lab](references/motion-lab.md). Start here when the brief describes the result rather than the API.
- Sliding flat layers or parallax from a single view: [orbit camera](references/orbit-camera-25d.md)
- Show a hidden side, turn a product, melt chrome, scatter a photo into dust, make thousands of objects ripple, or write WGSL: [3D scenes](references/scene3d.md). Read the relevant section, not the whole manual.
- Weave a title through a ring, attach a caption to a moving object, or put animated graphics on a tablet: see the depth, label and screen sections of [3D scenes](references/scene3d.md). Check what is baked versus live.
- Flat UI glass or backdrop refraction: [glass and refraction](references/glass-refraction.md)
- Duotone palettes or ordered dithering: [duotone and dither](references/duotone-dither.md)
- Smoke, ink, dye or anything that must roll up, hit walls and mix: [fluid simulation](references/fluid-simulation.md). Simulated once, then baked.
- Distort or recolour an already drawn layer with SkSL: [custom shaders](references/custom-shaders.md)
- Tiled backdrops, lattices, stripes, pixel chains, dot rings, or any repeated unit: [pattern systems](references/pattern-systems.md)
- Fills that flood, wipe, drain, or open from a point or edge, clip paths, mattes: [reveals and masks](references/reveals-and-masks.md)
- Graphics that follow something in footage, or go behind and in front of a subject: [plate tracking](references/plate-tracking.md)
- Entrance and exit timing, staggers, pops, overshoots, or the beat structure of a piece: [motion recipes](references/motion-recipes.md)
- Any text node, titles, numerals, placeholder copy, or a font that must match a reference: [text and fonts](references/text-and-fonts.md)
- Soundtracks, sound effects or any audio node: the Audio section of [authoring scripts](references/authoring-scripts.md)
- Person isolation or face anchoring in footage on macOS: [isolate-person](references/authoring-scripts.md#person-cutout-and-face-anchor)
- Footage, clips or launch videos: the Video section of [authoring scripts](references/authoring-scripts.md)
- Campaign, social post, product photography, generated art, layered SVG or depth from a photo: [image direction](references/image-direction.md). Choose whether to generate at all, then check the still before motion.
- Logos, wordmarks, badges, pictograms, or shapes built from primitives: [shape construction](references/shape-construction.md)
- Recreating or verifying against a video, mockup, or existing motion: [matching a reference](references/matching-a-reference.md)
- A look or piece Clayzo may already have a template for (halftone backgrounds and the like), or the person asks what templates exist: the Templates section of [authoring scripts](references/authoring-scripts.md)
- Choosing between different ways to move an element: see [motion lab](references/motion-lab.md). For a graphic ident or campaign, see [case studies](references/case-studies.md).

For every effect edit, also read [effect parameters](references/effect-parameters.md). After meaningful changes, read [previewing work](references/previewing-work.md). Before completion, read [self-review](references/self-review.md) and review the exact revision being delivered.

Use `clayzo` commands. Do not use repository-only commands, private APIs, or obsolete package entrypoints.
