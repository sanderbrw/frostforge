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
  - **Blueprint 2-Building Auto-Connect & Automatic Belt Direction** (`Mk.1`, `Mk.2`, `Mk.3`): click or drag between any two buildings/tiles (or use **`Connect` / `C`** in the Inspector) to preview and lay a complete curved 3D conveyor path in one atomic undoable batch. Flow direction is **detected automatically** (producer → consumer, even if clicked in reverse), and pressing **`R`** toggles **`Flip Curve`**.
  - **1-Click Belt Upgrades (Atomic Undo)**: upgrade a single belt, click **`Line (N)`** in the Inspector (or **`Shift+Click`** while holding `Mk.2`/`Mk.3`), or hit **`Upgrade All`** in the build bar / Analytics tab to upgrade every lower-tier belt in the factory while keeping items moving.
  - **5 New Satisfactory Buildings**: **Smart Splitter** (filter Front output to 1 item via Inspector chips), **AWESOME Sink** (shreds surplus into **FICSIT Tickets** + 70% instant cash), **Boost Pylon** (`+25%/+40%/+60%` speed aura in a 5×5 zone), **Power Battery** (stores surplus MW & auto-discharges up to `+60/95/140 MW`), and **Solar Array** (clean fuel-free `+45/75/115 MW`).
  - **Power Grid** (`50 MW` starter hub, **Coal Generators**, **Geothermal Plants**, **Solar Arrays**, **Power Batteries**) with proportional brownout — click the **Power Pill** anytime to check grid health or jump straight to a starved Coal Generator.
  - **Cryo Slugs & Supply Drop Crates** granting **Cryo Shards** for 3-level machine overclocking (`150% / 200% / 250%`).
- **Interactive 4-Tab FICSIT Codex & Hooked Goals UI**
  - **Recipes Book (`G`)**: searchable, filterable (`All`/`Unlocked`/`Raw`/`Refined`/`Endgame`) cards with expandable **recursive supply-chain trees**, downstream "Used In" tags, live rate/min, **`Build`** tool launcher, and **`Locate`** camera jump.
  - **Goals & Bottleneck Scanner** (click the **Tier Pill**): live **Factory Health Scanner** flagging starved generators, blocked outputs, missing inputs, and congested Mk.1 belts with 1-click **`Jump`**, plus 8 bite-sized **Pioneer Onboarding Steps**, Tier 1–5 roadmap, and quick Sector unlocks.
  - **AWESOME Shop (`B` / click Tickets pill)**: spend **FICSIT Tickets** earned from AWESOME Sinks & Express Orders on permanent upgrades (`Belt Grease`, `Precision Drive`, `Turbo Haulers`, `HUB Capacitor`, `Flow Stabilizer`, and repeatable `Shard Packs`).
  - **Live Analytics**: summary cards (Active Buildings, Tickets, Battery charge, FPS), 1-click **`Upgrade All Belts`**, and horizontal Produced vs. Shipped throughput bars.
- **Effortless FICSIT-Inspired UI/UX (Desktop + Mobile)**
  - **Obsidian Glass Blueprint Preview Bar** showing name, description, rate/min, MW badge, and deposit terrain tag.
  - **Upgraded Building Inspector** with live status badges (`Running · X/min`, `Congested`, `Waiting`, `Output Full`, `Discharging`, `Boosting`), recipe-pin & Smart Splitter filter chips, **`Line (N)`** belt upgrades, **`Connect` (`C`)**, belt inspection & `Take`, **`Copy` (`Q`)**, and **`Flush`**.
  - Glowing 3D **valid-tile deposit beacon rings & bobbing cones**, **Boost Pylon 5×5 aura preview**, **smart auto-orientation**, **floating ghost status pills**, and **drag-to-aim + touch offset + `Place ✓`** on mobile.
  - **Free `Move` Tool with Attached-Belt Auto-Rerouting & Elastic Belt Reshaping** and **Atomic Multi-Step Undo** (undoes builds, blueprint belt batches, belt upgrade batches, moves, belt reshapes, and demolishes cleanly).
- **Engagement & Auto-Save**
  - **Express Rush Orders** with Streak (`🔥`), **`?`** direct recipe jump, **`↻`** reroll (`$15`), weighted **variable bonus drops** (`+1 Shard`, `+1 Ticket`, `+45% Jackpot`, `15s Surge`), Flow Momentum multiplier, Mastery Ranks, and `localStorage` auto-save (`frostforge_v2_save` compatible).

## Controls

| Input | Action |
|---|---|
| `Right-Drag` / `Middle-Drag` / `Alt+Drag` | Free 360° 3D camera orbit & tilt |
| `Right-Click` (no drag) | Cancel active blueprint / build mode or close Inspector |
| `Orbit` button (top-right) / 2-finger twist | Mobile free 3D orbit & tilt |
| `E` / `Shift+E` (or `,` / `.`) | Spin camera smoothly yaw CW / CCW |
| `[` / `]` | Tilt camera pitch lower / higher |
| `Click A → B` / `Drag A → B` (belt tool) | Blueprint auto-connect 2 buildings (auto-detects flow direction) |
| `Shift+Click` (Mk.2 / Mk.3 belt) | Upgrade entire connected belt line in 1 click |
| `C` / `Connect` button (Inspector) | Start a blueprint belt connection from the selected building |
| `R` | Rotate machine or **`Flip Curve`** during blueprint belt preview |
| `F` / `Move` button | Relocate/rotate building (auto-reroutes belts) or bend any belt segment |
| `Ctrl/Cmd+Z` / `Z` / `Undo` button | Undo last build, belt batch, belt upgrade batch, move, or demolish |
| `Q` / `Copy` button | Eyedropper copy tool under cursor or Inspector |
| `G` / click Tier Pill | Open FICSIT Codex (Recipes, Goals, AWESOME Shop, Analytics) |
| `B` / click Tickets Pill | Open AWESOME Shop |
| `WASD` / Arrow keys | Move the lead arctic worker (camera-relative) |
| `M` | Toggle interactive sector minimap |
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

