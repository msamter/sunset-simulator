# AGENTS.md — Sunset Simulator Guardrails

Project guardrails and conventions for AI coding agents working in `sunset-simulator` (Sunset Cove). Follow these rules on every change unless the user explicitly overrides them.

---

## 1. Tech Stack & Repository Architecture

- **Application Model**: Single-file interactive 3D WebGL experience in `index.html` (~10.6k lines containing CSS, semantic HUD markup, and an inline `<script type="module">` engine).
- **3D Engine & Runtime**:
  - Three.js **`0.170.0`** loaded at runtime via `<script type="importmap">` from jsDelivr (`three` and `three/addons/`).
  - Post-processing pipeline (`EffectComposer`, `RenderPass`, half-res `UnrealBloomPass`, `OutputPass`), procedural textures/geometry, analytical terrain + Gerstner ocean shaders, custom sky dome, and zero-asset procedural Web Audio (`SunsetAudioEngine`).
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
  - Never commit `.env*` (other than `.env.example`), `.aistudio/`, `.vercel/`, or private screenshots/images excluded in `.gitignore`.

### `index.html` Map
- Lines `1–1340`: Metadata, Google Fonts, Three.js `importmap`, `:root` tokens, HUD/overlay styles, mobile breakpoint (`@media (max-width: 720px)`), and `@media (prefers-reduced-motion: reduce)`.
- Lines `1341–1680`: Canvas mount, `#webgl-fallback`, `#title-overlay`, and `#hud` (top anchors, boombox pill/player, prompts/toasts, `#photo-bar`, `#controls-panel`, `#bottom-dock` + `#mobile-more-menu`, `#sundial-arc-wrap`, `#restore-dock-btn`).
- Lines `1681–10620`: 11 numbered engine sections inside `<script type="module">` (1. WebGL/post-processing, 2. 6-phase day-night palette, 3. Procedural PBR materials, 4. Terrain, 5. Ocean shader, 6. Sky/sun/moon/clouds, 7. Lighting rig, 8. Colliders & props, 9. Web Audio soundscape, 10. Player/HUD/Sundial/Boombox controls, 11. Zero-GC render loop).

---

## 2. Typography & Color Tokens

Always reuse the existing tokens defined in `:root` (`index.html`) rather than introducing ad-hoc fonts or colors.

### Typography
- **Display Font**: `--font-display: 'Outfit', 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif` (weights `400`, `500`, `600`, `700`) — titles, brand lockup, primary CTA, `.kbd` keycaps, `.mix-title`, `.discovery-label`.
- **Body / UI Font**: `--font-body: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif` (weights `400`, `500`, `600`) — controls, menus, labels, descriptions, sundial metadata.
- **Numeric Stability**: Apply `font-variant-numeric: tabular-nums` (and fixed `min-width` where appropriate) on live-updating counters, timers, speed/tilt readouts, and key hints (`#sundial-countdown`, `#speed-label`, `#photo-tilt-label`, `.key-hint`, `.kbd`) to prevent layout jitter.

### Core Plum Glass & Warm Sunset Palette (`:root`)
| Token | Value | Intended Use |
| --- | --- | --- |
| `--plum-glass` | `rgba(24, 16, 42, 0.78)` | Standard translucent HUD pills, dock, restore button, look tip |
| `--plum-glass-strong` | `rgba(20, 13, 36, 0.9)` | Panels, popovers, toasts, `#webgl-fallback`, hover states |
| `--plum-border` | `rgba(255, 206, 168, 0.2)` | Default warm hairline border |
| `--plum-border-active` | `rgba(255, 179, 128, 0.55)` | Hover, active, and contextual prompt borders |
| `--coral` | `#ff9068` | Primary warm accent, `input[type="range"]` `accent-color` |
| `--gold` | `#ffd08a` | Phase label, key hints, `.kbd` glyphs, focus rings, mobile menu status |
| `--cream` | `#fff4ea` | Primary text and active icons on dark plum surfaces |
| `--muted` | `rgba(255, 232, 214, 0.72)` | Secondary copy and inactive control labels |
| `--dim` | `rgba(255, 224, 204, 0.5)` | Decorative separators (`·`) and subtle dividers only |

### Specialized Surface Palettes
- **Canvas & Fallback Base**: `#1a1230` document background; warm dusk gradients on `#canvas-mount` and `#webgl-fallback`.
- **Primary CTA (`.enter-btn`)**: `linear-gradient(135deg, #ff8f65 0%, #f5b46e 100%)` with dark plum ink `#1e122e`.
- **Solar Arc Sundial (`#sundial-arc-wrap`)**: Crisp monochrome white (`#ffffff` active, `rgba(255,255,255,0.84)` countdown, `rgba(255,255,255,0.56)` inactive stage labels, `rgba(255,255,255,0.42)` track) backed by dark drop/text shadows (`rgba(0,0,0,0.42–0.62)`).
- **Synthwave Boombox (`#boombox-pill`, `#boombox-player-host`)**: Cool neon-plum glass (`rgba(18, 15, 32, 0.84)` / `rgba(14, 12, 24, 0.94)`), lavender border (`rgba(196, 140, 255, 0.34)`), lilac text (`#f6eaff`, `#fff2ff`), cyan links (`#7ee8ff`), EQ gradient (`#5ce8ff` to `#e06cff`).

### Viewport & Layering Discipline
- Keep **85%+ of the viewport unobstructed**: `#hud` remains `pointer-events: none`, enabling `pointer-events: auto` only on interactive children.
- Respect the established `z-index` stack when adding or adjusting overlays:
  - `1`: `#canvas-mount`, collapsed `#boombox-player-host`
  - `15`: `#hud` wrapper
  - `21`: `#sundial-arc-wrap`
  - `26`: `#boombox-pill`
  - `28`: `#controls-panel`
  - `30`: `#title-overlay`, `#photo-bar`
  - `36`: `#boombox-player-host.expanded`
  - `40`: `#photo-flash`
  - `50`: `#webgl-fallback`

---

## 3. Contrast, Accessibility & Motion Expectations

- **WCAG AA Contrast**:
  - Maintain **≥ 4.5:1** contrast for normal text and **≥ 3:1** for large text, icons, and interactive boundaries across **all 6 sky phases** (bright `Noon` as well as `Midnight`).
  - Never place unbacked light text over the 3D sky without a `--plum-glass` / `--plum-glass-strong` surface or dark `text-shadow` / `drop-shadow`.
  - Never use `--dim` for essential labels or interactive controls.
  - Pair warm bright fills (such as `.enter-btn`) with dark plum ink (`#1e122e`), not white/cream text.
- **Keyboard & Focus**:
  - Every interactive element (`button`, `a`, `input`) must preserve a clear `:focus-visible` ring (`2px solid var(--gold)` with `outline-offset: 2px–4px`, or `#ffffff` on the monochrome sundial). Do not strip focus outlines without an equivalent visible replacement.
  - While `#hud.still` fades HUD chrome during stillness, `:hover`, `:focus-within`, and `:focus-visible` must restore full opacity (`opacity: 1`).
  - Keep `Escape` dismissal deterministic (release pointer lock → exit photo mode → close controls panel → close mobile menu → collapse boombox player).
- **Semantic HTML & ARIA**:
  - Use `<button type="button">` for controls and `<a href="...">` for navigation.
  - Icon-only buttons require `aria-label` (and descriptive `title`); mark decorative SVGs and dividers `aria-hidden="true"`.
  - Keep proper widget roles and states: `role="alert"` (`#webgl-fallback`), `role="toolbar"` (`#photo-bar`, `.dock-bar`), `role="menu"` / `role="menuitem"` with `aria-haspopup="menu"` and synced `aria-expanded` (`#mobile-more-btn`), and explicit `<label for="...">` pairings on all `<input type="range">` controls.
  - Use `aria-live="polite"` for status/toasts (`#boombox-pill`, `#discovery-toast`, `#context-prompt`) and `aria-live="off"` on high-frequency ticking timers (`#sundial-arc-wrap`).
- **Reduced Motion**:
  - Honor `@media (prefers-reduced-motion: reduce)` in CSS (shorten transitions, stop decorative keyframes like `.boombox-eq-icon span`) and `prefersReducedMotion` in JS (attenuate bloom, fire flicker, woofer pulse, and camera/UI motion).
- **Mobile & Touch (`<= 720px`)**:
  - Keep interactive touch targets `>= 36px–40px`, `touch-action: manipulation` on buttons, `touch-action: none` on `#canvas-mount`, and `env(safe-area-inset-top, 0px)` on top HUD elements.
  - Route secondary desktop dock actions cleanly into `#mobile-more-menu` without horizontal overflow.

---

## 4. Iframe, Sandbox & External-Link Rules

### Embedded Iframes (Boombox Synthwave Radio)
- **Single Approved Embed**: Only the Lofi Girl Synthwave Radio YouTube embed (`BOOMBOX_VIDEO_ID = '4xDzrJKXOOY'`) is permitted. Do **not** add new third-party iframes, analytics, or external media embeds without explicit user approval.
- **Lifecycle**: Mount lazily into `#boombox-iframe-slot` only when the boombox is turned ON; cleanly tear down (`iframe.src = 'about:blank'; iframe.remove()`) on disposal or when turned off before handshake readiness.
- **Required Attributes**:
  - Descriptive `title`
  - `allow="autoplay; encrypted-media; picture-in-picture"`
  - `referrerPolicy="strict-origin-when-cross-origin"`
- **Background Playback Visibility**: Keep `#boombox-player-host` in-viewport with `opacity: 0.001; pointer-events: none` when collapsed (never `display: none` while playing, which causes browsers to throttle iframe audio), and `opacity: 1; pointer-events: auto; z-index: 36` when `.expanded`.
- **Origin Safety & Fallbacks**:
  - Guard `window.location.origin` with `^https?:` inside `try/catch` before passing `origin` to YouTube.
  - Validate incoming `window` `message` events against `/^https:\/\/(www\.)?youtube(-nocookie)?\.com$/i`.
  - Wrap all `postMessage` calls in `try/catch`, sync mute state with `audio.isMuted`, call `releasePointerLock()` when expanding the player, and keep `#boombox-fallback` functional if autoplay/embeds are restricted.

### Running Inside a Host Iframe / Preview Sandbox
- Never assume Pointer Lock or canvas focus works in embedded previews. Always route pointer lock through `requestSafePointerLock()` (catching rejected promises), preserve click-and-drag look as a fallback, and resync `state.pointerLocked` against `document.pointerLockElement === renderer.domElement` on `mousemove` / `pointerlockchange` / `pointerlockerror`.
- Wrap `focus()`, `blur()`, `requestPointerLock()`, and `window.location.origin` reads in `try/catch`.

### External Links & CDN Policy
- **Mandatory Link Attributes**: Every external `<a href="https://...">` link must include `target="_blank" rel="noopener noreferrer"` and a clear external indicator (e.g., `↗` / `&nearr;` or explicit destination text).
- **Minimal Pinned External Origins**: Keep external origins restricted to Google Fonts, pinned jsDelivr Three.js `0.170.0`, and YouTube (on user action). Do not introduce unpinned CDNs or external audio/texture files that violate the procedural zero-asset design.
- **Software-GL & WebGL Safety**: Preserve `#webgl-fallback`, `isSoftwareGl` detection (disabling antialias, shadows, and post-processing composer on software renderers), clamped frame `dt`, and zero-GC allocation discipline inside the animation loop.

---

## 5. Task Scoping & Review Workflow

- **Scope Narrowly**: Handle **one concrete feature, audit, or bug fix per pass** (e.g., responsive layout checks, mobile menu behavior, contrast audit, or performance cleanup). Avoid bundling unrelated refactors into the same change.
- **Surgical Edits**: Because `index.html` is a single ~10.6k-line file, keep edits minimal and localized; preserve existing section headers, comments, and unrelated behavior.
- **Verify After Every Pass**:
  1. Inspect `git diff` and `git status` to verify the change is tightly scoped and free of accidental edits or untracked artifacts.
  2. Run the production build (`bun run build` or `npm run build`) and type-check (`bun run lint` or `npm run lint`), reviewing the full output for errors or warnings.
  3. For HUD/UI passes, verify both desktop and mobile (`<= 720px`) behavior, focus rings, keyboard shortcuts/`Escape` unwinding, and `prefers-reduced-motion`.
- **Report Clearly**: Summarize the exact files/sections changed, verification output, and any out-of-scope observations saved for a separate follow-up pass.
