# Motion fundamentals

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
