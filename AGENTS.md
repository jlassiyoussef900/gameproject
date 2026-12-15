# AGENTS.md — Instructions for AI agents working on this project

Read this file first, then follow the links. These rules apply to every AI agent (Claude Code, Codex, Copilot, etc.) and to humans too.

## What we are building

**gameproject** (working title) is a **2-player co-op-only, 2.5D atmospheric horror puzzle-platformer** in a stop-motion miniature style. The tone is dark but hopeful.

- A tiny being has been **split in two halves**: **Light** (a glowing wisp-child that floats, flares and fits through small gaps) and **Weight** (a cracked clay-child that pushes, stomps and breaks floors). Each player controls one half.
- The halves **never meet until the very end**. Each player sees **only their own half's screen**. They help each other by **changing each other's world** through puzzles.
- They talk through a built-in **spirit voice chat** (Steam Voice with a dreamy "voice in your head" effect). In story-driven **voice-loss zones** they can only use **glowing marks**.
- Prologue + **5 chapters, each a completely different place** with its own giant keeper (a threat with one readable sense). Puzzles get harder chapter by chapter.
- **Online (Steam) or LAN with two PCs.** No same-machine co-op. Windows + Linux, Steam required.

Full vision: [docs/GAME_DESIGN.md](docs/GAME_DESIGN.md).

## Originality rule (non-negotiable)

The game is *inspired by the genre and mood* of dark atmospheric puzzle-platformers and co-op-only games. It must **not copy any existing game**.

- Never reproduce characters, creatures, locations, level layouts, story, music, UI, logos or names from other games (for example Little Nightmares, Inside, Limbo, It Takes Two, Unravel).
- Everything we make is original. If a request would copy a specific existing asset or design, stop and propose an original alternative.
- Never prompt AI asset tools with other games' names or characters. See [docs/ART_DIRECTION.md](docs/ART_DIRECTION.md#originality-guardrails).

## Tech stack (short)

| Area | Choice |
|---|---|
| Engine | **Godot 4.x** (latest stable; exact version pinned in `.godot-version`) |
| Language | **Typed GDScript** (C#/GDExtension only with a written reason) |
| Physics / renderer | Jolt / Forward+. 3D scenes with a side-view camera (2.5D) |
| Networking | Godot high-level multiplayer, **host-authoritative listen-server**. Online = **GodotSteam** `SteamMultiplayerPeer`; LAN = **ENet** + LAN discovery |
| Voice | **Steam Voice API** → custom "spirit" effect bus. Steam client required in all modes |
| Tests / lint | **GUT** / **gdtoolkit** (`gdlint`, `gdformat`) |
| CI | GitHub Actions, headless Godot: lint, tests, Windows/Linux exports |
| Large files | **Git LFS** |

Full details and reasons: [docs/TECH_STACK.md](docs/TECH_STACK.md).

## Doc map

| Doc | Read it when… |
|---|---|
| [docs/GAME_DESIGN.md](docs/GAME_DESIGN.md) | You need the vision, pillars, the halves' abilities, voice, marks, hints, failure, replay |
| [docs/CHAPTERS.md](docs/CHAPTERS.md) | You work on a specific chapter: place, keeper, room plan, voice-loss zones, achievements |
| *Story bible (private, not in this repo)* | ⚠️ **Spoilers.** Needed to place story hints, visions or the ending. Ask the team for access. Never copy its content into this public repo |
| [docs/PUZZLE_DESIGN.md](docs/PUZZLE_DESIGN.md) | You design or build a puzzle or room |
| [docs/ART_DIRECTION.md](docs/ART_DIRECTION.md) | You touch visuals, characters, keepers, UI, audio, music, or source assets |
| [docs/ASSET_LOG.md](docs/ASSET_LOG.md) | You add any external, bought or AI-generated asset |
| [docs/TECH_STACK.md](docs/TECH_STACK.md) | You add a tool, addon, dependency or build step |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | You write code: folders, autoloads, networking, voice, puzzle framework, keepers, saves |
| [docs/CONVENTIONS.md](docs/CONVENTIONS.md) | You write code or commit: style, naming, git workflow |
| [docs/ROADMAP.md](docs/ROADMAP.md) | You need to know what to build next |

## Golden rules for agents

1. **Multiplayer-first.** Every gameplay feature works for 2 players on 2 machines, with **either** as host, over LAN and Steam. See [ARCHITECTURE.md § Networking](docs/ARCHITECTURE.md#networking-model).
2. **The host is the authority.** Clients send *requests*; the host changes the world and replicates it. Clients only own their own half's movement.
3. **No partner view.** Each player only sees their own half. Every cause → effect must give feedback on **both** players' own screens (sight or sound).
4. **Marks must be enough.** Every puzzle must be solvable with marks only, unless it is explicitly a voice puzzle outside voice-loss zones.
5. **The halves never meet** (no shared space, no touching) except in the finale.
6. **Puzzles are reusable components** (Trigger → Logic → Receiver), not one-off scripts. Write a puzzle spec in `docs/puzzles/` before building a puzzle. See [ARCHITECTURE.md § Puzzle framework](docs/ARCHITECTURE.md#puzzle-framework) and [PUZZLE_DESIGN.md](docs/PUZZLE_DESIGN.md).
7. **Keepers never hear voice chat.** Only in-world noise events.
8. **Typed GDScript, small scripts, signals over hard references, every UI string through `tr()`.** See [CONVENTIONS.md](docs/CONVENTIONS.md).
9. **Edit scenes as text carefully.** Keep `uid://` and `ExtResource` ids valid. For structural scene changes prefer describing the editor steps, or validate by opening the project in Godot.
10. **Assets:** binaries go through Git LFS. Every external or AI asset gets a row in [ASSET_LOG.md](docs/ASSET_LOG.md) with a license that allows commercial use.
11. **Story secrecy:** never put the hidden truth (kept in the private story bible) in plain view in the game before the finale (no text, file names visible to players, or achievement names that spoil it).
12. **Tests for logic.** Puzzle logic, keeper state machines and save data get GUT tests. Run lint + tests before you say a task is done, and report the results honestly.
13. **Keep docs true.** When you change a decision, mechanic or convention, update the matching doc in the same PR.
14. **Don't invent scope.** Build what the current [ROADMAP](docs/ROADMAP.md) milestone asks for. Write new ideas into `docs/ideas/`.
15. **Never commit secrets** (Steam keys, tokens). `steam_appid.txt` is local only. The repo is **public**.
16. **Git:** `main` is protected. Work on a branch and open a PR. It needs 1 approval from the other team member. See [CONVENTIONS.md § Git workflow](docs/CONVENTIONS.md#git-workflow).

## Common commands

```bash
# Run the game (Godot binary on PATH as `godot`)
godot --path game/

# Run all tests headless
godot --headless --path game/ -s addons/gut/gut_cmdln.gd -gdir=res://tests -gexit

# Lint and format
gdformat game/ && gdlint game/

# Two instances on one PC for network testing (ENet LAN mode; no voice)
godot --path game/ -- --host &
godot --path game/ -- --join=127.0.0.1

# Export builds (needs export templates installed)
godot --headless --path game/ --export-release "Windows Desktop" ../build/windows/gameproject.exe
godot --headless --path game/ --export-release "Linux" ../build/linux/gameproject.x86_64
```

> The `game/` Godot project doesn't exist yet. It is created in Milestone 0 ([ROADMAP](docs/ROADMAP.md)). Update these commands if anything changes.

## Team

Two developers, both doing code and design. Art comes from asset packs, AI tools and our own work.

- jlassiyoussef900 (repo owner)
- aymnart (Aymen)
