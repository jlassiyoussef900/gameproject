# Tech Stack

Decisions and the reasons for them. Change a decision only with a PR that updates this file.

## Summary

| Area | Choice | Notes |
|---|---|---|
| Engine | **Godot 4.x**, latest stable | Pin the exact version in `.godot-version` (e.g. `4.x.y-stable`). Both devs and CI use the same version |
| Edition | Standard (GDScript) | Use the .NET edition only if we ever adopt C# |
| Language | **GDScript, statically typed** | C++ GDExtension only for proven performance hot spots |
| Renderer | **Forward+** | Needed for volumetric fog, SDFGI/LightmapGI and quality lighting |
| Physics | **Jolt** (Project Settings → Physics → 3D) | More stable, deterministic-enough character and rigid body physics |
| Networking | Godot **High-level Multiplayer API** (`MultiplayerSpawner`, `MultiplayerSynchronizer`, RPCs) | Host-authoritative. See [ARCHITECTURE.md](ARCHITECTURE.md#networking-model) |
| Online transport | **GodotSteam** (GDExtension) + `SteamMultiplayerPeer` | Steam lobbies, friend invites, NAT traversal, Steam voice |
| Dev and LAN transport | `ENetMultiplayerPeer` | Two instances on localhost for testing, no Steam needed |
| Local co-op | Same process, two input devices, host-mode with 2 local players | Split screen via 2 `SubViewport`s |
| Input | Godot Input Map with per-device routing | Player 1 / Player 2 actions, any device assignable |
| Tests | **GUT** (Godot Unit Test) addon | Logic, puzzle state, save data |
| CI/CD | **GitHub Actions** with headless Godot (e.g. `chickensoft-games/setup-godot` or a `barichello/godot-ci` image) | Lint, test and export on every PR |
| Lint/format | **gdtoolkit** (`gdlint`, `gdformat`) | Run in CI and as a pre-commit hook |
| Version control | Git + **Git LFS** | Binary assets through LFS (see `.gitattributes`) |
| 3D art | **Blender** → glTF 2.0 (`.glb`) | Godot imports `.blend` directly too, but we commit `.glb` for CI (no Blender in CI) |
| Textures / 2D | Krita, GIMP, Material Maker (all free). Substance optional | |
| Audio | Godot audio buses; Audacity / Reaper for editing | FMOD/Wwise not needed now |
| Distribution | **Steam** (Windows + Linux, Steam Deck verified target) | itch.io for playtest builds before the Steam page exists |
| Task tracking | GitHub Issues + GitHub Projects board | Milestones match [ROADMAP.md](ROADMAP.md) |

## Why Godot 4

- Free, open source (MIT) with no runtime fees, which suits a 2-person team.
- Scenes (`.tscn`), resources (`.tres`) and scripts are **plain text**. Git diffs and merges work, and AI agents can read and edit them.
- Strong 3D for a 2.5D, diorama-scale game: volumetric fog, LightmapGI, decals, good post-processing.
- Built-in high-level multiplayer, plus mature Steam integration through GodotSteam.
- Native Windows and Linux exports. Runs well on Steam Deck.

**Known trade-offs:** a smaller asset store than Unity, and 3D tooling that is less mature than Unreal's. We accept these because of our art style (stylized, small rooms) and team size.

## Platform targets

| Platform | Export preset | Notes |
|---|---|---|
| Windows 10/11 x64 | `Windows Desktop` | Primary dev platform |
| Linux x64 | `Linux` | Also the Steam Deck target (native, not Proton) |

Minimum spec target: 4-core CPU, 8 GB RAM, GTX 1060 / RX 580, Vulkan support.

## Godot addons (in `game/addons/`)

| Addon | Purpose | Status |
|---|---|---|
| GodotSteam (GDExtension) | Steam API: lobbies, invites, networking, achievements | Add in Milestone 2 |
| GUT | Unit tests | Add in Milestone 0 |
| Phantom Camera *(optional)* | Cinematic 2.5D camera rigs | Evaluate in Milestone 1 |
| Dialogic or similar | **Not used** (no dialogue) | n/a |

Rules: pin addon versions (record them in `game/addons/VERSIONS.md`), prefer MIT-licensed addons, and record licenses.

## Required local setup (each developer)

1. Install **Godot 4.x** (the version in `.godot-version`) and its **export templates**.
2. Install **Git** and **Git LFS**, then run `git lfs install` once.
3. Install Python 3 and `pip install "gdtoolkit==4.*"` for lint and format.
4. *(Milestone 2+)* Have the Steam client running and use `steam_appid.txt` with `480` (Spacewar test app) until we get our own App ID.
5. Clone, then open `game/project.godot` in Godot.

## Steam / online notes

- Until we own a Steam App ID, development uses App ID **480** (Valve's public test app) for lobby and P2P testing.
- `steam_appid.txt` is git-ignored and never shipped.
- The Steamworks partner account and app fee are a business task. Track them in [ROADMAP.md](ROADMAP.md).
