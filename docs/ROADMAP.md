# Roadmap

Milestone-based, **with no fixed dates**. Each milestone ends with a playable build, playtested by both of us. Add dates only when a milestone starts.

## M0 — Foundation
- [ ] Install the pinned Godot 4.x and create `.godot-version`
- [ ] Create the `game/` Godot project (Forward+, Jolt, folder layout from [ARCHITECTURE.md](ARCHITECTURE.md))
- [ ] Add GUT. Set up gdtoolkit (lint/format) + a pre-commit hook
- [ ] GitHub Actions: lint + tests + Windows/Linux export artifacts, required for PR merge
- [ ] Git LFS verified on both machines
- [ ] GitHub Project board, issue templates (bug, feature, puzzle spec), PR template
- [ ] Localization setup (`tr()` + an English CSV)

## M1 — Core prototype (grey-box, LAN)
- [ ] 2.5D `HalfController` (move, jump, climb, grab, sneak, lanes)
- [ ] Light abilities: glow, flare, float. Weight abilities: push/pull, heavy, stomp, sink, dark fear
- [ ] `Net` over ENet: host/join on one PC (two instances) and LAN discovery
- [ ] Movement sync + host-authoritative interactions
- [ ] Puzzle framework v1: Lever, LightPlate, HeavyPlate, LightSensor, Door, MovingPlatform, Counterweight, AndGate, SequenceGate, SimultaneousGate (+ GUT tests)
- [ ] Marks system
- [ ] Checkpoints + respawn of both halves
- [ ] One grey-box test room with a 3-step cross-wall relay puzzle (prologue-like)

## M2 — Steam & spirit voice
- [ ] GodotSteam: lobby, friend invite, `SteamMultiplayerPeer` (App ID 480)
- [ ] Spirit voice: capture → send → effect chain → playback. Push-to-talk / open mic
- [ ] Voice-loss zones
- [ ] Disconnect handling, pause, and "waiting for your other half"
- [ ] Saves on both PCs + lobby chapter select
- [ ] The test room passes at 150 ms / 2% loss

## M3 — Vertical slice: Prologue + Chapter 1 *The Hushed House*
- [ ] Puzzle specs P0-xx, P1-01 … P1-07 written in `docs/puzzles/`
- [ ] Keeper framework + **The Hush** (hearing), hiding, cut-away fail
- [ ] Hint system, visions player, secret visions (3 in Ch0–1)
- [ ] Art: final Light and Weight models and animations, Chapter 1 environment in the stop-motion look, lighting
- [ ] Audio: Chapter 1 ambience, the lullaby theme (first distorted version), spirit voice tuning
- [ ] Menus: main, lobby, pause, settings (remapping, audio, voice, graphics, accessibility, hints)
- [ ] External playtest with 2–3 pairs of players. Iterate

## M4 — Production (one chapter at a time)
For each chapter: puzzle specs → grey-box → playtest → keeper → art → audio → polish.
- [ ] Chapter 2 *The Drowned Town* + the Wader + water systems
- [ ] Chapter 3 *The Lightless Deep* + the Lampless + mirrors/lenses
- [ ] Chapter 4 *The Grinding Works* + the Foreman + rhythm systems
- [ ] Chapter 5 *The Last Show* + the Showkeeper + spotlights + finale + ending (+ extra scene)
- [ ] All 13 secret visions, achievements, chapter select with half swap
- [ ] Full accessibility pass

## M5 — Release
- [ ] Decide the price and Friend's Pass ([open decisions](#open-decisions))
- [ ] Steamworks account + App ID, store page, AI content disclosure, trailer
- [ ] Steam Playtest → demo (optionally for Steam Next Fest)
- [ ] Steam Deck verification and performance pass
- [ ] Achievements and rich presence on the real App ID
- [ ] Check that no spoilers leaked into the public repo, store page or achievement names
- [ ] Credits, `CREDITS.md`, asset log review
- [ ] Launch. Later: more Steam languages

## Open decisions
- **Final game title.**
- **Price and Friend's Pass** (decide before M5).
- Final keeper names (current names are working names).
- The lullaby melody (compose in M3).
- Exact chapter room counts may change after playtests (target 6–9).
