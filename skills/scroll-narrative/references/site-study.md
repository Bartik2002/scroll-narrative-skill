# Reference study: Coping With Capitalism

Source: https://copingwithcapitalism.com/
Inspected: 9 December 2026, live desktop browser, approximately 856 × 808 viewport.

## Observed experience

| Layer | Observation | Reusable principle |
| --- | --- | --- |
| Opening | A short centered statement, accent-colored ending, large empty field, and a small scroll cue | Establish one idea before introducing detail |
| Visual thread | Thin blue line grows down the page; a blue dot with a translucent halo sits at its visible leading end | Make progress tangible with a recurring visual anchor |
| Connected illustration | The line curves through the composition and meets an outlined banknote illustration alongside a story | Let the motif participate in the subject rather than decorate margins |
| Data scenes | Large percentage-led statements, shaded U.S. maps, legends, selected-state summaries, and source links | Pair dramatic emphasis with inspectable evidence |
| Number transitions | A later disability scene showed a partially advanced number on arrival; the initial DOM contained zero-value counters | Values animate; do not treat intermediate animation values as final data |
| Composition | Data and story blocks alternate sides around the path, with generous space between beats | Create rhythm through controlled changes in alignment |
| Story scenes | Title, author, and underlined external reading link accompany line illustrations | Follow abstract evidence with a concrete human narrative |
| Navigation | Slim right-edge chapter marks appear during the story; the active mark is longer and blue. Accessible labels identify map/story destinations | Make a long narrative skippable and orient the reader |
| Persistent header | Rounded brand/back-to-top and About controls stay visible across observed scroll positions | Keep navigation quiet but available |
| Project archive | Horizontal image-card rail, dates, titles, external links on some cards, and current/total indicator | Finish with a browsable archive rather than another full-screen scene |
| Rail behavior | Horizontal scrolling moved the archive from its first cards to around card five; counter changed from 01 to 05 | Use actual rail position as the source for the counter |
| About | Rounded light overlay on a dimmed, blurred backdrop, with a close control | Put secondary context in a contained layer |
| Surface | Warm off-white, subtle grain, black typography, restrained blue accent, monospace-style metadata | A quiet surface makes a small amount of motion legible |

## Interaction inventory visible in accessibility state
Eight map/story pairs cover poverty, food insecurity, housing insecurity, disability, mental distress, minimum wage, income inequality, and student debt. A closing publication section precedes nine past-project cards.

Map controls expose state names, values, rankings, and instructions for Tab entry, arrow-key navigation, and Enter to open the data source. Chapter controls expose the subject and destination summary. These semantics were observed; a complete keyboard audit was not performed.

## What was actually exercised
- Initial page and several scroll positions, including upward scrolling.
- Early statistic/map scene, accompanying story/line illustration, and later data scene.
- End-of-page gallery, horizontal scrolling, and changing counter.
- Opening the About overlay.
- DOM/accessibility inspection of chapter controls, map controls, links, and content structure.

## Limits and interpretation
No source-code or dependency inspection succeeded. Do not assert that the original uses GSAP, Lenis, Three.js, WebGL, a specific framework, or a particular interpolation formula. SVG path drawing is a recommended reconstruction technique, not a verified original implementation.

Mobile, reduced-motion, exact easing/duration, pointer hover responses, chapter-click behavior, and complete keyboard navigation were not tested. Treat their implementation in the reusable skill as design requirements for new work, not proven properties of the reference.

Browser extension controls visible at the right edge of screenshots are not part of the site's design. The site's chapter-dot rail is a separate element.

This study is about interaction design, not validation of the site's statistical claims. Do not reuse its figures as current evidence without checking primary data.
