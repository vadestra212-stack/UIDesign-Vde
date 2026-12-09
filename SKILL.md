---
name: ui-design-guardrails
description: Apple-grade kinetic studio UI/UX design system using zero-build HTML5/CSS3/Vanilla ES6+ JS. Enforces frosted floating-pill navigation, detached mobile popover drawers, zero-overlap responsive orbital showcases, diagonal-to-bento mobile media walls, split two-tone headlines, smooth category filtering, studio product steppers, magnetic pill buttons, Inter typography, and fluid Light/Dark themes. Apply whenever designing, building, or refactoring web pages, portfolios, or UI components.
---

# UI Design Guardrails (Apple-Grade Kinetic Studio)

Build effortless, precision-crafted, Apple-grade studio interfaces using **zero-build semantic HTML5, modern CSS3, and Vanilla ES6+ JS** (no React, Vite, JSX, Vue, Tailwind CDN, or external JS animation/icon libraries). Fuse **Apple's material purity** (frosted glass, cool off-white/obsidian surfaces, whisper-soft elevation, `Inter` typography) with **60fps editorial kinetic choreography** across both desktop and mobile viewports.

---

## 1. Zero-Tolerance Guardrails (Hard Bans)
- **Zero-Build Self-Contained Output:** Deliver pure HTML, CSS, and Vanilla JS that executes immediately in any browser without bundlers or external JS dependencies.
- **Punchy Two-Tone Headlines:** Never stack 4–5 lines of dense text in hero titles. Keep headlines concise (**2–3 lines max, 4–10 words**) using **Two-Tone Contrast** (primary phrase in `--text-primary`, secondary phrase in `--text-muted`).
- **Surface Elevation Over Heavy Borders:** Never wrap cards, inputs, or blocks in dark `1px` borders or muddy drop shadows. Rely on clean tonal separation (`#FFFFFF` cards on `#F5F5F7` canvas in Light Mode; `#161618` on `#0B0B0D` in Dark Mode) with ambient shadows (`0 8px 30px rgba(0, 0, 0, 0.04)`).
- **No Text-Card Scroll Collisions:** Never apply scroll-driven `translateY` parallax to foreground text blocks, forms, or CTA buttons. Restrict scroll transforms strictly to **media-only elements** (orbital rings, diagonal/bento walls, inner-frame `<img>` parallax) and subtle background watermarks (`opacity: 0.025`).
- **Authentic Media & Human Copy:** Use domain-authentic photography (`https://images.unsplash.com/...`) or crisp UI mockups. Never use placeholder wireframes (`---`), gimmick badges (`SHA-256`), em dashes (`—`), exclamation marks in UI labels, sparkles (`✨`), generic trope icons (rockets, lightbulbs, brain gears), or AI buzzwords (*"revolutionary"*, *"seamless"*, *"elevate"*, *"delve"*, *"menyelami"*, *"revolusioner"*, *"mulus"*, *"terdepan"*).
- **No Unbalanced Grids:** Never leave orphan grid holes (e.g., 3 cards in a 2-column row). Enforce `minmax(0, 1fr)` on all CSS Grid tracks.

---

## 2. Navigation Architecture & Mobile Drawer (Bug-Free)
- **Micro Counter Preloader (`.preloader`, Optional on Landing):** Centered `44px × 44px` rounded-square monogram (`border-radius: 12px`) with a `JetBrains Mono` (`tabular-nums`) counter (`0` -> `100`) completing in `450ms–600ms`, fading/scaling out cleanly (`320ms cubic-bezier(0.16, 1, 0.3, 1)`).
- **Frosted Floating-Pill Navbar (`.nav-bar`):**
  - Fixed centered capsule: `position: fixed; top: 16px; left: 50%; transform: translateX(-50%); width: min(1120px, calc(100% - 32px)); height: 52px; border-radius: 9999px; z-index: 100`.
  - Material: `background: var(--bg-glass); backdrop-filter: saturate(180%) blur(20px); -webkit-backdrop-filter: saturate(180%) blur(20px); border: 1px solid var(--border-subtle); box-shadow: 0 8px 24px rgba(0, 0, 0, 0.06)`.
  - Entry animation: Smooth pill width/clip expansion (`520ms cubic-bezier(0.16, 1, 0.3, 1)`) synchronized with preloader exit.
  - Content: Left monogram + wordmark, centered desktop links (`13px–14px`, `font-weight: 500`) with sliding active indicator, and right utility cluster (magnetic Dark/Light toggle, pill CTA `border-radius: 9999px`, and mobile menu trigger below `768px`). Reserve `padding-top: clamp(104px, 13vh, 136px)` on the hero.
- **Detached Frosted Mobile Popover (`.nav-drawer` for `< 768px`):**
  - **CRITICAL DOM RULE:** Render `.nav-drawer` and `.menu-backdrop` as **siblings outside `.nav-bar`** (never nested inside `.nav-bar`, which clips children via `overflow: hidden`).
  - Positioning: `position: fixed; top: 78px; left: 16px; right: 16px; border-radius: 26px; z-index: 99` using the exact same frosted glass material (`blur(24px)`) and `box-shadow: 0 20px 48px rgba(0, 0, 0, 0.12)`.
  - Trigger & State: Use a two-line morphing hamburger button (`aria-expanded`) that rotates into an `×`. Animate drawer visibility with `transform-origin: top right`, `translate3d(0, -10px, 0) scale(0.96)` -> `translate3d(0, 0, 0) scale(1)`, `opacity`, and `visibility` (`340ms cubic-bezier(0.16, 1, 0.3, 1)`), staggering menu items by `40ms` (`--i`). Auto-close on link click, backdrop tap, or `Escape`.
- **Kinetic 5-Column Page Transition (`.page-transition`):**
  - Full-viewport overlay (`position: fixed; inset: 0; z-index: 999; pointer-events: none`) with 5 vertical tonal columns (`--bg-elevated`, `1px` dividers). Stagger exit (`35ms` stagger, `340ms cubic-bezier(0.76, 0, 0.24, 1)`) on internal `.html` clicks, and immediately reveal on `DOMContentLoaded` and `pageshow`.

---

## 3. Responsive Kinetic Layouts (Desktop & Mobile Parity)
- **Split-Corner Hero & Zero-Overlap Orbital Ring (`.hero-orbital`):**
  - *Desktop (`≥ 768px`):* Split two-tone display headlines across top-left and top-right anchors, framing a centered elliptical 3D ring of 6–8 borderless media cards (`border-radius: 16px`) driven by damped `requestAnimationFrame` rotation and pointer parallax.
  - *Mobile (`< 768px`) Zero-Overlap Rule:* **Strictly forbid** orbital cards from overlapping hero text or CTA buttons. Stack vertically in flex flow:
    1. Left-aligned two-tone headline (`clamp(2rem, 8.5vw, 2.75rem)`).
    2. Concise subtitle and full-width/balanced pill CTA buttons (`min-height: 44px`, `position: relative; z-index: 5`).
    3. Compact **Mobile Orbital Stage** (`height: 230px; margin-top: 28px`) placed **below** the CTA buttons with clamped radii (`rx: min(135px, 36vw)`, `ry: 38px`, card size `80px × 100px`) so all cards stay comfortably within screen bounds.
- **Sticky Split & Diagonal-to-Bento Media Wall (`.diagonal-showcase`):**
  - *Desktop (`≥ 768px`):* Pair a tilted multi-column card wall (`transform: rotate(-10deg)` inside `overflow: hidden`) translating in alternating vertical directions on scroll with a sticky editorial copy block.
  - *Mobile (`< 768px`) No-Gap Rule:* Replace `rotate(-10deg)` walls (which create empty triangular dead zones) with a **2-column staggered bento grid** (`gap: 12px`, `border-radius: 16px`, subtle `±8px` alternating scroll parallax).
- **Studio Product Stage & Numbered Pill Stepper (`.feature-stepper`):**
  - Pair a high-contrast rounded studio frame (`border-radius: 24px`, `--bg-elevated`) displaying an interactive UI preview with a vertical sequence of steps separated by `1px solid var(--border-subtle)` hairlines. Prefix each step with a `JetBrains Mono` pill badge (`01`, `02`, `03`).
- **Hover-Preview Case Index & Smooth Category Filtering:**
  - Arrange case rows with `1px` hairline dividers that crossfade/scale (`scale(1.05)` -> `1`) matching imagery in an adjacent rounded frame on hover/focus.
  - Animate category filter transitions (`All`, domain tags) smoothly using `opacity` and `transform: scale(0.96)` -> `scale(1)` (`300ms cubic-bezier(0.16, 1, 0.3, 1)`) rather than abrupt `display: none` snaps.

---

## 4. 60fps Fluid Physics, Micro-Interactions & Accessibility
- **Safe Cross-Page Delegation:** Guard optional DOM queries (`if (el)`) and bind `pointerdown`, `pointermove`, and `pointerover` via **event delegation** on `document`. Keep decorative overlays `pointer-events: none`.
- **Damped Spring Physics (`requestAnimationFrame`):** Use continuous exponential lerping (`current += (target - current) * 0.08`) for orbital motion, pointer tilt (`±3.5deg` inside `perspective: 1200px`), magnetic pill buttons (`±6px` outer, `±2px` inner label), and inner-frame `<img>` parallax (`height: 116%`, `±24px` Y-offset).
- **Fast Mobile Scroll Reveals:** Configure `IntersectionObserver` with `rootMargin: "0px 0px -8% 0px"` so `.text-mask` headings (`620ms cubic-bezier(0.16, 1, 0.3, 1)`, `65ms` line stagger) and cards reveal promptly on touch scrolling.
- **Tactile Feedback:** Add radial ink ripples (`480ms ease-out`) on `.ripple-host` pill buttons, directional `1.5px` underlines (`280ms`) on `.link-directional` text links, and a `2px` top scroll-progress bar (`z-index: 101`).
- **Motion Accessibility:** Disable orbital rotation, scroll parallax, 3D tilt, and magnetic offsets inside `@media (prefers-reduced-motion: reduce)`.

---

## 5. Typography (`Inter`), Fluid Dual Theme & Form Craft
- **Typography:** Load **only** `Inter` (`400;500;600;700`) and `JetBrains Mono` (`400;500`) via Google Fonts `<link>`. Enable `font-feature-settings: "cv02", "cv03", "cv04", "cv11"`. Set hero headings (`clamp(2.25rem, 4.5vw, 4rem)`, `font-weight: 600`–`700`, `letter-spacing: -0.035em`, `line-height: 1.06`, `text-wrap: balance`), body copy (`1rem–1.0625rem`, `line-height: 1.6`, `max-width: 52ch`, `text-wrap: pretty`), and `tabular-nums` on numbers.
- **Fluid Studio Dual Theme:** Persist theme in `localStorage` via CSS variables and apply `transition: background-color 380ms cubic-bezier(0.16, 1, 0.3, 1), color 380ms ease, border-color 380ms ease` on `body`, `.nav-bar`, `.nav-drawer`, and surfaces so Light/Dark toggling glides smoothly:
  - *Light Mode:* Canvas `--bg-base: #F5F5F7`, surface `--bg-surface: #FFFFFF`, glass `--bg-glass: rgba(255, 255, 255, 0.76)`, primary ink `--text-primary: #1D1D1F`, muted ink `--text-muted: #6E6E73`, hairline `--border-subtle: rgba(0, 0, 0, 0.08)`, accent `--accent: #0066CC`.
  - *Dark Mode:* Canvas `--bg-base: #0B0B0D`, surface `--bg-surface: #161618`, glass `--bg-glass: rgba(22, 22, 24, 0.76)`, primary ink `--text-primary: #F5F5F7`, muted ink `--text-muted: #98989D`, hairline `--border-subtle: rgba(255, 255, 255, 0.1)`, accent `--accent: #2997FF`.
- **Form Controls & Bespoke SVGs:** Style `<input>`, `<textarea>`, and `<select>` with `appearance: none`, custom SVG arrows, `14px 16px` padding, subtle `--bg-base` fills inside `--bg-surface` panels, and `:focus-visible` accent rings. Use minimal inline `<svg>` icons (`viewBox="0 0 24 24"`, `stroke-width="1.5"`, `currentColor`).
