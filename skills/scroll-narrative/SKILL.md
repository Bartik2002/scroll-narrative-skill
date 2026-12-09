---
name: scroll-narrative
description: Design and implement original scroll-driven storytelling websites with continuous visual motifs, coordinated scene transitions, and accessible responsive motion. Use for creative scrollytelling or editorial scroll-animation briefs, rather than routine UI transitions.
---

# Scroll narrative

Translate the user's website brief into a connected visual story that unfolds through scrolling. Preserve the requested brand, content, features, stack, and conversion goal.

Read [the reference study](references/site-study.md) when drawing inspiration from Coping With Capitalism. It separates observations from implementation proposals. Read [motion recipes](references/motion-recipes.md) when planning geometry, timelines, and responsive fallbacks.

## Design decisions
- Find the narrative spine: what should the visitor understand or feel differently by the end?
- Choose a single recurring visual motif tied to the subject. A continuous line is one option, not a required brand treatment.
- Storyboard the important beats with message, composition, trigger range, enter/transform/hold/exit states, and mobile/reduced-motion behavior.
- Favor connected transformations over unrelated entrance animations. Let each scene settle long enough to read.
- Adapt the reference's principles; invent original composition, artwork, and copy. Do not import its assets, political subject, statistics, or blue palette into unrelated briefs.
- Use data visualizations only when relevant and backed by provided or verified data. Optional galleries should solve a content need.

## Implementation
Inspect repository instructions and installed framework/version docs first. Prefer existing animation dependencies. Native scroll plus SVG/CSS may suffice; use a coordinated animation library for complex timelines if the project supports it.

Give each scene one scroll-progress authority. Map related transforms and SVG strokes to that progress. Keep geometry and pacing parameters configurable, with separate narrow-screen layouts. Use sticky/pinned scenes only when needed and give them an explicit release point.

Keep the page semantic and readable before animation initializes. Apply hiding only after successful enhancement; restore readable states on failure. Provide a complete static reduced-motion layout. Deactivate off-scene interactive controls with inert or equivalent focus management, not opacity alone. Keep keyboard navigation, anchors, and primary CTAs functional.

Clean up observers, animation frames, event handlers, and library contexts on unmount. Recompute geometry after size/content/font changes without layout reads on every animation frame. Preserve native touch and wheel scrolling.

## Verify and hand off
Inspect actual rendered behavior on desktop and mobile. Check slow/fast/reverse scroll, boundary overlaps, mid-page reload, anchor jumps, keyboard access, and reduced motion. Verify no clipped content, accidental horizontal overflow, focus traps, or missing fallback content.

Run checks required by the target repository. Summarize the implemented scenes, configurable parameters, evidence of verification, and real limitations. Do not report browser or performance tests that were not run.
