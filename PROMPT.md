# MASTER EXECUTION PROMPT — `wire` v3.0 FLAGSHIP DASHBOARD, LOGO & MOTION REBUILD (MAX EFFORT)

You are operating as a **Principal Creative Technologist, Staff Design Engineer, Brand Identity Designer, and Motion Director** inside Claude Code. Your mission is to completely rebuild the **`wire` v3.0** embedded dashboard (`crates/wire-daemon/assets/dashboard.html`), redesign its **SVG logo & visual identity**, engineer a **cinematic logo-to-dashboard opening animation**, and **autonomously verify the entire result in a real Chrome browser** until every pixel, transition, and interaction is an unmistakable **10/10 masterpiece**.

Do **NOT** cut corners, do **NOT** leave placeholder stubs, and do **NOT** settle for generic "AI slop" UI. Execute every phase below sequentially with maximum craft and strict adherence to every installed skill.

---

## PHASE 0 — MANDATORY SKILLS INSTALLATION & STRICT ACTIVATION
Before writing a single line of code, run ALL of the following commands in the workspace to install the required design, dashboard, logo, and motion skills, plus any missing dependencies needed for browser verification:

```bash
npx skills add [https://github.com/vercel-labs/skills](https://github.com/vercel-labs/skills) --skill find-skills
npx skills add [https://github.com/anthropics/skills](https://github.com/anthropics/skills) --skill frontend-design
npx skills add [https://github.com/heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) --skill hyperframes-animation
npx skills add [https://github.com/leonxlnx/taste-skill](https://github.com/leonxlnx/taste-skill) --skill design-taste-frontend
npx skills add [https://github.com/nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) --skill ui-ux-pro-max
npx skills add [https://github.com/anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) --skill build-dashboard
npx skills add [https://github.com/kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill) --skill logo-design
npx skills add [https://github.com/rknall/claude-skills](https://github.com/rknall/claude-skills) --skill 'SVG Logo Designer'
npx skills add [https://github.com/iart-ai/motion-design-skills](https://github.com/iart-ai/motion-design-skills) --skill logo-animation

STRICT RULE: After installing, read and load the instructions from EVERY installed skill (frontend-design, design-taste-frontend, ui-ux-pro-max, build-dashboard, hyperframes-animation, logo-design, SVG Logo Designer, and logo-animation). Explicitly apply their typography, spacing, motion curves, SVG construction, and anti-slop rules across every phase below.
PHASE 1 — REPOSITORY AUDIT & BACKEND PRESERVATION
 * Inspect crates/wire-daemon/assets/dashboard.html and crates/wire-daemon/src/ (admin.rs, server.rs, metrics.rs, etc.) to map every existing API endpoint, SSE event name, and WebSocket route (/api/stats, /api/metrics/history, /api/jails, /api/keys, /api/tasks, /api/undo, /api/tunnels, /api/notify, /api/fleet, /api/plugins, /api/traces, /api/index/stats, /api/ws/shell/{slug}, etc.).
 * GPU & System Telemetry Check: Check if /api/stats and /api/metrics/history expose GPU utilization (gpu_percent, gpu_name, gpu_temp_c). If not, add a lightweight, zero-bloat, cross-platform non-blocking reader in wire-daemon (e.g., querying nvidia-smi / Linux /sys/class/drm when available with a clean null / N/A fallback so it never slows down the daemon or breaks CI on headless machines) AND ensure the UI renders real live values gracefully.
 * Zero Broken Links: Ensure every GitHub URL points strictly to https://github.com/ishatxt/wire and https://ishatxt.github.io/wire.
 * Single-File Embedded Constraint: crates/wire-daemon/assets/dashboard.html MUST remain a 100% self-contained single file embedded via include_str!("../assets/dashboard.html") — zero external CDN runtime dependencies, zero Node.js required at runtime, instant local load.
PHASE 2 — COMPLETE LOGO REDESIGN (logo-design + SVG Logo Designer SKILLS)
Apply the installed logo-design and SVG Logo Designer skills to replace the old wire mark with an iconic, ultra-clean, precision-engineered SVG logo:
 * Design Direction: A razor-sharp geometric W conduit/monogram built on a strict mathematical grid—minimal, balanced, recognizable at 16px favicon scale AND breathtaking at 120px splash-screen scale. Incorporate a subtle Nothing OS dot-matrix node (a crisp micro-dot or 3-dot signal pulse in Blush Pearl #F2B5D4) to tie the hardware-OS identity together.
 * Clean SVG Craft: Hand-crafted <svg> paths with explicit viewBox, clean stroke/path geometry (ready for stroke-dashoffset animation), zero bloated metadata.
 * Sync Across Assets: Update the logo consistently in crates/wire-daemon/assets/dashboard.html (sidebar, favicon data-URI, splash screen, welcome guide) and any matching SVG asset files (site/favicon.svg, AppDir/wire.svg in .github/workflows/release.yml, etc.).
PHASE 3 — CINEMATIC OPENING LOGO ANIMATION (logo-animation + hyperframes-animation SKILLS)
When the dashboard opens, engineer a butter-smooth, jaw-dropping ~1.4s cinematic boot sequence that feels like booting a flagship piece of hardware—choreographed strictly with GPU-composited transform, opacity, clip-path, and stroke-dashoffset at 60/120fps:
 * 0ms – 350ms (Void & Precision Trace): Full-screen deep obsidian veil (#050506) with a faint radial dot-matrix grid breathing in. The new wire SVG logo draws itself cleanly along its geometric conduit paths (stroke-dashoffset with custom spring/cubic-bezier easing cubic-bezier(0.16, 1, 0.3, 1)).
 * 350ms – 750ms (Ignition & Signal Pulse): The Blush Pearl (#F2B5D4) signal dot ignites with a tight specular halo; a crisp micro-typewriter/dot-matrix status line flashes beneath (WIRE // MCP DAEMON · ONLINE) while a thin horizontal light beam sweeps across the logo mark.
 * 750ms – 1350ms (Aperture Zoom-Through & Glass Dissolve): The wire logo scales smoothly upward (scale(1) -> scale(2.8)) as the obsidian veil blurs and dissolves (opacity: 0, filter: blur(18px)), seamlessly revealing the dashboard underneath.
 * 950ms – 1450ms (Staggered Bento Cascade): As the veil clears, the sidebar, Nothing OS dot-matrix telemetry cards, and main performance chart cascade into place with tight 45ms staggered translateY(14px) -> 0 + opacity micro-entrances.
 * UX Polish:
   * Auto-play on fresh session (sessionStorage), allow instant click/Esc skip, respect prefers-reduced-motion: reduce, AND include a Replay Intro trigger in Settings so the user can watch/test it anytime.
PHASE 4 — EXACT VISUAL SYSTEM & GLASSMORPHISM EXTRACTION
Extract and fuse the exact visual craft from the attached reference images + Nothing OS dot-matrix hardware language:
Color & Material Tokens (Exact Extraction)
 * Void & Surface Stack:
   * Deep Canvas: #050506
   * Sidebar & Primary Glass Shell: rgba(11, 11, 14, 0.78) with backdrop-filter: blur(28px) saturate(140%)
   * Frosted Bento Card: rgba(17, 17, 22, 0.62) with backdrop-filter: blur(20px)
   * Elevated Glass / Inputs / Tooltips: rgba(24, 24, 30, 0.82)
   * Hairline Specular Borders: 1px solid rgba(255, 255, 255, 0.08) + top inner light catch inset 0 1px 0 rgba(255, 255, 255, 0.09)
 * Signature Blush Pearl / Rose-Glass Accent (from Reference 1):
   * Primary Rose Pearl: #F2B5D4 · Soft Mauve Glow: rgba(232, 162, 198, 0.22) · Deep Ambient Bloom: rgba(196, 128, 168, 0.14)
   * Applied surgically for premium depth:
     * Left-to-right frosted rose glow inside the active sidebar pill.
     * Subtle bottom-edge ambient bloom on hero CTA cards and the glowing interactive crosshair dot on the area chart.
     * Illuminated highlight LEDs inside the Nothing OS dot-matrix displays.
 * High-Contrast Monochrome Precision (from Reference 2):
   * Stark Pure White #FFFFFF (with #050506 ink) for primary pill buttons and the inverted white X-axis active timestamp pill on the main chart.
   * Typography: #F5F5F7 primary · #8E8E98 secondary · #4D4D56 muted · strict font-variant-numeric: tabular-nums on every number, latency, and percentage.
 * Semantic Status: Soft Mint #34D399 (online/healthy/positive delta) · Champagne Amber #F5D0A9 (guarded/pending) · Coral Rose #FB7185 (panic/error/negative delta).
Heavy, Buttery-Smooth Micro-Interactions (60/120fps)
 * Dual-Layer Mouse-Tracking Glass Spotlight: Track cursor (--mx, --my) via requestAnimationFrame on every bento card to drive both a crisp specular border beam and a subtle frosted rose-white internal sheen.
 * GPU Compositing: Use contain: layout style paint on bento cards, incremental DOM updates on SSE events (cap live log rows cleanly at 100), and requestAnimationFrame for all Canvas/SVG redraws so the UI feels smooth like butter.
PHASE 5 — COMPLETE DASHBOARD ARCHITECTURE (crates/wire-daemon/assets/dashboard.html)
1. Collapsible Frosted Glass Sidebar (252px ↔ 72px)
 * Brand header with the new animated geometric wire SVG logo + collapse toggle.
 * Frosted pill Search... ⌘K command palette trigger (full working keyboard launcher for tabs, actions, copying tunnel URL, toggling Guarded Mode, or triggering Panic Lock).
 * Clean grouped nav (PLATFORM: Dashboard, Repo Jails, Tasks, Time-Travel Undo, Live Terminal · NETWORK & EXT: Fleet Mesh, Tunnels, WASM Plugins, Traces & Flamegraph · SYSTEM: API Keys, Push Alerts, Setup Guide, Settings).
 * Active nav item: frosted glass pill with left-to-right Blush Pearl ambient glow and crisp white label/icon.
 * Bottom pinned Daemon Heartbeat Card (wire v3.0.0, live binary RSS MB, pulsing SSE dot) + tactile PANIC LOCK button.
2. Top Command Header
 * Breadcrumb (Overview / Mission Control) + live compact telemetry pills (ONLINE, LATENCY, CPU, RAM, TUNNEL 1-click copy).
 * Segmented glass switcher (Overview | Live Feed | Telemetry), Turbo / Guarded mode toggle, notification bell (badge for pending guarded approvals), and stark-white Setup Guide ↗ + + New Key buttons.
3. Mission Control Bento Grid (Heavy, Clean, Zero Clutter)
 * Slide-Down Guarded Approval Banner: Appears smoothly whenever an AI action pauses for approval—syntax-colored diff/command preview, dot-matrix countdown bar, Approve / Deny buttons.
 * Row 1 — 4 Nothing OS Animated Dot-Matrix Hardware Widgets (Pure Canvas/SVG):
   Matte obsidian tiles (border-radius: 18px, faint #1C1C22 LED matrix backdrop, crisp glowing #FFFFFF + #F2B5D4 active dots):
   * GPU USAGE — Dot-matrix % readout + segmented LED bar + GPU model/temp subtitle (cleanly adapts to CPU/NPU fallback if no discrete GPU is detected).
   * RAM USAGE — Dot-matrix GB readout + animated dot-matrix spectrum bars + wire tiny binary RSS (~4.5 MB) badge.
   * MCP SPEED / LATENCY — Dot-matrix ms readout + live scrolling dot-matrix ECG pulse waveform + WARM SHELL ACTIVE tag.
   * TOTAL MCP CALLS — Dot-matrix counter + live req/min + mint/coral delta pill.
 * Row 2 — Signature Full-Width Interactive Area Chart ("Wire Throughput & Speed"):
   * Smooth white-to-blush-pearl bezier curve with soft rose-obsidian gradient fill beneath, crisp horizontal gridlines, metric pills (Latency ms | Requests | CPU % | RAM), and time window pills (1M | 5M | 15M | 1H).
   * Interactive Hover Crosshair: Snaps a razor-thin vertical white line, a glowing #F2B5D4 pearl node dot, a solid stark-white pill (#FFFFFF bg, #050506 text) directly on the X-axis timestamp, and a frosted glass floating tooltip showing exact timestamp, metric value, and delta badge.
 * Row 3 — Split Bottom Bento Grid:
   * Left (60%) — Live Activity, Diff Viewer & Management Card: Underline tabs (All | Edits | Shell | Git | Undo), segmented horizontal status distribution bar, clean hairline rows with expandable line-numbered red/green unified diff viewer and 1-click Undo.
   * Right (40%) — Tool Usage Vertical Striped Bar Chart + Fleet/Terminal Quick Card: Clean monochrome vertical rounded bars with subtle diagonal hatch track textures (READ, EDIT, SHELL, GIT, WASM) plus quick jump actions.
4. Built-In Beginner Setup Guide (Modal on First Visit + Dedicated "Setup Guide" Tab)
Make wire effortless for first-time users and vibe coders:
 * Interactive 4-Step Checklist with Live Status Pills (Done / Active / Pending):
   * Mount a Repo Jail — 1-line plain-English explanation + inline button to add/view your first allowed project folder.
   * Generate an API Key — 1-click key creation with instant copy box.
   * Connect Your AI Client — Clean tabbed 1-click copy snippets pre-filled with the active endpoint for Gemini CLI, Claude Desktop / Claude Code, Cursor, and cURL.
   * Turn On Safety Guard — Explains Guarded Mode, Time-Travel Undo, and Panic Kill-Switch with live working switches right inside the guide.
 * Includes a "Don't show automatically on startup" checkbox on the welcome overlay while remaining 1-click accessible forever from the sidebar and top bar.
5. Full Parity Across Every Sub-View
Apply the exact same glassmorphism, dot-matrix accents, mouse-tracking borders, and clean spacing to Repo Jails, Tasks, Time-Travel Undo, Live Terminal (WebSocket Takeover), Fleet Mesh, Tunnels, WASM Plugins, Traces & Pure-SVG Latency Flamegraph, API Keys, Push Alerts, and Settings.
PHASE 6 — AUTONOMOUS CHROME BROWSER SELF-VERIFICATION & POLISH LOOP
Do NOT finish until you have opened and visually inspected the live dashboard yourself in Chrome:
 * Serve crates/wire-daemon/assets/dashboard.html locally (or launch the built wire daemon / a quick local HTTP server with mocked /api/* JSON responses so every chart, dot-matrix widget, approval banner, flamegraph, and table renders live data).
 * Open it in Chrome / Playwright / Puppeteer (install Playwright/Chromium if needed for verification—never add it to Cargo.toml or ship it in the Rust binary).
 * Self-Audit Checklist (Capture & Inspect Screenshots at Desktop 1440×900, Laptop 1280×800, and Mobile 390×844):
   * [ ] Zero Console Errors & Zero Uncaught Exceptions.
   * [ ] Opening Logo Animation: Verify smooth trace, ignition, zoom-through, and clean handoff with zero stuck overlay blocking clicks.
   * [ ] Dot-Matrix Widgets: Verify crisp alignment, zero clipping, readable numbers, and smooth animation for GPU, RAM, Speed, and Calls.
   * [ ] Area Chart Hover: Simulate mousemove across the chart and confirm the vertical hairline, glowing #F2B5D4 node, stark-white X-axis pill, and floating tooltip track cleanly without overflowing edges.
   * [ ] Interactive Navigation: Click through EVERY sidebar tab, open ⌘K Command Palette, open the Beginner Setup Guide, test card hover spotlight, and verify layout alignment.
   * [ ] Anti-Slop Final Pass: If ANY spacing, contrast, border, font size, or alignment looks less than 10/10 in your screenshots, fix it and re-verify in Chrome until spotless.
 * Clean up any temporary test scripts/screenshots so the git working tree stays spotless, run cargo check --workspace (if cargo is available in this environment), and summarize every upgrade and Chrome verification check completed.
 github repo - (https://github.com/ishatxt/wire)
 website - (https://ishatxt.github.io/wire/)
