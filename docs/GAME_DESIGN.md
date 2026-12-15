# Game Design Document

> Status: **draft v0.1**. The working title is `gameproject`. Items marked **TBD** are open decisions for the team.

## 1. Elevator pitch

Two tiny beings wake up in an enormous, decaying place where they were never meant to be. They are almost always **apart**: on different floors, on either side of a wall, in the foreground and background of the same room. They can see each other through cracks, windows and gaps in the floor, but they can rarely touch. To escape, each must keep changing the other's world. A pulled chain, a shifted shadow or a distraction can make a path for the other one. The deeper they go, the harder the puzzles get, and the more each depends on someone they can barely reach.

**Genre:** 2.5D co-op-only atmospheric horror puzzle-platformer
**Players:** exactly 2 (online or local co-op). No single-player mode.
**Platforms:** Windows, Linux (Steam; Steam Deck-friendly)
**Session length target:** 4–6 hours for the full game. Chapters take 30–60 minutes.

## 2. Design pillars

Every feature must serve at least one pillar. If it serves none, cut it.

1. **Separated, never alone.** The players are split apart physically, but the game is about their bond. They help each other *through the world*, not by touching.
2. **Small in a world too big.** Everything is huge, heavy and indifferent. Scale makes it scary and drives the puzzles: a doorknob is a climbing challenge and a sink is a lake.
3. **Tension without combat.** There is no fighting. Danger is avoided by hiding, timing, distraction and teamwork. Being seen means a fast restart at a checkpoint.
4. **Understandable, then demanding.** Each mechanic is taught safely, then combined, then put under pressure. The difficulty curve rises steadily ([PUZZLE_DESIGN.md](PUZZLE_DESIGN.md#difficulty-scaling)).
5. **Show, don't tell.** No dialogue and almost no text. Story, hints and goals come from the environment, light and sound.

## 3. The core co-op concept: "influence, not interaction"

The players **do not directly interact** (no carrying each other, no boosting, no handing items over, as a rule). Instead:

| Pattern | Example |
|---|---|
| **Cause → effect across a barrier** | Player A turns a valve. Water rises in Player B's room, so B can float a crate to reach a ledge. |
| **Information asymmetry** | A sees symbols painted on the ceiling, B sees a lock with matching dials. B can only solve it if A signals. |
| **Timing / simultaneity** | Two switches on two floors must be held at the same moment. |
| **Distraction** | A makes a noise in their room, which draws a threat away from B's path. |
| **Light and shadow** | A moves a lamp, B's shadow-side of the room changes, and a hidden path appears or a threat is blinded. |
| **Shared object, split control** | A long mechanism (a dumbwaiter, a counterweight) runs through both spaces. Each player controls one end. |

**Rare moments of contact** (reunions after a chapter, a single hand-reach) are reserved for big story beats. They hit hard *because* they are rare.

### Communication

- Online: players use voice chat (Steam voice or external).
- In-game **Call** button: the character makes a small sound and a visual ripple that the partner sees through walls (a ping). A second, "urgent" variant signals danger. Calls can be heard by threats in some areas, which adds risk.

## 4. Players and characters

Two original characters (designs **TBD**; see [ART_DIRECTION.md](ART_DIRECTION.md#characters)). Working names: **Character A** and **Character B**.

- Both share the same base moveset so either player can learn the game easily.
- Each has **one asymmetric trait** that shapes which side of a puzzle they get. *Proposal (TBD):*
  - **A, "the Light":** carries a small light source. It can light dark areas, cast shadows onto B's side and scare light-shy creatures. It is fragile and must be guarded from water and wind.
  - **B, "the Weight":** heavier and sturdier. It can push and pull large objects, hold down pressure plates and ring heavy bells. It can't jump as high and is afraid of the dark (needs light to move safely in dark zones).
- Players choose a character in the lobby. A chapter can sometimes swap their routes.

### Base moveset (both characters)

Move, sprint, jump, crouch/sneak, climb (ledges, ropes, ladders), grab/push/pull, interact, hide (inside objects and under furniture), Call.

## 5. World and story frame (TBD — proposals)

The world, its inhabitants and the story are **original** and still open. The frame we work toward:

- **Setting proposal:** a single colossal, decaying building, possibly half-flooded and half-mechanical. Each chapter is one "region" of it with its own mood and threat.
- **Antagonists:** large, unsettling inhabitants who don't fight. They patrol, sense and grab. Each region has one signature threat with readable rules (it hears, or it sees only in light, or it follows vibrations).
- **Story:** told through the environment only. Big beats happen when the two characters' paths cross.

### Chapter structure (draft)

| # | Chapter (working name) | New mechanic focus | Threat focus |
|---|---|---|---|
| 0 | Prologue — Waking | Movement, Call, first cross-wall switch | None (safe) |
| 1 | The Lower Floors | Levers, counterweights, cause → effect | Slow patroller (sound-based) |
| 2 | The Waterworks | Water levels, floating objects, timing | Something under the water |
| 3 | The Dark Wing | Light and shadow, information asymmetry | Light-sensitive threat |
| 4 | The Machinery | Simultaneous actions, moving mechanisms, longer chains | Multiple patrols |
| 5 | The Top / Escape | All mechanics combined under pressure; chase sequences | Final threat |

## 6. Game loop

**Moment to moment:** explore → spot the barrier → figure out what the *other* player can change → coordinate → act (often with timing) → advance.

**Room/puzzle loop:** enter a split space → each player reads their side → communicate → solve → short reunion or view of each other → next space.

**Chapter loop:** new region → learn its mechanic safely → combine it with older mechanics → set piece (chase or escape) → chapter end and a brief reunion.

## 7. Failure, checkpoints and fairness

- Getting caught, falling or drowning → a short fade, then **both players** respawn at the last shared checkpoint. Puzzle state rolls back to the checkpoint.
- Checkpoints are frequent (one per puzzle room at least). A restart should take under 5 seconds.
- A threat's rules must be learnable. Every death should feel like the player's mistake, not the game's.

## 8. Difficulty and progression

Difficulty rises through **puzzle complexity**, not enemy stats. The full model is in [PUZZLE_DESIGN.md § Difficulty scaling](PUZZLE_DESIGN.md#difficulty-scaling).

- There is no XP or upgrades. Progress means new places and mechanics.
- **Collectibles (optional):** hidden objects in each chapter that only make sense as pairs (one found by each player). They unlock concept art or a secret ending (TBD).

## 9. Camera and presentation

- **2.5D:** full 3D environments and characters. Movement is mostly on a 2D plane (side-scrolling) with a few depth planes (see [ARCHITECTURE.md § 2.5D movement](ARCHITECTURE.md#25d-movement-model)).
- The camera is a side view with slight perspective and a slow, cinematic drift.
- **Split presentation:** when the players are apart the screen can be split dynamically. When they are in the same view, the screen merges into one shot.
- Online: each player has their own full screen. Their camera favors their character and sometimes cuts to show the partner's side when something changes there.

## 10. Accessibility (baseline)

Fully remappable controls, controller and keyboard support, subtitles for any important sound cues (visual sound indicators), colorblind-safe puzzle signals (never color only), adjustable camera shake and flashing, and a "hold vs toggle" option for grab and sneak.

## 11. Out of scope (for now)

Single-player, more than 2 players, combat, procedural levels, crossplay with consoles, mod support.
