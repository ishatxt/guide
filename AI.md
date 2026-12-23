# DJ Zak Derdan — build prompt
<!--⁠‌​‌​‌‌‌​‌‌‌‌‌​‌‌​‌​‌​‌‌​‌‌‌​​​​‌‌​​‌​​​‌​‌​‌​‌​‌⁠ uberdesigner prompt format v1 · dj-zak · v1.0.1 -->

## Goal
You're building a five-screen, dark, scrolling website for a fictional deep house DJ called "DJ Zak Derdan" and his new
LP "Gridlock Hypnotics". Screen 1 is a full-screen orange-lit portrait of the DJ in headphones with his name in huge
type across the top; under the mouse the photo ripples outward in rings, splits slightly into red and blue and glows
orange, with a fading orange trail behind the cursor (WebGL). The name comes in letter by letter, rising out of a blur.
A black menu panel drops over the top with three big links whose letters roll on hover. Screen 2 is the artist
statement in five big lines that rise into view; a small photo follows the mouse over the text and inverts it
(difference blend). Screen 3 shows the LP title with the album cover over it in difference blend; the cover tilts in 3D
toward the mouse, a round "Listen to an excerpt" cursor appears over it, and clicking it plays the main theme while a
row of white bars pulses across the screen behind it. Screen 4 is the tracklist on a black-to-orange gradient: each row
plays its excerpt, filling white from the left in difference blend while its time counts down. Screen 5 is the tour
table; hovering a date shows a photo of its city. The template ships **without music**: with no audio file set, every
player runs a silent demo (the bars, fill and countdown animate exactly as if it played). Match everything below
exactly: layout, type, colors, images and motion. Keep the copy and images as given; the user swaps in their own
content afterwards.

## Stack and setup
- Vite + React 19 + TypeScript with `"strict": true` (newer scaffolds keep the compiler options in
  `tsconfig.app.json`: set it there). Plain CSS: one tokens file, one global file, CSS Modules per component. No CSS
  framework, no animation library: every motion is a CSS transition/animation or a small `requestAnimationFrame` loop.
- Create and run:
  ```bash
  npm create vite@latest dj-zak -- --template react-ts   # add --no-interactive if your tool can't answer prompts
  cd dj-zak
  npm install
  npm run dev
  ```
- Folder layout:
  ```
  index.html                        fonts, title, empty favicon, the hero photo preload
  src/main.tsx                      imports the global styles FIRST, then renders <App />
  src/App.tsx                       fetches the hero photo, waits for the fonts, holds the player, page structure
  src/content.ts                    every text, the tracks, the tour dates, the audio paths
  src/styles/tokens.css             all design tokens as CSS variables
  src/styles/global.css             reset, base styles, the .trim / .trim-display text utilities, .pill
  src/lib/useInView.ts              IntersectionObserver hook: true once the element is X% visible
  src/lib/usePlayer.ts              one player for the album and the ten excerpts (audio or silent demo)
  src/components/Letters.tsx        one span per letter, each with its own --delay
  src/components/Hero.tsx           screen 1: photo, name, notes, CTA, intro, scroll parallax
  src/components/HeroRipple.tsx     the WebGL ripple over the hero photo
  src/components/Nav.tsx            clock, menu button, "Buy tickets"
  src/components/Menu.tsx           the drop-down menu panel with rolling links
  src/components/Statement.tsx      screen 2
  src/components/Release.tsx        screen 3: title, album, caption, album cursor
  src/components/Wave.tsx           the bar wave canvas behind the album
  src/components/Tracklist.tsx      screen 4
  src/components/Tour.tsx           screen 5
  src/components/Cursor.tsx         the small round cursor
  ```
  Every component with styles gets its own `*.module.css`.
- **Import order matters:** in `main.tsx` import `tokens.css` and `global.css` before `App`, so the components' rules
  (including their phone rules) come after the global `.trim` utility (`display: block`) and can override it.
- Delete the scaffold leftovers (`App.css`, `index.css`, `src/assets/`, the sample icons in `public/`).
- Page title: "DJ Zak Derdan — Gridlock Hypnotics LP"; meta description: "Classic deep house from DJ Zak Derdan: the new
  LP Gridlock Hypnotics, its tracklist and the Spring / Summer Tour '26 dates."
- `index.html` gets `<link rel="icon" href="data:,">` and
  `<link rel="preload" as="fetch" href="https://assets.uberdesigner.ai/dj-zak/hero.webp" crossorigin>`: the hero photo is
  loaded once with `fetch()` (App turns it into a blob URL for the `<img>` and the WebGL texture reads that same
  `<img>`), so an `as="image"` preload wouldn't be reused. Load every other image only as `<img>`.
- In `main.tsx`, before rendering: `history.scrollRestoration = "manual"; window.scrollTo(0, 0);` so the intro always
  plays on the hero.
- Keep `<StrictMode>`. Every effect cleans up (cancel animation frames, disconnect observers, remove listeners, abort the
  fetch, revoke the blob URL), because StrictMode runs effects twice in development.
- Visual values live in `tokens.css`. Motion numbers live as named constants at the top of the component that uses them.

## Design tokens
**Scale.** All sizes below are design pixels. Desktop (width ≥ 1024 px) is designed at 1440 × 900 per screen:
1 design px = `--u: min(100vw / 1440, 100svh / 900)`. Phones and tablets (width < 1024 px) use a 415-wide layout:
`--u: min(100vw / 415, 100svh / 760)` (swap it in a `max-width: 1023px` media query). Write every size as
`calc(N * var(--u))`. Borders (1 px) and the blur radii of the city photo (8 px) and fallback glow (9 px) are CSS
pixels. The wave canvas needs the unit in JS: measure a hidden probe `div` that is `calc(100 * var(--u))` wide and
divide by 100.

**Frame.** Content sits in a frame `width: min(100%, calc(1440 * var(--u))); margin: 0 auto` (phones: `width: 100%`),
with a page edge of 40 inside it (phones: 20). On very wide screens (2560 × 1080) the frame is centred; the hero photo,
the wave and the tracklist gradient still run full width. Positions below are relative to the frame unless said
otherwise: every section's frame is `position: relative; height: 100%` (and `height: auto` where a phone section is
auto), so the absolute offsets are measured from the frame's top-left. Each desktop screen is a section 900 tall
(`calc(900 * var(--u))`), except the hero, which is `100svh`.

**Strokes.** Figma draws strokes inside a box; CSS borders add to it. Where a row or pill has a border, the bottom (or
all-round) padding is reduced by the border width so the box keeps the design's size, e.g. a row with 20 padding and a
1 px bottom border gets `padding-bottom: calc(20 * var(--u) - 1px)`.

**Colors**
| Name | Value | Role |
|---|---|---|
| black | `#000000` | page (set it on `html` and `body`) |
| white | `#FFFFFF` | text, pills, header rules, icons |
| orange | `#FF630F` | "TOUR '26", "Get Ticket" buttons, pill hover |
| grey | `#949494` | statement note, caption second line, tour table header |
| clock-grey | `#747474` | the clock's zone label |
| pill-text | `#A9A9A9` | equipment pills |
| muted | `rgba(255,255,255,0.5)` | track numbers, excerpt lengths, footer right |
| rule | `#E5E7EB` | tracklist row rules |
| rule-soft | `rgba(229,231,235,0.5)` | tour row rules |
| cursor-fill | `rgba(255,255,255,0.5)` | cursor disc |
| sunset | `linear-gradient(180deg, #000000 0%, #EA4F16 60%, #F6AF60 100%)` | tracklist bottom |
| hero-shade | `linear-gradient(180deg, #000000 0%, rgba(0,0,0,0) 100%)` | top of the hero photo |

**Typography.** Two families from Google Fonts (SIL Open Font License), one stylesheet in `index.html`:
`https://fonts.googleapis.com/css2?family=Geist:wght@400;500&family=Mona+Sans:wdth,wght@87.5,200..600&display=swap`
- Mona Sans (display): https://fonts.google.com/specimen/Mona+Sans — always with `font-stretch: 87.5%` (the
  SemiCondensed width). Weights 200 (ExtraLight), 400, 500 (Medium), 600 (SemiBold).
- Geist (text): https://fonts.google.com/specimen/Geist — 400 and 500.
- Body: `-webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale` (white on black looks too heavy
  without it).

| Style | Family, weight | Desktop size / pitch, tracking | Phone size / pitch |
|---|---|---|---|
| Name "DJ Zak Derdan" | Mona 500 (Derdan 200) | 231, −0.06em | 72 |
| ® | Mona 600 | 40, −0.06em | 16 |
| Statement | Mona 500 | 96 / 88, −0.04em | 40 / 38 |
| Release title | Mona 500 | 180 / 160, −0.04em | 72 / 64 |
| [LP] | Mona 400 | 28, −0.06em | 14 |
| Tour title | Mona 500 | 96, −0.05em | 48 / 44 |
| Menu links | Mona 500 | 96, pitch 118, −0.04em | 56, pitch 76 |
| Body, labels, buttons, table text | Geist 400 | 18 / 20, −0.045em | 16 / 19 (most phone labels use 13) |
| Small (table header, excerpt, duration, availability, album cursor) | Geist 400 | 14, −0.045em | 13 |
| Tour dates | Geist 500 | 18 / 20, −0.045em | 16 |

"Pitch" is the distance from one line's cap top to the next line's cap top. Geist tracking: −0.045em everywhere,
except the hero's subrow and "EQUIPMENT" (−0.035em) and the menu button label (−0.025em).

**Text boxes.** Every text element is trimmed to its cap height and baseline, as in Figma, and every position below is
measured to those edges. In `global.css`:
```css
.trim, .trim-display { display: block; line-height: var(--lh, 1em); text-box: trim-both cap alphabetic; }
.trim-display { font-family: var(--display); font-stretch: 87.5%; }
@supports not (text-box: trim-both cap alphabetic) {
  .trim { margin-block: calc(0.35em - var(--lh, 1em) / 2) calc(0.36em - var(--lh, 1em) / 2); }
  .trim-display { margin-block: calc(0.344em - var(--lh, 1em) / 2) calc(0.385em - var(--lh, 1em) / 2); }
}
```
(Geist: ascent 1.01, descent 0.29, cap height 0.71; Mona Sans: ascent 1.09, descent 0.32, cap height 0.729.) Never
give a `.trim` element `display: flex` (or grid) in a module: `text-box` only trims block containers, so the box
silently grows back to its line height; wrap it instead. Each
trimmed element sets `--lh` to its own line pitch (multi-line text) or leaves `1em` (single lines); it must be a length.
Headings whose lines are separate blocks stack them in a flex column with `gap: calc(pitch − 0.729 × size)`, so cap
tops are one pitch apart. Put `letter-spacing` on the element that has the `font-size`. CSS adds the tracking after
the last letter too, which Figma doesn't: right-aligned text gets `margin-right: <|tracking|>` (0.045em for Geist,
0.06em for the name and ®), centred text `margin-left: −<|tracking|>`.

**Pill** (`.pill` in `global.css`): `display: inline-flex; align-items: center; padding: 16 20` (phones 13 16),
`border-radius: 999px`, white background, black text, body size, `white-space: nowrap`, the label a `.trim` span (so a
pill is 45 tall). Hover (mouse only): orange background, white text, `scale(1.04)`, all 0.25 s
`cubic-bezier(0.44, 0, 0.56, 1)`.

**Easing.** `--ease: cubic-bezier(0.44, 0, 0.56, 1)` (most motion), `--ease-out: cubic-bezier(0.22, 1, 0.36, 1)`.

Set all of these up first as CSS variables in `tokens.css` and use them for every color, font, type size and shared
spacing; one-off positions (a `top: 129`) are written in place as `calc(129 * var(--u))`.

## Assets
| Asset | URL | Used in |
|---|---|---|
| Hero photo (2560 × 1440) | https://assets.uberdesigner.ai/dj-zak/hero.webp | Hero (fetched), ripple texture |
| Statement photo (638 × 638) | https://assets.uberdesigner.ai/dj-zak/statement.webp | Statement hover photo |
| Album cover (868 × 868, title baked in) | https://assets.uberdesigner.ai/dj-zak/album.webp | Release |
| London (360 × 360) | https://assets.uberdesigner.ai/dj-zak/tour-london.webp | Tour row 1 |
| Berlin | https://assets.uberdesigner.ai/dj-zak/tour-berlin.webp | Tour row 2 |
| Paris | https://assets.uberdesigner.ai/dj-zak/tour-paris.webp | Tour row 3 |
| Amsterdam | https://assets.uberdesigner.ai/dj-zak/tour-amsterdam.webp | Tour row 4 |
| Chicago | https://assets.uberdesigner.ai/dj-zak/tour-chicago.webp | Tour row 5 |
| Detroit | https://assets.uberdesigner.ai/dj-zak/tour-detroit.webp | Tour row 6 |
| Play icon (16 × 20, white) | https://assets.uberdesigner.ai/dj-zak/play.svg | Tracklist rows |
| Big play icon (42 × 52, white) | https://assets.uberdesigner.ai/dj-zak/play-lg.svg | Album |

Use these URLs as they are; don't substitute or regenerate them. The server sends CORS headers, so the hero photo can be
fetched from any origin. There is no audio file: see M7.

## Layout — section by section
The page is `<main>` with Hero, Statement, Release, Tracklist, Tour, then the Cursor (fixed). All copy lives in
`content.ts`.

### 1. Hero (`<section id="top">`, height `100svh`, `overflow: hidden`, `isolation: isolate`, black)
Layers, bottom to top:
- **Media** (`position: absolute; inset: 0`), scaled and lifted on scroll (M3): the photo `<img>` (`object-fit: cover;
  object-position: 50% 35%`, full size, `opacity: 0` until decoded, then 1 over 0.6 s `--ease`), and the ripple's host
  `div` (M2) on top of it.
- **Shade:** `position: absolute; top: 0; right: 0; height: 200;
  left: calc((100% − frame width) / 2 + 558u)` (it starts 558 into the frame, just left of the menu, and runs to the
  page's right edge), background hero-shade. Phones: `left: 0`, height 140.
- **Fallback glow** (only shown when WebGL is missing, mouse over the hero): `inset: 0`,
  `radial-gradient(circle 180u at var(--x) var(--y), rgba(255,99,15,0.44), rgba(255,99,15,0.08) 45%, transparent 73%)`,
  `mix-blend-mode: screen; filter: blur(9px)`, opacity 0 → 1 over 0.3 s on hover; `--x`, `--y` = pointer in the hero.
- **Menu panel** (section 1a, z-index 4).
- **Frame** (`position: relative; height: 100%`, no z-index), everything absolutely positioned:
  - **Nav** (z-index 6, above the menu panel): top 28, left/right 40, height 45, `display: flex; align-items: center;
    justify-content: space-between`.
    - Clock: a row with gap 4 of two trimmed spans (18): the zone label in clock-grey ("GMT+4 // LOCAL": the visitor's
      offset from `-getTimezoneOffset() / 60`, one decimal if not whole) and the time in white
      (`toLocaleTimeString("en-GB", { hour: "2-digit", minute: "2-digit", second: "2-digit", hour12: false })`,
      `tabular-nums`), updated every second. Phones: 13, the zone label hidden.
    - Menu button, centred (`left: calc(50% + 0.5u); top: 50%; translate: −50% −50%`), `aria-expanded`,
      `aria-controls="menu"`: a column, items centred, gap 3: the icon, a 34 × 13 row of nine white bars 2 wide, gap 2,
      bottom-aligned, heights 4, 8, 13, 4, 7, 5, 11, 7, 4; then "Menu" (trimmed, 14, tracking −0.025em,
      `margin-left: −0.025em`; phones 13). When the menu is open every bar is 4 tall (height transition 0.28 s
      `--ease-out`).
    - "Buy tickets": a pill, link to `#tour`.
    - Phones: the nav sits at top 20, left/right 20; the pills keep the body size (16).
  - **Name** `<h1 aria-label="DJ Zak Derdan">`: top 129 (cap top), left/right 40, `display: flex; align-items: center;
    justify-content: space-between`, Mona 500, 231, −0.06em, `white-space: nowrap`. Children: "DJ" (a `.trim-display`
    span) and a group 897 wide (`display: flex; justify-content: space-between`) holding "Zak" and "Derdan" (weight
    200, `margin-right: 0.06em`), each a `.trim-display` span. Every letter is its own `inline-block` span from
    `Letters` (`aria-hidden`), for the intro. Phones: top 104, size 72, the group is content-wide with gap 0.12em.
  - **®:** `.trim-display`, Mona 600, 40, −0.06em, `margin-right: 0.06em`, right 40, cap top 129, `aria-hidden`. Phones:
    16, top 86.
  - **Subrow:** top 325, left/right 40, `display: flex; justify-content: space-between`, 18, tracking −0.035em,
    uppercase, nowrap: "Classic deep house musician" and "[ SPEC-01 // DEEP HOUSE ]" (`margin-right: 0.035em`). Phones:
    11, top = 104 + 0.729 × 72 + 18.
  - **Notes:** a trimmed `<p>`, left 40, bottom 28 (its last baseline), width 319, 18 / pitch 20, written as lines with
    `<br>` and an empty line between the two notes:
    "• Analog synthetics, vinyl-only recordings," / "120BPM systemics." / (empty) / "• Open booking list // Spring-Summer" /
    "Tour '26". Phones: bottom 89, width 300, 13 / 17.
  - **CTA** "See schedule": a pill, link to `#tour`, right 40, bottom 28. Phones: left 20, bottom 20.

### 1a. Menu panel (`id="menu"`)
`position: absolute; z-index: 4; top: 0; left: 0; right: 0; height: 507` (phones 360), black, a column of three links
centred horizontally: "Statement" → `#statement`, "Release" → `#release`, "Tour" → `#tour`. Their cap tops are at 121,
239, 357 (pitch 118): each link is `display: flex; line-height: 1`, Mona 500, 96, −0.04em, `margin-left: −0.04em`, and
each letter is a clip span (`display: inline-block; height: 1em; overflow: hidden`) holding a track (a column) of the
same letter twice, each copy `display: block; height: 1em`. With line-height 1 the cap top sits 0.156em below the clip's
top, so: `padding-top: calc(121u − 0.156 × 96u)`, `gap: calc(118u − 96u)`. Phones: 56, pitch 76, first cap top 104.
Closed: `opacity: 0; visibility: hidden; transform: translateY(−24u)`; open: `opacity: 1; visibility: visible;
transform: none`, both ways 0.42 s `--ease` (visibility switches at the end when closing, at once when opening). Closed,
it's `aria-hidden` and `inert`. Clicking a link closes the menu; so does Escape.

### 2. Statement (`<section id="statement">`, height 900)
- "// Artist Statement" (18): left 40, cap top 48.
- **Text block:** `position: absolute; top: 130; left/right: 40`. Inside, a `<p>` with the whole sentence as its
  `aria-label`: a flex column, gap `88 − 0.729 × 96`, Mona 500, 96, −0.04em, nowrap. Five lines, each a clip span
  (`display: block; overflow: hidden; padding: 0.12em 0 0.26em; margin: −0.12em 0 −0.26em`, `aria-hidden`) around a
  `.trim-display` line span:
  1. "Rooted in the golden-era deep house"
  2. "aesthetics of Chicago and Detroit, Zak"
  3. "Derdan crafts stripped-back grooves"
  4. "utilizing original vintage synthesizers"
  5. "and analog mixing desks."
  Put a plain space after each line span (inside its clip) so the phone layout keeps its word breaks.
- **Hover photo:** an `<img>` inside the text block: `position: absolute; z-index: 3; top: 0; left: 0`, 319 × 319,
  `mix-blend-mode: difference`, `pointer-events: none`,
  `transform: translate3d(var(--fx), var(--fy), 0) translate(−45%, −38%)`, `scale: 0.94`, `opacity: 0`,
  `transition: scale 0.42s --ease-out`. While the mouse is over the text block: `opacity: 1; scale: 1` (opacity
  switches at once). `--fx`, `--fy` follow the pointer (M5).
- **Note:** a trimmed `<p>`, left 40, cap top 787, width 319, grey, 18 / 20, four lines with `<br>`:
  "Each composition is structured around" / "raw physical grooves, warm spatial" / "reverbs, and hypnotic basslines
  designed" / "for dark, extended club sets."
- **Equipment:** right 40, cap top 782, a column aligned right, gap 20: "EQUIPMENT" (18, −0.035em, `margin-right:
  0.035em`), then a row of pills with gap 4: "Drum machine", "Poly synth", "Bass synth". Each pill: padding
  `calc(16u − 1px)` all round, a 1 px white border, `border-radius: 999px`, pill-text colour, 18, the label a `.trim`
  span: 45 tall in all, like the design. Not interactive.
- Phones: height auto, padding 64 20 (normal flow); kicker 13; the text 32 below it at 40 / pitch 38, the lines run
  together and wrap: the `<p>` becomes a trimmed block (`display: block; white-space: normal; line-height: 38u;
  text-box: trim-both cap alphabetic`), the clips and lines `display: inline` (no transform; `--lh` 38u on the lines);
  no hover photo; note 48 below, 13 / 17; equipment 32 below, aligned left, gap 16, pills wrap, padding 13 14, 13.

### 3. Release (`<section id="release">`, height 900, `isolation: isolate; overflow: hidden`)
- **Wave:** a full-width `<canvas>` (`position: absolute; z-index: 1; left: 0; width: 100%; top: 620; height: 54`,
  `pointer-events: none`), plus its unit probe (that's where the design puts it: lower than the album's centre). Hidden (`opacity: 0`) until the main theme plays, then
  opacity 1, 0.4 s `--ease` both ways. Drawn by M8.
- Frame:
  - "// Latest Release & Set Showcase" (18): left 40, cap top 48. "RELEASING MAY '26 // VINYL & DIGITAL" (18): left
    1081, cap top 48. Both nowrap.
  - **Title** `<h2 aria-label="GRIDLOCK HYPNOTICS">`: top 157, `left: calc(50% − 404u)`, width 808, a column, items
    centred, gap `160 − 0.729 × 180`, Mona 500, 180, −0.04em, nowrap: "GRIDLOCK" and "HYPNOTICS" as `.trim-display`
    spans (`margin-left: −0.04em`), every letter its own inline-block span (M6). "[LP]": `.trim-display`, Mona 400, 28,
    −0.06em, `margin-right: 0.06em`, `position: absolute; right: 0; top: calc(13u − 0.3645 × 28u)` (its cap centred 13
    below the title's top), `aria-hidden`.
  - **Album:** a `<button>` (`aria-label` "Play the main theme" / "Pause the main theme", `data-cursor="hide"`):
    `position: absolute; z-index: 3; top: 320; left: calc(50% − 217u)`, 434 × 434, padding 0,
    `mix-blend-mode: difference`, `transform: perspective(850u) rotateX(var(--rx)) rotateY(var(--ry))`,
    `transition: transform 0.12s cubic-bezier(0.22, 0.8, 0.3, 1)`. Inside: the cover image (full size), and centred
    on it (`top/left: 50%; translate: −50% −50%`) either the big play icon (42 × 52) or, while playing, a pause icon:
    two white bars 13 × 48, radius 2, gap 8. Click: toggle the main theme (M7).
  - **Caption:** top 794, full width, a column, items centred, gap 12, 18, nowrap, each line trimmed with
    `margin-left: −0.045em`: "Listen to Promotional Mix" (white), "10 Tracks // 66 Mins Running Time" (grey).
- **Album cursor** (in the section, not the frame): `position: absolute; z-index: 20; top: var(--cy); left: var(--cx)`,
  100 × 100 circle, 1 px white border, a column centred, gap `12u − 0.71 × 14u`, two trimmed spans (14):
  "Listen to", "an excerpt". `opacity: 0; transform: translate(−50%, −50%) scale(0.68); pointer-events: none`,
  transitions opacity 0.22 s `--ease` and transform 0.38 s `--ease-out`. While the album is hovered (mouse only;
  `.release:has(.album:hover) .cursor`): opacity 1, `scale(1)`. `--cx`, `--cy` = pointer position in the section.
- **Tilt:** on `pointermove` over the section (mouse only), with x, y = pointer position in the section from −0.5 to 0.5:
  `--rx = y × −24.2deg`, `--ry = x × 30.8deg` on the album; on `pointerleave` both back to 0.
- Phones: height 600, the wave's top 313 (so it centres on the album), kickers 13, date at left 20, cap top 62 (kicker
  at 40); title 72 / 64 at top 120, `left: 50%; width: max-content; translate: −50% 0` (so "[LP]" sits at its top right:
  `top: −0.3645 × 14u; right: −4u`); album 280 at top 200; caption 13 at top 512; no album cursor.

### 4. Tracklist (`<section aria-label="Tracklist">`, height 900)
- **Sunset:** `position: absolute; left: 0; right: 0; bottom: 0; height: 459`, background sunset (full width).
- Frame: padding 60 40 0, in normal flow:
  - "TRACKLIST" (18, trimmed).
  - Table (`role="table"`), 16 below. Columns (all rows `display: flex; align-items: center; gap: 16`):
    number 40 wide · play control 16 × 20 · title (flex 1, nowrap) · excerpt 80 wide, right · duration 80 wide,
    right (excerpt and duration `tabular-nums`, `padding-right: 0.045em`).
  - Header row: padding 16 on top and sides, `calc(16u − 1px)` at the bottom, a 1 px white bottom border, and right
    under it a second 1 px rule in rule colour (`box-shadow: 0 1px 0 #E5E7EB; margin-bottom: 1px`); 14, white, gap 16:
    "#" (40 wide), "Track name" (flex 1, so it starts 72 from the table's left), "Example" (67 wide, left-aligned),
    "Duration" (content width, `margin-right: 0.045em`). The header has no play column, so it doesn't line up with
    the row cells below: that's the design ("Example" starts at about x 1252 while the excerpt values end at 1288).
  - Ten rows: padding 20 on top, 16 at the sides, `calc(20u − 1px)` at the bottom, a 1 px bottom border in rule colour (the
    last row none, padding-bottom 20), so every row is exactly 60 tall. `position: relative; isolation: isolate`.
    Cells: the number "01"–"10" (14, muted);
    the play `<button>` (`aria-label` "Play the excerpt of …" / "Pause the excerpt of …") showing the play icon
    16 × 20, or while playing a pause icon: two white bars 4.73 × 17.73, radius 1, gap 3.54; the title (18, white,
    nowrap; don't clip it with `overflow: hidden`: on a trimmed cap-to-baseline box that cuts off the descenders); the
    excerpt length "mm:ss" (14, muted; while playing white, counting down the remaining time, rounded up); the
    duration (14, white).
  - The fill: an empty span in each row, `position: absolute; z-index: 1; top: 0; bottom: −1px; left: 0;
    width: var(--progress)`, white, `mix-blend-mode: difference`, `pointer-events: none`. `--progress` is 0% except on
    the playing row (progress × 100%).

    | # | Title | Excerpt | Duration |
    |---|---|---|---|
    | 01 | Midnight Horizon (Original Mix) | 00:32 | 07:42 |
    | 02 | Subterranean Cables (Dub) | 00:43 | 06:18 |
    | 03 | Detroit Wire (Classic Echo Cut) | 00:40 | 08:05 |
    | 04 | Dusty Faders (Studio Jam) | 00:42 | 05:51 |
    | 05 | Echoes in the Grid (Live Edit) | 00:41 | 07:12 |
    | 06 | Low Frequency Drift (Deep Mix) | 00:41 | 08:30 |
    | 07 | Signal Loss (Reprise) | 00:44 | 04:22 |
    | 08 | The Last Transmission (Outro) | 00:38 | 03:10 |
    | 09 | Resonant Horizon (Extended Mix) | 00:39 | 09:44 |
    | 10 | Static Pulse (Bonus Track) | 00:46 | 06:00 |
  - Bottom row: `position: absolute; top: 815; left/right: 40; height: 45`, space-between, centred: "HEAR IT LIVE –
    SUMMER TOUR '26" (18, trimmed) and the pill "View Schedule" (padding 16 24, link to `#tour`; on hover it keeps white
    with black text and only scales).
- Phones: height auto, padding-bottom 32, the sunset 50% tall; frame padding 48 0 0; kicker 13 with 20 side margins; no
  header row and no excerpt column; rows padding 16 20, gap 12, number 22 wide at 12, title 13, duration auto at 12;
  bottom row in flow, margin 48 20 0, 13, the pill padding 13 16.

### 5. Tour (`<section id="tour">`, height 900)
- **Title** `<h2>` (`.trim-display`, `aria-label="SPRING / SUMMER TOUR '26"`): left 40, cap top 48, Mona 500, 96,
  −0.05em, nowrap; two spans "SPRING / SUMMER " (white) and "TOUR '26" (orange), every letter its own inline-block span
  (M9).
- "// TOUR DATES" (18): right 40, cap top 48, `margin-right: 0.045em`.
- **Table:** top 198, left/right 40. Rows `display: flex; align-items: center; gap: 32`; columns: date 180 · location
  240 · venue flex 1 · availability 160 · registration 140 (content right-aligned).
  - Header: padding 20 on top, `calc(20u − 2px)` at the bottom, none at the sides, a 2 px white bottom border, grey, 14:
    "DATE", "LOCATION", "VENUE / SYSTEM SETUP",
    "AVAILABILITY", "REGISTRATION" (right-aligned, `padding-right: 0.045em`).
  - Six items. Each item is a wrapper (`position: relative`, no z-index) holding the row and the city photo. The row:
    padding 16 on top, `calc(16u − 1px)` at the bottom, none at the sides, a 1 px bottom border in rule-soft, no
    min-height: a row with a "Get Ticket" button is 77 tall, the sold-out row 76 (its button is 44), as in the design;
    date in Geist 500 (18), location and
    venue 18, availability 14 ("Available", or "SOLD OUT"); then the button: "Get Ticket": min-height 45, padding 16 20,
    orange, white text 18, radius 999px, hover (mouse) white with black text, 0.3 s `--ease`; or for the sold-out date
    a disabled "Sold Out": height 44, padding 0 24, 1 px white border, transparent. The sold-out row has opacity 0.5.

    | Date | Location | Venue | Availability | Photo |
    |---|---|---|---|---|
    | 12 MAY 2026 | London, UK | Halden Room | Available | tour-london |
    | 19 MAY 2026 | Berlin, DE | Ostkern (Basement) | Available | tour-berlin |
    | 05 JUN 2026 | Paris, FR | Salle Orbe | Available | tour-paris |
    | 12 JUN 2026 | Amsterdam, NL | Kade Vault | Available | tour-amsterdam |
    | 24 JUN 2026 | Chicago, US | Lowfield | Available | tour-chicago |
    | 02 JUL 2026 | Detroit, US | Relay Lounge | SOLD OUT | tour-detroit |
  - City photo (`<img loading="lazy">`): `position: absolute; z-index: 4; top: 50%; left: 836` (its centre, measured
    from the table's left), 180 × 180, `object-fit: cover`, `mix-blend-mode: difference`, `pointer-events: none`,
    `opacity: 0; transform: translate(−50%, −44%) scale(0.96); filter: blur(8px)`; when its item is hovered (mouse):
    `opacity: 1; transform: translate(−50%, −50%) scale(1); filter: none`, all three over 0.42 s `--ease`. The item
    wrapper must not become a stacking context (no z-index, no leftover transform or opacity), so the photo blends with
    the neighbouring rows too.
- Footer: top 847 (cap top), left/right 40, space-between, 18, nowrap: "* General admission doors open at 22:00. Sound
  checking starts 2 hours prior." (white) and "DOCUMENT SYSTEM WIREFRAME V1.0 // ZAK DERDAN" (muted,
  `margin-right: 0.045em`).
- Phones: height auto, padding 64 0 40, frame padding 0 20, everything in flow: the title 48 / pitch 44 in two lines
  (each span `display: block`); "// TOUR DATES" 24 below, 13; table 32 below, no header; each row a grid
  `1fr auto`, gap 10 16, padding 18 0, 13: date (16, weight 500), location, venue stacked in column 1, availability
  hidden, the button in column 2 spanning the three rows, centred (13, padding 13 16; "Sold Out" padding 12 16); no
  city photos; footer 40 below, a column with gap 16, 12 / 15, wrapping.

### 6. Cursor (mouse only: `(hover: hover) and (pointer: fine)`)
Hide the system cursor everywhere (`html, body, body * { cursor: none !important }`). A fixed zero-size anchor
(z-index 100, `pointer-events: none`) moves to the pointer on every `pointermove` (`translate3d(x, y, 0)`, no easing);
centred on it, a 20 × 20 disc with a 1 px white border and cursor-fill. Hidden until the first move, when the pointer
leaves the window or the window blurs, and while the pointer is over anything with `data-cursor="hide"` (the album):
opacity 0.16 s `--ease`. Touch: no custom cursor.

## Motion
### M1 · Loading and hero intro
App fetches the hero photo (`fetch` with an `AbortController`), makes a blob URL and passes it to Hero (if the fetch
fails, it logs the error and passes the plain URL instead). Hero's `<img>` `onLoad` awaits `img.decode()`, marks itself
loaded, hands the element to the ripple and reports "photo done" (race `decode()` against a 1.5 s timeout: it can stall
in a background tab); `onError` reports it too. In parallel App waits for
`document.fonts.load()` of `"semi-condensed 500 1em 'Mona Sans'"`, `"semi-condensed 200 1em 'Mona Sans'"`,
`"semi-condensed 600 1em 'Mona Sans'"`, `"400 1em Geist"` and `"500 1em Geist"` (not `document.fonts.ready`).
`ready` = fonts done and photo done (decoded or failed), or 4 s after mount, whichever is first. The hero gets `data-ready` and, from then (t = 0), CSS
animations with fill `both` (the CTA's is `backwards`, see below), all `--ease`:
- nav: 0.5 s at 0, from `opacity: 0; translateY(−16u)`;
- every letter of the name: 0.5 s from `opacity: 0; translateY(130%); filter: blur(40u)`, starting at
  "DJ" 0.38 s, "Zak" 0.58 s, "Derdan" 0.88 s, +0.1 s per letter within a word;
- subrow: fade 0.5 s at 1.18 s; ®: fade 0.5 s at 1.48 s;
- notes: 0.5 s at 1.55 s, and the CTA 0.5 s at 2.075 s, both from `opacity: 0; translateY(56u)`.
Before `data-ready` all of these are `opacity: 0`. The keyframes only have a `from` step, so after the intro the
elements are back on their own styles. The CTA is itself a pill, so its animation's fill is `backwards`, not `both`: a
`both` fill keeps holding `transform` after the intro, and the hover `scale(1.04)` then snaps instead of easing over
0.25 s. Scrolling isn't locked.

### M2 · Hero ripple (the hard bit; desktop layout and mouse only)
Only when `(min-width: 1024px) and (hover: hover) and (pointer: fine)` matches. Create the `<canvas>` inside the effect
(not in JSX: StrictMode's second mount must not reuse the first one's context), append it to the host div
(`position: absolute; inset: 0; width/height 100%`, `opacity: 0`, opacity 0.45 s `--ease`; set `opacity: 1` after its
first draw, since a WebGL canvas is black before that). `getContext("webgl", { alpha: false, antialias: false })`; if
that, linking or the texture upload fails (wrap `texImage2D` in try/catch: a cross-origin photo without CORS can't be
read), tell Hero to use the fallback glow. A full-screen quad (two triangles over −1…1). Upload the
decoded `<img>` as the texture with `UNPACK_FLIP_Y_WEBGL`, `CLAMP_TO_EDGE`, `LINEAR`. Uniforms: `imageSize` (natural
size), `positionY` 0.35 (matches `object-position`), and each frame `resolution` (canvas px), `mouse`, `trail`,
`strength`, `time` (seconds).
```glsl
// vertex
attribute vec2 position;
varying vec2 vUv;
void main() { vUv = position * 0.5 + 0.5; gl_Position = vec4(position, 0.0, 1.0); }

// fragment
precision highp float;
varying vec2 vUv;
uniform sampler2D image;
uniform vec2 resolution, imageSize, mouse;
uniform vec2 trail[9];
uniform float strength, time, positionY;

vec2 coverUv(vec2 uv) { // object-fit: cover, object-position: 50% (positionY × 100%)
  float rs = resolution.x / resolution.y, is = imageSize.x / imageSize.y;
  vec2 scale = rs < is ? vec2(rs / is, 1.0) : vec2(1.0, is / rs);
  return uv * scale + vec2((1.0 - scale.x) * 0.5, (1.0 - scale.y) * (1.0 - positionY));
}
void main() {
  vec2 uv = vUv;
  vec2 aspect = vec2(resolution.x / resolution.y, 1.0);
  vec2 delta = (uv - mouse) * aspect;
  float dist = length(delta);
  float falloff = smoothstep(0.47, 0.0, dist) * strength;
  vec2 dir = delta / (dist + 0.0001);
  vec2 tangent = vec2(-dir.y, dir.x);
  float wave = sin(dist * 38.0 - time * 2.15) * falloff;
  float secondary = sin(dist * 19.0 + time * 0.7) * falloff;
  vec2 displacement = dir * (wave * 0.00525 + falloff * 0.004) + tangent * secondary * 0.001875;
  vec2 sampleUv = coverUv(uv + displacement);
  vec2 rgbShift = dir * (falloff * 0.0016 + abs(wave) * 0.0012);
  vec3 color = vec3(texture2D(image, sampleUv + rgbShift).r, texture2D(image, sampleUv).g,
                    texture2D(image, sampleUv - rgbShift).b);
  float glow = falloff * (0.10 + 0.08 * (sin(dist * 28.0 - time * 1.5) * 0.5 + 0.5));
  float trailGlow = 0.0;
  for (int i = 0; i < 9; i++) {
    float d = length((uv - trail[i]) * aspect);
    float age = 1.0 - float(i) / 9.0;
    float shimmer = 0.82 + 0.18 * sin(time * 2.0 - float(i) * 0.72);
    trailGlow += (exp(-d * d * 145.0) * 0.48 + exp(-d * d * 420.0) * 0.28) * age * age * shimmer;
  }
  trailGlow = min(trailGlow, 1.35) * strength * smoothstep(0.035, 0.105, dist);
  color += vec3(1.0, 0.22, 0.025) * glow;
  color += vec3(1.0, 0.31, 0.045) * trailGlow * 0.46;
  color += vec3(1.0, 0.58, 0.20) * pow(trailGlow, 1.65) * 0.11;
  gl_FragColor = vec4(color, 1.0);
}
```
- Pointer (`pointermove` on the hero section, `pointerType === "mouse"` only): target = position in the canvas's
  `getBoundingClientRect()` as 0…1, y flipped (`1 − y`), target strength 1; `pointerleave`: target strength 0.
- Every frame, frame-rate independent with `k(a) = 1 − (1 − a)^(dt / 16.667 ms)` (dt capped at 64 ms): the centre eases
  toward the target with `k(0.075)`; strength with `k(0.07)` rising, `k(0.028)` falling; nine trail points each ease
  toward the one before it (the first toward the centre) with `k(0.19 − i × 0.009)`. All start at 0.5, 0.5.
- Canvas size = its CSS size × `min(devicePixelRatio, 2.25)`, re-measured by a ResizeObserver (then redraw). Draw on
  demand: keep the loop running only while the target strength is 1 or the strength is above 0.001, and pause while
  the hero is off-screen (IntersectionObserver); at rest the canvas holds the plain photo. Clean up: cancel the frame,
  disconnect observers, remove listeners, delete program, texture and buffer, `WEBGL_lose_context.loseContext()`,
  remove the canvas.

### M3 · Hero scroll
On scroll and resize (one rAF per change): p = clamp(−hero.top / hero.height, 0, 1); the media layer gets
`--scale: 1 + 0.2p` and `--shift: −7p%` and is styled `transform: translate3d(0, var(--shift), 0) scale(var(--scale))`
with `transform-origin: 50% 50%`. Off with reduced motion.

### M4 · Menu
The panel opens and closes as in 1a. Hovering a link (mouse only) moves every letter's track to `translateY(−1em)`,
0.5 s `--ease`, letter i delayed i × 34 ms, so the letters roll up one after another to their copy; leaving rolls them
back with the same delays.

### M5 · Statement
- Reveal: when 20% of the section is visible (IntersectionObserver, once; in every observer here check
  `intersectionRatio >= threshold` as well as `isIntersecting`, since the first callback fires at any ratio), each line goes from `translateY(108%)`,
  `opacity: 0.15` to none / 1: transform 0.9 s `--ease-out`, opacity 0.65 s `ease`, line i delayed i × 110 ms.
  Phones: opacity only (0.15 → 1, 0.9 s).
- Hover photo follow (mouse only): on `pointermove` over the text block, the target = pointer position relative to the
  block; on the very first move (once per page load) jump straight there, after that always ease. Each frame `current += (target − current) × (1 − e^(−dt / 140 ms))`
  (dt capped at 32 ms), written to `--fx`, `--fy` in px; stop the loop when within 0.1 px.

### M6 · Release title
When 22% of the section is visible (once): every title letter goes from `opacity: 0; filter: blur(40u);
transform: translateY(130%)` to `opacity: 1; filter: none; transform: none`, 0.5 s `--ease` each, letter i (counted
across both lines, GRIDLOCK 0–7, HYPNOTICS 8–16) delayed i × 0.05 s. "[LP]" fades in 0.5 s `--ease` at 1.35 s.

### M7 · Player (album and excerpts)
`content.ts` holds `MAIN_THEME: string | null = null` and a `preview: string | null` (null) per track. One player
(`usePlayer` in App, passed to Release and Tracklist) plays one thing at a time: `"album"` or a track index.
`toggle(id)`: the same id again stops it; another id stops the current one and starts this one with progress 0 and
remaining = its excerpt length (the album: endless). If it has a source, play an `Audio(src)` (on `ended`, stop; if
`play()` rejects, carry on silently); with no source (the shipped state) it runs a **demo clock** from
`performance.now()`. While something plays, a rAF loop sets progress = elapsed / length and remaining = length − elapsed
(from the audio's `currentTime` and `duration` when there is audio); a demo excerpt stops itself at its length, the
album demo runs until it's clicked again. Stopping resets progress to 0.

### M8 · Wave (while the album plays)
Each frame: canvas at `min(devicePixelRatio, 2)`, `setTransform(dpr, 0, 0, dpr, 0, 0)`, clear, white bars 2 design px
wide every 8 design px, centred on the canvas width with the nearest bar centre 4 design px right of the middle
(`x = w / 2 + 4u + k × 8u − 1u` for every k that reaches across the canvas), each vertically centred. Bar k's height:
```ts
const PATTERN = [16, 34, 54, 16, 28, 20, 46, 28, 16, 12, 26, 38, 12, 22, 16, 34, 22, 14, 12, 28, 46, 14, 26, 16, 38,
  26, 14, 8, 18, 28, 8, 16, 10, 26, 16, 8, 14, 28, 46, 14]; // design px, from the design
const base = PATTERN[((k % PATTERN.length) + PATTERN.length) % PATTERN.length];
const pulse = 0.5 + 0.5 * Math.sin(t * 6.1 + k * 0.47);  // t = seconds since play started (0 with reduced motion)
const swell = 0.5 + 0.5 * Math.sin(t * 2.3 - k * 0.11);
const height = Math.max(4, base * (0.25 + 0.75 * (0.6 * pulse + 0.4 * swell))) * unit;
```
Only run the loop while playing (the canvas fades out over 0.4 s when it stops).

### M9 · Tracklist and tour reveals
When 50% of the section is visible (once), each part goes from `opacity: 0; transform: translateY(34u)` to
`opacity: 1; transform: none`, 0.5 s `--ease`:
- Tracklist: "TRACKLIST" at 0, header 0.08 s, row i at 0.16 + i × 0.085 s, bottom row 1.5 s.
- Tour: title letters as in M6 (blur 40u, 130%, 0.5 s, letter i × 0.05 s, counted across both colours, the space
  included), "// TOUR DATES" 0.08 s, header 0.1 s, item i 0.16 + i × 0.085 s, footer 1.2 s.

### Reduced motion (`prefers-reduced-motion: reduce`)
`scroll-behavior: auto` (it's `smooth` on `html` otherwise). The hero's intro becomes a plain 0.4 s fade of every part
together, no parallax; statement lines, release and tour titles and the table reveals are simply visible; the wave's
bars stand still. The ripple, the hover photos, tilt, cursor and the menu roll stay, since they follow the user's own
movement.

## Build order
1. Set up the project (no extra libraries).
2. Add the design tokens (`tokens.css`), the global styles with `.trim` / `.trim-display` and `.pill`, the fonts, and
   `content.ts`.
3. Build the static layout of every section, desktop first: hero (photo, shade, nav, name, subrow, notes, CTA), menu
   panel, statement, release, tracklist, tour, cursor.
4. Add the phone layouts.
5. Add motion one behaviour at a time: M1, M3, M4, M5, M6, M9, then the player (M7) with the album and row states, the
   wave (M8), and last the ripple (M2).
6. Compare with this description section by section and fix the differences.
After each step: run the project and check it before going on.

## Done when
- [ ] At 1440 × 900 on the hero: the name's cap tops at 129, its ink from x ≈ 55 ("D") to ≈ 1397 (the last "n"),
      the subrow at 325, the last note baseline and the CTA's bottom 28 above the bottom.
- [ ] Statement: the five lines' cap tops at 130, 218, 306, 394, 482 (screen-relative); note at 787; pills 45 tall,
      their bottom at 860.
- [ ] Release: GRIDLOCK / HYPNOTICS cap tops at 157 / 317, centred; the album 434 square from 320, the blue letters of
      "PNOTI" where it covers the title; caption at 794.
- [ ] Tracklist: header rules at 130 / 131, rows exactly 60 apart, the gradient over the bottom 459, the bottom row
      centred on 837; titles with their descenders (g, y, p) whole. Tour: the header rule at 246–247, row rules at 324,
      401, 478, 555, 632 and 708.
- [ ] At 1280 × 720, 1920 × 1080, 2560 × 1080 (frame centred), 768 × 1024 and 375 × 667: nothing cut off, no
      horizontal scroll.
- [ ] Mona Sans (SemiCondensed 200 / 400 / 500 / 600) and Geist (400 / 500) load; no fallback fonts anywhere.
- [ ] The name comes in letter by letter after the nav, then the subrow, ®, notes and CTA.
- [ ] Moving the mouse over the hero ripples the photo with an orange glow and trail; it settles back when the mouse
      leaves.
- [ ] The menu opens and closes, its bars drop to 4, and its links roll on hover.
- [ ] The statement lines rise in; the photo follows the mouse over the text and inverts it.
- [ ] The release title letters blur in; the album tilts with the mouse, shows the round cursor, and clicking it
      shows the pause icon and the pulsing bars.
- [ ] Clicking a track's play fills its row white from the left over its excerpt length while the time counts down,
      then stops; only one thing plays at a time.
- [ ] Hovering a tour date shows its city photo in difference blend; the sold-out row is half transparent.
- [ ] Phones: no hover photos, no custom cursor, no ripple; statement wraps; tracklist without header and excerpt
      column; tour rows as two-column cards.
- [ ] Reduced motion shows everything without the reveals.
- [ ] No console errors.

## Make it yours
- **Copy and data:** everything is in `src/content.ts`: the artist's name (three words: first, name, surname), hero
  notes, statement lines (one per line at 1440: keep each to about the same length), equipment pills, release texts,
  the tracks (title, excerpt seconds, duration) and the tour dates (date, city, venue, sold out, photo).
- **Music:** put MP3s in `public/audio/` and set `MAIN_THEME` (the album button) and each track's `preview` to their
  paths (e.g. `"/audio/main-theme.mp3"`). Tracks without a file keep the silent demo. Only use music you have the
  rights to.
- **Images:** replace `hero.webp` (16 : 9, the subject's face around 35% from the top), `statement.webp` (square),
  `album.webp` (square, your cover art) and the six `tour-*.webp` (square). The WebGL ripple works with any hero photo.
- **Colors:** `--orange` for the accent; the tracklist gradient is `--sunset`; the ripple's glow colours are the three
  `vec3` lines at the end of the fragment shader.
- **Feel:** ripple follow, rise and fall, trail length are constants at the top of `HeroRipple.tsx`; the wave's
  pattern and pulse in `Wave.tsx`; letter and line delays at the top of each section component.
