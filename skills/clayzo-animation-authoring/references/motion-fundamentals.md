# Motion fundamentals

## Direct the viewer's attention

For a demonstration, decide what the viewer should understand after one viewing. Show the starting state long enough to recognize it. Keep a meaningful detail trackable as the action changes it. Let the result settle before another message competes. If the product changes the arrangement, move the existing elements to their destinations so the viewer can follow where they went.

Use the subject to set the rhythm. A rapid succession can build momentum, a pause can make a decision legible, and a quiet hold can sell the finish. If everything moves at once, try holding the frame steady and moving only the part that explains the action.

For an exact move, check start, travel and landing against the request. Work backward from any fixed arrival time. Coordinate different distances with a shared arrival, and inspect the frames immediately before and after contact for unintended rebound or drift.

## Combine techniques around one action

Before committing to a difficult shot, compare two ways to make the decisive moment. Pick by what must stay editable, what the camera reveals and where it must play. Test the uncertain part at low resolution. If the illusion fails, reconsider the construction before dressing it up.

| What the viewer needs to see | How the parts can work together |
| --- | --- |
| A drawing comes apart yet stays recognizable | Generate layered SVG or import paths. Inspect the groups, set pivots at actual joints and carry a point on one moving part into the next gesture. |
| Light or weather moves across a still | Keep the source aligned with its maps. Depth controls distance, normals orient highlights and a material mask limits where they appear. SkSL takes one input. For parallax, process depth separately and use it as the displacement map over the picture. Check edges at maximum travel. |
| The camera moves from graphic marks into solid forms | Match contours at the transition. Use meshes or an imported GLB for newly visible sides, then use projected labels, depth masks or a post pass to weave graphics through the scene. |
| A gesture or sound sets off a chain reaction | Drive the initiating motion and its response from the same input or cue times. Delay the response by travel distance. Let the aftermath settle independently. |

Mix methods only when each solves a visible problem. For a single convincing surface, one shader may suffice.

## Story and scale

For an open-ended film, sketch the opening, the moment that changes its meaning and the payoff. Spend the first render on the transition that could break the illusion. For example, start on a tight crop of a moving line. Pull back until it reads as a mountain ridge. As the line lifts off the page, reveal the hand drawing it. Keep its leading edge moving continuously through both reveals.

- **Crossing worlds.** Track one contour, highlight or moving object through the boundary. Match screen position, size, direction and speed on both sides. Use a foreground occluder, animated matte or displacement for the instant of contact. Check several frames either side for a jump, double edge or hidden cut.
- **Changing scale.** Give the eye a reference before the camera accelerates. Fly past a near edge while a distant landmark barely moves. Use real geometry when the camera reveals new faces or passes through openings. A depth map only describes the visible surface.
- **Graphic rhythm.** Build the sound and motion from one list of event times. Give each voice a distinct shape and movement. Vary density, leave rests and decide which accent deserves the whole frame. For a silent piece try the same exercise with visual events.
- **Review.** Play the rough sequence at speed, then sample the fastest passage. Can someone follow the subject and explain the reveal without the brief? If playback is unavailable, report that and what the frame samples actually establish.

## Block the movement before polishing it

1. Name the change in plain language: “the latch releases, then the lid
   swings open.” Place the start, decisive contact or reveal, and readable
   end pose. In a loop, decide where the motion continues through the cut.
2. Scrub the gaps. Equal distances per frame read as constant speed;
   widening gaps show acceleration. A heavy lid starts slowly, travels fast
   through the middle and stops at its hinge limit. A spring belongs on the
   latch, not automatically on the lid, title and camera too.
3. Link the secondary action to an event: the interior light appears as the
   seam opens; the label waits until the feature can be seen. Stagger by
   distance from the cause, not by array index unless that is the order seen.
4. Play at delivery size and speed. If the eye misses contact, move the
   competing accent later or hold the contact longer. If the subject floats,
   check its pivot and contact point before adding shadows or changing ease.

For contrasting treatments of the same brief and actual tracks, see
`motion-lab.md`. For measured entrances and exits see `motion-recipes.md`.

## Decision principles
- Animate hierarchy and causality, not decoration. One dominant movement should explain each state change.
- Use integer ticks and deliberate landings. Prefer transform/opacity tracks over layout-changing motion.
- Match easing to intent: Bezier for directed transitions, spring for interruptible physical response, hold for explicit cuts.

## Diagnostics to inspect
- Semantic keyframe/landing samples, motion energy, frozen intervals, flashes, loop seam difference, and edge clipping.
- Track count, first/last ticks, overshoot samples, and exact end values.

## Anti-patterns
- Identical easing and duration on every element.
- Unbounded spring oscillation, accidental frozen spans, movement without visual causality, or keyframes outside visibility.

## Parameter ranges
- Product transitions: 120–320 ms. Emphasis: 300–600 ms.
- Bezier control points generally remain in `[0,1]`; spring damping ratio should avoid more than one visible rebound unless expressive.

## Adaptation
Start from content hierarchy, distance, density, and input modality. Scale duration with travel distance and simplify motion when several regions compete; never copy timing without reviewing semantic frames.
