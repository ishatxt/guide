# MASTER PROMPT: `ishatxt-ascii` (AVADRA) — PURE SPELLCASTING OVERHAUL, REALISTIC OWL & FLUID HIGH-SPEED HORSE

You are the Lead Gameplay & Animation Engineer for **AVADRA (`ishatxt-ascii`)**, a Three.js 3D ASCII action RPG built for smooth desktop and mobile play.

Your mission is to execute **3 major gameplay & animation upgrades** cleanly, with extreme visual realism inside the native AVADRA ASCII/glyph pipeline, while preserving existing sword combat for sword-wielding characters/enemies.

---

### STEP 1: READ THE CODEBASE FIRST (DO NOT WRITE CODE YET)
Inspect the repository thoroughly before editing:
1. Read `CLAUDE.md`, `IMPLEMENTATION_STATUS.md`, and `src/core/config.js`.
2. Read all player combat, movement, rig, and animation files:
   - `src/entities/player/model.js`, `src/entities/player/heroDims.js`, `src/entities/player/stances.js`, `src/entities/player/swings.js`, `src/entities/player/combat.js`, `src/entities/player/gear/hands.js` (and any spell/character-class files, including where **Wizard, Witch, Knight, and Grim** are defined).
3. Read all **Horse / Mount** entity, animation, physics, collision, and input files (locate where the horse mesh, mounting, steering, speed, and mobile/keyboard controls live).
4. Read `src/world/colliders.js`, `src/world/world.js`, `src/render/materials.js`, and `src/render/glyphs.js`.
5. Read `tests/run.mjs` and `tests/glyphcheck.mjs`.

Output a short plan confirming the exact files you will create/edit before making changes.

---

### STEP 2: PURE SPELLCASTING COMBAT FOR WIZARD / WITCH (PRESERVE SWORD FOR KNIGHT & GRIM)

Transform the player's **Wizard / Witch** combat style from sword-fighting into **100% pure wand spellcasting** with **free casting (zero cooldowns)**:

1. **Preserve Sword Combat for Knight & Grim (CRITICAL):**
   - **Do NOT delete** existing sword meshes, sword swings, melee hitboxes, or sword stances.
   - Keep all existing sword attacks and animations strictly intact and routed to the **Knight**, **Grim**, and any sword-wielding enemies/bosses.
   - Route the **Wizard / Witch** (the active spellcaster) exclusively to the new wand-only combat & movement system.

2. **Replace Light & Heavy Attacks with Free-Cast Spells (Zero Cooldowns):**
   - **Light Attack (Free-Cast 3-Hit Wand Combo — No Cooldown):**
     - Rapid, fluid wand-flick spellcasting with a 3-step rhythmic cadence:
       - *Hit 1:* Quick right-to-left flick firing a crisp **Arcane Bolt** (bright cyan-white glyph dart with trailing sparks).
       - *Hit 2:* Reverse left-to-right snap firing a twin **Glyph Shard** volley.
       - *Hit 3:* Forward wrist thrust firing a slightly wider **Arcane Pulse / Piercing Bolt** with a crisp micro-recoil and particle burst.
     - Zero cooldown—players can weave and chain light casts freely without waiting on timers.
   - **Heavy Attack (Free-Cast High-Impact Spell — No Cooldown):**
     - Dramatic two-beat wand sweep/surge unleashing a heavy **Arcane Wave / Eldritch Blast** (dense, bright ASCII energy arc that pushes grass outward via `world.gust`, lights up nearby trees/stones, and deals heavy stagger/damage).
     - Zero cooldown—always ready to cast freely (keeping cast animation snappy and cancelable into dodge/movement cleanly).
   - **Keep Existing Spell Slots (e.g., Spell #1 Blue-Fire Ring):**
     - Ensure existing special spells (like the sweeping blue-fire protective circle) integrate seamlessly with the new wand-only posture and have no frustrating lockout timers.

3. **Wizard / Witch Movement & Stance Overhaul:**
   - Replace heavy sword-fighter stances with a graceful, poised **spellcaster silhouette**:
     - **Idle:** Relaxed athletic stance, wand held ready at a natural angle with subtle wrist poise and a faint ambient tip glow; off-hand balanced naturally.
     - **Walk / Run / Strafe:** Smooth, agile locomotion with upper-body wand aim blending, natural shoulder/elbow articulation, and subtle robe/cloak sway.
     - **Cast Transitions:** Clean anatomical elbow flexion, wrist flicks, and torso twist during casts—no stiff robotic arms or snapping back to idle.

---

### STEP 3: EXTREMELY REALISTIC 3D ASCII OWL COMPANION (READY FOR FUTURE LETTERS)

Create a modular, hyper-realistic **3D ASCII Owl** companion (e.g., `src/entities/owl.js`) rendered through AVADRA's native `createAsciiObjectMaterial` / glyph style:

1. **Anatomically Detailed Articulated Mesh:**
   - Build a cohesive, lifelike owl silhouette with proper joint hierarchy:
     - **Head** (independent yaw/pitch tracking so the owl subtly turns its head to look at the player, spells, or nearby landmarks), small **ear tufts**, curved **beak**, and softly **glowing golden-amber eyes**.
     - **Plumage Body** (softly layered brown/cream/snowy-owl glyph shading with subtle breast mottling).
     - **Articulated Wings (Left & Right):** Separate **inner wing (shoulder)** and **outer wingtip (wrist/primary feathers)** pivots so wingbeats bend realistically instead of flapping like flat cardboard boards.
     - **Fanned Tail** (pitches/spreads slightly when braking or banking) and **tucked/extended talons**.

2. **Realistic Flight & Behavior State Machine:**
   - **Soaring & Circling:** When the player runs or rides the horse, the owl glides smoothly overhead or alongside, banking into turns, alternating authentic **power downstrokes** (outer wing folding slightly on upstroke, sweeping wide on downstroke) with calm **gliding coasts**.
   - **Perching & Idle:** When the player stops for a few seconds, the owl swoops down gracefully—flaring its wings and spreading its tail to brake—and lands on a nearby standing stone, lantern post, or hovers/perches close to the player's shoulder.
   - **World Reactivity:** Startles into a quick climb when lightning strikes or a heavy spell erupts, shedding 2–3 tiny drifting feather glyphs (`~` `'`).
   - **Future-Ready Letter Hook:** Include a clean, unused state/method hook (e.g., `owl.setCarryingLetter(bool)` / `owl.deliverMessage(text)`) so letter and message delivery can be wired in later without rewriting the owl.

---

### STEP 4: HORSE OVERHAUL — FULL STEERING, FLUID ANATOMY & HIGH SPEED

Completely fix and upgrade the **Horse** so riding across the massive open world feels thrilling, responsive, and natural:

1. **Fix Steering & Controls Completely (Desktop + Mobile):**
   - Diagnose and fix why the horse currently only moves straight forward and ignores left/right steering.
   - Implement **full, responsive 360° / left-right steering** working seamlessly on both **Keyboard (WASD / Arrow keys)** and **Mobile touch joystick/controls**.
   - Support smooth **acceleration, braking/reversing, tight turning at slow speeds, and wide sweeping arcs at full gallop**.
   - Make mounting and dismounting smooth and reliable.

2. **High-Speed Exploration Tuning:**
   - Significantly **increase the horse's trot and top gallop speed** so exploring large maps like `i++` feels fast, powerful, and exhilarating.
   - Add kinetic speed feel: kicking up subtle hoof-dust / grass-trample gusts (`world.gust` / `uPushers`), gentle camera pull-back or subtle FOV/follow-lag smoothing at full gallop.

3. **Fluid, Realistic Horse Rig & Gait Animation (Fix Stiffness):**
   - Replace any stiff sliding/rocking animation with a **multi-gait procedural skeleton**:
     - **Articulated 4-Leg Kinematics:** Separate upper leg (shoulder/hip) and lower leg (knee/hock + hoof) bends driven by realistic phase offsets for **Idle (breathing, occasional head nod/tail swish) → Walk → Trot → Full Gallop**.
     - **Body Dynamics:** Natural spinal pitch, vertical stride bounce, **neck & head bob synced to the gallop**, **flowing tail and mane physics**, and **body banking/leaning smoothly into left/right turns**.
     - **Rider Alignment:** Seat the Wizard/Witch cleanly in the saddle with subtle hip/torso absorption matching the horse's stride (no floating or clipping through the horse).

4. **Proper Horse Collision (No Walking Through Objects):**
   - Wire the mounted horse into `colliders` so it **cannot walk straight through trees, standing stones, arches, or boulders**.
   - Use smooth **circle-slide collision resolution** so brushing past a tree trunk glides cleanly along it instead of dead-stopping or clipping inside.

---

### STEP 5: VERIFICATION & REPORTING
1. Ensure every glyph used by the new spells, owl, and horse effects exists in the glyph atlas (`tests/glyphcheck.mjs`).
2. Keep draw calls and particle counts mobile-friendly.
3. Run `node tests/run.mjs` and `node tests/glyphcheck.mjs` and fix every error/warning until 100% pass.
4. Provide a clear summary covering:
   - All files created/modified.
   - How Wizard/Witch pure spellcasting is routed vs. preserved Knight/Grim sword combat.
   - How to summon/observe the Owl and how the horse controls & speed are tuned.
