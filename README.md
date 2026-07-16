# Isles of Kaira — Interactive World Map Prototype

A navigable "world map" interface built as a working prototype for **travokarma's Game Design Intern (2D Concept Art & Interactive World Systems)** role — the interactive-systems half of the JD, plus a level-design annotation layer and one fully explorable location as a vertical slice.

**Live demo:** https://isles-of-kaira.vercel.app
**Stack:** Single-file HTML + SVG + vanilla JS. No frameworks, no build step. Desktop + mobile (touch, pinch-zoom).

## What it demonstrates (mapped to the JD)

| JD requirement | Where it lives in the prototype |
|---|---|
| "Navigable world-map style interfaces (zoom, pan…)" | Full camera system: drag-to-pan, scroll-wheel zoom, pinch-to-zoom, zoom buttons, animated reset |
| "…clickable hotspots, location previews" | 5 lantern hotspots with pulse affordance → preview card with type, description, stats, actions |
| "Take guided tours" | **Guided Tour mode** — camera auto-flies stop-to-stop along a dashed voyage route with per-stop narration and progress |
| "Enter specific locations" | "Enter location" detail views for all 5 POIs; **Lantern Harbor is a full vertical slice** — an explorable district map with its own interactive points of interest |
| "Level design principles (flow, pacing, landmarks, sightlines)" | **Design Lens toggle** — blueprint-style overlay annotating landmarks, sightlines, player flow and pacing decisions directly on the map |
| "Basic UX principles for navigation and map-style interfaces" | Screen-constant marker sizing, camera bounds clamping, Esc-to-close everywhere, visible focus states, reduced-motion support |
| "Visual consistency between concept art and in-game environment" | One token system (ink sea / parchment land / lantern amber) shared by world map, harbor interior, HUD and cards |
| "Document design decisions and asset specifications" | This file: design decisions, asset specs, playtest log, engine-port notes |

## Interaction flow

```mermaid
flowchart LR
    W[World map\npan / zoom] -->|tap hotspot| P[Preview card]
    W -->|Guided tour| T[Tour mode\nauto-camera, 5 stops]
    T -->|Next stop| T
    T -->|End tour| W
    P -->|Enter location| D[Location detail\nlore + inner POIs]
    D -->|Lantern Harbor only| V[District map\nvertical slice]
    V -->|tap spot| S[Spot tooltip]
    V --> D --> W
```

## Design decisions

- **Camera math on an SVG group, not the viewBox** — zoom-at-cursor and pinch-at-midpoint are exact via `getScreenCTM()`, and the guided tour animates scale + translate with one eased interpolation. Tour framing and manual hotspot framing reuse the same `focusPOI()` primitive, so the camera language stays consistent.
- **Markers counter-scale (1/zoom)** — hotspots keep constant on-screen size, so tap targets never shrink below usable at high zoom and never dominate when zoomed out.
- **Design Lens as a separate layer, not baked in** — level-design reasoning (landmarks, sightlines, flow, pacing) toggles on top of the presentation layer, mirroring how design annotation should live separately from shipped art.
- **Vertical slice over five shallow interiors** — one location (Lantern Harbor) is fully explorable with its own POIs and in-fiction design notes; the other four stay at the lore-view level. Depth in one place beats thin coverage everywhere.
- **All art is inline SVG placeholder** — islands, mountains, harbor buildings are hand-placed paths standing in for real 2D concept art. Swapping in illustrated layers requires zero changes to the interaction system (see asset specs below).

## Asset specifications (artist hand-off)

| Asset | Canvas / anchor | Format | Notes |
|---|---|---|---|
| World map base | 1600 × 1000 units, POI anchors at fixed coords in `POIS[]` | Layered raster (PNG/WebP) or SVG | Replaces the placeholder island paths; safe zone 60u from edges (wave-mark band) |
| POI marker | 44 px min tap target at any zoom (counter-scaled in code) | SVG/PNG sprite | Pulse ring drawn by system; art only needs the lantern icon |
| Voyage route | Spline through POI anchors, drawn in tour order | Path data | Dash animation applied by system |
| Harbor district | 1200 × 700 units, 4 spot anchors in `SPOTS[]` | Layered: sky / hills / buildings / quay / water | Layer split is parallax-ready |
| Design Lens plates | Same world coords | Vector overlay | Annotation color #7FD8EC, mono type, kept on separate layer |

## Playtest & iteration log

| # | Found | Fix |
|---|---|---|
| 1 | Hotspot taps died on Android — pointer capture on the pan surface retargeted click events away from markers | Moved move/up listeners to `window`, removed capture; taps guarded by a drag-distance threshold instead |
| 2 | Markers became untappable when zoomed in (targets scaled down with the world) | Counter-scale markers by 1/zoom, clamped |
| 3 | Preview card covered the focused POI on phones | Camera focus biased 30u upward so the POI sits above the card |
| 4 | Wheel zoom drifted away from the cursor | Anchor zoom at the pointer via `getScreenCTM().inverse()` |

## Porting to a game engine (Unity mapping)

I haven't shipped in Unity yet — this is the port plan I'd execute while learning it:

- Camera group transform → **Cinemachine** virtual camera with confiner (bounds clamp)
- `POIS[]` / `SPOTS[]` data arrays → **ScriptableObjects** per location
- SVG hotspot click handling → 2D colliders + raycast on tap
- Guided tour sequence → **Timeline** or DOTween camera track reusing the same per-POI framing
- SVG paint layers → sorted sprite layers (the asset spec above is already split this way)

## Controls

Drag to pan · scroll or pinch to zoom · tap a lantern for a preview · **▶ Guided tour** for the auto-camera walkthrough · **Design lens** for level-design annotations · in Lantern Harbor, tap spots for design notes · Esc closes everything.

## Running it

Open `index.html`. To deploy: push to GitHub, import in Vercel (preset: "Other").
