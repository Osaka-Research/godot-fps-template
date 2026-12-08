# godot-fps-template

**Server-authoritative multiplayer FPS sandbox for Godot 4.3** — built-in ENet networking, drivable vehicles, rule-driven voxel building with moderation, and adaptive mobile touch controls in pure GDScript with zero plugins.

[![Godot 4.3](https://img.shields.io/badge/Godot-4.3-478CBF?logo=godotengine&logoColor=white)](https://godotengine.org/)
[![GDScript](https://img.shields.io/badge/GDScript-100%25-355570)](scripts/)
[![Platforms](https://img.shields.io/badge/Platform-Desktop%20%7C%20Android-3DDC84)](export_presets.cfg)
[![Assets CC0](https://img.shields.io/badge/3D%20Assets-CC0%20Kenney-lightgrey)](assets/licenses/)
[![GitHub Stars](https://img.shields.io/github/stars/Osaka-Research/godot-fps-template?style=flat)](https://github.com/Osaka-Research/godot-fps-template/stargazers)

```mermaid
flowchart LR
    subgraph Client["Local / Remote Peer (Desktop & Mobile)"]
        UI["Main Lobby<br/>Host / Join"]
        Input["FPS + Touch Input<br/>& Vehicle Controls"]
        Editor["Block Editor (B)<br/>Name, Color, Trigger, Action"]
    end

    subgraph Server["Authoritative Server (ENet UDP :8910)"]
        Net["Net Autoload<br/>Peers, Spawning & Grid"]
        Sim["Physics Simulation<br/>CharacterBody3D & VehicleBody3D"]
        Mod["Moderation Autoload<br/>Heuristics + Optional HTTP AI"]
    end

    UI -->|"ENet Peer"| Net
    Input -->|"RPC input (unreliable_ordered)"| Sim
    Editor -->|"submit_block_type RPC"| Mod
    Mod -->|"Approved palette sync"| Net
    Net -->|"MultiplayerSpawner<br/>Players/ & Blocks/"| Client
    Sim -->|"_sync_transform &<br/>_sync_vehicle_state"| Client
```

[Quick Start](#quick-start) · [Features](#features) · [How It Works](#how-it-works) · [Controls & Configuration](#controls--configuration)

---

## Why This Exists

Most Godot FPS starter projects are single-player controllers or client-authoritative demos where modified clients can teleport, spam entities, or desync vehicles. `godot-fps-template` gives you a complete, readable multiplayer foundation (<900 lines of GDScript across 10 files) where the server owns movement, vehicles, block placement, and player-created block rules out of the box.

| Capability | Typical Godot FPS Starter | `godot-fps-template` |
| :--- | :--- | :--- |
| **Movement & Vehicles** | Local-only or client-authoritative | Server-simulated `CharacterBody3D` & `VehicleBody3D` |
| **Networking** | None or single-scene stub | `ENetMultiplayerPeer` (UDP `8910`, up to `8` peers) + `MultiplayerSpawner` |
| **Building System** | Static prefabs only | Runtime Block Editor with custom trigger/action rules |
| **User-Generated Safety** | Unchecked RPCs | Heuristic allowlists + optional external HTTP moderation hook |
| **Mobile Support** | Desktop mouse/keyboard only | Auto-detected touch joystick, look drag, and action buttons + Android export preset |

---

## Features

- **Server-Authoritative FPS & Combat**: Clients send raw input via `_submit_input` RPCs; the server simulates movement (`6.0` walk / `9.5` sprint), gravity, jumping, health (`100 HP`), respawn points, and `100`-unit raycast hitscan shooting (`0.15s` cooldown).
- **Multiplayer Vehicles**: Enter and drive a 4-wheel `VehicleBody3D` (`E` within `4.0` units); the server locks `driver_id`, hides the driver's body, simulates steering/throttle/braking, and syncs velocity and transform to all peers.
- **Runtime Block Inventor & Grid Builder**: Press `B` to design new block types with custom colors, triggers (`touch`, `hit`, `timer`, `break`), and actions (`apply_force`, `deal_damage`, `heal`, `change_color`, `spawn_particle`, `destroy_self`, `spawn_block`), then place them on a `2.0`-unit 3D grid (`Right-Click` / `PLACE`).
- **Two-Stage Block Moderation**: Submitted block types pass server-side heuristic validation (length `1–24`, banned-word check, max `4` rules, min `0.5s` timer, parameter clamping) with an optional async `HTTPRequest` endpoint (`ai_review_url`) for LLM review.
- **Adaptive Mobile Touch HUD & Android Preset**: Automatically enables an on-screen left movement joystick, right camera drag, and `SHOOT` / `JUMP` / `PLACE` / `NEW` touch buttons when `DisplayServer.is_touchscreen_available()` is true, paired with a ready-to-export Android preset (`minSdk 21`).
- **Zero-Dependency Arena Scene**: Ships with a 40×40 enclosed test arena (`World.tscn`), 4 respawning hit targets, smoke particles, and a custom GLSL spatial wave shader (`water.gdshader`).

---

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/Osaka-Research/godot-fps-template.git
cd godot-fps-template
```

### 2. Open in Godot 4.3

Launch **Godot 4.3** (configured with the Mobile renderer), import `project.godot`, and run the main scene (`res://scenes/Main.tscn`, `F5`).

> To test multiplayer locally, enable **Debug -> Customize Run Instances** in the Godot editor and set **Instances** to `2` (or run a second instance from your terminal).

### 3. Host and join a session

1. In instance 1, click **Host** to start an ENet server on UDP port `8910` and load `World.tscn`.
2. In instance 2, leave the server IP at `127.0.0.1` (or enter the host's LAN IP) and click **Join**.
3. Walk around (`WASD`), shoot the targets (`Left-Click`), drive the car (`E`), or press `B` to invent and place a custom interactive block.

---

## How It Works

1. **Lobby (`Main.tscn` / `scripts/main.gd`)**: Calls `Net.host()` or `Net.join(ip)` using `ENetMultiplayerPeer` on port `8910` and transitions to `World.tscn` upon hosting or `connected_to_server`.
2. **World Replication (`scripts/net.gd`, `scenes/World.tscn`)**: `World` registers `$Players` and `$Blocks` with `Net`. Two `MultiplayerSpawner` nodes replicate player and block instances from the server to all connected peers.
3. **Input & State Loop (`scripts/player.gd`, `scripts/car.gd`)**: Each local peer captures keyboard/mouse or touch input and sends it via `unreliable_ordered` RPC to peer `1` (the server). The server steps physics and broadcasts transforms back to peers.
4. **Custom Block Pipeline (`scripts/block_editor.gd`, `scripts/moderation.gd`, `scripts/block.gd`)**:
   - Client submits a `{name, color, rules}` dictionary via `Net.submit_block_type.rpc_id(1, def)`.
   - Server runs `Moderation.review(def)` (heuristics + optional `ai_review_url` POST).
   - Approved types receive a sequential ID (`t1`, `t2`, …) and sync via `_sync_block_type` (or `_receive_full_palette` on late join).
   - Placed `Block.tscn` nodes encode cell coordinates and type ID in their replicated node name (`b_x_y_z_typeId`) so every peer renders the right color and executes local/server rules.

### Project Layout

```text
godot-fps-template/
├── project.godot              # Godot 4.3 config, Mobile renderer, Net & Moderation autoloads
├── export_presets.cfg         # Android debug export preset (minSdk 21, package com.template.fpstemplate)
├── assets/
│   ├── licenses/              # Kenney CC0 licenses (Blaster Kit 2.1, Car Kit 3.1)
│   ├── models/                # gun.glb, car.glb
│   └── shaders/               # water.gdshader (animated vertex waves + Fresnel)
├── scenes/
│   ├── Main.tscn              # Host / Join lobby UI
│   ├── World.tscn             # 40x40 arena, 4 targets, car, water, smoke, spawners
│   ├── Player.tscn            # CharacterBody3D, camera head, viewmodel, HUD, BlockEditor
│   ├── Block.tscn             # StaticBody3D + TouchArea + Timer + GPUParticles3D
│   ├── BlockEditor.tscn       # In-game custom block creation UI
│   ├── Car.tscn               # VehicleBody3D scene
│   ├── Target.tscn            # Respawning shooting target
│   ├── Water.tscn             # Shaded water plane
│   └── Smoke.tscn             # Particle effect node
└── scripts/
    ├── net.gd                 # ENet host/join, player/block spawning, block palette sync
    ├── moderation.gd          # Rule/name validation + optional HTTP AI review endpoint
    ├── player.gd              # Server-authoritative FPS movement, shooting, building, vehicle entry
    ├── car.gd                 # Server-authoritative VehicleBody3D driving & seat ownership
    ├── block.gd               # Trigger/action runtime for placed custom blocks
    ├── block_editor.gd        # UI controller for creating & submitting block types
    ├── mobile_controls.gd     # Auto-enabled touch joystick, look drag & action buttons
    ├── target.gd              # Hit detection & 2.0s respawn timer
    ├── main.gd                # Lobby button handlers
    └── world.gd               # Registers $Players and $Blocks with Net
```

---

## Controls & Configuration

### Controls

| Action | Desktop (Keyboard / Mouse) | Mobile (Touchscreen) |
| :--- | :--- | :--- |
| **Move / Steer** | `W` `A` `S` `D` | Left-half screen virtual joystick |
| **Sprint** | `Shift` | — |
| **Jump / Handbrake** | `Space` | `JUMP` button |
| **Look / Aim** | Mouse (`Esc` releases cursor, click recaptures) | Right-half screen drag |
| **Shoot** | `Left-Click` | `SHOOT` button |
| **Place Block** | `Right-Click` | `PLACE` button |
| **Cycle Block Type** | `Q` | — |
| **Block Editor** | `B` | `NEW` button |
| **Enter / Exit Car** | `E` (within `4.0` units) | — |

### Network, Gameplay & Moderation Constants

| Setting / Constant | Location | Default | Description |
| :--- | :--- | :--- | :--- |
| `PORT` | `scripts/net.gd` | `8910` | UDP port used by `ENetMultiplayerPeer` |
| `MAX_PLAYERS` | `scripts/net.gd` | `8` | Maximum concurrent ENet peers |
| `GRID_SIZE` | `scripts/net.gd` | `2.0` | World-unit cell size for snapped blocks |
| `MAX_FORCE` / `MAX_DAMAGE` / `MAX_HEAL` | `scripts/net.gd` | `20.0` / `50.0` / `50.0` | Server-enforced clamps on block rule effects |
| `MIN_TIMER_INTERVAL` | `scripts/net.gd` | `0.5` | Minimum seconds allowed for `timer` triggers |
| `ai_review_url` | `scripts/moderation.gd` | `""` | Optional HTTP endpoint (`POST` `{"block": def}`) for AI block moderation |
| `ai_review_key` | `scripts/moderation.gd` | `""` | Bearer token sent in `Authorization` header when `ai_review_url` is set |
| `MAX_RULES` / `NAME_MAX_LEN` | `scripts/moderation.gd` | `4` / `24` | Max rules per block type and max block name length |
| `speed` / `sprint_speed` / `jump_velocity` | `scripts/player.gd` | `6.0` / `9.5` / `4.5` | Exported player movement parameters |
| `engine_force_value` / `max_steer` | `scripts/car.gd` | `300.0` / `0.5` | Exported `VehicleBody3D` handling parameters |

### Block Editor Triggers & Actions

| Triggers (`TRIGGERS`) | Actions (`ACTIONS`) |
| :--- | :--- |
| `touch`, `hit`, `timer`, `break` | `apply_force`, `deal_damage`, `heal`, `change_color`, `spawn_particle`, `destroy_self`, `spawn_block` |

---

## Assets & License

- 3D models (`gun.glb`, `car.glb`) are from **Kenney** (*Blaster Kit 2.1* and *Car Kit 3.1*) under [CC0 1.0 Universal](assets/licenses/blaster-kit-License.txt).
- All Godot scenes, shaders, and GDScript source files are in this repository; open an issue if you need an explicit code license added.

If this template helped you ship faster, consider starring the repo so other Godot developers can find it.
