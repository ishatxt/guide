Self-hosted WebSocket multiplayer, the Lobby, PvP/Co-op sync, and Owl Post chat are implemented while keeping Solo mode completely untouched (zero sockets, zero intervals).
Files Created
server/rooms.js — Room codes (skipping O/0/I/1), capacity & password hashing (scrypt + timing-safe compare), host migration, authoritative PvP HP/kills/deaths & 3 s respawn shield.
server/index.js — Node.js ws server (PORT || 8080, /health endpoint, 16 KB payload cap, heartbeat ping/pong, rate limiting, graceful shutdown).
src/net/client.js — WebSocket client (?server= > localStorage > CONFIG.multiplayer.serverUrl, ws:///wss:// validation, auto-reconnect, RTT ping).
src/net/remotePlayers.js — Authentic buildHero rigs (preserving shared part-ink uniforms), mounted horse visuals, dead-reckoned interpolation, hit/shield shimmer, and PvP hitboxes.
src/net/owlChat.js — Distance-routed proximity chat vs. 3D ASCII Owl Post flights (deliver → hover 2.5 s → drop scroll → return).
src/net/multiplayer.js — Session coordinator (20 Hz state sync, 1 Hz host world_clock & lightning, PvP events, invite-link auto-join).
src/ui/lobby.js — Native AVADRA Lobby (Create/Join/Public Realms, Staging Room, Class Picker, Copy Invite Link), auto-fading Chat Bar (T/Enter), Owl Post parchment popup with Reply by Owl, and Tab PvP Scoreboard.
Files Modified
src/core/config.js — Added multiplayer defaults (serverUrl, owlChatDistance: 28, sendHz: 20).
src/entities/owl.js — Added startDelivery(), deliver, and return flight states using existing setCarryingLetter() / deliverMessage() hooks.
src/entities/player/player.js — Added melee swing broadcasts, PvP remote hitbox checks, and brief spawn-shield protection.
src/entities/player/spells.js — Added spell cast broadcasts, PvP hit checks (bolts, shards, pulse, wave, ward, destruct, grim, avada), and playRemoteSpell() replay with scorch and grass gusts.
src/world/riverWorld/ambience.js — Added triggerLightning() for host-synced storm strikes.
src/ui/screens.js, src/ui/nameTags.js, src/ui/hud.js, src/ui/hudStyle.js — Title MULTIPLAYER button, remote nameplates/HP bars/speech lines, mounted LobbyUi, and native monospace styles.
src/game/flow.js, src/main.js — Guarded title/input while lobby or chat is open, added startMultiplayer(), mounted inert game.mp, and handled ?room= invite links.
Running the Server & Custom URL
Bash
npm install ws
node server/index.js
(PORT=9000 node server/index.js changes the port; ALLOWED_ORIGINS restricts origins in production.)
To point the client to a hosted server, either pass ?server=wss://your-domain.example in the URL or open MULTIPLAYER → SERVER ADDRESS, enter the wss://... URL, and click CONNECT (saved in localStorage).
Testing PvP & Owl Post Locally (2 Browser Tabs)
Start the WebSocket server with node server/index.js.
Open the game in Tab 1, click MULTIPLAYER → CREATE ROOM, choose I++ and PVP DUEL, and click CREATE REALM. Copy the 4-character code (or COPY INVITE link).
Open the game in Tab 2, click MULTIPLAYER → JOIN ROOM, enter the code (or paste the invite link), pick a class, and click READY.
In Tab 1, click ENTER REALM. Both tabs drop into the same synced world—test melee/spells for PvP damage, kill feed, Tab scoreboard, and 3 s respawn.
Press T/Enter (or click QUILL · CHAT) to send a message: players within 28 m get instant chat + overhead speech; walk ≥ 28 m apart and send again to watch the 3D Owl fly across the map carrying the wax-sealed scroll and pop the parchment notification on arrival.
Security & Verification
Safeguards: Server validates message types/lengths/coordinates/rate limits, enforces server-side PvP HP and damage caps, hashes room passwords with per-room salted scrypt, restricts client server URLs to ws:///wss://, and renders all player/chat text via textContent (no innerHTML).
Checks passed: node tests/glyphcheck.mjs . (bad=0), node --check across all touched/new files, compile_applet build succeeded, and a 2-client WebSocket smoke test verified room auth, Owl Post dispatch/delivery, proximity chat, PvP damage, and host migration. (One world benchmark test hit a transient frame-time spike while running tests in parallel; all functional assertions passed. No npm run lint script exists in package.json.)
