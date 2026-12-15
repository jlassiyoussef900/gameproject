# Art & Audio Direction

> Goal: an **original** look in the spirit of dark, whimsical, miniature-scale horror. It should be unsettling but beautiful, never gory.

## Originality guardrails

We take our cues from a **genre mood** (miniature dioramas, oversized worlds, muted palettes and warm practical lights), **not from any specific game**.

- Do **not** reproduce or closely imitate characters, creature designs, locations, costumes, logos, UI or music from existing games (for example Little Nightmares, Inside, Limbo, Unravel, It Takes Two).
- Avoid signature elements of those games. Examples: a small child in a bright raincoat as the hero, a giant ship as the setting, long-armed blind caretakers, or the specific chef, guest or teacher monsters. Our characters, silhouettes and threats must be clearly our own.
- Use reference boards for **mood, materials, lighting and real-world photography** (old buildings, dollhouses, stop-motion film craft, museum dioramas). Don't use screenshots of other games as references for assets.
- Every new character or threat gets a short "why it's ours" note in its concept doc.

## Visual pillars

1. **Diorama / dollhouse cutaway.** Rooms are seen in cross-section, like a model behind glass. A clear foreground frame, a mid-ground play plane and a deep background.
2. **Scale contrast.** The players are tiny. Furniture, doors and inhabitants are huge. Everything is about 8–15× human scale relative to the characters.
3. **Light tells the story.** Darkness is the default. Warm practical lights (bulbs, candles, lanterns) draw the eye to the path. Cold light means danger.
4. **Handmade texture.** It should feel like stop-motion: fabric, clay, worn wood, peeling paint, rust and dust. Slightly exaggerated proportions.
5. **Readability first.** Despite the darkness, interactables and the play plane always read clearly (rim light, subtle highlights).

## Palette

- Base: desaturated browns, greys and deep teal shadows.
- Accents: warm amber (safety, the path, player light) and sickly greens or cold blues (danger, threats).
- **Each character has one small signature accent color** (TBD), never a full-body bright color.
- Each chapter shifts the palette slightly (for example Waterworks → teal and green, Machinery → rust and orange).

## Characters

- Small, simple, iconic silhouettes that are readable at small size in dark scenes. Each player must be recognizable by silhouette alone.
- Faces mostly hidden or minimal, so animation and posture carry the emotion.
- Asymmetric traits are visible: the Light character carries its light, the Weight character is bulkier (see [GAME_DESIGN.md § 4](GAME_DESIGN.md#4-players-and-characters)).
- Threats are grotesque in proportion but not gory. Their senses (big ears, covered eyes, a light-hating posture) tell players how they hunt.

## Technical art (Godot)

| Topic | Guideline |
|---|---|
| Renderer | Forward+ |
| Lighting | Baked lightmaps (LightmapGI) for static rooms, plus a few dynamic lights for characters, threats and puzzles. Volumetric fog for atmosphere |
| Post-processing | Tonemap (Filmic or AgX), subtle vignette, film grain, light bloom on practical lights, depth of field on the foreground frame |
| Shaders | Stylized shaders: dust, water, cloth wobble. Keep them in `game/art/shaders/` |
| Models | Made in Blender, exported as **glTF 2.0 (.glb)**. 1 unit = 1 m at *character scale* (character height ≈ 1 m) |
| Textures | PBR (albedo, normal, ORM). Hero props up to 2048 px, the rest 1024 px or lower. Hand-painted overlays welcome |
| Performance target | 60 fps at 1080p on a GTX 1060 / RX 580-class GPU and on Steam Deck (at reduced settings) |

## Animation

- Characters: weighty, slightly clumsy, expressive idle animations (breathing, looking around in fear).
- Threats: slow, heavy motion with clear "tells" before they act (anticipation frames).
- Use Godot's AnimationTree with a state machine for characters. Root motion only where needed.

## Audio direction

- **Mostly silence and ambience:** creaking, dripping, distant machinery. Music only for set pieces and emotional beats.
- **Sound is gameplay:** threats react to noise, and players read the world by ear. Mix important cues clearly above ambience and give them visual indicators for accessibility.
- Each player's actions on the other side of a wall must be **audible as muffled sounds** (cause → effect feedback).
- Tools: Godot audio buses (Master / Music / SFX / Ambience / UI), with reverb zones per room. Sound sources: our own recordings, Foley and licensed libraries with licenses tracked in `game/audio/LICENSES.md`.

## Concept pipeline

1. Mood board (real-world references) → 2. silhouettes → 3. color keys → 4. blockout in Godot (grey boxes) → 5. final model → 6. lighting pass.
Concept docs live in `docs/art/`. Source files (`.blend`, `.kra`, `.psd`) live in `art-source/` (Git LFS).
