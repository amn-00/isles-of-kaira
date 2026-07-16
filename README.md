# Isles of Kaira — Interactive World Map Prototype

A navigable "world map" interface built as a working prototype for **travokarma's Game Design Intern (2D Concept Art & Interactive World Systems)** role — specifically the interactive-systems half of the JD.

**Live demo:** _(add your deployed URL here)_
**Stack:** Single-file HTML + SVG + vanilla JS. No frameworks, no build step, ~zero load time. Runs on desktop and mobile.

## What it demonstrates (mapped to the JD)

| JD requirement | Where it lives in the prototype |
|---|---|
| "Navigable world-map style interfaces (zoom, pan…)" | Full camera system: drag-to-pan, scroll-wheel zoom, pinch-to-zoom on touch, zoom buttons, animated reset |
| "…clickable hotspots, location previews" | 5 lantern hotspots with pulse affordance; tapping opens a preview card with type, description, stats and actions |
| "Take guided tours" | **Guided Tour mode** — camera auto-flies stop-to-stop along a dashed voyage route, with per-stop narration and progress (Stop 2 / 5) |
| "Enter specific locations" | "Enter location" opens a full detail view with lore and interior points of interest |
| "Basic UX principles for navigation and map-style interfaces" | Screen-constant marker sizing (markers counter-scale so they stay tappable at any zoom), camera bounds clamping, coordinate readout, escape-to-close, visible focus states |
| "Visual consistency between concept art and in-game environment" | One token system (ink sea / parchment land / lantern amber) applied across map, HUD, cards and detail views |
| "Document design decisions" | This file |

## Design decisions

- **Camera math on an SVG group, not the viewBox** — makes zoom-at-cursor and pinch-at-midpoint exact via `getScreenCTM()`, and lets the tour animate scale + translate with a single eased interpolation.
- **Markers counter-scale (1/zoom)** — hotspots keep a constant on-screen size, so tap targets never shrink below usable at high zoom and never dominate the map when zoomed out.
- **Tour = the same camera primitive** — the guided tour reuses `focusPOI()`, so tour framing and manual hotspot framing are always consistent.
- **Reduced motion respected** — pulse/route animations and camera easing are disabled under `prefers-reduced-motion`; the tour jump-cuts instead.
- **All art is inline SVG** — islands, mountains, forest, river, dunes are hand-placed paths, standing in for real 2D concept art. Swapping in actual illustrated layers (raster or vector) requires no changes to the interaction system.

## Controls

Drag to pan · scroll or pinch to zoom · tap a lantern for a preview · **▶ Guided tour** for the auto-camera walkthrough · Esc closes everything.

## Running it

Open `index.html`. That's it. To deploy: push to a GitHub repo and import in Vercel (framework preset: "Other").
