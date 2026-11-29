VESSEL · Single-file exploration prototype

Application
-----------
Open VESSEL_STANDALONE\index.html in a modern desktop browser. The standalone
folder is intentionally limited to that one HTML file; the application has no
required runtime files beside it and does not need a network connection.

Controls
--------
Click Begin exploration on the title screen to enter the vessel. Mouse capture
is optional: click and drag to look or click the game view to capture the mouse.
WASD works without pointer lock, and the game buttons remain clickable.

W / S     Walk forward / backward
A / D     Strafe left / right
Shift     Sprint
Mouse     Look around
E         Interact with the visible prompt
Esc       Release pointer lock; open pause controls when the mouse is already free
F         Toggle flashlight
M         Open the deck map
J         Open the field journal

Developer diagnostic
---------------------
Append ?debug=movement to the HTML file URL to show the temporary movement
diagnostic and enable the browser-only movement test hooks. Do not use this
query in a public release.

Validation
----------
From the project folder, run:

  node --test tools/*.test.mjs

The browser suite launches Chrome against the actual standalone HTML file.
It checks renderer initialization, keyboard movement, collisions, doors,
interactions, deck boundaries, floor transitions, modal recovery, and save
restoration. Browser verification does not certify production visual quality.

Asset status and limitations
----------------------------
VESSEL now has a stylized expedition-cruise exterior treatment: navy hull and
red antifouling, passenger cabin windows, a sun deck and pool, lifeboats, funnel,
colored passage trim and deck wayfinding. The vessel and interior remain
procedural temporary geometry; no production GLB is integrated. Walkable floors
are rendered as sections, with authored collision proxies rather than complete
mesh-accurate collision. This is a richer blockout, not a photoreal model.
See VESSEL_DECK_AND_MOVEMENT_REPAIR_REPORT.md for the recorded browser results.
