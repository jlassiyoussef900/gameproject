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
│   ├── puzzles/               # one spec per puzzle (P1-01_….md)
│   ├── art/                   # concept docs
│   └── ideas/                 # parked ideas, not scheduled
├── art-source/                # .blend/.kra/.psd source files (LFS)
└── game/                      # THE GODOT PROJECT (res://)
    ├── project.godot
    ├── addons/                # gut, godotsteam, VERSIONS.md
    ├── autoload/              # global singletons (see below)
    ├── core/
    │   ├── net/               # lobby, peers, LAN discovery
    │   ├── voice/             # spirit voice system
    │   ├── save/
    │   └── flow/              # scene/chapter flow, checkpoints
    ├── actors/
    │   ├── halves/            # shared controller + light/ and weight/
    │   └── keepers/           # keeper base, senses, one folder per keeper
    ├── puzzles/
    │   ├── components/        # Trigger / Logic / Receiver scenes
    │   └── logic/             # pure logic classes (unit tested)
    ├── systems/               # marks, hints, visions, secrets, voice-loss zones
    ├── levels/
    │   ├── ch0_prologue/
    │   ├── ch1_hushed_house/
    │   ├── ch2_drowned_town/
    │   ├── ch3_lightless_deep/
    │   ├── ch4_grinding_works/
    │   └── ch5_last_show/     # one scene per room: ch1_kitchen.tscn …
    ├── ui/                    # menus, lobby, pause, settings, marks wheel
    ├── art/                   # imported models, textures, materials, shaders
    ├── audio/                 # sfx, ambience, music, LICENSES.md
    ├── localization/          # translation CSV/PO
    └── tests/                 # GUT tests, mirrors the folders above
```

## Autoloads (singletons)

Keep them few and thin.

| Autoload | Responsibility |
|---|---|
| `Steam` (GodotSteam) | Steam API init (provided by the addon) |
| `Net` | Session lifecycle: host and join over Steam or LAN, LAN discovery, disconnects, pause on drop |
| `PlayerRegistry` | Which peer plays which half (Light / Weight) |
| `GameFlow` | Scene and chapter loading, checkpoints, respawn of both halves, visions playback |
| `SaveSystem` | Local save on **each** PC (progress, secrets, settings) |
| `Voice` | Spirit voice capture, send, receive, effects, and voice-loss state |
| `Events` | A global signal bus *only* for cross-cutting events (`noise_made`, `checkpoint_reached`, `vision_started`, `voice_lost`, `voice_restored`) |

## Networking model

- **Host-authoritative listen-server.** One PC hosts (and plays), the other joins. **One player per machine**; there is no same-machine co-op.
- **Peers:**
  - Online: `SteamMultiplayerPeer` (a Steam lobby, friend invites).
  - LAN: `ENetMultiplayerPeer`. The host broadcasts a small UDP beacon on the local network (port configurable, default 24680). The joiner lists hosts found and can also enter an IP directly.
  - Game code never talks to the transport. It only uses `Net` and Godot's `multiplayer` API.
- The Steam client is required in both modes (voice + achievements).

### Who owns what

| Thing | Authority | Replication |
|---|---|---|
| Own half's movement | Owner-predicted, host-validated (speed and teleport sanity checks) | `MultiplayerSynchronizer` with position, velocity and anim state, interpolated remotely |
| Interactions (lever, push, stomp, flare) | Client sends a **request RPC** → host validates → host changes state | State synced from the host |
| Puzzle state | **Host only** | A synchronizer on each component, or a reliable RPC on change |
| Physics objects | Host simulates | Synced transform, interpolated on the client |
| Keepers / AI | Host only | Synced transform + state |
| Marks | Placed by the owner → host relays | Reliable RPC (symbol, position, owner, timestamp) |
| Voice | Peer to peer, not authoritative | Unreliable packets (see below) |
| Checkpoints, respawn, scene changes, visions | Host (`GameFlow`) | Reliable RPC |
| Save data | **Each PC saves locally** when the host announces a checkpoint or chapter end | A reliable RPC `save_progress(checkpoint_id, secrets)` |

**Rule of thumb:** a client decides only *where its own half is*. The host decides *what happens in the world*.

### Rules

- Every gameplay script must work on the host and on the client. Guard world changes with `if not multiplayer.is_server(): return`.
- Reliable RPCs for state changes, unreliable sync for continuous values.
- No gameplay randomness on clients. The host decides and replicates.
- **Disconnect:** the game pauses for the remaining player with a "waiting for your other half…" screen (60 s), then offers to return to the menu. Progress up to the last checkpoint is already saved on both PCs.
- **Either player can host** any session. Saves on both PCs are compared on join, and the lobby offers chapters both have unlocked (or the host's progress if they differ, configurable in the lobby).

## Spirit voice system

```
Mic → Steam.startVoiceRecording / getVoice (compressed)
    → send to partner via multiplayer (unreliable, channel "voice", ~every 50 ms)
    → partner: Steam.decompressVoice → PCM → AudioStreamGenerator
    → "Voice" audio bus with the spirit effect chain → ears
```

- **Spirit effect chain** (on the "Voice" bus; values are starting points to tune by ear):
  1. `AudioEffectHighPassFilter` about 180 Hz (light, airy)
  2. `AudioEffectEQ`: slight boost at about 3–5 kHz (clarity), slight cut at 300 Hz (less "phone")
  3. `AudioEffectChorus`, very subtle (a ghostly shimmer)
  4. `AudioEffectDelay`: one or two soft echo taps (about 180 ms and 360 ms, low feedback, high-cut) for a fading tail
  5. `AudioEffectReverb`: small, bright room, wet about 25%
  6. Optional: a slow volume "breath" modulation (±1.5 dB) driven by script
- The voice is **not positional**. It is "inside the head", centered with slight stereo width.
- **Voice-loss zones** (`VoiceLossZone`, an `Area3D`): when *either* half is inside one, both sides fade voice out over 1.5 s to static, then mute sending and receiving, and `Events.voice_lost` fires (UI vignette + icon). Leaving restores it over 1.5 s.
- Options: open mic / push-to-talk, mic device, input gain, partner volume, mute partner. A speaking indicator is shown for accessibility.
- Keepers **never** hear voice chat.

## 2.5D movement model

- Full 3D world. Halves move on **lanes**: the main play plane (z = 0) plus a few defined depth lanes (foreground and background walkways).
- The controller is a `CharacterBody3D` locked to its lane's z. Lane changes only happen at **LaneTransition** areas (doorways, stairs into depth), with a short animated move.
- A shared `HalfController` holds the base moveset. `LightHalf` and `WeightHalf` add ability components:
  - Light: `GlowComponent` (radius, dim meter), `FlareAbility` (burst, cooldown), `FloatInWater`.
  - Weight: `HeavyPushPull`, `HeavyBody` (heavy plates, breaks `WeakFloor`), `StompAbility` (vibration + noise event), `SinkInWater`, `DarkFear` (speed and vision penalties when unlit).
- All tunable values are exported on the components or in `HalfStats` resources ([GAME_DESIGN.md § 4](GAME_DESIGN.md#4-the-two-halves)).
- **Camera:** one `Camera3D` per PC, following only the local half. A side view with smoothing and per-room `CameraZone`s (limits, framing, zoom). **There is never a partner view.**

## Puzzle framework

Puzzles are assembled from reusable components connected in the editor, **not** hand-coded per room.

```
[Trigger] --signal--> [Logic] --signal--> [Receiver]
 Lever, LightPlate,     AND / OR / NOT /     Door, MovingPlatform, WaterLevel,
 HeavyPlate, Valve,     Sequence / Timer /   LightToggle, Counterweight,
 LightSensor,           Counter /            Conveyor, Trapdoor, Spotlight,
 VibrationSensor,       Simultaneous /       KeeperLure, WeakFloor
 NoiseSensor            Rhythm
```

- **Trigger** (`PuzzleTrigger` base): emits `activated` / `deactivated`.
- **Logic** (`PuzzleLogic` base): combines inputs. **Pure GDScript classes in `puzzles/logic/`, unit tested.** `SimultaneousGate` (window, default 1 s) and `RhythmGate` (beats from a `RhythmClock`).
- **Receiver** (`PuzzleReceiver` base): reacts.
- Connections use exported `NodePath`s or signals. Each component has a stable `puzzle_id`.
- All state changes happen **on the host** and are replicated.
- Every component implements `get_state() -> Dictionary` / `set_state(Dictionary)` for checkpoints.
- **Feedback on both sides:** each Trigger plays local actor feedback. Each Receiver plays its effect and sound locally *and* can emit a muffled "through-wall" sound at a linked position on the other side (`feedback_sound_on_other_side`).
- Each puzzle room has a `PuzzleRoom` node: it tracks progress for the **hint system** and owns its checkpoint and secrets.

## Systems

| System | Description |
|---|---|
| **Marks** (`MarkSystem`) | Place a mark: owner request → host validates (cooldown 1 s, max 2 per player) → reliable broadcast. Marks render through walls on the partner's screen, with off-screen edge arrows. 4 symbols. Lifetime 8 s. Light-seeing keepers can be configured to notice marks |
| **Hints** (`HintSystem`) | Per `PuzzleRoom`: a timer resets on progress. At `hint_1_time` (default 180 s) it plays `hint_1` (glint or sound) on the configured target. At `hint_2_time` (360 s) it plays a stronger hint plus a camera nudge on the relevant player's screen. Can be turned off by the host |
| **Visions** (`VisionPlayer`) | The host triggers a vision → both halves are frozen and safe → the vision scene plays on both PCs in sync → resume |
| **Secrets** (`SecretVision`) | Hidden vision triggers needing both halves. Found secrets are saved on both PCs. 13 total. All found → an extra scene is unlocked at the end |
| **Voice-loss zones** | See [Spirit voice system](#spirit-voice-system) |
| **Achievements** | `AchievementService` wraps the Steam API. Unlocked on each PC from events. List in [CHAPTERS.md § Achievements](CHAPTERS.md#achievements) |

## Keeper AI

- `KeeperBase` with a state machine: `Idle → Patrol → Suspicious → Search → Chase → Grab → Return`.
- Sense components (each keeper uses only its own):
  - `HearingSense` (noise events with loudness and radius): the Hush, the Showkeeper.
  - `WaterVibrationSense` (movement in water volumes): the Wader.
  - `LightSight` (sees only targets with light above a threshold, including Light's glow and lit objects): the Lampless.
  - `RhythmPatrol` (moves on `RhythmClock` beats, checks fixed points): the Foreman.
  - `SpotlightSight` (sight only inside spotlight beam cones): the Showkeeper.
- Noise events: `Events.noise_made(position, loudness, source)` from stomps, running, falling objects and mechanisms. **Never from voice.**
- A grab triggers a cut-away fail: a short grab animation, then fade to black, then `GameFlow.respawn_both()`.
- Runs on the host only.

## Checkpoints and save

- A `Checkpoint` triggers when **both** halves have passed theirs (each side can have its own marker), or when a room is completed. It snapshots all puzzle component states in the room.
- Respawn: `GameFlow` restores the snapshot and teleports both halves (under 5 s).
- Save file per PC: `user://save_<slot>.json` = `{version, chapter, checkpoint_id, unlocked_chapters, secrets_found[], last_half_played}`. It has a version field for migrations. Settings are stored in `user://settings.cfg` (controls, audio, voice, accessibility, hints, language).

## Scene flow

`Boot (Steam init) → Main menu → Play: Host online / Host LAN / Join (Steam invite or LAN list) → Lobby (pick halves, pick chapter) → Chapter (rooms streamed) → Chapter end (glimpse + vision) → next chapter → Finale → Credits (+ extra scene if all secrets)`

- Rooms load additively in the background (`ResourceLoader.load_threaded_request`) with no loading screens mid-chapter.

## Testing multiplayer

- On one PC: two instances, `--host` and `--join=127.0.0.1` (ENet). Voice can't be tested this way.
- On two PCs: LAN mode (and online mode with two Steam accounts) for voice and real latency.
- Simulate bad networks (e.g. clumsy on Windows, `tc netem` on Linux). Puzzles must survive **150 ms latency + 2% packet loss**.
- Every puzzle is tested with each player as host.
