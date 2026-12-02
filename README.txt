PROP IMPOSTOR v0.17.9 — IMMERSION EDITION

Solo: extract ZIP, then open index.html. Co-op: run Start-Coop.bat on host and both players open the same server URL.
New: 45 themed prop models (five per room), distinct furniture and room arrangements, variety-biased prop selection, supported surface placement, monotonic ADS smoothing. Existing timer, reference photos, music and custom MP3 effects retained.
Verification: 18 generated rooms (5 and 10 impostors in each theme), target intersection and reference visibility, new prop/furniture presence, supported placement for newly generated props, simulated WebGL solo startup and capture; server, timer and fart tests passed. Actual live GPU visual quality not tested.

Previous release notes and instructions:

v0.17.5 — Bubble Beat
Elimination MP3 playback skips 0.735 s of leading silence; original sample is retained. Clue MP3 and 45-second schedule unchanged. New original 132 BPM instrumental music, no lyrics; music briefly ducks on eliminations. Co-op elimination sound follows server-confirmed hits.

PROP IMPOSTOR v0.17.4 — UNIFIED EDITION

Solo: open index.html directly. Co-op: run Start-Coop.bat on the host (Node.js 22+); both players open the same server URL.

Custom sounds: eliminate.mp3 plays when an impostor is eliminated. sound clue.mp3 plays every 45 seconds from a surviving impostor. Both MP3s are embedded in index.html for offline playback; no separate downloads or file requests are needed. Playback is spatial, and M toggles audio. The original MP3 files are also included in sounds/ for reference.

PROP IMPOSTOR — v0.16.4 COOPERATIVE HUNT — VISUAL REFINEMENT
====================================
A visual update of v0.15, retaining solo mode, co-op, all nine rooms and photo
inspection controls. Crossbow defaults to 75% of its old projected size.
Choose Minimal (65%), Compact (75%), Medium (85%) or Original (100%)
in the main menu. World camera and shot raycasts are unchanged.
Both renderers have new static floor contact shading; hidden impostors do not
contribute to that shading. Three.js additionally uses procedural indoor
environment reflections and a 3072-pixel shadow map; offline WebGL uses
2048-pixel shadows and revised lighting. Three.js still loads from CDN.

QUICK START — TWO WINDOWS LAPTOPS ON THE SAME NETWORK
1. Extract the entire ZIP onto the host's laptop. Do not run inside the ZIP.
2. Install Node.js 22 or newer on the host only: https://nodejs.org/
3. Double-click Start-Coop.bat. (On other operating systems: open a terminal
   in the extracted folder and run `node server.js`.) No npm install needed.
4. Keep the server window open. If Windows Firewall asks, allow Node.js on
   your trusted private network only.
5. Host opens http://localhost:8080 in Chrome or Edge.
6. Friend opens the LAN friend address printed by the server, e.g.
   http://192.168.1.10:8080 (use YOUR actual printed address).
   Your friend does not need Node.js or a separate copy of the game.
7. Host clicks Host private hunt and sends the six-character room code.
8. Friend enters the code and clicks Join. Host chooses room and impostor
   count, then clicks Start co-op hunt. Each player clicks inside the scene
   to capture the mouse. Loading photos can take a little time.
9. Both hunt together. E marks the point at your crosshair for 9 seconds.
   Each player has separate ammo; total team ammo = impostors + 10, divided
   between the two hunters. Both win when all impostors are eliminated;
   both lose only when both have no bolts left and impostors remain.
10. After a hunt, Return to lobby allows another round. Main menu leaves.

DIFFERENT NETWORKS / OVER THE INTERNET
The room code identifies a lobby on ONE shared server, not a public matchmaking
service. You must make that server reachable by both players. Either use a
trusted private virtual LAN (both install and connect to the same virtual
network, friend opens the host's virtual LAN IP with :8080), or deploy the
folder to a Node.js hosting service. Set startup command `node server.js`;
server listens on PORT (default 8080) on all interfaces. Both open the same
hosted HTTPS address and use the room code. No public hosting is included.
Do not expose the prototype directly to the public internet without appropriate
HTTPS, access controls and hosting/security configuration.

SOLO MODE
Open index.html directly to play offline, or select Start Solo Hunt from the
server page. Three.js is loaded from CDN when available; the original WebGL
renderer remains the offline fallback. Co-op requires the server page.

CONTROLS
WASD move, mouse aim, LMB shoot, Space jump, scroll reference photos,
MMB enlarge photo, F match reference viewpoint, Q hide/show photo, E ping,
Escape release mouse. No friendly-fire damage or teammate collision.

TECHNICAL NOTES
The host sends the exact generated room geometry, object IDs and reference
camera positions to the server. Each client generates its own reference images
from that same baseline (display aspect and graphics renderer can differ).
The server validates shot raycasts and manages ammunition, eliminations and
win/loss. Position updates use HTTP polling (~10 times per second), with basic
client interpolation; this is a casual prototype, not a hardened competitive
server. Teammate models are simple 3D characters; full animation, voice chat,
ammo transfers and automatic reconnection are not included. Keep the host's
server running; room state is in memory. If a player refreshes or closes their
browser, create a new lobby if needed. Room codes expire with the server or
one hour without activity.

VERIFICATION
Run `node test.js` in this folder for automated HTTP integration checks.
The v0.16.4 server integration test and JS syntax checks passed. Browser logic
was tested with mocked WebGL calls across all nine room types (four photos
per room), including weapon projection and contact map consistency. Native
OpenGL ES compilation/linking of the three classic shader pairs passed.
Actual live GPU rendering, Three.js shader integration and two-laptop play
remain unverified in this environment. The local-network access requirements
are unchanged from v0.15.

V0.16.4: wall and ceiling impostors, dedicated inspection photos, world-space player legs/boots. Look down to see your legs; the weapon lowers automatically.

 v0.17.1: Select No timer, 3, 5 or 10 minutes before launching. Co-op countdown starts once both hunters have sent their first position. The server enforces the deadline. Music and effects start after a click; M toggles sound.

V0.17.3 — Sneaky Sounds: Eliminated impostors play a positional fart. Every 45 seconds a surviving impostor gives an audio-only clue, including unlimited hunts. In co-op clues start after both players enter and are shared. M mutes all sound.

V0.17.6 — Aim Down Sights: Hold RMB to align the crossbow sight and zoom in. Release to return to hip fire. LMB fires in either mode. Photo inspection, F, loss of mouse capture and end of hunt reset ADS. Reference photos retain the normal field of view.
