---
name: clayzo-animation-authoring
description: Author or edit Clayzo animations and interactive components in TypeScript. Use for motion direction and timing, vector morphs, product interactions, 2.5D parallax, 3D scenes, particles, custom shaders, previewing and revision-bound self-review.
---

# Clayzo animation authoring

Read [authoring scripts](references/authoring-scripts.md), [art direction](references/art-direction.md) and [motion fundamentals](references/motion-fundamentals.md) for every authoring task. Before building, name what moves, what causes it and the pose the viewer should remember. For a revision, preserve the existing direction unless asked to change it.

Load only the additional references the brief needs:

- Composition or text hierarchy: [composition and typography](references/composition-typography.md)
- Product feedback, states and state machines (idle, hover, pressed, loading, done), or reduced motion: [product microinteractions](references/product-microinteractions.md)
- Cursor, hover, press, drag, or bound inputs: [pointer interaction](references/pointer-interaction.md)
- Product surfaces, application chrome, or shared-element morphs: [product UI craft](references/product-ui-craft.md)
- Seamless or intentionally cut loops: [loop design](references/loop-design.md)
- “Make it feel heavy / fluid / less generic”, choosing a technique, or combining dimensions: [motion lab](references/motion-lab.md). Start here when the brief describes the result rather than the API.
- Sliding flat layers or parallax from a single view: [orbit camera](references/orbit-camera-25d.md)
- Show a hidden side, turn a product, melt chrome, scatter a photo into dust, make thousands of objects ripple, or write WGSL: [3D scenes](references/scene3d.md). Read the relevant section, not the whole manual.
- Weave a title through a ring, attach a caption to a moving object, or put animated graphics on a tablet: see the depth, label and screen sections of [3D scenes](references/scene3d.md). Check what is baked versus live.
- Glass or backdrop refraction: [glass and refraction](references/glass-refraction.md)
- Duotone palettes or ordered dithering: [duotone and dither](references/duotone-dither.md)
- Distort or recolour an already drawn layer with SkSL: [custom shaders](references/custom-shaders.md)
- Tiled backdrops, lattices, stripes, pixel chains, dot rings, or any repeated unit: [pattern systems](references/pattern-systems.md)
- Fills that flood, wipe, drain, or open from a point or edge, clip paths, mattes: [reveals and masks](references/reveals-and-masks.md)
- Entrance and exit timing, staggers, pops, overshoots, or the beat structure of a piece: [motion recipes](references/motion-recipes.md)
- Any text node, titles, numerals, placeholder copy, or a font that must match a reference: [text and fonts](references/text-and-fonts.md)
- Soundtracks, sound effects or any audio node: the Audio section of [authoring scripts](references/authoring-scripts.md)
- Footage, clips or launch videos: the Video section of [authoring scripts](references/authoring-scripts.md)
- Campaign, social post, product photography, generated art, layered SVG or depth from a photo: [image direction](references/image-direction.md). Choose whether to generate at all, then check the still before motion.
- Logos, wordmarks, badges, pictograms, or shapes built from primitives: [shape construction](references/shape-construction.md)
- Recreating or verifying against a video, mockup, or existing motion: [matching a reference](references/matching-a-reference.md)
- A look or piece Clayzo may already have a template for (halftone backgrounds and the like), or the person asks what templates exist: the Templates section of [authoring scripts](references/authoring-scripts.md)
- No visual reference: compare two approaches in [motion lab](references/motion-lab.md). For a graphic ident or campaign, see [case studies](references/case-studies.md).

For every effect edit, also read [effect parameters](references/effect-parameters.md). After meaningful changes, read [previewing work](references/previewing-work.md). Before completion, read [self-review](references/self-review.md) and review the exact revision being delivered.

Use `clayzo` commands. Do not use repository-only commands, private APIs, or obsolete package entrypoints.
