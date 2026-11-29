# VESSEL Deck and Movement Repair Report

**Date:** 23 November 2026  
**Authoritative application:** `C:\Users\hp\Desktop\Vessel\VESSEL_STANDALONE\index.html`

## Delivery state

The standalone distribution remains one file: `VESSEL_STANDALONE\index.html`. The folder contains no other files or subdirectories.

- Size and SHA-256: to be refreshed after the visual update.
- Three.js: embedded r128
- GLTFLoader: embedded matching r128
- External runtime dependency count: **0 required**

CSS, application code, shaders, floor/room configuration, and procedural geometry remain embedded. The only `href` is an inline data URI icon. The embedded GLB loader can accept a future model, but the application does not require one to run. The original Three.js MIT notice remains in the HTML.

## Movement investigation and fixes

Keyboard input was captured, and the player controller already used camera-relative directions. The movement problem came from the spatial collision layer: stair handrail footprints without a floor assignment were blocking unrelated decks, and some open door leaves obstructed room routes. The engine catwalk ramps also met closed room bulkheads.

Changes made:

- Kept W/S forward and backward, A/D strafe, Shift sprint, E interact, mouse look, and pointer-lock-independent keyboard handling.
- Scoped each stair handrail collision proxy to the two floor levels connected by its ramp. The utility ramp no longer blocks the main weather deck.
- Swept walking movement in small increments, retained floor-height sampling, and kept collision active at walls and closed doors.
- Set interior doors to swing toward the corridor and exterior access doors to swing outward, clearing the room-side approach.
- Added framed openings from the engine service/workshop rooms onto both raised catwalk ramps and connected those openings in the room graph.
- Preserved the clear main-deck spawn at `(0, 0)`, floor elevation `4.6 m`, and first-person eye height `1.62 m`.
- Added a developer-only live movement panel and hooks at `?debug=movement`. It reports interaction state, enabled state, floor, position, heading, floor height, collision state, inputs, and measured speed.

The 0.08 m movement sweep and the browser's measured coordinates are simulation state, not presentation animation. The browser test waits for actual coordinate change and reads the state after key release to avoid sampling during an extra held frame.

## Deck and route work

`Walk_MainDeck`, `Walk_Bridge`, `Walk_Laboratory`, `Walk_EngineRoom`, and `Walk_CaptainCabin` remain the five canonical floor nodes. Each contains rendered surface meshes divided into sections; the weather deck follows the provisional hull polygon and contains ramp openings. The main deck includes anti-slip lanes, drainage and access details, railings, hatches, mooring/handling equipment, and shaped bow and stern sections. Port and starboard weather lanes use the same main-deck floor and are reached through the cargo-hold and ROV-hangar door pairs.

The four physical ramp pairs remain `utility-engine`, `engine-main`, `main-accommodation`, and `accommodation-bridge`. Tests traverse the accommodation and bridge routes, the engine/utility route, and both engine catwalk approaches. Floor transitions come from crossing the ramp gates and checking the destination floor, not from teleporting or assigning a floor based only on Z position.

## Browser and regression results

The user reported being unable to leave the opening view. Inspection found the UI wrapper had been opened inside the `<canvas>` element. Browsers hide canvas fallback children when WebGL is supported, so the menu, controls and HUD were invisible even though the simulation initialized. The old browser check called the hidden start button through the DOM, masking this failure.

Closed the canvas before opening the UI wrapper. The menu, HUD and controls now render as normal HTML above the canvas. Pointer lock is now opt-in so the game buttons remain clickable after starting.

The forward accommodation and bridge ramps now rise in the direction the player walks from the start. Transition gates sit inside each landing by the player radius, and the ramps have gold safety edges. The central passage gained teal wall bands and generated deck wayfinding signs.

The exterior has a stylized expedition-cruise pass: navy hull, red antifouling and warm waterline stripe, warm-white passenger-deck surfaces, framed ocean-view cabin windows, an upper sun deck with turquoise pool and teal loungers, a red-and-navy funnel, and brighter lifeboats. Interior surfaces have brighter sea-glass colors. This remains procedural blockout geometry rather than a production vessel model.

Ran `node --test tools/*.test.mjs` against the final standalone HTML after the visual updates.

**Result: 22 tests passed, 0 failed, 0 skipped.** This includes 18 headless Chrome browser checks and 4 suite-level/source-contract checks. The final Chrome run reported no uncaught browser exceptions. A post-run screenshot also confirmed the visible HUD, controls, navigation buttons, staircase trim and brighter passage panels in the current build.

The browser suite launches the actual local HTML in headless Google Chrome with SwiftShader. It verifies the visible title screen and WASD hint, a real mouse click to start, Three.js r128, a ready WebGL renderer, the ocean and sky shader materials, all five rendered floor nodes, the exploration spawn, actual W/S/A/D key events, collision boundaries, open/closed doors, the raycast prompt and E-key interaction, walking to bow/stern, both weather-deck entrances, bridge and engine ramp traversal, both raised engine catwalks, modal recovery, and save restoration. No uncaught browser exceptions were recorded.

The run used software rendering and automated controls. Mouse yaw was exercised through the developer control hook; physical mouse movement and pointer-lock release were not automated. The screenshot review also used software rendering, so this does not certify appearance on every GPU or display.

## Remaining limitations

- This is still a **temporary procedural blockout**, not a production research-vessel model. No exterior-and-interior GLB has been integrated.
- Floor boundaries and many obstacles use authored polygons and 2D collision footprints. They are not complete mesh-accurate collision for every visible object.
- The tests exercise representative doors and routes, not every room, furnishing, interaction, or module entrance.
- The browser validation does not certify photorealism, GPU-specific appearance, or detailed interior/model alignment. Those require a licensed vessel asset and artist review.
- Sailing and docking behavior were outside this first-person deck test run and are not newly certified by this report.

The current result verifies a functional first-person traversal of the tested blockout routes while keeping its temporary status explicit.
