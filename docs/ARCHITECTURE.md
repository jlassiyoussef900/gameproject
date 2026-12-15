# Architecture

How the game is structured in code. Read this before writing gameplay code.

## Repository layout

```
/
├── AGENTS.md / CLAUDE.md      # AI agent instructions
├── README.md
├── .godot-version             # pinned Godot version (created in M0)
├── .gitignore / .gitattributes
├── .github/workflows/         # CI: lint, test, export
├── docs/                      # all design and tech docs
│   ├── puzzles/               # one spec per puzzle
│   ├── art/                   # concept docs
│   └── ideas/                 # parked ideas, not scheduled
├── art-source/                # .blend/.kra/.psd source files (LFS)
└── game/                      # THE GODOT PROJECT (res://)
    ├── project.godot
    ├── addons/                # gut, godotsteam, …
    ├── autoload/              # global singletons (see below)
    ├── core/                  # engine-level systems: net, input, save, scene flow
    ├── actors/
    │   ├── player/            # shared player controller + character A/B variants
    │   └── threats/           # threat AI
    ├── puzzles/
    │   ├── components/        # reusable Trigger / Receiver / Link scenes
    │   └── logic/             # pure logic classes (unit tested)
    ├── levels/
    │   ├── ch0_prologue/
    │   ├── ch1_lower_floors/
    │   └── …                  # one folder per chapter, one scene per room
    ├── ui/                    # menus, lobby, HUD, pause
    ├── art/                   # imported models, textures, materials, shaders
    ├── audio/                 # sfx, ambience, music, LICENSES.md
    └── tests/                 # GUT tests, mirrors the folders above
```

## Autoloads (singletons)

Keep them few and thin. Anything else is a node in a scene.

| Autoload | Responsibility |
|---|---|
| `Net` | Session lifecycle: host, join, local co-op, disconnects. Wraps Steam/ENet peers |
| `PlayerRegistry` | Which peer controls which character, plus local device assignment |
| `GameFlow` | Scene/chapter loading, checkpoints, respawn of both players |
| `SaveSystem` | Chapter progress, collectibles, settings (host owns progress) |
| `InputRouter` | Maps devices → local player slot (P1/P2) for local co-op |
| `Events` | Global signal bus *only* for cross-cutting events (e.g. `checkpoint_reached`) |

## Networking model

- **Host-authoritative, listen-server.** One player hosts (and plays). The other connects. There are no dedicated servers.
- **Peers:** `SteamMultiplayerPeer` for online and `ENetMultiplayerPeer` for LAN and dev. Game code never talks to the transport directly, only to `Net` and Godot's `multiplayer` API.
- **Local co-op** = the host runs both characters. Both are local. No remote peer exists. The same gameplay code path is used, so local co-op is "online with zero latency".

### Who owns what

| Thing | Authority | Replication |
|---|---|---|
| Player character movement | **Client-predicted, owner-authoritative movement** with host validation (sanity checks on speed and teleport) | `MultiplayerSynchronizer` with position, velocity and anim state, interpolated on the remote side |
| Interactions (pull lever, push crate) | Client sends a **request RPC** → the host validates → the host changes state | State synced from the host |
| Puzzle state (switches, doors, water level) | **Host only** | `MultiplayerSynchronizer` on each puzzle component, or reliable RPC on change |
| Physics objects (crates, floating items) | Host simulates | Synced transform; the client interpolates |
| Threats / AI | Host only | Synced transform + state |
| Checkpoints, respawn, scene changes | Host (`GameFlow`) | Reliable RPC to the client |

**Rule of thumb:** a client may decide *where its own character is*. Only the host decides *what happens in the world*.

### Rules

- Every gameplay script must work when `multiplayer.is_server()` is true **and** when it is false. Guard world-changing code with `if not multiplayer.is_server(): return`.
- Use **reliable** RPCs for state changes (switch flipped) and **unreliable** sync for continuous values (positions).
- Never use `randf()` for gameplay outcomes on clients. The host decides and replicates.
- Handle disconnects: if the client leaves, the host pauses and returns to the lobby. If the host leaves, the client returns to the menu with a message.

## 2.5D movement model

- The world is fully 3D. Characters move on **lanes**: the main play plane (z = 0) plus a few defined depth lanes (e.g. foreground and background walkways).
- The character controller is a `CharacterBody3D` constrained to its current lane's z. Lane changes happen only at explicit **LaneTransition** areas (doorways, stairs into depth) with a short animated move.
- **Split by depth:** the two players are often on different lanes of the same room (foreground versus background), separated by a wall or glass. This is the main "separated but visible" tool.
- Camera: one `Camera3D` per local player. A side view, following along x/y with smoothing and per-room camera zones (limits, framing, zoom). When both local players share a view, the cameras merge into one shared view.

## Split screen (local co-op)

- Two `SubViewport`s each with their own camera, composited in a `SubViewportContainer` layout.
- Dynamic split: one full-screen shared view when the players are close or in the same camera zone, a split view otherwise (vertical or horizontal depending on their relative position).

## Puzzle framework

Puzzles are assembled from reusable components connected in the editor, **not** hand-coded per room.

```
[Trigger] --signal--> [PuzzleLink / Logic] --signal--> [Receiver]
 lever, plate,         AND / OR / NOT / Sequence /      door, platform,
 valve, light          Timer / Counter / Simultaneous   water, light, threat lure
```

- **Trigger** (`PuzzleTrigger` base): emits `activated` / `deactivated`. Examples: `Lever`, `PressurePlate`, `Valve`, `LightSensor`, `NoiseSensor`.
- **Logic** (`PuzzleLogic` base): combines inputs. Examples: `AndGate`, `OrGate`, `SequenceGate` (order matters), `SimultaneousGate` (within N seconds), `TimerGate`, `CounterGate`. **Pure GDScript logic classes in `puzzles/logic/`, unit tested with GUT.**
- **Receiver** (`PuzzleReceiver` base): reacts. Examples: `Door`, `MovingPlatform`, `WaterLevel`, `LightToggle`, `ThreatLure`, `Counterweight`.
- Connections are configured with exported `NodePath`s or signals in the editor. Each component has a stable `puzzle_id` for save and checkpoint state.
- All state changes happen **on the host** and are replicated.
- Every component implements `get_state() -> Dictionary` / `set_state(Dictionary)` so checkpoints can snapshot and restore whole rooms.
- **Feedback hooks:** every Receiver plays effect, sound and an optional "partner camera nudge" when it changes, so the other player notices.

## Threat AI

- A `ThreatBase` with a state machine: `Idle → Patrol → Suspicious → Chase → Grab/Return`.
- Senses are components: `HearingSense` (noise events with radius), `SightSense` (cone + light level), `VibrationSense`. Each threat uses only the senses that match its readable rules.
- Noise events are emitted on a global channel (`Events.noise_made(position, loudness, source)`), triggered by Calls, falling objects and running.
- Runs on the host only.

## Checkpoints and save

- A `Checkpoint` area is reached when **both** players have passed it (or the room is complete). It snapshots every puzzle component's state in the room.
- Respawn: `GameFlow` reloads the snapshot and teleports both players.
- Saves (host side): chapter, checkpoint id, collectibles, at `user://save_<slot>.json`, with a version field for migrations. Settings are stored per player locally at `user://settings.cfg`.

## Scene flow

`Boot → MainMenu → Lobby (host / join / local) → Character select → Chapter (rooms streamed) → Chapter end → next chapter`

- Rooms within a chapter load additively (background loading with `ResourceLoader.load_threaded_request`) to avoid loading screens mid-chapter.

## Testing multiplayer

- Run two instances locally: `--host` and `--join=127.0.0.1` (ENet).
- Simulate bad networks during development with Godot's network debug or an OS-level tool (e.g. clumsy on Windows). Puzzles must survive **150 ms latency + 2% packet loss**.
- Every puzzle is tested in: host, client, local co-op.
