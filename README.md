# Pro 3D Floor Plan & Interior Design Simulator

A pure front-end 2D CAD & 3D architectural simulator built in a single `index.html` with no build step: draw or customize multi-floor house plans (orthogonal or angled walls), scan blueprints using AI Vision, furnish rooms in 2D or directly with 3D gizmos, simulate geographic sunlight & indoor Kelvin lighting, record walkthrough tours, export 360° panoramas & `.glb` models, and compute a full Bill of Materials (BOM).

> **Fork Credits:** Forked from [`wy51ai/floorplan-3d`](https://github.com/wy51ai/floorplan-3d) originally created by **wuyi** ([MIT License](LICENSE)).

## Features

**2D CAD & Custom Floor Plan Editor**
- Custom editable house layouts (`Edit Plan` / `P`): draw orthogonal or **free-angle walls**, rectangular/polygonal rooms, carve swing doors, double doors, archways, sliding doors, and windows
- Multi-floor levels (`+` / `−` floor switcher in header) with lower-floor ghost overlay in 2D
- Blueprint image underlay: upload `.png`/`.jpg`, move, adjust opacity, and calibrate real-world millimeter scale
- **AI Vision Floor Plan Scanner (`AI Scan Plan`)**: upload any architectural plan, screenshot, or hand sketch (supports Gemini, OpenAI, and Anthropic keys stored locally in browser) to auto-generate walls, rooms, doors, windows, and furniture
- Electrical & Plumbing (`MEP`) layer: outlets, 16A AC outlets, switches, ceiling lamps, data/LAN, water valves, floor drains
- Door-swing clearance collision warnings, alignment guides, selectable grid step (`10mm`/`50mm`/`100mm`), measuring tool (`M`), and non-bearing wall demolition (`X`)

**Pro 3D Scene & Simulator**
- **Direct 3D Editing**: `TransformControls` gizmo (`Move`, `Rotate`, `Scale`) in Orbit mode + elevation (`mm`) editing
- **Realistic PBR & Lighting**: `RoomEnvironment` studio reflections, textured wall finishes (`Paint`, `Tile`, `Wood Slat`, `Brick`, `Concrete`, `Wallpaper`) + custom per-wall colors, baseboards/trim, continuous section cut slider (`0.4m`–ceiling height), and night lighting with per-lamp **Kelvin color temperature** & intensity
- **Geographic Sun Simulation**: real solar azimuth/altitude by latitude and season (`Winter`, `Spring`, `Summer`, `Autumn`, time slider)
- **Multi-Floor 3D Stacking** & staircases (`Straight`, `L-Shaped`, `Spiral`)
- **Custom 3D Model Import**: drop/upload `.glb` / `.gltf` objects into your library (persisted in browser IndexedDB)
- **Virtual Tours & Exports**: Saved Camera Views, smooth camera tour playback, `.webm` video recording, **360° equirectangular panorama PNG**, 3D `.glb` export, and 2D/3D PNG snapshots

**Bill of Materials (BOM) & Cost Estimate**
- Automatic itemized BOM modal (`Estimate`): net floor areas + 10% waste, net wall finish areas (openings deducted), furniture & MEP quantities, and **CSV export**
- Full Undo / Redo history (`Ctrl/⌘ + Z` / `Ctrl/⌘ + Shift + Z`), JSON project export/import, and browser `localStorage` persistence

## Quick Start

```bash
git clone <repository-url>
cd <repository-directory>
```

Then simply open `index.html` in your browser. Alternatively, start a local static server:

```bash
python3 -m http.server 8000
# Visit http://localhost:8000
```

> Three.js is loaded from the jsDelivr CDN, so an internet connection is required the first time you open the 3D scene.

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `T` | Toggle 2D / 3D |
| `V` / `P` / `M` / `X` | Select / Edit Plan / Measure / Demolish walls |
| `R` / `Shift+R` | Rotate selected furniture or plan element |
| `Delete` / `Backspace` | Delete selected furniture |
| `Ctrl/⌘ + D` | Duplicate selected furniture |
| `Ctrl/⌘ + Z`, `Ctrl/⌘ + Shift + Z` | Undo, redo |
| `F` | Fit to window |
| `+` / `-` | Zoom in / out |
| `[` / `]` | Show / hide the furniture library (left) and the side panel (right) |
| `Shift + F` | Fullscreen |
| `Esc` | Cancel current action |
| Walkthrough: `WASD` / arrow keys, `Shift`, `E` | Move, walk faster, open / close doors |

## Tech Stack

- Vanilla HTML / CSS / JavaScript — no framework, no build step
- 2D floor plan rendered with SVG
- 3D scene built with [Three.js](https://threejs.org/) r160 (`OrbitControls`, `PointerLockControls`, `TransformControls`, `GLTFLoader`, `GLTFExporter`, `RoundedBoxGeometry`, `RoomEnvironment`, `CSS2DRenderer`)
- Project state stored in `localStorage`; custom `.glb` assets stored in `IndexedDB`

## Customizing Defaults

Built-in templates and catalog data live in `index.html`:

- `DEFAULT_ROOMS` / `PLAN_TEMPLATES`: default floor plans and presets
- `MATS` / `WALL_FINISHES`: floor materials and wall surface finishes
- `LIB` / `PLAN_ITEMS` / `MEP_ITEMS`: furniture, staircases, architectural elements, and MEP points
- `buildFurniture()`: 3D procedural meshes & custom `.glb` loader

## Contributors & Credits

- **Fork Maintainer:** [Anas15161](https://github.com/Anas15161)
- **Co-developed with:** Google Gemini (Antigravity)
- **Original Repository:** [wy51ai/floorplan-3d](https://github.com/wy51ai/floorplan-3d)
- **Original Author:** **wuyi** — X (Twitter): [@akokoi1](https://x.com/akokoi1)

## License

[MIT](LICENSE) — Original work Copyright (c) 2026 wuyi.
