# Roadmap

Milestones build a playable game early, then grow it. Each milestone ends with a playable build, playtested by both of us.

## M0 — Foundation
- [ ] Install the pinned Godot 4.x and create `.godot-version`
- [ ] Create the `game/` Godot project (Forward+, Jolt physics, folder layout from [ARCHITECTURE.md](ARCHITECTURE.md))
- [ ] Add GUT. Set up gdtoolkit (lint/format)
- [ ] GitHub Actions: lint + tests + Windows/Linux export artifacts
- [ ] Git LFS verified on both machines
- [ ] GitHub Project board + issue templates

## M1 — Core prototype (local, single room)
- [ ] 2.5D player controller (move, jump, climb, grab/push, crouch, lanes)
- [ ] Two players locally (two input devices, `InputRouter`)
- [ ] Split screen + dynamic merge camera
- [ ] Puzzle framework v1: Lever, PressurePlate, Door, MovingPlatform, AndGate, SequenceGate
- [ ] One grey-box test room with a 3-step cross-wall relay puzzle
- [ ] Checkpoint + respawn of both players

## M2 — Online co-op
- [ ] `Net` autoload: host/join over ENet (LAN)
- [ ] Player sync + host-authoritative interactions
- [ ] Puzzle state replication + checkpoint restore over network
- [ ] GodotSteam: lobby, friend invite, `SteamMultiplayerPeer` (App ID 480)
- [ ] Disconnect handling
- [ ] Test room passes at 150 ms / 2% loss

## M3 — Vertical slice (Chapter 1, grey-box → art)
- [ ] Threat AI v1 (hearing-based patroller) + hiding
- [ ] Call / ping mechanic
- [ ] Chapter 1: 6–8 rooms following teach → combine → pressure
- [ ] Art direction locked: characters' final designs, Chapter 1 environment art, lighting
- [ ] Audio pass for Chapter 1
- [ ] Main menu, lobby, pause, settings (remapping, audio, graphics)
- [ ] External playtest with 2–3 pairs of players

## M4 — Production
- [ ] Chapters 2–5 (one at a time: puzzle specs → grey-box → playtest → art)
- [ ] Remaining threats and mechanics (water, light/shadow, simultaneous machines)
- [ ] Collectibles + save slots
- [ ] Accessibility features

## M5 — Release
- [ ] Steamworks account + App ID, store page, trailer
- [ ] Steam Deck verification pass, performance pass
- [ ] Achievements, rich presence
- [ ] Beta → launch

## Open decisions (TBD)
- Final game title
- Character and threat designs (see [ART_DIRECTION.md](ART_DIRECTION.md))
- World and story frame (see [GAME_DESIGN.md § 5](GAME_DESIGN.md#5-world-and-story-frame-tbd--proposals))
- Whether a chapter swaps the two players' routes
- Pricing and release window
