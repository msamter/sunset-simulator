# AGENTS.md — Sunset Simulator Guardrails

Project guardrails and conventions for AI coding agents working in `sunset-simulator` (Sunset Cove). Follow these rules on every change unless the user explicitly overrides them.

---

## 1. Tech Stack & Repository Architecture

- **Application Model**: Single-file interactive 3D WebGL experience in `index.html` (~25k lines containing CSS, semantic HUD/dialog markup, and an inline `<script type="module">` engine).
- **3D Engine & Runtime**:
  - Three.js **`0.170.0`** loaded at runtime via `<script type="importmap">` from jsDelivr (`three` and `three/addons/`, currently importing `mergeGeometries` from `three/addons/utils/BufferGeometryUtils.js`).
  - Direct hardware-MSAA `THREE.WebGLRenderer` (`SRGBColorSpace`, `ACESFilmicToneMapping`, `PCFShadowMap`), procedural coastal PMREM environment map (`buildCoastalEnvMap`), 3-tier dynamic `perfTier` quality scaling (`0` full quality, `1` DPR `1.0`, `2` shadows off), and an on-demand non-MSAA `HalfFloatType` FBO Zen optical lens-blur pass (`zenLensRT`, `samples: 0`) with FBO completeness verification and automatic fallback to direct rendering. Do **not** reintroduce `EffectComposer` or multisampled FBO blits unless explicitly requested.
  - Procedural textures/geometry, analytical tropical island terrain + Gerstner ocean shaders, custom sky dome + sunlit 3D clouds + high-altitude airplanes, composite island props + coastal pier/skiff/kayak + Level 2 (`Aurora Cove`), and zero-asset procedural Web Audio (`SunsetAudioEngine`).
  - Static public assets: `public/favicon.webp` only.
- **Build & Tooling**:
  - **Vite 8** (`vite.config.ts`) + **TypeScript 7** (`tsconfig.json`) + **Bun** lockfile (`bun.lock`; `bun` or `npm` scripts work).
  - `package.json` scripts:
    - `dev`: `vite --port=3000 --host=0.0.0.0`
    - `build`: `vite build`
    - `preview`: `vite preview`
    - `lint`: `tsc --noEmit`
    - `clean`: `rm -rf dist server.js`
  - **Template Dependencies Note**: `package.json` retains template packages (`react`, `react-dom`, `tailwindcss`, `@tailwindcss/vite`, `lucide-react`, `motion`, `express`, `@google/genai`, `three@^0.187.0`). Do **not** rewrite `index.html` into React/Tailwind or mix the npm `three` version with the `0.170.0` importmap unless explicitly requested.
- **Protected Config & Privacy Rules**:
  - In `vite.config.ts`, preserve the `copy-unbundled-src-assets` plugin and the `DISABLE_HMR` server/watch guard.
  - Never commit `.env*` (other than `.env.example`), `.aistudio/`, `.vercel/`, or private assets/screenshots/images excluded in `.gitignore` (`public/assets/`, `screenshots/`, `images/`, `*screenshot*`, `*.jfif`, `public/*.png|jpg|jpeg` except `!public/favicon.webp`).

### `index.html` Map
- Lines `1–3331`: Metadata, Google Fonts, Three.js `importmap`, `:root` tokens, HUD/overlay/modal/sundial/boombox/tablet styles, responsive breakpoints (`max-width: 1060px`, `max-width: 720px`, `max-height: 540px`), and `@media (prefers-reduced-motion: reduce)`.
- Lines `3333–3804`: `#canvas-mount`, `#webgl-fallback`, `#runtime-error-boundary`, `#start-menu-overlay` (over the live 3D bonfire scene), and `#hud` (top-left brand/phase/`#level-badge`, `#score-hud`, `#reticle`, `#zen-crosshair`, `#boombox-player-host`, `#look-tip`, `#tab-tools-popup`, `#discovery-toast`, `#context-prompt`, `#tool-hotbar`, `#photo-flash`/`#photo-aperture`, `#controls-panel`, 7-phase `#sundial-arc-wrap`, `#achievement-tray`, `#settings-anchor` bottom-right controls, and dialogs `#main-menu-overlay`, `#gallery-modal`, `#score-modal`, `#tablet-modal`).
- Lines `3805–25067`: 11 numbered engine sections inside `<script type="module">` (1. Constants/WebGL/PMREM/Zen lens FBO, 2. Continuous day-to-night palette & time curve, 3. Procedural PBR materials, 4. Analytical island terrain, 5. Gerstner ocean shader, 6. Sky/sun/moon/clouds/airplanes, 7. Lighting rig, 8 & 8B. Colliders, island props, coastal pier/skiff/kayak, 9. Procedural Web Audio soundscape, 10. Player/HUD/7-phase Sundial/Boombox/Gallery/Achievements/Tablet/Level 2 controls, 11. Zero-GC render loop & runtime error boundary).

---

## 2. Typography & Color Tokens

Always reuse the existing tokens defined in `:root` (`index.html`) rather than introducing ad-hoc fonts or colors.

### Typography
- **Display Font**: `--font-display: 'Outfit', 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif` (weights `400`, `500`, `600`, `700`) — titles, brand lockup, primary CTAs, `.kbd` keycaps, `.mix-title`, `.discovery-label`, `.hud-level-badge`, modal/terminal headings.
- **Body / UI Font**: `--font-body: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif` (weights `400`, `500`, `600`) — controls, menus, labels, descriptions, sundial metadata.
- **Numeric Stability**: Apply `font-variant-numeric: tabular-nums` (and fixed `min-width` where appropriate) on live-updating counters, timers, badges, zoom/speed readouts, and keycaps (`#sundial-countdown`, `.hud-phase-label`, `#score-value`, `#score-delta`, `#achievement-count`, `.gallery-count-badge`, `#zen-zoom-readout`, `.mix-slider-value`, `.tablet-count-value`, `.key-hint`, `.kbd`) to prevent layout jitter.

### Core Plum Glass & Warm Sunset Palette (`:root`)
| Token | Value | Intended Use |
| --- | --- | --- |
| `--plum-glass` | `rgba(24, 16, 42, 0.78)` | Standard translucent HUD pills, icon circles, hotbar, look tip |
| `--plum-glass-strong` | `rgba(20, 13, 36, 0.9)` | Panels, modals, popovers, toasts, `#webgl-fallback`, `#runtime-error-boundary`, hover states |
| `--plum-border` | `rgba(255, 206, 168, 0.2)` | Default warm hairline border |
| `--plum-border-active` | `rgba(255, 179, 128, 0.55)` | Hover, active, and contextual prompt borders |
| `--coral` | `#ff9068` | Primary warm accent, `input[type="range"]` `accent-color` |
| `--gold` | `#ffd08a` | Phase label, key hints, `.kbd` glyphs, focus rings, active achievements accent |
| `--cream` | `#fff4ea` | Primary text and active icons on dark plum surfaces |
| `--muted` | `rgba(255, 238, 224, 0.84)` | Secondary copy and inactive control labels |
| `--dim` | `rgba(255, 224, 204, 0.5)` | Decorative separators (`·`) and subtle dividers only |

### Specialized Surface Palettes
- **Canvas, Start Menu & Fallback Base**: `#1a1230` document/canvas background; warm dusk gradient (`#251942 → #6d3b62 → #d9765f → #f4a460`) on `#webgl-fallback` & `#runtime-error-boundary`; subtle dark scrim (`.start-menu-scrim`) over the live 3D scene on `#start-menu-overlay`.
- **Primary Warm CTA (`.enter-btn`, `.start-game-btn`)**: `linear-gradient(135deg, #ff8f65 0%, #f5b46e 100%)` paired with dark plum ink `#1e122e`.
- **7-Phase Solar Arc Sundial (`#sundial-arc-wrap`)**: Crisp monochrome white (`#ffffff` active/hover, `rgba(255,255,255,0.96)` traversed progress arc, `rgba(255,255,255,0.94)` countdown/meta, `rgba(255,255,255,0.72)` inactive stage labels & ticks, `rgba(255,255,255,0.52)` upcoming track) backed by dark drop/text shadows (`rgba(0,0,0,0.45–0.96)`).
- **Synthwave Boombox (`#boombox-pill`, `#boombox-fallback`, `#boombox-player-host`)**: Cool neon-plum glass (`rgba(18, 15, 32, 0.92)` / `rgba(14, 12, 24, 0.94)`), lavender border (`rgba(196, 140, 255, 0.32–0.34)`), lilac text (`#fff2ff`, `#e8d8ff`), cyan links (`#7ee8ff`), EQ gradient (`#5ce8ff` to `#e06cff`).
- **Emerald Terminal & Level 2 / Aurora Cove (`#tablet-modal`, `.prompt-action-btn.tablet-green`, `.hud-level-badge`)**: Deep slate-navy/emerald glass (`rgba(16, 18, 34, 0.96)`, `rgba(14, 48, 38, 0.82)`), emerald borders (`rgba(72, 242, 160, 0.36–0.56)`), mint accents (`#6ef7b6`, `#9effd1`), and dark ink on bright action gradients (`.tablet-submit-btn` `#2be38d → #6cf7b8` with `#0b241b`; `.tablet-level-btn` `#32d99a → #52b8ff` with `#0b1c2a`).

### Viewport & Layering Discipline
- Keep **85%+ of the viewport unobstructed**: `#hud` remains `pointer-events: none`, enabling `pointer-events: auto` only on interactive children.
- Respect the established `z-index` stack when adding or adjusting overlays:
  - `1`: `#canvas-mount`, collapsed `#boombox-player-host`
  - `15`: `#hud` wrapper
  - `20`: `#zen-crosshair`
  - `21`: `#sundial-arc-wrap`
  - `22`: `#score-hud`
  - `23`: `#tool-hotbar`
  - `24`: `#achievement-tray`
  - `26`: `.hud-bottom-right` (`#settings-anchor` / `#boombox-pill`)
  - `28`: `#controls-panel`
  - `32`: `#main-menu-overlay`
  - `34`: `#gallery-modal`, `#score-modal`
  - `35`: `#tablet-modal`
  - `36`: `#boombox-player-host.expanded`
  - `40`: `#photo-flash`
  - `41`: `#photo-aperture`
  - `45`: `#start-menu-overlay`
  - `50`: `#webgl-fallback`, `#runtime-error-boundary`

---

## 3. Contrast, Accessibility & Motion Expectations

- **WCAG AA Contrast**:
  - Maintain **≥ 4.5:1** contrast for normal text and **≥ 3:1** for large text, icons, and interactive boundaries across **all 7 solar phases** (bright `Noon` through `Midnight`).
  - Never place unbacked light text over the 3D sky without a `--plum-glass` / `--plum-glass-strong` surface, `.start-menu-scrim`, or strong dark `text-shadow` / `drop-shadow`.
  - Never use `--dim` for essential labels or interactive controls.
  - Pair bright gradient fills with dark ink (`.enter-btn` → `#1e122e`, `.tablet-submit-btn` → `#0b241b`, `.tablet-level-btn` → `#0b1c2a`), never white/cream text.
- **Keyboard, Focus & `inert` Discipline**:
  - Every interactive element (`button`, `a`, `input`) must preserve a clear `:focus-visible` ring (`2px solid var(--gold)` with `outline-offset: 2px–4px`, or `1.5px solid #ffffff` on the monochrome sundial). Do not strip focus outlines without an equivalent visible replacement.
  - While `#hud.still` fades HUD chrome during stillness, `:hover` and `:focus-within` must restore full opacity (`opacity: 1`).
  - Toggle hidden or inactive overlays, drawers, and modals through `setElInert(el, flag)` (blurring focused descendants and syncing both `inert` and `aria-hidden="true"`), including `#hud.pre-start` before the player clicks Start Game.
  - Preserve native keyboard activation: `Space`/`Enter` on focused `<button>`/`<a>` and arrow/`Home`/`End`/`PageUp`/`PageDown` on focused `<input type="range">` must not trigger player jump or movement.
  - Keep `Escape` dismissal deterministic: release pointer lock / seamless hover-look (honoring the `120ms` native-unlock grace) → `#tablet-modal` → `#score-modal` → `#main-menu-overlay` → `#gallery-modal` (lightbox back to grid, then close modal) → Photo/Zen mode → `#achievement-tray` → `#controls-panel` → mobile menu → collapse `#boombox-player-host`.
- **Semantic HTML & ARIA**:
  - Use `<button type="button">` for controls and `<a href="...">` for navigation.
  - Icon-only buttons require `aria-label` (and descriptive `title`); mark decorative SVGs and dividers `aria-hidden="true"`.
  - Keep proper widget roles and states: `role="alert"` (`#webgl-fallback`, `#runtime-error-boundary`), `role="dialog" aria-modal="true" aria-labelledby="..."` (`#start-menu-overlay`, `#main-menu-overlay`, `#gallery-modal`, `#score-modal`, `#tablet-modal`), `role="toolbar"` (`#tool-hotbar`), `role="region"` (`#achievement-tray`), `role="list"` (`#achievement-grid`, `#gallery-grid`, `#score-modal-grid`), `role="status"` (`#boombox-fallback`), synced `aria-expanded`/`aria-controls`/`aria-pressed`, and explicit `<label for="...">` pairings on every `<input type="range">`.
  - Use `aria-live="polite"` for status updates and toasts (`#level-badge`, `#score-delta`, `#tab-tools-popup`, `#discovery-toast`, `#context-prompt`, `#boombox-fallback`, `.boombox-expand-body`, `#tablet-approval-banner`) and `aria-live="off"` on high-frequency ticking timers (`.sundial-meta`).
- **Reduced Motion**:
  - Honor `@media (prefers-reduced-motion: reduce)` in CSS (shorten transitions to `0.05s`, disable decorative keyframes like `.boombox-eq-icon span` and `#photo-aperture.shut .aperture-blade`, remove sundial/tray transitions) and `prefersReducedMotion` (synced via `reducedMotionQuery`) in JS (pass `uReducedMotion` to shaders and attenuate fire flicker, embers, particles, wildlife, wave/camera sway, woofer pulse, and shutter timings).
- **Mobile, Touch & Short Viewports (`<= 1060px`, `<= 720px`, `max-height: 540px`)**:
  - Keep interactive touch targets `>= 36px–44px` (`.icon-circle-btn` and `#sundial-speed-btn` `44px × 44px`, `.mix-chip-btn` and `.boombox-mini-btn` `min-height: 36px`, `.start-game-btn` `min-height: 52px`, `.tablet-submit-btn` / `.tablet-level-btn` `min-height: 44px`).
  - Keep `touch-action: manipulation` on buttons, `touch-action: none` on `#canvas-mount`, and `env(safe-area-inset-top, 0px)` / `env(safe-area-inset-bottom, 0px)` on edge-anchored HUD controls without horizontal overflow.

---

## 4. Iframe, Sandbox & External-Link Rules

### Embedded Iframes (Boombox Synthwave Radio)
- **Single Approved Embed**: Only the Lofi Girl Synthwave Radio YouTube embed (`BOOMBOX_VIDEO_ID = '4xDzrJKXOOY'`) is permitted. Do **not** add new third-party iframes, analytics, or external media embeds without explicit user approval.
- **Lifecycle**: Mount lazily into `#boombox-iframe-slot` only when the boombox is turned ON; cleanly tear down (`iframe.src = 'about:blank'; iframe.remove()`) on disposal or when turned off before YouTube handshake readiness.
- **Required Attributes**:
  - Descriptive `title` (`Lofi Girl — synthwave radio beats to chill/game to`)
  - `allow="autoplay; encrypted-media; picture-in-picture"`
  - `referrerPolicy="strict-origin-when-cross-origin"`
- **Background Playback Visibility**: Keep `#boombox-player-host` in-viewport with `opacity: 0.001; pointer-events: none; z-index: 1` when collapsed (never `display: none` while playing, which causes browsers to throttle iframe audio), and `opacity: 1; pointer-events: auto; z-index: 36` when `.expanded`.
- **Origin Safety & Fallbacks**:
  - Guard `window.location.origin` with `^https?:` inside `try/catch` before passing `origin` to YouTube.
  - Validate incoming `window` `message` events against both `e.source === this.iframe.contentWindow` and `/^https:\/\/(www\.)?youtube(-nocookie)?\.com$/i`.
  - Wrap all `postMessage` calls in `try/catch`, sync mute and tab-visibility pause state (`syncGlobalMute`, `setTabPaused`), call `releasePointerLock()` when expanding the player, and keep `#boombox-fallback` functional (`4800ms` timeout / iframe error) if autoplay or embeds are restricted.

### Running Inside a Host Iframe / Preview Sandbox
- Never assume Pointer Lock, `localStorage`, or canvas focus works in embedded previews.
- Always route pointer lock through `requestSafePointerLock()` / `releasePointerLock()` (catching rejected promises), preserve click-and-drag + seamless hover-look fallbacks, and resync `state.pointerLocked` against `document.pointerLockElement === renderer.domElement` on `mousemove` / `pointerlockchange` / `pointerlockerror`.
- Wrap `localStorage` reads/writes (score, achievements, level progress), `focus()`, `blur()`, `requestPointerLock()`, `exitPointerLock()`, and `window.location.origin` reads in `try/catch`.

### External Links & CDN Policy
- **Mandatory Link Attributes**: Every external `<a href="https://...">` link must include `target="_blank" rel="noopener noreferrer"` and a clear external indicator (e.g., `↗` / `&nearr;` or explicit destination text).
- **Minimal Pinned External Origins**: Keep external origins restricted to Google Fonts (`fonts.googleapis.com` / `fonts.gstatic.com`), pinned jsDelivr Three.js `0.170.0` (`cdn.jsdelivr.net`), and YouTube (`www.youtube.com`, loaded lazily on user action). Do not introduce unpinned CDNs or external audio/texture files that violate the procedural zero-asset design.
- **WebGL, Runtime Error Boundary & Software-GL Safety**: Preserve `#webgl-fallback`, `#runtime-error-boundary` (`webglcontextlost` / `unhandledrejection` recovery with Resume & Reload), `isSoftwareGl` detection (disabling antialias, shadows, and the `zenLensRT` FBO pass on software renderers), `perfTier` degradation, clamped frame `dt`, and zero-GC allocation discipline inside the animation loop.

---

## 5. Task Scoping & Review Workflow

- **Scope Narrowly**: Tackle **one concrete feature, audit, or bug fix per pass** (e.g., responsive layout checks, mobile menu/HUD behavior, contrast audit, modal accessibility, or performance cleanup). Avoid bundling unrelated refactors into the same change; if a request spans multiple areas, propose or execute one focused pass at a time.
- **Surgical Edits**: Because `index.html` is a single ~25k-line file, keep edits minimal and localized; preserve existing section headers, comments, and unrelated behavior.
- **Verify After Every Pass**:
  1. Inspect `git diff` and `git status` to verify the change is tightly scoped and free of accidental edits or untracked artifacts.
  2. Run the production build (`bun run build` or `npm run build`) and type-check (`bun run lint` or `npm run lint`), reviewing the full output for errors or warnings before concluding the pass.
  3. For HUD/UI passes, verify desktop and mobile (`<= 720px`) behavior, focus rings, `inert` state on hidden overlays, keyboard shortcuts/`Escape` unwinding, and `prefers-reduced-motion`.
- **Report Clearly**: Summarize the exact files/sections changed, diff and build/lint verification output, and any out-of-scope observations saved for a separate follow-up pass.
