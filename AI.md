# OPENCODE TASK: EXTRACT 3D ASCII DRAGON INTO STANDALONE `dragon/` SHOWCASE WEBSITE

Inspect the current repository and extract the **exact 3D ASCII Dragon model, wing/body animations, flame-breath attack, and ASCII rendering pipeline** into a clean, self-contained **`dragon/`** folder that works as a standalone interactive website (and can be embedded directly on our download page).

---

### STRICT RULES
1. **Use the Real Game Dragon (Do NOT Rebuild From Scratch):**
   - First inspect `src/entities/dragon/*`, `src/levels/cinderwood.js`, and `src/render/*` (`pipeline.js`, `materials.js`, `shaderLib.js`, `glyphs.js`, `lights.js`) to locate the exact dragon geometry, rig, wing/neck/tail animation, flame-breath particle/cone system, and ASCII shader/renderer.
   - Extract or cleanly import only what is needed so the dragon inside `dragon/` looks **100% identical** to the real in-game 3D ASCII dragon.
2. **Do NOT Break the Main Game:**
   - Keep all new files strictly inside `dragon/`. Do not alter gameplay, levels, or Dev Vault logic in `src/`.
3. **Pure Black Showcase Aesthetic:**
   - Full-viewport (`100vw × 100vh`) **pure `#000000` black screen** with the 3D ASCII dragon centered cleanly like an interactive 3D model showcase.
   - Strip out all game UI (no HP/MP bars, no minimap, no menus, no terrain/ground clutter)—just the 3D ASCII dragon floating in pitch-black space, illuminated by subtle rim lighting and warm amber-orange dynamic light whenever it breathes fire.

---

### FOLDER STRUCTURE TO CREATE
Create a clean, self-contained `dragon/` directory:
- `dragon/index.html` — Entry page ready to open in a browser or embed via `<iframe>` on the download site.
- `dragon/style.css` — Pure `#000000` background, zero scrollbars, crisp monospace rendering, subtle minimal control hint pill.
- `dragon/main.js` — Standalone Three.js + ASCII renderer scene, autonomous flight/idle choreography, keyboard controller, and flame-breath trigger.
- `dragon/dragonRig.js` *(or direct ES module reuse from `../src/...` if cleanly decoupled — prefer making `dragon/` self-contained or cleanly resolving relative paths so it works on GitHub Pages at `/dragon/`).*

---

### REQUIRED ANIMATION & INTERACTIVE BEHAVIOR

1. **Autonomous Movement (Default on Page Load):**
   - As soon as the page opens, the dragon **moves on its own**: smooth hovering wingbeats, sinuous neck and tail sway, gentle 3D figure-8 / banking turns, and a periodic cinematic **flame breath burst** every ~7–9 seconds so the download page looks alive immediately without the user touching anything.
   - Keep the dragon framed cleanly in view at all times (never flies off-screen).

2. **Full Keyboard Controls (Instant Seamless Takeover):**
   - Pressing any control key smoothly switches into manual control (and after ~8 seconds of inactivity, or pressing `R`, it smoothly blends back into autonomous showcase flight):
     - **`W / S` or `↑ / ↓`**: Pitch / move forward & backward (with banking and wing speed response).
     - **`A / D` or `← / →`**: Turn / bank left & right (smooth roll angle + tail lag).
     - **`Q / E`**: Ascend / descend vertically (or rotate view smoothly).
     - **`Space`**: Powerful wing-flap surge / boost.
     - **`F` or `Enter`** *(hold or tap)*: **Unleash Dragon Flame Breath Attack** — opens the dragon's jaw, fires the full sweeping ASCII fire cone & ember particles, and lights up the dragon's scales in glowing orange-gold against the black screen.
     - **`R`**: Reset position & toggle Autonomous Mode on/off.
   - Also allow optional **mouse drag to orbit** around the 3D dragon and **scroll wheel to zoom** slightly so visitors can inspect it like a real 3D model.

3. **Download-Website & Embed Polish:**
   - Display a tiny, ultra-clean translucent key-hint bar at the bottom (`WASD Move · F Flame · Space Flap · R Auto`) that stays subtle and unobtrusive.
   - Support `?embed=1` in the URL (e.g., `dragon/index.html?embed=1`) to hide the key-hint bar completely for ultra-clean iframe embedding on the download page.
   - Handle window/iframe `resize` cleanly with zero aspect-ratio stretching and smooth 60 FPS performance.

---

### VERIFICATION
1. Verify `dragon/index.html` loads cleanly with zero console errors, zero missing imports, and pure `#000000` background.
2. Confirm autonomous flight, keyboard movement (`WASD`, `Space`, `Q/E`, `R`), and keyboard flame breath (`F` / `Enter`) all work smoothly.
3. Run the existing repo checks (`node tests/run.mjs` and `node tests/glyphcheck.mjs` if present) to confirm zero regressions to the main game.
4. Summarize the files created in `dragon/` and the exact local URL / `<iframe>` snippet to embed it on the download website.
