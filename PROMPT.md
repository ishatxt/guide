# MASTER PROMPT: OFFICIAL `AVADRA` (`ishatxt-ascii`) HOMEPAGE — CLEAN ASCII DESIGN & OS-DETECTED DOWNLOADS

You are the Lead Frontend Designer & Web Engineer building the official **Homepage / Landing Page** for **AVADRA** (`ishatxt-ascii`), a 3D ASCII Wizard Action RPG.

### OFFICIAL LINKS (USE THESE EXACT URLS)
- **Playable Web Game / Website:** `https://ishatxt.github.io/ascii/`
- **GitHub Repository:** `https://github.com/ishatxt/ascii/`
- **GitHub Releases (Downloads):** `https://github.com/ishatxt/ascii/releases/latest`

---

### STEP 1: INSPECT THE REPO FIRST (DO NOT OVERWRITE THE GAME)
Before writing code:
1. Check `index.html`, `package.json`, and the root folder structure of `ishatxt-ascii`.
2. **CRITICAL:** Do NOT overwrite or break the playable game entry point at `https://ishatxt.github.io/ascii/`. Create the homepage cleanly as a self-contained site folder (e.g., `website/index.html`, `website/style.css`, `website/main.js`) or a dedicated `home.html` with zero dependency on external build steps so it can be hosted directly or deployed via GitHub Pages.
3. Read `CLAUDE.md` / `README.md` (if present) to ensure all game names, realms, and class details match the live game accurately.

---

### STEP 2: VISUAL DIRECTION — FULL, CLEAN, MODERN ASCII AESTHETIC
Design the site to feel like an **elite, minimal, dark-arcane ASCII grimoire / terminal**—not a generic rounded SaaS template:
- **Color Palette:**
  - Deep obsidian background (`#06070a` / `#0b0e14`)
  - Crisp off-white / silver monospace body text (`#d8e1eb`)
  - Signature **AVADRA Blue-Fire** primary accent (`#38bdf8` / `#00d2ff`)
  - Secondary **Morning Sanctuary Amber-Gold** accent (`#f59e0b`) and muted ash borders (`#243040`)
- **Typography & Borders:**
  - Load a crisp monospace font (`JetBrains Mono` or `IBM Plex Mono` with system monospace fallback).
  - Use authentic **ASCII / Unicode box-drawing borders** (`┌─┐ │ └─┘`, `╔═╗`, `├──┤`), subtle scanline/grid polish, and clean alignment.
  - Zero clutter, zero generic stock icons—use clean ASCII glyphs (`✦`, `⚡`, `»`, `[#]`, `~`) for UI markers.
- **Subtle Live ASCII Canvas Background:**
  - Add a lightweight, full-bleed `<canvas>` behind the hero that gently animates drifting **blue-fire embers, faint falling rain/autumn glyphs, and soft mouse-reactive shimmer**.
  - Must stay silky-smooth on mobile and automatically pause/simplify if `prefers-reduced-motion: reduce` is enabled.

---

### STEP 3: AUTOMATIC OS DETECTION & SMART DOWNLOAD HUB
Build a clean, reliable client-side **OS Detector** (`detectOS()`) using `navigator.userAgentData?.platform` with a thorough `navigator.userAgent` fallback:

1. **Supported Platforms:**
   - **Windows** (`windows`) → Suggests Windows build (`.exe` / `.zip`)
   - **macOS** (`macos`) → Suggests macOS build (`.dmg` / `.zip`)
   - **Linux** (`linux`) → Suggests Linux build (`.AppImage` / `.tar.gz`)
   - **Mobile (Android / iOS)** → Detects mobile and promotes **"PLAY INSTANTLY IN BROWSER"** (`https://ishatxt.github.io/ascii/`) as the primary button while still offering desktop download links below.

2. **Smart Download UI Behavior:**
   - Display a subtle live detection readout: e.g., `[ DETECTED SYSTEM: LINUX ]` (or `WINDOWS`, `MACOS`, `MOBILE`).
   - Automatically highlight the **matching OS download button** as the primary download CTA (e.g., `» DOWNLOAD FOR WINDOWS`, `» DOWNLOAD FOR MACOS`, `» DOWNLOAD FOR LINUX`).
   - Always keep a prominent **"PLAY IN BROWSER"** button linking directly to `https://ishatxt.github.io/ascii/` and a **"VIEW ON GITHUB"** button linking to `https://github.com/ishatxt/ascii/`.
   - Directly below the main button, include clean **platform tabs / switcher pills** (`[ Windows ] [ macOS ] [ Linux ] [ Source ]`) so any visitor can manually switch and download for another OS in one click.
   - **Easy Release Wiring:** Put all download URLs in a single clean `DOWNLOAD_CONFIG` object at the top of `main.js` (defaulting cleanly to `https://github.com/ishatxt/ascii/releases/latest` and `https://github.com/ishatxt/ascii/archive/refs/heads/main.zip`), plus an optional lightweight fetch to `https://api.github.com/repos/ishatxt/ascii/releases/latest` (with graceful offline/rate-limit fallback) to display the latest version tag and matching installer assets automatically when releases exist.

---

### STEP 4: HOMEPAGE SECTIONS (CLEAN, HIGH-IMPACT STRUCTURE)

1. **Sticky Minimal ASCII Navigation Bar:**
   - Left: `[ AVADRA ]` wordmark.
   - Right: `PLAY` (`https://ishatxt.github.io/ascii/`), `DOWNLOAD` (`#download`), `FEATURES` (`#features`), `REALMS` (`#realms`), `GITHUB` (`https://github.com/ishatxt/ascii/`).
   - Clean mobile menu toggle on small screens.

2. **Hero Section:**
   - Crisp, responsive **ASCII Art Logo** for `AVADRA` (scales cleanly on mobile without breaking or causing horizontal scroll).
   - Short, atmospheric tagline: *"A 3D ASCII Wizard Action RPG. Weave blue fire, ride across a living day–night realm, and duel in real time."*
   - Primary CTA cluster:
     - **OS-Detected Download Button** (auto-matches Windows / macOS / Linux, or Play Now on mobile)
     - **Play Live in Browser** → `https://ishatxt.github.io/ascii/`
     - **GitHub Repo** → `https://github.com/ishatxt/ascii/`

3. **ASCII Showcase Frame (`[ LIVE PREVIEW ]`):**
   - A clean terminal-bordered showcase viewport featuring an interactive **live mini ASCII blue-fire spell ring animation** (clickable/hoverable to pulse runes) with clean hooks/placeholders so screenshots or gameplay clips can be dropped in easily.

4. **Core Features Section (`#features`):**
   - 4 crisp box-bordered ASCII cards:
     - **01 // PURE SPELLCRAFT:** Zero-cooldown wand combos, sweeping 360° blue-fire rings, and scorch shockwaves.
     - **02 // LIVING REALM (`i++`):** Seamless Morning → Afternoon → Evening → Night cycle, morning god-rays, shimmering ASCII water reflections, and storm lightning.
     - **03 // MOUNT & FAMILIAR:** Full-speed steerable horse riding and an articulated 3D ASCII Owl soaring overhead.
     - **04 // MULTIPLAYER REALMS:** Room-code Co-op exploration, Wizard Duels, and Co-op Boss Raids right from the browser.

5. **Realms & Classes Interactive Terminal Tabs (`#realms`):**
   - Clean ASCII tab switcher letting visitors preview:
     - **Realms:** `i++ Pilgrimage`, `Verdant Field`, `Cinderwood Hollow`, `Ashfall Courtyard`, `The Obsidian Throne`
     - **Classes:** `Wizard` (Pure Spellcaster), `Witch` (Pure Spellcaster), `Knight` (Sword-Fighter), `Grim` (Sword-Fighter)

6. **Dedicated Download & Quick-Run Section (`#download`):**
   - Full OS-detected download panel with tabs for **Windows**, **macOS**, **Linux**, and **Play in Browser**.
   - Includes a clean **Run from Source** terminal block with a working **one-click Copy button**:
     ```bash
     git clone [https://github.com/ishatxt/ascii.git](https://github.com/ishatxt/ascii.git)
     cd ascii
     ```

7. **Clean ASCII Footer:**
   - Direct links to **Play AVADRA** (`https://ishatxt.github.io/ascii/`), **GitHub Repository** (`https://github.com/ishatxt/ascii/`), **Releases** (`https://github.com/ishatxt/ascii/releases`), and **Issues** (`https://github.com/ishatxt/ascii/issues`).

---

### STEP 5: RESPONSIVENESS, POLISH & VERIFICATION
- Test layout responsiveness for **Desktop (1440px+)**, **Tablet**, and **Mobile (375px)**—zero horizontal overflow on ASCII art or terminal blocks.
- Ensure keyboard accessibility, clear focus outlines, fast load time, and zero console errors.
- Confirm existing game files and tests (`node tests/run.mjs`, `node tests/glyphcheck.mjs`) remain 100% untouched and passing.
- Provide a short summary of all files created, how to preview the homepage locally, and where to paste direct `.exe` / `.dmg` / `.AppImage` release links in `DOWNLOAD_CONFIG`.
