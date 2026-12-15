# Tech Stack

Decisions and the reasons for them. Change a decision only with a PR that updates this file.

## Summary

| Area | Choice | Notes |
|---|---|---|
| Engine | **Godot 4.x**, latest stable | Pin the exact version in `.godot-version` (e.g. `4.x.y-stable`). Both devs and CI use the same version |
| Edition | Standard (GDScript) | Use the .NET edition only if we ever adopt C# |
| Language | **GDScript, statically typed** | C++ GDExtension only for proven performance hot spots |
| Renderer | **Forward+** | Needed for volumetric fog, LightmapGI and quality lighting |
| Physics | **Jolt** (Project Settings → Physics → 3D) | Stable character and rigid body physics |
| Networking API | Godot **High-level Multiplayer API** (`MultiplayerSpawner`, `MultiplayerSynchronizer`, RPCs) | Host-authoritative listen-server. See [ARCHITECTURE.md](ARCHITECTURE.md#networking-model) |
| Online transport | **GodotSteam** (GDExtension) + `SteamMultiplayerPeer` | Steam lobbies, friend invites, NAT traversal |
| LAN transport | `ENetMultiplayerPeer` + UDP broadcast **LAN discovery** (direct IP as fallback) | Two PCs on the same network. Also used for dev testing on one PC (two instances) |
| Voice | **Steam Voice API** via GodotSteam (`startVoiceRecording`, `getVoice`, `decompressVoice`) | Compressed voice is sent over the active multiplayer peer (Steam **or** ENet), played through `AudioStreamGenerator` on a "Voice" bus with spirit effects. **The Steam client is required in all modes** |
| Input | Godot Input Map, **one player per machine** | Keyboard + mouse and controller (Xbox, PlayStation, Steam Deck, Steam Input) |
| Localization | Godot `TranslationServer` with CSV or gettext `.po` files | English at launch. Every UI string goes through `tr()` from day one |
| Tests | **GUT** (Godot Unit Test) addon | Logic, puzzle state, save data, keeper state machines |
| CI/CD | **GitHub Actions** with headless Godot (`chickensoft-games/setup-godot` or a `barichello/godot-ci` image) | Lint, test and export on every PR |
| Lint/format | **gdtoolkit 4** (`gdlint`, `gdformat`) | In CI and as a pre-commit hook |
| Version control | Git + **Git LFS** on a public GitHub repo, `main` protected (PR + 1 review) | Binary assets through LFS (see `.gitattributes`) |
| 3D art | **Blender** → glTF 2.0 (`.glb`), plus asset packs and AI tools | Commit `.glb` (no Blender in CI). Log every external asset in [ASSET_LOG.md](ASSET_LOG.md) |
| Textures / 2D | Krita, GIMP, Material Maker (free). Substance optional | |
| Audio | Godot audio buses. Audacity / Reaper for editing | No FMOD or Wwise |
| Distribution | **Steam** (Windows + Linux, Steam Deck Verified target) | Playtest builds through Steam Playtest. Steam is required (voice + online) |
| Task tracking | GitHub Issues + GitHub Projects board | Milestones match [ROADMAP.md](ROADMAP.md) |

## Why Godot 4

- Free and open source (MIT) with no runtime fees, which suits a 2-person team with no budget decided.
- Scenes (`.tscn`), resources (`.tres`) and scripts are **plain text**. Git diffs and merges work, and AI agents can read and edit them.
- 3D is strong enough for a small-room diorama game: volumetric fog, LightmapGI, decals, good post-processing.
- Built-in high-level multiplayer, plus mature Steam integration (GodotSteam), including the voice API.
- Native Windows and Linux exports. Runs well on Steam Deck.

**Trade-offs we accept:** a smaller asset store than Unity, and less mature 3D tooling than Unreal. Our stylized look and small rooms make these acceptable.

## Why Steam Voice for all modes

- One code path for online and LAN. Proven compression, echo handling and quality.
- The game ships only on Steam, so requiring the Steam client costs nothing.
- **Alternative rejected:** an Opus GDExtension with Godot microphone capture. It works without Steam but means more work and more risk. Revisit only if we ship outside Steam.

## Platform targets

| Platform | Export preset | Notes |
|---|---|---|
| Windows 10/11 x64 | `Windows Desktop` | Primary dev platform |
| Linux x64 | `Linux` | Also the Steam Deck target (native build) |

**Minimum spec:** 4-core CPU, 8 GB RAM, GTX 1060 / RX 580, Vulkan, microphone (optional; marks work without voice), internet or LAN.

## Godot addons (in `game/addons/`)

| Addon | Purpose | When |
|---|---|---|
| GUT | Unit tests | M0 |
| GodotSteam (GDExtension) | Lobbies, invites, P2P networking, voice, achievements, rich presence | M2 |
| Phantom Camera *(optional)* | Cinematic 2.5D camera rigs and zones | Evaluate in M1 |

Rules: pin versions in `game/addons/VERSIONS.md`, prefer MIT-licensed addons, and record licenses there.

## Required local setup (each developer)

1. Install **Godot 4.x** (the exact version in `.godot-version`) and its **export templates**.
2. Install **Git** and **Git LFS**, then run `git lfs install` once.
3. Install Python 3 and `pip install "gdtoolkit==4.*"`.
4. Install the **Steam client** and log in (needed from M2 for networking and voice).
5. Use a microphone or headset (for testing voice).
6. Clone, then open `game/project.godot` in Godot.

## Steam / online notes

- Until we own a Steam App ID, development uses App ID **480** (Valve's public Spacewar test app) for lobbies, P2P and voice.
- `steam_appid.txt` is git-ignored and never shipped.
- Two Steam accounts are needed to test online (one per developer). Testing on one PC uses ENet LAN mode with two instances. For voice tests, use two PCs.
- The Steamworks partner account, app fee, store page and AI content disclosure are release tasks (see [ROADMAP.md](ROADMAP.md)).
