# Adaptable motion recipes

These are proposed implementation strategies, not recovered source code.

## 1. A continuous path
Place a decorative SVG over a narrative wrapper. Compute its control points from content anchors in the wrapper's coordinate system; do not hard-code viewport screenshots as geometry. Set pointer-events:none and aria-hidden on decorative layers.

For path length L and clamped progress p:
- stroke-dasharray = L
- stroke-dashoffset = L × (1 − p)
- marker point = path.getPointAtLength(L × p)

SVG length progress is not necessarily vertical page progress: a loop can consume much of the stroke length without much vertical travel. For a marker intended to track reading position, use per-scene path segments or a sampled scroll-position-to-path-distance lookup. Verify joins so the marker does not jump. Give illustration strokes separate local ranges when appropriate.

Recompute after fonts load, image dimensions settle, and resize. Separate DOM measurements from drawing updates. On mobile, use a new simpler path beside or between stacked sections. Avoid a desktop center line crossing body text.

## 2. Scene progress
For a scene with document start s and intended scroll distance d > 0, use p = clamp((scrollY − s) / d, 0, 1). Define s and d from real layout and a chosen viewport anchor, not arbitrary document percentages. Zero-height or missing content must leave a readable static scene.

Suggested starting ranges, to tune for content:
- 0–0.18: introduction
- 0.18–0.45: primary transformation
- 0.45–0.82: readable hold
- 0.82–1: transition

Treat these as adjustable choreography, not mandatory timings. Use eased local progress inside ranges, but keep the main timeline tied to scroll so reversal works. Avoid competing CSS transitions on values updated each frame.

## 3. Diagram or statistic → story
Introduce the statement, emphasize the meaningful quantity, reveal the explanatory visual, then hold. Transition to a human story/product use case before repeating the pattern.

If animating a value, expose its final value to assistive technology without announcing every frame. Never animate percentages independently of a chart in a way that misrepresents the data. Source actual claims and provide text equivalents to visual comparisons.

For interactive diagrams/maps, mirror hover information on keyboard focus and tap. Include a discernible selected state, a clear legend, and a source link when appropriate. Do not render fake maps solely for visual similarity.

## 4. Chapter navigation
Use semantic links to real chapter IDs when possible. Derive the current chapter from observed scroll position and update aria-current. Give tiny visual markers larger hit targets and descriptive labels.

Programmatic chapter jumps must settle on a fully readable scene. Under reduced motion, use immediate native navigation. Account for sticky headers with scroll-margin. If inactive overlapping scenes contain controls, manage inert/focusability; aria-hidden alone is not enough.

## 5. Horizontal archive
Prefer native overflow-x:auto with touch support and optional scroll snapping. Derive the index from the nearest card's actual position, accounting for gaps and variable widths. Offer accessible previous/next controls if the affordance would otherwise be unclear.

Do not assume vertical-wheel-to-horizontal conversion is necessary: the reference's tested behavior was horizontal input. If a pinned horizontal sequence is deliberately chosen, provide a simple stacked or native-overflow fallback on small screens and reduced motion.

## 6. Lifecycle and fallback
Keep content visible in the base HTML/CSS. Activate scene hiding only after setup succeeds. On reduced-motion preference changes, release pinning and reset transforms, opacity, and focusability.

With React, initialize browser-only animation in a client effect and clean up everything; verify strict-mode remounts do not duplicate handlers. With Next.js, read the project's installed docs before choosing component and effect boundaries. Avoid multiple smoothing systems and multiple scroll listeners doing the same work.

Favor transforms and opacity for moving DOM content. SVG stroke updates still need testing; limit path complexity and avoid huge filters. Pause irrelevant decorative loops and use requestAnimationFrame only when needed.

## 7. Acceptance checks
- Slow scroll: every important sentence gets a readable interval.
- Fast/reverse scroll: correct state without stale callbacks.
- Scene boundaries: no double-visible overlapping copy or blank holes.
- Mid-page reload and chapter jump: complete readable destination.
- Narrow viewport: original content order, no line/text collisions.
- Keyboard: all controls usable, no invisible tab stops, focus visible.
- Reduced motion and script failure: all content and CTAs remain available.
- Resize/font/image settling: path stays attached to the intended anchors.
- Performance: inspect a real trace if making frame-rate claims; never promise 60 fps from code inspection.
