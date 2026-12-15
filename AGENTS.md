# AGENTS.md — Instructions for AI agents working on this project

Read this file first, then follow the links. These rules apply to every AI agent (Claude Code, Codex, Copilot, etc.) and to humans too.

## What we are building

**gameproject** (working title) is a **2-player co-op, 2.5D atmospheric horror puzzle-platformer**.

- Two tiny characters in a huge, unsettling world, seen from the side like a dollhouse cut open.
- The two players **cannot really interact with each other directly**. They are usually separated (different rooms, floors or depth layers) and solve puzzles **by changing each other's world**. One pulls a chain, a platform drops on the other side of the wall.
- Puzzles get harder as the game goes on: more steps, tighter timing, less information per player, more threats.
- Online co-op (Steam) **and** local co-op on one PC. Windows and Linux.

Full vision: [docs/GAME_DESIGN.md](docs/GAME_DESIGN.md).

## Originality rule (non-negotiable)

The game is *inspired by the genre and mood* of dark atmospheric puzzle-platformers and co-op-only games. It must **not copy any existing game**.

- Never reproduce characters, creatures, locations, level layouts, story, music, UI, logos or names from other games (for example Little Nightmares, Inside, Limbo, It Takes Two, Unravel).
- Everything we make (characters, world, antagonists, art and sound) is original. If a request would copy a specific existing asset or design, stop and propose an original alternative.
- See [docs/ART_DIRECTION.md](docs/ART_DIRECTION.md#originality-guardrails).

## Tech stack (short)

| Area | Choice |
|---|---|
| Engine | **Godot 4.x** (latest stable; exact version pinned in `.godot-version`) |
| Language | **GDScript with static typing** (C#/GDExtension only with a written reason) |
| Physics | Jolt (Godot built-in 3D physics engine option) |
| Rendering | Forward+ renderer, 3D scenes with a side-view camera (2.5D) |
| Networking | Godot high-level multiplayer: **host-authoritative**. Steam transport via **GodotSteam**; ENet for LAN and dev testing |
| Tests | **GUT** (Godot Unit Test) |
| CI | GitHub Actions, headless Godot: tests plus Windows/Linux exports |
| Large files | **Git LFS** |

Full details and reasons: [docs/TECH_STACK.md](docs/TECH_STACK.md).

## Doc map

| Doc | Read it when… |
|---|---|
| [docs/GAME_DESIGN.md](docs/GAME_DESIGN.md) | You need the vision, pillars, story frame, characters or mechanics |
| [docs/PUZZLE_DESIGN.md](docs/PUZZLE_DESIGN.md) | You design or build a puzzle or level |
| [docs/ART_DIRECTION.md](docs/ART_DIRECTION.md) | You touch visuals, lighting, models, audio mood |
| [docs/TECH_STACK.md](docs/TECH_STACK.md) | You add a tool, plugin, dependency or build step |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | You write code: folder layout, systems, networking model |
| [docs/CONVENTIONS.md](docs/CONVENTIONS.md) | You write code or commit: style, naming, git workflow |
| [docs/ROADMAP.md](docs/ROADMAP.md) | You need to know what to build next |

## Golden rules for agents

1. **Multiplayer-first.** Every gameplay feature must work for 2 players over the network *and* locally. Never write gameplay state that only exists on one client. See [ARCHITECTURE.md § Networking](docs/ARCHITECTURE.md#networking-model).
2. **The host is the authority.** Clients send *input*; the host simulates and replicates state. Never let a client decide puzzle outcomes.
3. **Puzzles are data plus reusable components**, not one-off scripts. Use the puzzle framework in [ARCHITECTURE.md § Puzzle framework](docs/ARCHITECTURE.md#puzzle-framework).
4. **Typed GDScript, small scripts, signals over hard references.** See [CONVENTIONS.md](docs/CONVENTIONS.md).
5. **Edit scenes as text carefully.** `.tscn`/`.tres` files are text, but keep `uid` and `ExtResource` ids consistent. Prefer building scenes in the editor when the change is structural; when editing by hand, re-open in Godot to validate.
6. **No binary assets in plain git.** Binaries go through Git LFS (see `.gitattributes`).
7. **Tests for logic.** Puzzle logic, state machines and save data get GUT tests. Run them before you say a task is done.
8. **Keep docs true.** If you change an architecture decision, a convention or a mechanic, update the matching doc in the same PR.
9. **Don't invent scope.** Build what the current [ROADMAP](docs/ROADMAP.md) milestone asks for. Write new ideas into `docs/ideas/` instead of building them.
10. **Never commit secrets** (Steam keys, API tokens). `steam_appid.txt` is only for local dev.

## Common commands

```bash
# Run the game (from repo root; Godot binary on PATH as `godot`)
godot --path game/

# Run all tests headless
godot --headless --path game/ -s addons/gut/gut_cmdln.gd -gdir=res://tests -gexit

# Two local instances for network testing (host + client)
godot --path game/ -- --host &
godot --path game/ -- --join=127.0.0.1

# Export builds (needs export templates installed)
godot --headless --path game/ --export-release "Windows Desktop" ../build/windows/gameproject.exe
godot --headless --path game/ --export-release "Linux" ../build/linux/gameproject.x86_64
```

> The `game/` Godot project doesn't exist yet. It is created in Milestone 0 ([ROADMAP](docs/ROADMAP.md)). Update these commands if anything changes.

## Team

- Repo owner: jlassiyoussef900
- Collaborator: aymnart (Aymen)

Work goes through branches and pull requests. See [CONVENTIONS.md § Git workflow](docs/CONVENTIONS.md#git-workflow).
