# FrostForge 3D

A self-contained **full-3D WebGL Satisfactory-style arctic factory game** built in pure HTML5, WebGL, vanilla CSS, and JavaScript — **zero external dependencies or build steps**.

Open `index.html` in any modern desktop or mobile browser (or deploy on Cloudflare Workers / GitHub Pages) to play instantly.

## Features

- **Full-3D WebGL Alpine Wilderness World (`26×20`, 4 Unlockable Sectors)**
  - Custom self-contained **WebGL 3D engine** with WebGL2 soft PCF directional shadows, glossy Blinn-Phong lighting, sunlit sky dome with wispy clouds & horizon fog, procedural alpine tundra/gravel/steel textures, and a crisp 2D screen-space label overlay.
  - **Static GPU Batching & `HD`/`Eco` Quality Toggle**: Craggy alpine mountains, winding frozen glacial meltwater river, 64 layered pine/spruce trees, granite boulders, fallen mossy logs, and bioluminescent cyan flora are baked into static GPU draw batches with VBO state caching and shadow-pass culling. Toggle **`HD` / `ECO`** in the top bar anytime (and view live FPS in the Analytics Codex).
  - **Free 360° Camera Orbit & Tilt** (`Right-Drag` / `Middle-Drag` / `Alt+Drag` / **Orbit Mode button** / 2-finger twist & tilt), smooth zoom, camera-relative panning, rotating live compass needle, and true 3D frustum quad on the wilderness sector minimap.
  - Every entity is **fully 3D**: modular FICSIT steel & amber foundation pads under buildings, curved extruded conveyor belts on twin amber-footed stanchions, Pioneer Field HUB terminal pad, articulated animated machines, Expedition Rovers on a compacted gravel haul trail with tire ruts & steel loading docks, compact outpost beacon tripods, walking parka workers carrying swaying 3D stacks, and translucent frost barriers.
  - Start in **Starter Yard** and shatter frost barriers to unlock **Iron Ridge** (`2×` Pure Iron veins), **Copper Basin** (Copper, Geothermal Vent & 2nd truck dock), and **Glacial Spire** (Pure Cryo Quartz & Thermal Vent).
- **Deep Production Chains & Satisfactory Logistics**
  - **Timber Logger** → **Charcoal Kiln** → Coal Briquettes (also fuels **Coal Generators**)
  - **Ore Drill** (`2×` on Pure veins) → **Blast Smelter** (Steel Ingots / Copper Ingots) → **Wire Refiner** (Copper Coils / Cryo Lenses) → **Frost Assembler** (Frost Turbines) → **Cryo Forge** (Cryo Cores)
  - **Multi-Recipe Pinning**: Pin multi-recipe machines (e.g., Blast Smelter, Wire Refiner) directly inside the Inspector (`Auto` or specific recipe), persisted across saves.
  - **Blueprint 2-Building Auto-Connect & Automatic Belt Direction** (`Mk.1`, `Mk.2`, `Mk.3` — drag over lower belts to upgrade in place): click or drag between any two buildings/tiles (or use **`Connect` / `C`** in the Inspector) to preview and lay a complete curved 3D conveyor path in one atomic undoable batch. Flow direction is **detected automatically** (producer → consumer, even if clicked in reverse), and pressing **`R`** toggles **`Flip Curve`**. Also supports **Splitters**, **Mergers**, **48-item FIFO Storage Buffers**, and dual-dock **Loading Hoppers** feeding Expedition Rovers.
  - **Power Grid** (`50 MW` starter hub, **Coal Generators**, **Geothermal Plants**) with proportional brownout — click the **Power Pill** anytime to check grid health or jump straight to a starved Coal Generator.
  - **Cryo Slugs & Supply Drop Crates** granting **Cryo Shards** for 3-level machine overclocking (`150% / 200% / 250%`).
- **Effortless FICSIT-Inspired UI/UX (Desktop + Mobile)**
  - **Obsidian Glass Blueprint Preview Bar** appears above the dock on hover/selection showing name, description, rate/min, MW badge, and deposit terrain tag.
  - **Upgraded Building Inspector** with live status badges (`Running · X/min`, `Waiting`, `Output Full`, `Brownout`), recipe-pin chips, **`Connect` (`C`)**, belt inspection & `Take`, **`Copy` (`Q`)**, and **`Flush`**.
  - Glowing 3D **valid-tile deposit beacon rings & bobbing cones**, **smart auto-orientation**, **floating ghost status pills**, and **drag-to-aim + touch offset + `Place ✓`** on mobile.
  - **Free `Move` Tool with Attached-Belt Auto-Rerouting & Elastic Belt Reshaping** (relocate/rotate buildings with live rerouted ghost belts, or grab any middle belt segment to bend the chain while staying connected on both ends; charges/refunds only length changes) and **Atomic Multi-Step Undo** (undoes builds, blueprint belt batches, moves, belt reshapes, and demolishes cleanly).
- **Engagement & Auto-Save**
  - Express Rush Orders with Streak (`🔥`) and 20s **Hyper-Overdrive (`2×`)** surge, Flow Momentum multiplier (`1.0×–1.5×`), Mastery Ranks, Live Analytics Codex (with FPS), and `localStorage` auto-save (`frostforge_v2_save` compatible).

## Controls

| Input | Action |
|---|---|
| `Right-Drag` / `Middle-Drag` / `Alt+Drag` | Free 360° 3D camera orbit & tilt |
| `Right-Click` (no drag) | Cancel active blueprint / build mode or close Inspector |
| `Orbit` button (top-right) / 2-finger twist | Mobile free 3D orbit & tilt |
| `E` / `Shift+E` (or `,` / `.`) | Spin camera smoothly yaw CW / CCW |
| `[` / `]` | Tilt camera pitch lower / higher |
| `Click A → B` / `Drag A → B` (belt tool) | Blueprint auto-connect 2 buildings (auto-detects flow direction) |
| `C` / `Connect` button (Inspector) | Start a blueprint belt connection from the selected building |
| `Drag Belt` (over lower tier) | Upgrade existing belts to Mk.2 / Mk.3 in place |
| `R` | Rotate machine or **`Flip Curve`** during blueprint belt preview |
| `F` / `Move` button | Relocate/rotate building (auto-reroutes belts) or bend any belt segment |
| `Ctrl/Cmd+Z` / `Z` / `Undo` button | Undo last build, belt blueprint batch, move, reshape, or demolish |
| `Q` / `Copy` button | Eyedropper copy tool under cursor or Inspector |
| `WASD` / Arrow keys | Move the lead arctic worker (camera-relative) |
| `M` | Toggle interactive sector minimap |
| `G` | Open Recipes Codex & Live Analytics |
| `Home` | Fly camera back to hero angle |
| `Esc` / `V` | Select / Pan mode |
| `X` / `Delete` | Demolish (80% refund + shards, undoable) |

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

