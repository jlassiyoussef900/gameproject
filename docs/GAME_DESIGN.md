# Game Design Document

> Status: **v1.0** (filled in from the design interview, 2026-12-15). Working title: `gameproject`.
> Story spoilers are kept out of this file. The hidden truth is in the private story bible (kept outside the public repo; ask the team).
> Chapter-by-chapter detail is in [CHAPTERS.md](CHAPTERS.md).

## 1. Elevator pitch

A tiny being has been **split in two**. One half is light, the other is weight. Each half wakes up alone in an enormous, unsettling world that changes from place to place: a giant's house, a drowned town, a lightless underground, a monstrous factory, a decaying theater-carnival. The halves can feel each other and **hear each other's voice inside their heads**, but they never meet. To go on, each has to change the other's world: pull a chain, flood a room, shine a light, make a noise. Sometimes even the voice fades out, and all they have left are glowing marks. Only at the very end do the two halves finally meet and become whole.

| | |
|---|---|
| **Genre** | 2.5D co-op-only atmospheric horror puzzle-platformer |
| **Players** | Exactly 2. Online, or LAN with **two PCs**. No single-player mode, no same-screen co-op |
| **Platforms** | Windows and Linux on Steam (the Steam client is required) |
| **Length** | Prologue + 5 chapters, 45–60 min each, about **4–6 hours** total |
| **Tone** | **Dark but hopeful.** Scary, lonely and sad along the way, with a warm, bittersweet ending |
| **Age target** | Around PEGI 12 / ESRB T. Fear and tension, implied danger, no gore |
| **Language** | No dialogue. Menus in English at launch, more Steam languages later |
| **Price** | TBD (see [ROADMAP.md](ROADMAP.md#open-decisions)) |

## 2. Design pillars

Every feature must serve at least one pillar. If it serves none, cut it.

1. **Separated, never alone.** The two halves are always apart until the finale. They help each other *through the world* and through a fragile voice connection, never by touching.
2. **Small in a world too big.** Everything is huge, heavy and indifferent. Scale is both the horror and the puzzle.
3. **Tension without combat.** No fighting. Danger is avoided by hiding, timing, distraction and teamwork.
4. **Understandable, then demanding.** Each mechanic is taught safely, then combined, then put under pressure. Difficulty rises steadily ([PUZZLE_DESIGN.md](PUZZLE_DESIGN.md#difficulty-scaling)).
5. **Show, don't tell.** No dialogue, no lore text. Story and hints come from places, objects, light, sound and wordless visions.

## 3. The core co-op concept: "influence, not interaction"

The halves **never directly interact and never meet** before the final scene. Each player sees **only their own half's view** (no partner camera, no picture-in-picture). Everything they know about the other side comes from the voice, the marks, sounds through walls and rare glimpses.

| Pattern | Example |
|---|---|
| **Cause → effect across a barrier** | Light turns a valve. Water rises on Weight's side, lifting a crate to a ledge Weight can reach. |
| **Information asymmetry** | Light sees symbols scratched on a ceiling. Weight has a lock with matching dials and can only solve it if Light describes them (voice) or marks them (marks). |
| **Timing / simultaneity** | Two plates on two floors must be pressed within one second of each other. |
| **Distraction** | Weight stomps to draw the keeper toward its side while Light sneaks past on the other side. |
| **Light and shadow** | Light flares near a lamp lens that projects light into Weight's dark room, revealing a path for a few seconds. |
| **Shared machine, split control** | A dumbwaiter, counterweight or set of gears runs through both spaces. Each half controls one part. |

### Glimpses, not meetings

Players may **see** each other at rare, designed moments: through a keyhole, a crack, a flooded window, or across a gap too wide to cross. These are reserved for chapter ends and key story beats ([CHAPTERS.md](CHAPTERS.md)). **No touch and no shared space until the finale.**

## 4. The two halves

Both are original characters. Visuals are in [ART_DIRECTION.md § Characters](ART_DIRECTION.md#characters).

| | **Light** (the wisp-child) | **Weight** (the clay-child) |
|---|---|---|
| Look | A tiny, pale, semi-translucent child figure that glows from within | A tiny, solid child figure of clay or stone, cracked, with eyes that glint in the dark |
| Body | Light, agile | Heavy, sturdy, slow |
| Jump | High. Can fit through small gaps and vents | Low. Can't fit through small gaps |
| Strength | Can't move heavy objects. Can carry small items | **Pushes and pulls heavy objects** |
| Weight | Too light for heavy pressure plates | **Holds heavy plates. Breaks weak floors and boards** by jumping on them |
| Special | **Glow + Flare** (see below) | **Stomp**: a ground shake that knocks loose hanging objects, triggers vibration sensors and makes a loud noise that lures keepers |
| Water | **Floats** and paddles on the surface. Its glow **dims fast** in water. Fully dimmed = lost (respawn) | **Sinks.** Shallow water is fine. Deep water = lost (respawn) |
| Darkness | Its own glow lets it see | **Afraid of the dark.** In unlit zones it moves slowly, can't sprint and sees almost nothing. Needs light from the world (lamps, mirrors, the Light half's flare reaching through gaps) |
| Weakness | Water, wind (dims the glow), keepers that see light | Deep water, darkness, small gaps, high ledges |

### Light's glow and flare (tunable defaults)

- **Glow:** always on. Lights a radius of about 3 m around Light. It reveals nearby hidden marks and textures, and makes Light visible to light-seeing threats.
- **Flare:** a button press. A bright burst with a radius of about 8 m for 1.5 s. It reveals hidden things (light-reactive symbols, invisible platforms), scares light-shy small creatures, and triggers light sensors (also through windows and gaps into Weight's area). **Cooldown 6 s.**
- **Dimming:** water, wind and certain hazards reduce the glow meter. It recovers out of danger. At zero, Light is lost and both respawn.

### Shared base moveset

Move, sprint, jump, crouch/sneak, climb (ledges, ropes, ladders), grab (small items for Light, heavy push/pull for Weight), interact (levers, valves, doors), hide (in objects, under furniture), **place mark**, **voice** (push-to-talk or open mic).

Players pick a half in the lobby. On **chapter select replays** they can switch halves.

## 5. Communication: the spirit voice and the marks

### Spirit voice (built-in voice chat)

- Voice is part of the world. The halves hear each other **as a voice inside their head**: soft, clear and intimate, with a gentle echo and a fading tail, like a thought drifting away.
- Implemented with Steam Voice plus a "spirit" audio effect chain (see [ARCHITECTURE.md § Voice](ARCHITECTURE.md#spirit-voice-system)).
- Options: open mic or push-to-talk, input and output volume, mute partner, and a "speaking" indicator (a soft pulse at the screen edge) for accessibility.

### Connection loss (story-driven)

- In **specific story places** the voice connection fails: total darkness, deep water, deafening machinery, the keeper's "silence" rooms. Each is explained by the place, so players learn to predict it.
- The effect: the voice fades out with a breathy static and the screen edges desaturate slightly. A clear UI cue appears ("the bond is quiet"). Voice returns smoothly when the zone ends.
- During connection loss, **marks are the only communication**. Some puzzles are designed specifically for this ([PUZZLE_DESIGN.md](PUZZLE_DESIGN.md#connection-loss-puzzles)).
- Where they happen: see each chapter in [CHAPTERS.md](CHAPTERS.md). They get longer and more frequent as the game goes on.

### Marks (glowing signs)

- The player aims and places a small glowing symbol on a surface. The partner sees it **through walls** as a soft glowing icon at that world position (shown in their own view only if the position is on screen, plus an edge arrow if it is off screen).
- **4 symbols:** **Here / Look** (a circle), **Wait** (a hand), **Go / Now** (an arrow), **Danger** (a jagged mark).
- Lasts 8 s. At most 2 active marks per player; placing a third removes the oldest. Placing has a 1 s cooldown.
- A selection wheel on controller (hold button + stick) and mouse (hold key + flick). There are also quick-keys per symbol.
- Some keepers notice marks in their area (light-seeing keepers in later chapters), which adds risk.

## 6. World and structure

The world is a series of **five completely different places**, one per chapter, plus a prologue. The places feel like they belong to one strange, dreamlike reality. The reason is the hidden truth (the private story bible (kept outside the public repo; ask the team)), revealed only at the end and hinted at along the way.

| # | Chapter | Place | Keeper (working name) and sense | New mechanic focus |
|---|---|---|---|---|
| 0 | Prologue — *Waking* | Corners of the Giant House | None (safe) | Movement, voice, marks, first cross-wall puzzle |
| 1 | *The Hushed House* | A giant's home: kitchen, nursery, cellar stairs, attic | **The Hush**: hearing | Levers, counterweights, cause → effect, noise |
| 2 | *The Drowned Town* | Flooded streets, sinking houses, sewers | **The Wader**: feels vibrations in water | Water levels, floating, timing |
| 3 | *The Lightless Deep* | Caves, mines, underground tunnels | **The Lampless**: sees only lit things | Light and shadow, info asymmetry, darkness |
| 4 | *The Grinding Works* | A monstrous factory | **The Foreman**: patrols to a machine rhythm | Simultaneous actions, rhythm, long machines |
| 5 | *The Last Show* | A decaying theater and carnival | **The Showkeeper**: spotlights + sound | Everything combined, chases, finale |

Full detail for each (rooms, puzzles, hints, voice-loss zones, set pieces, endings): [CHAPTERS.md](CHAPTERS.md).

## 7. Story delivery

No words. Story comes through three channels, used in every chapter:

1. **Environmental details:** objects, drawings, toys and rooms that echo the hidden truth.
2. **Shared visions:** at key moments **both players see the same short wordless vision at the same time**: a flash of a memory, 3–8 s long. Both players are frozen safely while it plays.
3. **Chapter-end glimpses:** at the end of each chapter the halves see each other through a barrier (glass, a gap or water), followed by a short wordless scene. They never touch.

The full reveal happens in the finale. **Secret visions** (see §10) add an extra scene to the ending.

## 8. Game loops

- **Moment to moment:** explore → spot the barrier → work out what the *other* half can change → talk or mark → act (often with timing) → advance.
- **Room loop:** enter a split space → each player reads their side → communicate → solve → advance → occasionally a glimpse.
- **Chapter loop:** new place → learn its mechanic safely → combine with older mechanics → keeper pressure → set piece (chase or escape) → chapter-end glimpse and vision.

## 9. Failure, checkpoints and fairness

- Caught by a keeper, a fall, Light fully dimmed, or Weight in deep water → a **cut-away**: the threat grabs, then a quick fade to black with a sound. **No gore and no shown death.** Both players respawn at the last checkpoint.
- Checkpoints: at least one per puzzle room. A restart takes under 5 s. Puzzle state rolls back with it.
- A keeper's senses are consistent and learnable. Every failure should feel like the players' mistake.

## 10. Progression, secrets and replay

- No XP and no upgrades. Progress means new places and mechanics.
- **Secret visions:** 2–3 hidden per chapter (13 total, including the prologue's 1). Each needs **both halves to cooperate** to reach (e.g. one opens the way, the other enters). Finding one plays a short extra vision for both. **Finding all 13 adds an extra scene to the ending.**
- **Chapter select:** any finished chapter can be replayed and halves can be swapped. Secrets found on replay count.
- **Steam achievements:** chapter completion, secrets, and a few skill or fun challenges (list in [CHAPTERS.md § Achievements](CHAPTERS.md#achievements)).

## 11. Difficulty and hints

- **One difficulty.** Difficulty rises through puzzle complexity, not enemy stats ([PUZZLE_DESIGN.md](PUZZLE_DESIGN.md#difficulty-scaling)).
- **Optional in-world hints** (on by default, can be turned off by the host):
  - If a puzzle has been active for **3 min** without progress: a subtle hint (a glint on the key object, a soft sound).
  - At **6 min:** a clearer hint (a stronger glow, a short camera nudge toward the key object on the player's own screen).
  - Timings are tunable per puzzle. Hints never solve the puzzle.

## 12. Camera and presentation

- **2.5D:** full 3D places and characters. Movement is mostly on a side-scrolling plane with a few depth lanes ([ARCHITECTURE.md § 2.5D](ARCHITECTURE.md#25d-movement-model)).
- **Each player has their own full screen on their own PC**, showing only their half. There is never a partner view.
- The camera is a side view with slight perspective, a slow cinematic drift and per-room framing zones. A short camera move only when *your own* action changes something in *your own* view.

## 13. Multiplayer setup

- **Online:** a Steam lobby; invite a friend from the Steam friends list, or join by invite.
- **LAN:** two PCs on the same network. Host and join via automatic LAN discovery (or direct IP). The Steam client must still be running (voice uses Steam).
- **No same-machine co-op** (no split screen, no shared keyboard).
- The host can pause for both. If a player disconnects, the game pauses and offers to wait or return to the menu.
- **Saves:** both players keep their progress. Reaching a checkpoint or chapter end saves on both PCs, so either can host the next session.
- **Friend's Pass** (one copy needed): decided together with the price, TBD.

## 14. Accessibility

Fully remappable controls (keyboard + mouse and controller), visual indicators for important sounds and for partner speech, colorblind-safe puzzle signals (never color only), camera shake and flash reduction, hold or toggle for grab, sneak and push-to-talk, separate volume sliders (master, music, SFX, ambience, voice), subtitles for the very few important non-voice cues, and the option to turn hints on or off.

## 15. Out of scope

Single-player; more than 2 players; same-screen or split-screen co-op; combat; procedural levels; consoles; mod support; spoken dialogue or written lore.
