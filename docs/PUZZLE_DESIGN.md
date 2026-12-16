# Puzzle Design Guide

How we design, build and test co-op puzzles. Read [GAME_DESIGN.md § 3–5](GAME_DESIGN.md#3-the-core-co-op-concept-influence-not-interaction) first. Chapter room plans are in [CHAPTERS.md](CHAPTERS.md).

## Rules every puzzle must follow

1. **Both halves are needed.** If one player can solve it alone, it doesn't belong in this game. Test this explicitly: try to solo it.
2. **No direct interaction, no shared space.** Halves affect each other only *through the world*. They never touch and never stand in the same space (except in the finale).
3. **Both players have something to do.** Avoid "one player waits for 2 minutes". A passive side gets an observation role (they see the clue) or a threat to manage.
4. **Feedback on both screens, with no partner view.** Each player only ever sees their own half. So:
   - The **actor** gets local feedback (the lever clunks, a chain runs into the wall, a sound travels away).
   - The **receiver** sees or hears the result in their own view (the platform drops, a muffled clank comes through the wall, water rises).
   - Never rely on a player seeing the other side.
5. **Communicable.** Every piece of information one half must pass on can be expressed with **marks only** (here, wait, go, danger) as well as with voice, unless the puzzle is explicitly a voice puzzle and not in a connection-loss zone.
6. **Fair failure.** Failure resets fast and its cause is obvious.
7. **No color-only signals.** Pair color with shape, symbol or sound.
8. **Built from components.** Use the puzzle framework ([ARCHITECTURE.md § Puzzle framework](ARCHITECTURE.md#puzzle-framework)).

## Abilities available to puzzles

| Light | Weight |
|---|---|
| High jump, small gaps and vents | Push and pull heavy objects |
| Carry small items (keys, pebbles, fuses) | Hold heavy plates, break weak floors |
| Glow (3 m), Flare (8 m, 1.5 s, 6 s cooldown) | Stomp: shake loose objects, vibration sensors, loud noise |
| Floats on water (glow dims fast) | Sinks in deep water. Fine in shallow water |
| Sees in the dark | Slow and nearly blind in darkness without world light |

## Puzzle building blocks

| Block | Description |
|---|---|
| Lever / switch / valve | Toggles or holds a state |
| Pressure plate (light / heavy) | Light plates take anything; heavy plates only take Weight or heavy objects |
| Counterweight / pulley | One side moves the other, often across a barrier |
| Water level | Raise or lower, float objects, open or close paths. A hazard for both halves in different ways |
| Light sensor | Triggered by Light's flare or by redirected light (mirrors, lenses) |
| Mirror / lens | Weight rotates it, light travels into other spaces |
| Vibration sensor | Triggered by Weight's stomp |
| Weak floor / boards | Weight breaks them, opening a path down for itself or dropping things onto the other side |
| Noise maker | Bells, falling objects, stomps. Lures hearing-based keepers |
| Gap / crack / keyhole / window | Lets light or sound pass between spaces. Rarely a glimpse |
| Timed mechanism | Opens for N seconds |
| Rhythm mechanism | Acts on a beat (Chapter 4+) |
| Conveyor / moving platform / dumbwaiter | Carries objects between the two spaces |
| Spotlight | A moving sight cone (Chapter 5) |
| Hiding spot | Safe from threats while inside |
| Voice-loss zone | Disables voice inside its volume, and only marks work |

## Puzzle archetypes

1. **Relay:** A acts → B advances → B acts → A advances.
2. **Simultaneous:** both act within a time window (default 1 s).
3. **Information split:** one sees the clue, the other has the lock. Must be passable with marks *or* voice (rule 5).
4. **Guard and go:** one distracts or blocks a keeper while the other moves.
5. **Shared machine:** one mechanism spans both spaces. Each controls part of it.
6. **Light courier:** light has to travel from Light's side into Weight's (flare, mirrors, lenses).
7. **Rhythm:** actions must land on a machine beat (Chapter 4+).

## Connection-loss puzzles

Inside voice-loss zones the only channel is **marks** (4 symbols, 8 s each, at most 2 active per player).

- Design so the needed information fits **one or two marks**: "here", "now", "wait", "danger".
- Information split puzzles in these zones must point to *where*, not *what* (marks can point to a dial, not spell a code).
- Allow a little more time than in voiced rooms.
- The first connection-loss room (P1-05) is a gentle teach room with no threat.
- Zones are story-driven and announced by the place (darkness, deep water, deafening noise, the Hush's silence) so they never feel random.

## Difficulty scaling

Difficulty grows along these **axes**. Introduce **one new axis level at a time**.

| Axis | Level 1 | Level 2 | Level 3 |
|---|---|---|---|
| **Steps** (actions in the chain) | 1–2 | 3–5 | 6+ with branches |
| **Timing** | No time limit | Generous window (≥5 s) | Tight (≤2 s), simultaneous or rhythmic |
| **Information** | Both see everything they need | One side has a hidden clue | Clues split across both, combined, possibly without voice |
| **Communication** | Voice available | Short voice-loss sections | Long voice-loss, marks only, under pressure |
| **Threat** | None | Predictable keeper patrol | Keeper reacting to puzzle actions, or several threats |
| **Mechanic mix** | 1 mechanic | 2 combined | 3+ including earlier chapters |
| **Reversibility** | Free to retry | Some actions are one-way | Mistakes cost progress (checkpoint reset) |

### The teach → practice → combine → pressure → set piece pattern

1. **Teach:** a safe room where the new mechanic is the only thing going on.
2. **Practice:** the same mechanic with a twist.
3. **Combine:** mix it with a mechanic from an earlier chapter.
4. **Pressure:** add timing, a keeper or voice loss.
5. **Set piece:** a chase or escape at the end of the chapter.

### Chapter difficulty targets

| Chapter | Max axis levels | Typical puzzle |
|---|---|---|
| 0 Prologue | 1 everywhere | Single relay |
| 1 Hushed House | Steps 2, Threat 2, Comms 2 (one gentle zone) | 3-step relay with noise |
| 2 Drowned Town | Steps 2, Timing 2, Threat 2 | Timed water puzzles |
| 3 Lightless Deep | Info 3, Comms 2–3 | Split clues in the dark |
| 4 Grinding Works | Steps 3, Timing 3 | Long simultaneous and rhythmic machines |
| 5 Last Show | Level 3 on most axes | Everything, under pursuit |

### Target solve times (first-time pair)

Teach under 2 min · Practice under 4 min · Combine under 6 min · Pressure under 8 min. Hints trigger at 3 and 6 min ([GAME_DESIGN.md § 11](GAME_DESIGN.md#11-difficulty-and-hints)).

## Puzzle spec template

Every puzzle gets a spec file in `docs/puzzles/P<chapter>-<nn>_<name>.md` **before** it is built:

```markdown
# P1-04 Dining Hall Chandelier
- Chapter: 1   Room: ch1_dining_hall
- Type: Combine   Archetype: Shared machine + Guard and go
- Difficulty axes: Steps 2, Timing 1, Info 1, Comms 1, Threat 2, Mix 2, Reversibility 1
- Light side: …
- Weight side: …
- Solution steps: 1. … 2. … 3. …
- Feedback: what the actor sees and hears / what the receiver sees and hears
- Can it be solved with marks only? How?
- Failure states and reset: …
- Solo-proof check: why one half can't do it alone
- Hints: 3 min hint … / 6 min hint …
- Secrets in this room: …
- Components used: HeavyPlate, Counterweight, NoiseEmitter, SequenceGate(…)
```

## Playtesting checklist

- [ ] Tried to solve it solo: impossible.
- [ ] Both players were active at least 50% of the time.
- [ ] A first-time pair solved it within the target time.
- [ ] Every cause → effect was noticed on **both** screens without hints.
- [ ] Solvable with marks only (unless it is an explicit voice puzzle outside voice-loss zones).
- [ ] Works online at about 150 ms latency + 2% loss, and on LAN ([ARCHITECTURE.md § Testing](ARCHITECTURE.md#testing-multiplayer)).
- [ ] Works with either player as host.
- [ ] A checkpoint reset restores the full puzzle state.
- [ ] Hints at 3 and 6 min point to the right object.
