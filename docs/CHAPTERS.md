# Chapter Bible

The per-chapter plan. Puzzle IDs follow [PUZZLE_DESIGN.md](PUZZLE_DESIGN.md#puzzle-spec-template). Each puzzle gets a full spec in `docs/puzzles/` before it is built. Hint and vision content is defined in the private story bible (spoilers, not in this repo).

Common to every chapter:
- 6–9 puzzle rooms, 1 keeper, 1 set piece (chase or escape), 1–3 voice-loss zones, 2–3 secret visions, 1 shared vision, and 1 chapter-end glimpse.
- The structure follows **teach → practice → combine → pressure → set piece**.
- Each chapter has its own palette shift and a distorted version of the lullaby.

---

## Chapter 0 — Prologue: *Waking*

| | |
|---|---|
| Place | Hidden corners of the Giant House: the space under a bed and inside a wall cavity |
| Duration | 10–15 min |
| Keeper | None. Completely safe |
| Teaches | Movement, climbing, Light's flare, Weight's push and stomp, voice, marks, a cross-wall lever puzzle |
| Voice loss | None (voice is introduced here: the first time a player speaks, the other hears the spirit voice for the first time) |
| Secrets | 1 |

**Flow:**
1. A black screen with the heartbeat. A short wordless vision of a glow splitting in two.
2. Each half wakes in a different spot, separated by a wall.
3. A tutorial puzzle: Light flares at a light-sensor through a crack, which opens a hatch for Weight. Weight pushes a box onto a plate, which drops a rope for Light.
4. A marks tutorial: Light sees a hidden symbol and must mark it for Weight.
5. They exit into Chapter 1 through two separate holes.

---

## Chapter 1 — *The Hushed House*

| | |
|---|---|
| Place | A giant's dim home: kitchen, nursery, cellar stairs, attic. Warm amber light, dust, oversized bottles and jars everywhere |
| Palette | Amber, brown, faded wallpaper green |
| Keeper | **The Hush**: a towering, thin figure with enormous ear-trumpet ears, wrapped in a long shawl, moving silently in felt slippers. **Senses: hearing only.** Reacts to running, stomps, falling objects and noise from mechanisms. Doesn't react to voice chat (players' voices are "inside their heads") |
| New mechanics | Levers, counterweights, pulleys, cause → effect across walls, noise management (sneak vs run) |
| Voice-loss zones | 1: **the Silence Room** (the nursery), where the Hush's presence muffles everything |
| Set piece | Escape up the cellar stairs while the Hush follows the noise, with a stomp-to-distract relay |
| Shared vision | Vision 2 (story bible) |
| Chapter end glimpse | Through a keyhole between two attic rooms, each sees the other's glow or glinting eyes |
| Secrets | 2 |

**Room plan:**

| ID | Room | Type | Notes |
|---|---|---|---|
| P1-01 | Kitchen floor | Teach | Counterweight: Weight's weight lifts a platform for Light |
| P1-02 | Pantry shelves | Practice | Relay chain of 3 steps across shelves and a wall |
| P1-03 | Sink and drain | Teach noise | Sneak past the Hush. A falling object is a noise trap |
| P1-04 | Dining hall | Combine | Counterweight + noise: lowering a chandelier makes noise, so it must be timed with the Hush's position |
| P1-05 | Nursery (Silence Room) | Connection loss | Marks only. A mobile toy puzzle with shapes Light sees from above |
| P1-06 | Cellar stairs | Set piece | The stomp-lure escape |
| P1-07 | Attic | Pressure | Simultaneous plates while the Hush searches |

---

## Chapter 2 — *The Drowned Town*

| | |
|---|---|
| Place | A town half underwater: flooded streets, tilted houses, rooftops, sewers. Constant rain |
| Palette | Teal, grey-green, sickly yellow lamplight |
| Keeper | **The Wader**: a huge, long-limbed figure that moves slowly through the water, half submerged, with a face never fully seen. **Senses: vibrations in water.** Anything moving in the water (Light paddling, objects falling in) draws it. It can't sense anything on dry land |
| New mechanics | Water levels (raise or lower), floating objects and rafts, Light floating vs Weight sinking, timing |
| Voice-loss zones | 2: **under the flooded bridge** (water muffles the bond) and the **sewer outflow** (the roar of water) |
| Set piece | The flood wave: the water rises quickly. Light rides a floating door while Weight climbs and opens gates ahead of it |
| Shared vision | Vision 3 (story bible) |
| Chapter end glimpse | Through a flooded shop window, one above the water and one below the waterline in a dry pocket |
| Secrets | 3 |

**Room plan:**

| ID | Room | Type | Notes |
|---|---|---|---|
| P2-01 | Sunken street | Teach | Light opens a valve, the water lowers, Weight's path is revealed |
| P2-02 | Leaning house | Practice | Raising water floats a crate to a ledge |
| P2-03 | Market canal | Teach keeper | Light paddles only while the Wader is far, and Weight drops things to lure it |
| P2-04 | Flooded bridge | Connection loss | Marks only. A timed sluice gate |
| P2-05 | Bell tower | Combine | Counterweight (Ch1) + water levels |
| P2-06 | Sewer outflow | Connection loss + pressure | Water timer, the Wader nearby |
| P2-07 | Rooftops | Set piece | The flood wave |

---

## Chapter 3 — *The Lightless Deep*

| | |
|---|---|
| Place | Caves, old mine tunnels, crystal caverns, an underground lake |
| Palette | Near black. Cold blue crystals, and Light's warm glow as the main light source |
| Keeper | **The Lampless**: a large, pale, eyeless-looking creature with huge glassy lenses that **sees only lit things**. In darkness, anything is invisible to it, but anything lit is seen. Puts Light in danger and forces Light to hide its glow (behind objects, in water at a cost) |
| New mechanics | Light and shadow, mirrors and lenses redirecting light into Weight's area, Weight's fear of the dark, information asymmetry (symbols only visible under light) |
| Voice-loss zones | 3, the longest so far: **the deep dark tunnels**, where only Light's glow exists |
| Set piece | Collapsing mine: Weight holds up a failing support beam (a hold action) while Light guides it with marks through a dark corridor |
| Shared vision | Vision 4 (story bible) |
| Chapter end glimpse | Across an underground lake: Light on a crystal island, Weight on the shore. Their reflections almost meet in the water |
| Secrets | 3 |

**Room plan:**

| ID | Room | Type | Notes |
|---|---|---|---|
| P3-01 | Mine entrance | Teach | Light's flare through a crack lights Weight's path |
| P3-02 | Mirror gallery | Practice | Weight rotates heavy mirrors, Light's glow is bounced to a sensor |
| P3-03 | Lampless hall | Teach keeper | Light must stay hidden or out of view while Weight works in the dark guided by marks |
| P3-04 | Symbol cavern | Info asymmetry | Symbols visible only under Light's flare. Weight has the dials |
| P3-05 | Deep tunnels | Connection loss | Marks only, in darkness |
| P3-06 | Underground lake | Combine | Water (Ch2) + light |
| P3-07 | Collapsing mine | Set piece | Hold the beam + mark guidance |

---

## Chapter 4 — *The Grinding Works*

| | |
|---|---|
| Place | A colossal factory: conveyor belts, presses, furnaces, gear rooms, a clock-in hall |
| Palette | Rust, orange furnace light, dark steel |
| Keeper | **The Foreman**: a massive, stooped figure in an endless work coat, carrying a huge clock or bell. **It patrols to the machine rhythm**: it moves on beats and checks fixed positions on a schedule. Breaking the rhythm (jamming a machine) changes its route |
| New mechanics | Simultaneous actions, rhythm and timing windows, long multi-step machines spanning both sides, conveyor belts |
| Voice-loss zones | 2: **the press hall** (deafening noise) and **the furnace core** |
| Set piece | Factory meltdown: both halves run on parallel conveyor lines, each stopping hazards for the other in rhythm |
| Shared vision | Vision 5 (story bible) |
| Chapter end glimpse | The halves pass each other on two crossing conveyor belts, separated by a grille. A moment side by side |
| Secrets | 2 |

**Room plan:**

| ID | Room | Type | Notes |
|---|---|---|---|
| P4-01 | Loading dock | Teach | Conveyor belts: one powers, one rides |
| P4-02 | Gear room | Practice | A shared machine: each half turns half of a gear train |
| P4-03 | Clock-in hall | Teach keeper | Learn the Foreman's beat |
| P4-04 | Press hall | Connection loss | Simultaneous presses timed by marks only |
| P4-05 | Furnace core | Combine | Light (Ch3) + rhythm + counterweights (Ch1) |
| P4-06 | Assembly line | Pressure | A 6+ step machine with the Foreman patrolling |
| P4-07 | Meltdown | Set piece | Parallel conveyor escape |

---

## Chapter 5 — *The Last Show*

| | |
|---|---|
| Place | A decaying theater merged with a carnival: backstage rigging, trapdoors, a carousel, a hall of mirrors, the main stage |
| Palette | Faded reds and golds, harsh white spotlights, dusty darkness |
| Keeper | **The Showkeeper**: a tall figure with a stretched, painted smile and many arms holding spotlights. **Senses: spotlights (sight inside beams) + sound.** Combines all earlier threat rules |
| New mechanics | Spotlights as moving sight cones, trapdoors, rigging and counterweights at scale, all earlier mechanics combined |
| Voice-loss zones | 3: **the hall of mirrors**, **under the stage**, and the final silent approach |
| Set piece | Two chases: the carousel escape, and the spotlight chase on stage |
| Shared vision | Vision 6 (story bible) |
| Ending | The halves meet on stage → merge → the reveal (story bible) |
| Secrets | 2 |

**Room plan:**

| ID | Room | Type | Notes |
|---|---|---|---|
| P5-01 | Ticket booth | Teach | Spotlight cones |
| P5-02 | Backstage rigging | Combine | Counterweights + rhythm |
| P5-03 | Carousel | Set piece 1 | Carousel escape |
| P5-04 | Hall of mirrors | Connection loss | Light + mirrors + marks |
| P5-05 | Under the stage | Connection loss + pressure | Trapdoors, water tank (Ch2) |
| P5-06 | Main stage | Set piece 2 | The spotlight chase, all mechanics |
| P5-07 | Finale | Story | The reunion: both players hold "reach" |

---

## Achievements

| Achievement | Condition |
|---|---|
| Two Halves | Finish the Prologue |
| Shh… | Finish Chapter 1 |
| Keep Your Head Above Water | Finish Chapter 2 |
| Afraid of the Dark | Finish Chapter 3 |
| Clocked Out | Finish Chapter 4 |
| Curtain Call | Finish the game |
| Whole Again | Find all 13 secret visions and see the extra ending |
| Hidden Visions I–V | Find all secret visions in a chapter (one achievement per chapter, Ch1–Ch5) |
| Without a Word | Finish any connection-loss room without placing a mark (hidden) |
| Light Sleeper | Finish Chapter 1 without being caught by the Hush |
| Both Sides Now | Finish any chapter once as each half |
