PROP IMPOSTOR — v0.15 COOPERATIVE HUNT
====================================
A two-player extension of v0.14.1, retaining all nine rooms, the existing
3D graphics, crossbow, and reference photo inspection controls.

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
Actual room generation/validation was checked for all nine environments.
JavaScript syntax checks passed. A live browser playtest was blocked by the
restricted test browser's local navigation policy; graphics, mouse input,
and real network latency still need testing on your laptops.
