# Art & Audio Direction

> Goal: an **original stop-motion miniature look**: dark, tender and unsettling, never gory. Each chapter is a different place but clearly part of the same dream.

## Originality guardrails

We take our cues from a **genre mood** (miniature dioramas, oversized worlds, muted palettes, warm practical light, stop-motion craft), **not from any specific game**.

- Do **not** reproduce or closely imitate characters, creature designs, locations, costumes, logos, UI or music from existing games (for example Little Nightmares, Inside, Limbo, Unravel, It Takes Two).
- Avoid their signature elements. Examples: a child in a bright raincoat as the hero, a giant ship setting, long-armed blind caretakers, specific chef, guest or teacher monsters. Our halves and keepers must be clearly our own.
- Reference boards use **real-world photography, stop-motion film craft, miniatures, museum dioramas and architecture**. Never use screenshots of other games as asset references.
- Every character or keeper concept gets a short "why it's ours" note.

## Visual pillars

1. **Stop-motion miniature.** Everything looks hand-built at a tiny scale: clay, felt, wood, wire, cracked paint, dust. Slightly imperfect shapes. Animation may use a subtle "on twos" stepped feel for keepers.
2. **Diorama cutaway.** Rooms are seen in cross-section: a foreground frame (often blurred), a mid-ground play plane and a deep background.
3. **Scale contrast.** The halves are tiny (about 1 m in engine units). Furniture, machines and keepers are 8–15× bigger.
4. **Light tells the story.** Darkness is the default. Warm light = safety and path, cold or harsh light = danger. Light's own glow is often the main light in a scene.
5. **Readability first.** Interactables and the play plane always read clearly (rim light, subtle highlight), even in the darkest chapter.

## Characters

### Light, the wisp-child
- A tiny, pale, **semi-translucent child figure that glows from within**. A soft warm-white core with a faint cool edge.
- The glow brightens and dims with state: calm, afraid, in water (flickering, dimming), flaring (a bright burst with a bloom ring).
- A simple silhouette: a big head, a small body, a slightly wispy trailing edge at the feet and hair. No detailed face: two soft darker eye spots.
- Moves lightly and fluidly, with small floaty jumps.

### Weight, the clay-child
- A tiny, **solid child figure of clay or stone**: grey-brown, with **cracks**, thumbprint marks and a rough texture. **Two small glinting eyes** that catch light in the dark.
- A heavier build, short legs, a sturdy stance. Small pebbles crumble when it lands hard or stomps.
- Moves heavily and deliberately: a weighty landing, slow starts, strong pushes. Trembles in darkness.

**Shared:** the halves are the same height and have mirrored silhouettes. When placed side by side they look like two halves of one child. Each must be recognizable by silhouette alone.

### Keepers (one per chapter)
Grotesque in proportion, unsettling, **not gory**. Their bodies advertise their sense, so players can read the rules.

| Keeper | Look | Sense made visible |
|---|---|---|
| **The Hush** (Ch1) | Towering, thin, a long knitted shawl, felt slippers, a face hidden in shadow | Enormous ear-trumpet ears that turn toward sounds |
| **The Wader** (Ch2) | Long-limbed, half submerged, waterlogged clothing, a face never fully seen | Long fingers trailing in the water, ripples that react to movement |
| **The Lampless** (Ch3) | Large, pale, hunched, with glassy, lens-like eyes | Its lenses swivel toward any light and glint when they find it |
| **The Foreman** (Ch4) | Massive and stooped, an endless work coat, a huge clock or bell on its back | Moves strictly on the machine beat, and its bell ticks |
| **The Showkeeper** (Ch5) | Tall, a stretched painted smile, many arms each holding a spotlight | Spotlight beams = its sight, it also turns to sound |

## Palette

- Base: desaturated browns, greys and deep teal shadows.
- Safety and path: warm amber. Danger: cold blue, sickly green, or harsh white (Ch5 spotlights).
- Light's glow (warm white) and Weight's eye glint (pale gold) are the signature accents.

| Chapter | Palette |
|---|---|
| 0–1 Hushed House | Amber, brown, faded green wallpaper |
| 2 Drowned Town | Teal, grey-green, sickly yellow lamps |
| 3 Lightless Deep | Near black, cold blue crystals, Light's warm glow |
| 4 Grinding Works | Rust, furnace orange, dark steel |
| 5 Last Show | Faded red and gold, harsh white spotlights |
| Visions | Warm, washed out, soft focus, like old home video |
| Finale | From darkness → the merged glow → soft, warm morning light (details in the story bible) |

## Visions (look)

Shared visions and secret visions are shown full screen, from a first-person point of view: soft focus, warm and washed-out colors, slight film grain, real-world proportions (not miniature). They should feel like a memory surfacing. **Never show a full face in a vision.**

## UI

- Minimal, wordless where possible. Diegetic signals first (glow meter = Light's brightness, not a HUD bar).
- Marks: 4 soft glowing hand-drawn symbols (circle, hand, arrow, jagged), each a different shape as well as color.
- The voice indicator is a soft pulse at the screen edge. The voice-loss cue is a desaturated vignette plus a quiet icon.
- Menus use a hand-made look (paper, thread, chalk). The font must support all future Steam languages (use a Noto-family fallback).

## Technical art (Godot)

| Topic | Guideline |
|---|---|
| Renderer | Forward+ |
| Lighting | LightmapGI baked for static rooms plus dynamic lights for the halves, keepers, puzzles and Light's glow. Volumetric fog everywhere |
| Post-processing | AgX/Filmic tonemap, tilt-shift-style depth of field (miniature look), subtle vignette, film grain, bloom on practical lights and Light's glow |
| Shaders | Light's translucent glow, clay crack and wear, water, dust, cloth wobble. Kept in `game/art/shaders/` |
| Models | Blender → glTF 2.0 (`.glb`). The character is about 1 m tall in engine units |
| Textures | PBR (albedo, normal, ORM). Hero assets up to 2048 px, the rest 1024 px or lower. Visible handmade texture detail (fingerprints, fabric weave) |
| Performance | 60 fps at 1080p on a GTX 1060 / RX 580 class GPU, and on Steam Deck (reduced settings) |

## Animation

- **Halves:** expressive idles (Light flickers nervously, Weight breathes heavily), reactions to the partner's voice (a small head tilt when spoken to), and fear poses near keepers.
- **Keepers:** slow and heavy, with clear anticipation "tells" before a grab. Optional stepped stop-motion timing.
- AnimationTree state machines. Root motion only where needed.

## Audio direction

- **Mostly ambience and silence:** creaks, drips, rain, machinery, crowd murmurs, all distorted and dreamlike.
- **Music: minimal ambient + one lullaby theme.** The lullaby is the game's musical heart (its meaning is in the story bible):
  - It appears faintly in every chapter, distorted to match the place (muffled underwater, out of tune on a music box, swallowed by machine noise, as a carnival organ).
  - It is **never heard clean** until the final scene.
  - Set pieces get tense ambient scores built from the lullaby's motifs.
- **Hidden story sounds** in the ambience (list in the story bible).
- **Sound is gameplay:** keepers react to noise. Cross-wall cause → effect must be audible as muffled sounds. Every important cue has a visual indicator.
- **Spirit voice sound:** the partner's voice is soft, close and clear, with a short airy reverb, a gentle echo tail that fades away, a slight high shimmer and a subtle low cut. It should sound like a thought inside your head, never robotic. Spec in [ARCHITECTURE.md § Spirit voice](ARCHITECTURE.md#spirit-voice-system).
- Audio buses: Master / Music / SFX / Ambience / Voice / UI, with per-room reverb zones.

## Asset sourcing policy

Art and audio come from **asset packs, AI tools and our own work** (both team members code and design; there is no dedicated artist).

1. **Every external or AI asset is logged** in [ASSET_LOG.md](ASSET_LOG.md): file path, source, author, license, date, and whether AI was used (which tool).
2. Only use licenses that allow **commercial use and modification** (CC0, CC-BY with credit, paid licenses allowing games). No "personal use only" or unclear licenses.
3. **AI-generated content is allowed** but must be disclosed on the Steam store page (Steam's AI content disclosure). Never prompt AI tools with other games' names, characters or art. Never use AI to copy a specific living artist's style.
4. **Hero assets** (the two halves, the 5 keepers, key vision images) get a **human polish pass** (cleanup, retopology, texture edits) so they are consistent and ours.
5. Asset packs are restyled to match the stop-motion look (materials, texture overlays, lighting) so the game never looks like a mix of different packs.
6. Credits for CC-BY assets go in the game credits and `game/CREDITS.md`.

## Concept pipeline

1. Mood board (real-world references) → 2. silhouettes → 3. color keys → 4. grey-box blockout in Godot → 5. final model (pack, AI or self-made, then restyle) → 6. lighting pass → 7. log in `ASSET_LOG.md`.
Concept docs: `docs/art/`. Source files (`.blend`, `.kra`, `.psd`): `art-source/` (Git LFS).
