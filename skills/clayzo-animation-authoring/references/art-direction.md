# Art direction

## Find the idea in the brief

When the user leaves room to invent, take the creative lead. Keep their constraints. For a real product, ground the idea in something it actually does. If brand details are missing, keep copy replaceable and use a neutral ending. Confirm availability, dates and performance claims before putting them on screen. For an imagined product, make design choices freely.

Consider a few different things that could **happen**. For an abstract theme, set aside its obvious symbol for one candidate. Find a specific human situation where the theme changes what someone does. For another, start from a physical behavior or an impossible rule and follow its consequences. If the candidates share the same central image or action, try a different premise before choosing. Choose the one whose motion makes the subject most specific. If a different product or title could drop in unchanged, look again. Proceed with the strongest direction unless the user wants to choose.

Try describing the memorable moment as an action without mood adjectives. What causes it? What changes because of it? For an interaction, what can the viewer discover by acting, hesitating or reversing? A quiet observation can carry a whole piece. A reveal is optional.

## Push the concept and artwork

Use this when the user invites ambition. Match the effort to the freedom they gave you. A fixed story can still leave room for extraordinary art. A restrained piece can be ambitious in a single detail. Preserve explicit limits on time, cost, format and scope. For pitches alone, explore in words and stop there.

**Challenge the first idea.** Picture the obvious version someone else would make. Keep what the brief requires, then look for a more specific way in. Who experiences this event, what does it change for them, and what trace is left behind? For abstract work, what rule can the audience learn and then see broken? Compare genuinely different answers. If each could use the same storyboard, branch earlier. Favor a striking action or image that belongs to this subject and reads without an explanation.

For animation, [block the defining action](#block-the-defining-action) before choosing a finished look. For a still, concentrate on composition.

**Design the picture.** Decide what makes the subject worth looking at while paused. Give it a distinctive silhouette, evidence of how it was made or used, and a relationship to its surroundings. Compose the negative space and the path of light. Decide which details survive at viewing size. Replace placeholder geometry, default type and generic surfaces where they weaken the idea.

**Prove the strongest moment early.** For visual work, render at least two inexpensive studies that differ in viewpoint, medium, composition or what actually happens. A palette swap tests color alone. If the concept is fixed, vary only what is open. For an ambitious animation, compare short moving studies. Two still images only test the look. Inspect them side by side at thumbnail and delivery size. Keep the stronger choice and develop it. Show only what the user asked for.

**Go beyond the easiest construction.** Look up the technique that could change the picture most in the authoring skill. For example, try layered illustration with independently moving parts (`image-direction.md`), a detailed imported model with custom lighting and material response (`scene3d.md`), or an effect driven by the subject's actual contours (`custom-shaders.md`). Use supplied or licensed assets and authorized generation. A local sketch can test composition before spending credits. When a technique disappoints, change how the image is built before shrinking the idea.

**Stay with the hard part.** Save a comparison frame. Name the biggest visible gap between the best study and the intended experience. Make a substantial change at its source and render again. If polish leaves the gap intact, revisit the staging, asset or premise. Compare at the same moment and keep the better take. Continue while a concrete change can materially improve the result within the brief. Stop when the intended moment reads, the artwork holds up and further changes are cosmetic, or a real constraint intervenes. State any remaining compromise.

## Block the defining action

When the user wants an ambitious animation and leaves the action open, find something worth watching *happen*. Imagine the most beautiful still you could generate. What experience would someone miss if they saw only that frame? If the answer is incidental atmosphere, develop the action further. Preserve deliberate stillness, cinemagraphs, supplied compositions and requests for a single frame.

1. **Stage the change.** Choose a starting state, a difficult intermediate moment and a consequence. Identify what the eye tracks across them. For an abstract piece it might be a changing relationship between shapes. For a camera journey it might be a shift in scale or a newly revealed space.
2. **Test it cheaply in Clayzo.** Before spending the art budget, render a short sequence with rough shapes, paths, simple meshes or small samples of the actual material. Test the part most likely to fail, including the in-between frames. When the premise is open, give the second study a different storyboard. If both use the same backdrop and camera with a different effect on top, try changing whose perspective we follow, the scale we travel through or what the subject becomes. For a fixed action, vary the staging within the brief. Choose by what reads in motion. These rough tests count as the two studies above.
3. **Give the artwork a job.** Generate or import whatever the winning move needs. A painting can carry the setting. Separate artwork can supply articulated parts, textures, masks, depth or particle colors. A single image may even drive the whole transformation when the engine reconstructs and moves its contents. Keep poses, changing silhouettes, occlusion and timing editable wherever the action needs them.
4. **Check the finished sequence against the rough one.** Temporarily mute incidental overlays and camera drift. If the finished pose is visible from the beginning, build the missing change with separate parts, intermediate poses or a rig. Restore any lost action before adding atmosphere. When the camera, typography or light *is* the action, keep it and check what it reveals or changes.

## Choose a visual treatment

Translate everyday language into decisions a viewer can see. “Clean” might mean generous space, an orderly sequence and a still interval to read. “Expensive” might mean a carefully shaped reflection, close framing and confident timing. Let the supplied assets, intended audience and destination refine that interpretation.

When the look is open, consider how the piece should feel in motion. These are starting points, not presets.

| Desired impression | Try in Clayzo |
| --- | --- |
| Editorial precision | Use a type baseline or grid as a fixed reference. Move text ranges or crop windows against it. Let a key phrase land long enough to read. |
| Tactile, handmade | Separate painted or scanned layers. Turn parts around imperfect joints, hold selected poses and let texture travel with the surface. |
| Cinematic scale | Use a near edge for speed and a distant subject for orientation. Light the silhouette first. Choose geometry when the camera needs to see a new side. |
| Surreal continuity | Carry a recognizable contour, shadow or gesture between incompatible spaces. Align it at the crossing before adding a matte or distortion. |
| Abstract musical energy | Give related shapes one motion rule. Change density or phase with the sound and leave negative space for a rest. |
| Quiet atmosphere | Hold the composition. Move the light, a reflection or a small gesture just enough to show what changed. |

If the user wants to explore looks, show contrasting frames of the same subject or short motion studies when timing is the difference. Explain the visible tradeoff in ordinary language. For a request to deliver a piece, choose and proceed. Respect generation permissions and budgets.

## Choose the medium before the style

Preserve supplied references, copy, assets and brand constraints. Identify the
change that must be visible. A button should show the result of a press; a product
turn should reveal a feature; a material study should show how light travels
over the form. A single moving highlight on a still object may say more than
a camera orbit. For implementation details, use the relevant references in `clayzo-animation-authoring`.

For a campaign, poster or photo, design the held frame first. Choose what
belongs in the picture and what must remain editable. See the authoring reference `image-direction.md`
for prompt craft, the choice between layers and depth, and a still quality check.

- **Interaction:** design rest, response and interruption. Keep the target
  legible and the hit area stable. See `product-microinteractions.md` in the authoring skill.
- **Physical object:** first check the silhouette against the background.
  Use reflections to describe curvature, a contact shadow for weight, and a
  quiet interval to inspect the feature. See `scene3d.md` in the authoring skill.
- **Story or illustration:** choose a change of state the drawing can act
  out. Stage the cause before the reaction. Keep negative space for travel.
- **Graphic ident or poster:** for bold, flat graphic systems see the
  [poster playbook](graphic-ident.md). Keep its palette and scale rules local to that style.
