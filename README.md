# AeroPath UK — CAA VFR Beta (`v3`)

A lightweight, mobile-ready **Progressive Web App (PWA)** for UK VFR flight planning, built in a single self-contained HTML/Canvas file (`index.html`) with offline tile caching, live GPS tracking, airspace conflict detection, weight & balance, and shareable flight plans.

> **Disclaimer:** AeroPath UK is a **beta flight planning tool** for planning and educational use only. Always check official **NATS / CAA AIS**, charts, and **NOTAMs** before flight. Never use this app as a sole navigation reference in flight.

---

## Features

### 1. Interactive Web Mercator Map & Layers
- **Multiple background styles:** OpenStreetMap Standard (default), CartoDB Dark Matter, CartoDB Positron Light, and an offline built-in UK coastline outline.
- **Offline tile caching:** One-tap **Cache View Offline** saves visible map tiles via the browser Cache API (`aeropath-tiles-v1`).
- **Touch & mouse controls:** Tap/click to add waypoints, drag pins to move, right-click/long-press to delete, pan & pinch-to-zoom.
- **Layer toggles:** Lat/Lon grid, airspace labels, and category-filtered airfields (**GA**, **Major/Commercial**, **Farm Strips**).

### 2. Multi-Leg Route Planning & Timing
- **Airfield Route Builder:** Search and filter built-in UK airfields, major airports, and farm strips. Reorder stops, add intermediate stops, or add a one-tap **Return Leg**.
- **Custom Coordinates Mode:** Add waypoints via `lat, lon` input or by tapping directly on the map. Manage and delete individual waypoints.
- **Quick Demo Presets:** Built-in `EGLL → EGPH` and `EGKB → EGBJ` routes.
- **Waypoint Timing & PLOG:** Toggleable timing shown on both the map and the Pilot Log (PLOG) in **Real Time (ETA Clock)** or **Elapsed Travel Time (`Xh Ym`)**.

### 3. Airspace Conflict Detection & Auto-Avoid
- **GeoJSON Airspace Support:** Automatically loads `./airspace.geojson` (with a toggle to switch back to built-in demo circles) and supports uploading custom `.geojson` / `.json` files.
- **Conflict Checking:** Segment-vs-polygon intersection and point-in-polygon detection for GeoJSON zones; circle-distance checks for built-in fallback zones.
- **Auto-Avoid NFZ:** Automatically inserts purple (`A`) perpendicular detour waypoints with a `2.5 NM` buffer around prohibited/restricted zones.
- **Color-coded Legs:**
  - **Green:** Clear
  - **Amber:** Controlled TMA/CTR advisory
  - **Red:** NFZ/Restricted conflict, altitude/MTOW limit, or refuel required
  - **Purple:** Auto-detour leg

### 4. Aircraft Profiles, Fuel & Weight & Balance
- **CAA Standard Units:** `kt`, `ft`, `NM`, `kg`, `L`, `L/hr` (Avgas density `0.72 kg/L`).
- **Built-in Aircraft Presets:**
  - Evektor SportStar (LAA Microlight / VLA)
  - Bölkow Bo 209 Monsun (SEP)
  - Cessna 172S Skyhawk (SEP)
  - Piper PA-28 Archer III (SEP)
- **Live Calculations:** Groundspeed (with headwind/tailwind), weight-adjusted effective fuel burn (`0.88 + 0.24 × load ratio`), MTOW bar & CG range, max range with configurable reserve (`30–90 min`), and per-leg remaining fuel.

### 5. Live GPS & Off-Path Intercept
- **Device Geolocation:** Shows your live position with a custom aircraft icon rotated to heading.
- **Off-Path Warning:** Displays a red warning banner, intercept heading, and dashed intercept line whenever GPS position deviates more than `1.5 NM` from the active route.

### 6. Saved & Shared Flight Plans
- **Local Storage:** Save, load, rename, and delete flight plans locally (`aeropath_saved_plans_v1`).
- **Shareable Links:** Encode the entire flight plan (aircraft, fuel, weights, altitude, wind, stops, waypoints) into a URL hash (`#plan=...`) using Base64url encoding. Auto-loads when opened from a shared link.

### 7. PWA, System Info & Error Console
- **Installable Mobile PWA:** Includes manifest, iOS/Android install guide modal, `beforeinstallprompt` handling, and Service Worker registration (`sw.js`, cache `aeropath-beta-v3`).
- **System Info Modal (`i`):** Displays active data sources, GeoJSON zone count, tile provider, routing rules, and aircraft profile.
- **Built-in Error Console (`⚠`):** Captures runtime, promise, tile, GPS, GeoJSON, cache, and PWA errors with deduplication and a pulsing badge.

---

## What's Loaded & Where From

### External Map Tile Providers (Online)
- **OpenStreetMap Standard (Default):** `https://tile.openstreetmap.org/{z}/{x}/{y}.png`
- **CartoDB Dark Matter:** `https://a.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}.png`
- **CartoDB Positron Light:** `https://a.basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png`

### Local Repository / App Files Referenced
- `./airspace.geojson` — Auto-fetched on startup for GeoJSON airspace polygons and conflict checking (with option to upload custom `.geojson` / `.json`).
- `./sw.js` — Service Worker registered for offline PWA caching (`aeropath-beta-v3`).
- `./manifest.webmanifest` — Web App Manifest for installable PWA metadata.
- `./apple-touch-icon.png`, `./favicon-32x32.png`, `./favicon-16x16.png` — App icons.

### Built-in Data (Hardcoded inside `index.html`)
- **UK & Ireland Coastlines:** Built-in polygon coordinates (`GB_COAST`, `NI_COAST`, `IRE_COAST`) for offline fallback rendering.
- **Fallback Airspace Zones (8 demo circles):** `EG P101` (Central London), `EG D133` (Salisbury Plain), `EG R313` (Sellafield), `EG D201` (Aberporth), `EG D323` (Spadeadam), `MAN TMA`, `BHX CTR`, and `EDI CTR`.
- **UK Airfields & Farm Strips:** Curated list of GA airfields, major/commercial airports, and unlicensed grass farm strips across England, Scotland, Wales, Northern Ireland, Isle of Man, and the Channel Islands.
- **Aircraft Presets:** Performance, fuel, and W&B specs for SportStar, Monsun, C172S, and PA-28 Archer III.

### Browser APIs Used
- `navigator.geolocation` — Live GPS tracking and heading.
- `caches` (Cache API) — Offline storage of map tiles (`aeropath-tiles-v1`).
- `localStorage` — Persistence for saved flight plans (`aeropath_saved_plans_v1`).
- `navigator.share` / `navigator.clipboard` — Sharing and copying plan links.
- `navigator.serviceWorker` — PWA offline shell registration.