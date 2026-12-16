# Conventions

## GDScript style

Follow the [official GDScript style guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html), enforced with `gdformat` and `gdlint`.

- **Static typing everywhere:** `var speed: float = 4.0`, `func open(instant: bool = false) -> void:`. Turn on the project setting that warns on untyped declarations.
- Use `class_name` for reusable types (`class_name PuzzleTrigger`).
- One script = one responsibility. Keep scripts under ~300 lines and split them if they grow.
- **Signals over direct references.** Call down (parent → child) and signal up (child → parent).
- Use `@export` for anything a designer tunes. No magic numbers in logic.
- Use `@onready var` for node references. Avoid `get_node()` with long paths.
- Prefer composition (child component nodes) over deep inheritance.

### Script order

`class_name` → `extends` → doc comment → signals → enums → constants → `@export` vars → public vars → private vars (`_name`) → `@onready` vars → `_ready`/`_process`/built-ins → public methods → private methods.

## Naming

| Thing | Style | Example |
|---|---|---|
| Files and folders | `snake_case` | `pressure_plate.gd`, `pressure_plate.tscn` |
| Classes / `class_name` | `PascalCase` | `PressurePlate` |
| Nodes in scenes | `PascalCase` | `DoorHinge`, `HearingSense` |
| Functions, variables | `snake_case` | `apply_weight()`, `is_open` |
| Private members | `_snake_case` | `_timer` |
| Constants, enum values | `CONSTANT_CASE` | `MAX_LANES`, `State.CHASE` |
| Signals | past tense `snake_case` | `activated`, `player_caught` |
| Input actions | `snake_case` verbs (one player per machine, no prefixes) | `jump`, `interact`, `flare`, `stomp`, `place_mark`, `push_to_talk` |
| UI strings | Translation keys, always through `tr()` | `tr("MENU_PLAY")` |
| Levels | `ch{n}_{room}.tscn` | `ch1_stairwell_a.tscn` |
| Puzzle specs | `P{chapter}-{nn}` | `P1-03` |

## Multiplayer code checklist

- [ ] Does it change world state? Then it runs on the host only.
- [ ] Is the client's request validated on the host (distance, cooldown, state)?
- [ ] Is the result replicated (synchronizer or reliable RPC)?
- [ ] Does it work with either player as host, on LAN (ENet) and online (Steam)?
- [ ] Does each player get feedback on their own screen (there is no partner view)?
- [ ] Does it still work inside a voice-loss zone (marks only)?
- [ ] Is it included in `get_state()` / `set_state()` for checkpoints?

## Tests

- GUT tests in `game/tests/`, mirroring the source path: `tests/puzzles/logic/test_sequence_gate.gd`.
- Required for: puzzle logic gates, threat state machines, save/load, and any bug fix (add a regression test).
- Tests must pass headless in CI.

## Git workflow

- `main` is always playable. **No direct pushes to `main`.** Everything goes through a pull request.
- Branch names: `feat/<short-name>`, `fix/<short-name>`, `art/<short-name>`, `docs/<short-name>`, `level/<chapter>-<room>`.
- Commit messages: [Conventional Commits](https://www.conventionalcommits.org/) such as `feat(puzzles): add SimultaneousGate`, `fix(net): resync water level on join`.
- A PR needs: a description, linked issue, passing CI and **1 review from the other team member**. Use squash merge.
- **Scene merge conflicts are painful.** Coordinate who is editing which `.tscn`. One person per level scene at a time, so announce it in the issue.
- Binary files must be tracked by LFS. Check `git lfs status` before committing art.

## AI agent specifics

- Read [AGENTS.md](../AGENTS.md) first.
- When hand-editing `.tscn`/`.tres`: keep `[ext_resource]` ids and `uid://` values valid, and don't renumber unrelated entries. If unsure, describe the change for a human to do in the editor.
- Never edit files in `.godot/` (that is a generated cache) or `*.import` files by hand.
- After changes: run `gdformat`, `gdlint` and the GUT tests, and report the results honestly.
