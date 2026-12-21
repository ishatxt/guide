# MASTER PROMPT: `ishatxt-ascii` (AVADRA) — SELF-HOSTED MULTIPLAYER, CLEAN LOBBY, PVP & LONG-DISTANCE OWL POST CHAT

You are the Lead Multiplayer & Gameplay Engineer for **AVADRA (`ishatxt-ascii`)**, a Three.js 3D ASCII action RPG.

**Goal:** Add full, low-latency **Multiplayer** powered by our **own self-hosted Node.js WebSocket server** (`server/`), featuring:
1. A **clean, minimalist Multiplayer Lobby** (Create Room, Join by Code, Public Rooms, Class/Map/Mode selector).
2. Full **PvP Wizard Duels & Co-op** with synced spells, melee combat, horses, and day–night time.
3. **Long-Distance "Owl Post" Chat** — when two players are far apart in the world, their actual 3D ASCII Owl physically flies across the map carrying a wax-sealed scroll to deliver the message.

### STRICT RULES
- **Self-Hosted Server (No Third-Party P2P):** Build a clean, lightweight Node.js WebSocket server using `ws` under `server/` so we can host it directly on our own server.
- **Solo Mode Untouched:** Playing Solo must have zero WebSocket connections, zero network overhead, and zero regressions across all levels (`i++`, `field`, `cinderwood`, `ashfall`, `starless`, `trainingRoom`).
- **Native AVADRA Style Only:** All new UI, nameplates, letter popups, and remote effects must match AVADRA's house aesthetic and pass `tests/glyphcheck.mjs` and `tests/run.mjs`.

---

### STEP 1: READ THE CODEBASE FIRST (NO EDITS YET)
Inspect these exact files before writing code:
- `package.json`, `index.html`, `src/main.js`, `src/core/config.js`, `src/game/flow.js`
- `src/entities/owl.js` (note existing `setCarryingLetter(on)` and `deliverMessage(text)` hooks)
- `src/entities/player/model.js`, `src/entities/player/combat.js`, `src/entities/player/spells.js`, `src/entities/player/gear/index.js`, `src/entities/player/gear/looks.js`
- `src/entities/horse/horse.js`
- `src/levels/index.js`, `src/levels/iplusplus.js`, `src/world/riverWorld/ambience.js`
- `src/ui/screens.js`, `src/ui/nameTags.js`, `src/ui/feed.js`, `src/ui/hud.js`
- `tests/run.mjs`, `tests/glyphcheck.mjs`

Output a short architecture plan confirming the exact files you will create/modify before implementing.

---

### STEP 2: SELF-HOSTED WEBSOCKET SERVER (`server/`)
Create a clean, production-ready Node.js server under `server/`:
- **`server/index.js`** & **`server/rooms.js`** (using `ws`, configurable `PORT = process.env.PORT || 8080`, graceful shutdown, heartbeat ping/pong to prune dead sockets):
  - **Room Management:**
    - `create_room`: Generates a 4-character room code (e.g. `K7M2`, skipping `O/0/I/1`), sets `level` (`i++`, `field`, `cinderwood`, `ashfall`, `starless`), `mode` (`pvp` | `coop`), `maxPlayers` (2–8), `isPublic` (bool), and optional `password`. Assigns creator as Host.
    - `join_room`: Validates room code, capacity, and password; sends full room snapshot to joiner and notifies peers.
    - `list_rooms`: Returns active public rooms (code, host name, map, mode, player count).
    - **Host Migration:** If the Host disconnects, automatically promote the next player in the room so the match never dies.
  - **Real-Time State & Combat Relay:**
    - `state` (throttled 15–20 Hz): Broadcasts compact player transform `{ id, x, y, z, yaw, vx, vz, anim, charClass, hp, maxHp, mounted, horseYaw, horseSpeed }`.
    - `world_clock` (1 Hz from Host): Keeps `i++` day–night cycle and storm lightning synced for everyone.
    - `spell_cast` & `melee_swing`: Reliable instant broadcast of spell/attack origin, direction, spellId, and combo step.
    - `pvp_hit`: Server validates attacker/target in `pvp` mode, applies damage to target's authoritative server HP, broadcasts `pvp_damage`, and on HP ≤ 0 increments kills/deaths and triggers `pvp_kill` + respawn timer.
    - `chat_msg`: Routes proximity chat instantly OR dispatches `owl_dispatch` / `owl_delivered` events when sender and recipient are beyond the long-distance threshold.

---

### STEP 3: CLIENT NETWORKING LAYER (`src/net/`)
- **`src/core/config.js`:** Add `multiplayer: { serverUrl: 'ws://localhost:8080', owlChatDistance: 28, sendHz: 20 }`. Support overriding the server via URL param (`?server=wss://...`) or a clean Server Address input saved in `localStorage`.
- **`src/net/client.js`:** Clean WebSocket client with auto-reconnect feedback, latency ping readout, and typed message handlers.
- **`src/net/remotePlayers.js`:**
  - Spawn authentic AVADRA character rigs (`src/entities/player/model.js` + `gear/*`) matching each remote player's class (**Wizard, Witch, Knight, Grim**), plus their mounted **Horse** (`src/entities/horse/horse.js`) when riding.
  - Smooth position/yaw interpolation and dead-reckoning (zero jitter on mobile/Wi-Fi).
  - Attach clean floating nameplates & HP bars reusing `src/ui/nameTags.js`.

---

### STEP 4: CLEAN MULTIPLAYER LOBBY (`src/ui/lobby.js`)
Integrate a crisp, clutter-free, mobile-friendly **Multiplayer Lobby** into `src/ui/screens.js`:
1. **Title Screen Entry:** Add a clean **MULTIPLAYER** button alongside Solo (keep Solo 1-click fast).
2. **Lobby Hub (3 Clean Views):**
   - **CREATE ROOM:** Pick Realm (`i++`, `field`, `cinderwood`, `ashfall`, `starless`), Mode (**PvP Duels** or **Co-op**), Max Players (2–8), Public/Private toggle, optional Password, and **Create**. Generates 4-letter code + one-tap **Copy Invite Link** (`?room=XXXX&level=...`).
   - **JOIN ROOM:** 4-letter code input + optional password + clear status feedback (`Connecting...`, `Room full`, `Wrong password`).
   - **PUBLIC REALMS:** Clean list of open public rooms with one-click Join + Refresh.
   - **Server Config (Collapsed/Subtle):** Small gear icon or footer field to set custom `ws://` / `wss://` server address.
3. **Waiting / Staging Room:**
   - Editable **Player Name** (persisted in `localStorage`).
   - **Class Picker:** `Wizard` / `Witch` (Spellcaster) / `Knight` / `Grim` (Sword).
   - **Live Roster:** Connected players, class badge, Host icon, `[READY]` state, and ping.
   - **Host Launch:** **"ENTER REALM"** button launches everyone into the world simultaneously (late joiners drop straight into the live match).

---

### STEP 5: FULL PVP COMBAT SYSTEM
When `mode === 'pvp'`:
- Enable hit detection between local spells/melee and remote player hitboxes (zero cooldown wand combos, Heavy Arcane Wave, Spell #1 blue-fire ring, and Knight/Grim sword swings).
- Replay full remote spell visuals, blue-ash ground scorch, grass gusts (`world.gust`), and target ember/flinch recoil on every client.
- Send `pvp_hit` to the server; update remote/local HP bars cleanly.
- On defeat: broadcast kill announcement to `src/ui/feed.js`, update a compact toggleable **PvP Scoreboard** (Kills / Deaths), and respawn the defeated player at a safe spawn point/bonfire after 3s with brief spawn-shield shimmer.

---

### STEP 6: LONG-DISTANCE "OWL POST" CHAT (`src/entities/owl.js` + `src/net/owlChat.js`)
Make communication across the huge `i++` world feel genuinely magical:
- **Chat Input UI:** Compact, non-intrusive toggleable chat bar (Press `T` / `Enter` on desktop or tap small quill icon on mobile). Auto-fades when idle.
- **Distance-Based Delivery (`CONFIG.multiplayer.owlChatDistance`, default `28m`):**
  - **Nearby (< 28m):** Message appears immediately in the chat feed + subtle short-lived speech line above the speaker.
  - **Long Distance (≥ 28m) — OWL POST:**
    1. Wire directly into `src/entities/owl.js` using its existing `setCarryingLetter(true)` (crimson wax-sealed scroll in its talons) and `deliverMessage(text)` hooks.
    2. Add `deliver` and `return` states to `OwlCompanion`:
       - When Player A sends a message while far from Player B, Player A's 3D Owl equips the wax-sealed scroll, emits a brief status cue (`"Owl dispatched to [Player B]..."`), and **physically flies at brisk cruise speed across the world toward Player B's live position** (synced so both players can literally see the owl approaching through the sky!).
       - When the owl reaches Player B, it swoops down beside them, flares its wings, sheds 2 feather glyphs, and triggers a sleek **Parchment Letter Notification** displaying the sender's name, distance traveled, and message (with a 1-tap **Reply by Owl** button).
       - After a brief hover (2.5s), the owl drops the scroll (`setCarryingLetter(false)`), enters `return` state, and flies back to Player A.
    3. If more than 2 players are in the room, allow picking a recipient (`@Name` or quick pill selector) or default to the furthest/selected player.

---

### STEP 7: VERIFICATION & DELIVERABLES
1. Run `node tests/run.mjs` and `node tests/glyphcheck.mjs` and fix any failures until 100% pass.
2. Verify Solo mode across all levels has zero console errors and zero regressions.
3. Provide a clear summary listing:
   - All files created/modified.
   - Exact commands to start the server (`npm install ws` if needed, `node server/index.js`) and how to point the client to our custom server URL (`wss://...`).
   - How to test PvP and Long-Distance Owl Post locally with 2 browser tabs.
