# Small Magic Mobile: design extract

Values are read from the game's code. "Not present" means the file has no such system.
Units are three.js world units. Ground is X/Z, Y is up.

## Spells

All seven share a 5 s cooldown. There is no mana cost. Holding a spell button charges it over 1.2 s, from power 1 to 2.5. Power multiplies speed, size and direct damage. Keyboard casts are always power 1.

| Key | Spell | Damage | Speed | Gravity | Life (s) | Scale | Colour | Cast animation |
|---|---|---|---|---|---|---|---|---|
| 1 | 🔥 Fireball | 34 | 26 | -2 | 2.2 | 1 | #ff5522 | thrust |
| 2 | ⚡ Lightning | 40 | 42 | 0 | 1.4 | 1 | #ffee55 | point |
| 3 | ❄️ Freeze | 9 per shard, 5 shards | 24 | -1 | 2 | 1 | #88ddff | spread |
| 4 | 💥 Explosion | 70 | 19 | -9 | 2.6 | 1.5 | #ff3322 | fist slam |
| 5 | 🛡️ Shield | 0 | 0 | 0 | 3.2 | 2.4 | #66ffcc | palm |
| 6 | ⭕ Magic Circle | 30 | 7 | 0 | 3 | 2 | #cc66ff | circle |
| 7 | ☄️ Sky Slam | 65 | 15 | -14 | 2.4 | 1.7 | #ffaa22 | overhead |

Effects:
- **Projectiles:** explode on a palace section, on the ground, or when life ends (40 sparks, 7 smoke puffs, a shock ring, camera shake if close).
- **Explosion, Sky Slam:** also hit other sections within 3.5 × power for half their base damage (not scaled by power).
- **Freeze:** a fan of five shards. No freezing effect.
- **Shield:** a dome that follows the wizard. It blocks nothing.
- **Magic Circle:** a slow tumbling ring fired forward.
- **Sky Slam:** a fast-falling meteor fired from the wizard, not from the sky.
- **Aim:** follows the camera. In third person it is limited to -0.3 to 0.7 radians.
- **Sound:** one generated tone per cast, 0.42 s. Start frequency (Hz): 220, 880, 660, 90, 440, 520, 140 in spell order. Lightning is a sawtooth, the rest sine.

## Palaces

Six palaces. Each has a main hall and two towers, each with 100 HP.

| # | Centre (x, z) | Rotation | Hall wall | Roof | Shutters |
|---|---|---|---|---|---|
| 1 | (0, -48) | 0° | #ffe2b0 | #c8422c | #2e7a6a |
| 2 | (47, -6) | 270° | #ffc8b0 | #3a62b0 | #8a2a3a |
| 3 | (30, 52) | 180° | #e8f0c0 | #8a3a9a | #2a5a9a |
| 4 | (-32, 48) | 180° | #c8e0f8 | #2e8a5a | #a85a20 |
| 5 | (-54, 4) | 90° | #f0d0f0 | #d06a20 | #4a7a2a |
| 6 | (62, -60) | 0° | #fff0c8 | #b03050 | #6a3a8a |

Towers use the next palace's wall colour.

| Section | Local position | Hit box (w × d × h) | Model size |
|---|---|---|---|
| Hall | centre | 10.2 × 7.4 × 11 | walls 10 × 7 × 7, gable roof rise 3.4, door, steps, balcony, chimneys, fences, vines |
| Towers | x ∓ 6.9 | 3.9 × 3.9 × 13.4 | radius 1.75, height 9.4, cone roof |

Destruction: collapses over 1.6 s with rubble (260-piece pool) and smoke, stays down 45 s, rebuilds over 2.5 s.

## Map

- **Terrain:** 256 × 256 (-128 to 128), 8 × 8 chunks of 32, 24 subdivisions each. The wizard is limited to ±92.
- **Shape:** noise hills, flattened near spawn, palaces, ponds and paths. Stepped cliffs rise around the edge from about 78 outwards.
- **Spawn:** (0, 6), facing -Z.

| Pond | Centre (x, z) | Base radius |
|---|---|---|
| 1 | (-24, 14) | 9 |
| 2 | (27, 22) | 8 |
| 3 | (22, -30) | 10 |
| 4 | (-36, -28) | 8 |

Water height -0.28. Irregular shores with rocks, lilies, flowers, reeds and mist.

**Paths**
- A round path of radius 9 at the centre.
- A spoke from (0, 0) to each palace front: (0, -38), (37, -6), (30, 42), (-32, 38), (-44, 4), (62, -50).
- A loop joining the fronts of palaces 1 to 5. Palace 6 has only its spoke.

**Objects** (fixed seed 7 for placement; mana orbs move as you collect them)
- Up to 80 trees in three shapes (leaf colours #4f9e2c, #78b62e, #e09a2a)
- Lamps every 17 along paths
- Up to 22 floating crystals
- Up to 10 benches at radius 11.6
- Boulders, pebbles, grass (up to 620 per chunk), flowers, mushrooms, bushes, ferns
- 12 birds, 13 clouds, 90 fireflies at night

**Day cycle:** 300 s, starting at 0.4 (golden afternoon). Stages: day, sunset, dusk, night, sunrise.

## Enemies

Not present.

## Wizard stats

| Stat | Value |
|---|---|
| Health / mana | Not present |
| Walk / run speed | 7 / 11 (run when input is above 92%; dead zone 12%) |
| Jump | Double jump: 8.5, then 7.5. Gravity 20 |
| Collision radius | 0.55 |
| Model height | 2.6 |
| Name | "Anwar" by default, editable (14 characters) |

## Progression

- **Mana orbs:** 30 in the world. Collecting one resets all cooldowns, adds 1 to a counter and moves the orb elsewhere.
- **Level:** the profile shows a fixed "Level 1".
- No XP, unlocks or win condition.

## Save system

Browser `localStorage`, JSON values:

| Key | Holds |
|---|---|
| `mw_name` | Player name |
| `mw_view` | "tp" or "fp" |
| `mw_sens` | Sensitivity, 2 to 12 (default 5) |
| `mw_sound` | Sound on or off |
| `magicFriends` | Up to 30 friend names (local list only, no online features) |

Orb count, time of day, staff/hand choice and palace damage are not saved.

## Controls

| Action | Touch | Keyboard / mouse |
|---|---|---|
| Move | Left joystick | WASD or arrows, Shift to run |
| Look | Drag on the right 55% of the screen | Mouse drag |
| Jump | ⬆ | Space |
| Cast | Press and release a spell button | 1-7; Q or E for the selected spell; click |
| Staff / hand | 🪄 / ✋ (changes the first-person item only) | buttons |
| Close panels | Close | Esc |

The player must choose First Person or Third Person before the first Play. Top buttons: settings, friends, profile. The minimap covers a radius of 60.

## Models used

| Model | Source | Details |
|---|---|---|
| Mage | Embedded in the HTML (`<script id="mageGLB">`), no filename | GLB 2.0, about 1.5 MB, 5,480 triangles, no textures; root node `animal-human-mage`; clips `Idle`, `Walk`, `Run`; includes `magic-wand` with `crystal` |

Spell poses and the jump pose are done in code on the arm and spine bones. A code-built wizard is the fallback if the model fails to load. Everything else (first-person staff and glove, world, textures) is generated in code.

Libraries: three.js r128 and `GLTFLoader` 0.128.0.

## Graphics settings

Starts at level 1.

| Level | Max pixel ratio | Shadow refresh (frames) | Particles | Trail sparks | Grass | Leaves |
|---|---|---|---|---|---|---|
| 0 | 1.5 | 1 | 100% | 3 | 100% | 100% |
| 1 | 1.25 | 2 | 100% | 2 | 85% | 90% |
| 2 | 1 | 2 | 70% | 2 | 70% | 70% |
| 3 | 0.85 | 3 | 50% | 1 | 50% | 50% |
| 4 | 0.7 | 6 | 35% | 1 | 35% | 35% |

- Auto quality in the fixed file: lowers after 2 s under 52 FPS; raises after 10 s at 58 FPS or more.
- ACES filmic tone mapping, exposure 1.12; 1024 soft shadow map; no antialiasing; vignette; saturation 1.08 at levels 0 to 2.
- Fog 40 to 165. Camera field of view 68°, far plane 700.
- Distance limits: chunks 175, grass 42, pebbles 46, flowers and mushrooms 50, ferns 52, bushes 66, tree impostors beyond about 56 to 62.
