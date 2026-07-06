# ARCHER'S PEAK

A 3D archery game built with Three.js — run, aim, and loose your arrows across a purple dusk landscape. Hit the bullseye for glory.

**Play:** [https://solar-open2-archers.vercel.app](https://solar-open2-archers.vercel.app)

**Version:** v4.2.0

---

## Features

- **3D Archery** — realistic arrow physics with parabolic trajectory
- **Multi-target arena** — 10 targets scattered across procedural terrain, respawn after being hit
- **Score zones** — 5 concentric rings (10/7/5/3/1 points) + bullseye bonus
- **Combo system** — consecutive hits multiply your score (up to 3x)
- **Time attack** — 60-second rounds with countdown timer and slowdown mechanic on bullseye
- **Charge & fire** — hold to charge power (FOV zooms out), release to shoot
- **Atmospheric particles** — floating purple particles for ambiance
- **Hit particles** — colored burst on target impact
- **Score popups** — floating score indicators
- **Screen shake** — camera shake on hit (bigger for bullseye)
- **Mobile support** — on-screen directional buttons, jump, and fire with drag-to-aim

---

## Controls

| Input | Action |
|-------|--------|
| **WASD / Arrow Keys** | Move |
| **Shift** | Jump |
| **Mouse** | Look around (desktop) |
| **Hold Mouse / Space** | Charge power, release to fire |
| **Touch drag** | Aim (mobile) |
| **On-screen buttons** | Move, Jump, Fire (mobile) |

---

## Technical Architecture

### Stack

| Component | Technology |
|-----------|-----------|
| Rendering | Three.js 0.160.0 (via jsdelivr CDN importmap) |
| Physics | Custom 3D movement + gravity simulation |
| Audio | Web Audio API (procedural sound synthesis) |
| Input | Pointer Lock API (desktop) + Touch events (mobile) |
| Deployment | Vercel (static site) |
| Hosting | [solar-open2-archers.vercel.app](https://solar-open2-archers.vercel.app) |

### Arrow Geometry

The arrow is a `THREE.Group` with multiple components, all centered so the **tip sits at the group origin (z=0)**:

| Component | Geometry | Purpose |
|-----------|----------|---------|
| Arrowhead | `ConeGeometry(0.12, 0.4, 8)` rotated 90° | Flight tip, points in +Z (flight direction) |
| Tip marker | `SphereGeometry(0.08, 8, 8)` | Bright yellow indicator at exact tip position |
| Tip ring | `RingGeometry(0.15, 0.22, 24)` flat in XY | Decorative ring at tip |
| Glow | `PointLight(0xffff00, 3.0, 8)` | Small beacon light at tip |
| Shaft | `CylinderGeometry(0.04, 0.07, 3.2, 8)` | Body of the arrow |
| Fletching | 3× `BoxGeometry(0.04, 0.18, 0.10)` at z=-3.4 | 3 tail feathers in purple |

Arrow spawning: spawned at `cam.position + (0, 0.2, 0)` so the entire arrow (including fletching behind) is visible in front of the camera.

### Terrain

- 50×50 grid (`TSeg=50`, `TS=100` world units) generated via procedural height function (`thr()`)
- 4-layer sine combination creates natural-looking hills and valleys
- Color varies with elevation (darker purple at low points, lighter at peaks)
- Fog (`THREE.FogExp2`) for atmospheric depth

### Collision Detection

**Swept collision** — checks if the arrow crossed a target's Z-plane during the current frame:

1. **Case 1: Z-plane crossing** — sign-change detection between `A0.z` and `A1.z` straddling `center.z`. Linear interpolation finds the exact crossing point.
2. **Case 2: Proximity fallback** — when arrow is within ±0.5 of the target's Z-plane. Uses closest position with a **travel-distance guard** (minimum 0.1 units from spawn) to prevent first-frame false hits.
3. **Scoring** — horizontal distance to target center determines ring (normalized against target radius `0.3`). Y-tolerance of **5.0 units** accounts for parabolic arc height and terrain elevation differences.

### Audio

All sound effects are procedurally generated via Web Audio API oscillators and noise buffers:

| Sound | Type | Description |
|-------|------|-------------|
| `sCharge` | Sine oscillator | Rising pitch while charging |
| `sLaunch` | Noise buffer | Sharp "thwip" on release |
| `sHit` | Sine oscillator | Hit sound (pitch varies by ring) |
| `sBull` | 4-note chord | Triumphantly ascending notes on bullseye |
| `sStart` | 3-note triangle | Game start fanfare |
| `sEnd` | 3-note triangle | Game over tone |

### Mobile HUD

On-screen controls appear on touch devices (`@media(pointer:coarse)`):

- 4-way directional pad (◀ ▲ ▼ ▶)
- Jump button (⬆ Jump)
- Fire button (🔥 Fire) — same charge/release mechanic as desktop
- Drag-to-aim on the game canvas
- **Critical fix**: `#hud.on` requires `pointer-events: auto` for touch input to pass through

---

## Development History

### v1 — Initial Prototype

- Basic Three.js scene with terrain and arrow shooting
- Simple collision with disc targets

### v2 — Scoring & Rings

- Added concentric ring targets (10/7/5/3/1 point zones)
- Bullseye detection
- Score tracking and timer (60s)

### v3 — Arrow Redesign & Hitbox Refinement

- **Arrow geometry**: Redesigned from large BoxGeometry disc to thin ConeGeometry arrowhead (radius=0.12, height=0.4)
- **Hitbox**: Tightened from 2.5 to 0.12+0.05 tolerance for precision aiming
- **Arrow origin**: Fixed fletching-behind-camera bug — tip now at group origin (z=0), fletching extends in -Z
- **Collision**: Added 3-level swept collision (maxT=50) to catch fast arrows between frames
- **Y-tolerance**: Added `vDist <= 0.3` check to prevent scoring when arrow flies over/under target

### v4.0 — Full Rewrite & Mobile Support

Complete rewrite with fresh design decisions:

- **Clean HTML structure** — proper document structure (prior version had extra `</div>` that closed `<body>` prematurely, breaking Three.js module execution)
- **CDN reliability** — switched from esm.sh to jsdelivr importmap for Three.js module loading
- **Arrow spawn fix** — spawn at `cam.position + (0, 0.2, 0)` instead of `cam + dir`, so fletching doesn't clip behind camera
- **Mobile HUD** — 6 on-screen buttons (move x4, jump, fire) with touch/mouse event binding
- **Drag-to-aim** — touch drag rotates camera yaw/pitch
- **CSS fix** — `#hud.on` now has `pointer-events: auto` to enable mobile button interaction (parent `#hud` had `pointer-events: none` which blocked all touch input)
- **Versioning** — version number shown on title screen

#### Key bugs fixed during v4.0 development:

| Bug | Root Cause | Fix |
|-----|-----------|-----|
| Black blank screen | Extra `</div>` closed `<body>` prematurely, Three.js `<script type="module">` ended up outside body and never executed | Removed extra closing tag, fixed HTML structure |
| Arrow invisible despite sound | Fletching at z=-2.5 placed behind camera when spawned at cam+dir. Group origin was 1 unit forward of camera | Spawn at cam position, redesign arrow so tip at z=0 (group origin) |
| Arrow too large/easy | BoxGeometry(5,5,10) arrowhead made oversized hitbox | ConeGeometry(0.12, 0.4) + 0.12+0.05 tolerance |
| Collision scoring Y-insensitive | Only checked horizontal distance, ignored vertical offset | Added vDist = Math.abs(P.y - center.y) <= 0.3 check |
| Vercel CLI version error | CLI 43.2.0 too old for deployment API | Upgraded with npx vercel@54.20.1 |
| Mobile controls inactive | `#hud { pointer-events: none }` blocked all touch input on child buttons | Added `#hud.on { pointer-events: auto }` |
| Three.js CDN unreliable | esm.sh had intermittent module loading failures | Switched to jsdelivr CDN |

### v4.1.0 — Scoring Fix

Fixed collision detection so arrows hitting targets at any distance register properly:

- **Removed** destructive `clamp(t, 0, 1)` that truncated intersection positions on fast arrows
- **Added** proper Z-plane crossing detection via sign-change interpolation
- **Widened** Y-tolerance from 0.3 to 5.0 to handle parabolic arcs and terrain elevation differences
- **Fixed** multi-frame hit detection — arrows crossing target Z-plane between frames now properly detected

### v4.1.1 — Arrow Visibility Fix

Fixed issue where arrows disappeared immediately after firing:

- **Root cause**: Case 2 Z-plane extrapolation predicted hits on far targets on the very first frame, removing the arrow before it was ever rendered
- **Fix**: Removed predictive extrapolation. Only detect hits when arrow physically crosses or is adjacent (±0.5) to target's Z-plane
- **Added** travel-distance guard (minimum 0.1 units from spawn) to prevent first-frame false hits from proximity check

### v4.2.0 — Deployment Refresh

- Version bump for cache invalidation on Vercel deployment

---

## Directory Structure

```
archers/
├── archers_peak.html      # Production game (v4.2.0) — 49.5 KB, ~1265 lines
├── archers_peak_old.html  # Original v3 version (backup) — 47.1 KB
└── README.md              # This file

Vercel staging (separate location):
/tmp/vercel-archers/
├── index.html             # Staging copy for Vercel deployment
└── vercel.json            # Static site routing config
```

---

## Deployment

### Vercel

The game is deployed as a static site with a catch-all route (`vercel.json`):

```json
{
  "version": 2,
  "builds": [{ "src": "index.html", "use": "@vercel/static" }],
  "routes": [{ "src": "/(.*)", "dest": "/index.html" }]
}
```

- **Production URL**: `https://solar-open2-archers.vercel.app`
- Deployed via: `npx vercel@54.20.1 --prod --yes` from `/tmp/vercel-archers/`

### GitHub

- **Repository**: `https://github.com/hunkim/archers_peak`
- **Branch**: `main`
- Commits tracked with version-annotated messages

---

## Performance Notes

- Frame rate independent physics (dt-clamped to max 50ms)
- Object pooling for arrows (max 6 active) and hit particles (200 max)
- `frustumCulled = false` on arrow groups for consistent visibility
- Shadow map: 2048×2048 with PCFSoftShadowMap
- Tone mapping: ACESFilmic with exposure 1.5

---

## License

Created by Upstage Solar Open2. Built with Three.js (MIT License).
