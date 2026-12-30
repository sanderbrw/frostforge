# FrostForge 3D

A self-contained **full-3D WebGL Satisfactory-style arctic factory game** built in pure HTML5, WebGL, vanilla CSS, and JavaScript — **zero external dependencies or build steps**.

Open `index.html` in any modern desktop or mobile browser (or deploy on Cloudflare Workers / GitHub Pages) to play instantly.

## Features

- **Full-3D WebGL Arctic World (`26×20`, 4 Unlockable Sectors)**
  - Custom self-contained **WebGL 3D engine** with WebGL2 soft PCF directional shadows, glossy Blinn-Phong lighting, sky dome & horizon fog, procedural shader textures, beveled toy-3D geometry, and a crisp 2D screen-space label overlay.
  - **Free 360° Camera Orbit & Tilt** (`Right-Drag` / `Middle-Drag` / `Alt+Drag` / **Orbit Mode button** / 2-finger twist & tilt), smooth zoom, camera-relative panning, rotating live compass needle, and true 3D frustum quad on the sector minimap.
  - Every entity is **fully 3D**: curved extruded conveyor belts, articulated animated machines (rotating kiln drum, spinning logger sawblade, bobbing drill cone, dual refiner coils, stamping assembler press, levitating Cryo Forge core, spinning geothermal turbine), delivery trucks with 6 rotating wheels, walking parka workers carrying swaying 3D stacks, wooden palisade fences, hooded streetlamps, snowy pines, glacial crystals, alpine peaks, and translucent frost barriers.
  - Start in **Starter Yard** and shatter frost barriers to unlock **Iron Ridge** (`2×` Pure Iron veins), **Copper Basin** (Copper, Geothermal Vent & 2nd truck dock), and **Glacial Spire** (Pure Cryo Quartz & Thermal Vent).
- **Deep Production Chains & Satisfactory Logistics**
  - **Timber Logger** → **Charcoal Kiln** → Coal Briquettes (also fuels **Coal Generators**)
  - **Ore Drill** (`2×` on Pure veins) → **Blast Smelter** (Steel Ingots / Copper Ingots) → **Wire Refiner** (Copper Coils / Cryo Lenses) → **Frost Assembler** (Frost Turbines) → **Cryo Forge** (Cryo Cores)
  - **Welded Auto-Curving 3D Conveyors** (`Mk.1`, `Mk.2`, `Mk.3` — drag over lower belts to upgrade in place), **Splitters**, **Mergers**, **48-item FIFO Storage Buffers**, and dual-dock **Loading Hoppers** feeding orange cargo trucks.
  - **Power Grid** (`50 MW` starter hub, **Coal Generators**, **Geothermal Plants**) with proportional brownout.
  - **Cryo Slugs & Supply Drop Crates** granting **Cryo Shards** for 3-level machine overclocking (`150% / 200% / 250%`).
- **Effortless Building & Placement UX (Desktop + Mobile)**
  - Glowing 3D **valid-tile deposit beacon rings & bobbing cones** whenever placing a Logger, Drill, Geothermal Plant, or Hopper.
  - **Smart Auto-Orientation** aligns machines and starting belts with adjacent inputs/outputs.
  - **Floating Ghost Status Pills** (`✓ $60`, `⇄ Swap`, `↻ Tap to rotate belt`, or exact error reason).
  - **Drag-to-Aim + Touch Offset + `Place ✓` Confirmation** on touch devices so your thumb doesn't hide the tile.
  - **Free `Move` Tool** (move or swap any building for free) and **100% Refund `Undo`**.
- **Engagement & Auto-Save**
  - Express Rush Orders with Streak (`🔥`) and 20s **Hyper-Overdrive (`2×`)** surge, Flow Momentum multiplier (`1.0×–1.5×`), Mastery Ranks, Live Analytics Codex, and `localStorage` auto-save (`frostforge_v2_save` compatible).

## Controls

| Input | Action |
|---|---|
| `Right-Drag` / `Middle-Drag` / `Alt+Drag` | Free 360° 3D camera orbit & tilt |
| `Orbit` button (top-right) / 2-finger twist | Mobile free 3D orbit & tilt |
| `E` / `Shift+E` (or `,` / `.`) | Spin camera smoothly yaw CW / CCW |
| `[` / `]` | Tilt camera pitch lower / higher |
| `Drag Belt` | Lay auto-curving 3D conveyors & upgrade lower belts |
| `Tap Belt` (belt tool) | Rotate an existing belt 90° |
| `R` | Rotate machine / belt direction |
| `F` / `Move` button | Relocate or swap any building for free |
| `Z` / `Undo` button | Undo last build or move (100% refund) |
| `Q` | Eyedropper copy tool under cursor |
| `WASD` / Arrow keys | Move the lead arctic worker (camera-relative) |
| `M` | Toggle interactive sector minimap |
| `G` | Open Recipes Codex & Live Analytics |
| `Home` | Fly camera back to hero angle |
| `Esc` / `V` | Select / Pan mode |
| `X` / `Delete` | Demolish (80% refund + shards) |

## Running Locally

Just open `index.html` directly in your browser, or run any static server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploying on Cloudflare Workers (`frostforge.brauwers.be`)

This repo is pre-configured for **Cloudflare Workers Static Assets** via `wrangler.jsonc`, `.assetsignore`, and `_headers` (keeping `index.html` at the root so local opening and GitHub Pages also continue to work):

1. In the Cloudflare dashboard, go to **Workers & Pages → Create application → Connect to Git** and select `sanderbrw/frostforge`.
2. Set the Worker **name** to `frostforge` (matching `wrangler.jsonc`), **Production branch** to `main`, leave the **Build command** empty, and use the default **Deploy command** (`npx wrangler deploy`).
3. Once deployed, go to the Worker's **Settings → Domains & Routes → Add → Custom Domain** and add `frostforge.brauwers.be`.
   - Alternatively, uncomment the `routes` block in `wrangler.jsonc` (make sure there is no existing conflicting CNAME record for `frostforge.brauwers.be`).

