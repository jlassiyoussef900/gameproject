# Puzzle Design Guide

How we design, build and test co-op puzzles. Read [GAME_DESIGN.md § 3](GAME_DESIGN.md#3-the-core-co-op-concept-influence-not-interaction) first.

## Rules every puzzle must follow

1. **Both players are needed.** If one player can solve it alone, it is not a puzzle for this game. Test this explicitly: try to solo it.
2. **No direct interaction.** Players affect each other *through the world* (mechanisms, light, water, noise), not by touching.
3. **Both players have something to do.** Avoid "one player waits for 2 minutes". If one side is passive, give them an observation role (they see the clue) or a threat to manage.
4. **Readable cause and effect.** When A acts, B must *see or hear* the result (camera nudge, sound, particles, light). No invisible effects.
5. **Fair failure.** Failing resets fast and its cause is obvious.
6. **No color-only signals.** Pair color with shape, symbol or sound.
7. **Built from components.** Use the puzzle framework (Triggers, Receivers, Links). See [ARCHITECTURE.md § Puzzle framework](ARCHITECTURE.md#puzzle-framework).

## Puzzle building blocks

| Block | Description |
|---|---|
| Switch / lever / valve | Toggles or holds a state |
| Pressure plate | Active while weighted (by a character or an object) |
| Counterweight / pulley | Moving one side moves the other, often across a barrier |
| Water level | Raise or lower, floats objects, blocks or opens paths, threatens the Light character |
| Light source / shadow | Reveals hidden things, scares light-shy threats, projects shadow paths |
| Noise maker | Bell, falling object or Call. Attracts sound-sensitive threats |
| Window / gap / crack | Lets players see each other's side (to share information) |
| Timed mechanism | Opens for N seconds, so the partner must act fast |
| Moving platform / dumbwaiter | Carries objects between the two spaces |
| Hiding spot | Safe from threats while inside |

## Puzzle archetypes

1. **Relay:** A acts → B advances → B acts → A advances (a chain of hand-offs).
2. **Simultaneous:** both act at the same moment (paired plates, a two-key lock).
3. **Information split:** one sees the clue, the other has the lock.
4. **Guard and go:** one distracts or blocks a threat while the other moves.
5. **Shared machine:** one mechanism spans both spaces. Each controls part of it.
6. **Mirror:** the two rooms are mirrored versions. A change in one shows up differently in the other.

## Difficulty scaling

Difficulty grows along these **axes**. A puzzle's difficulty is roughly the sum of its levels. Introduce **one new axis level at a time**.

| Axis | Level 1 | Level 2 | Level 3 |
|---|---|---|---|
| **Steps** (actions in the chain) | 1–2 | 3–5 | 6+ with branches |
| **Timing** | No time limit | Generous window | Tight or simultaneous windows |
| **Information** | Both see everything | One side has a hidden clue | Clues split across both and must be combined |
| **Threat** | None | Predictable patrol | Several threats, or a threat reacting to puzzle actions |
| **Mechanic mix** | 1 mechanic | 2 combined | 3+ including mechanics from earlier chapters |
| **Reversibility** | Free to retry | Some actions are one-way | Mistakes cost progress (reset to checkpoint) |

### The teach → combine → pressure pattern (for each mechanic)

1. **Teach:** a safe room where the mechanic is the only thing going on (difficulty about 1–2 axes at level 1).
2. **Practice:** the same mechanic with a twist.
3. **Combine:** mix it with a mechanic from an earlier chapter.
4. **Pressure:** add timing or a threat.
5. **Set piece:** a chase or escape that uses the mechanic under stress at the end of the chapter.

### Chapter difficulty targets

| Chapter | Max axis level | Typical puzzle |
|---|---|---|
| 0 Prologue | 1 everywhere | Single relay |
| 1 | Level 2 on Steps | Relay with 3–4 steps, one patrol |
| 2 | Level 2 on Steps, Timing | Timed water puzzles |
| 3 | Level 2–3 on Information | Split clues in the dark |
| 4 | Level 3 on Steps, Timing | Long simultaneous machines |
| 5 | Level 3 on most axes | Everything, under pursuit |

## Puzzle spec template

Every puzzle gets a spec file in `docs/puzzles/<chapter>_<id>_<name>.md` **before** it is built:

```markdown
# P1-03 Counterweight Stairwell
- Chapter: 1   Room: stairwell_a
- Archetype: Shared machine
- Difficulty axes: Steps 2, Timing 1, Info 1, Threat 1, Mix 1, Reversibility 1
- Player A side: …
- Player B side: …
- Solution steps: 1. … 2. … 3. …
- What each player sees of the other's actions: …
- Failure states and reset: …
- Solo-proof check: why one player can't do it alone
- Components used: PressurePlate, Counterweight, PuzzleLink(…)
```

## Playtesting checklist

- [ ] Tried to solve it solo: impossible.
- [ ] Both players were active at least 50% of the time.
- [ ] A first-time pair solved it in the target time (Teach under 2 min, Combine under 5 min, Pressure under 8 min).
- [ ] Every cause/effect was noticed without hints.
- [ ] Works online with ~150 ms simulated latency (see [ARCHITECTURE.md § Testing multiplayer](ARCHITECTURE.md#testing-multiplayer)).
- [ ] Works in local co-op split screen.
- [ ] Reset from the checkpoint restores the full puzzle state.
