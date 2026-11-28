# Art Direction, Visual Grammar, and Coherence Specification

Blueprint for organizing art direction, eliminating childish or conflicting visual debt, and maintaining top-tier aesthetic discipline across entire game worlds.

## 1. The 5 Next-Gen Aesthetic Pillars

Choose ONE dominant pillar per game and enforce its rules everywhere (world, actors, VFX, lighting, HUD):

| Aesthetic Pillar | Core Visual DNA | Lighting & Material Signature | Ideal Genre Fit |
| :--- | :--- | :--- | :--- |
| **1. Atmospheric Realism / Dark-Epic** | Monumental scale, weathered stone/metal, restrained desaturated world with scorching focal energy | Strong directional key light, deep volumetric fog, PBR Fresnel, ACES incandescent embers, real-time fluid smoke & fracture debris | Action RPG, Boss-Rush, Tactical Sci-Fi, Open-World |
| **2. Painterly Stylized Film** | Hand-crafted brushstroke value grouping, sculpted silhouettes, rich bounce-color harmony (Arcane / Ghibli feel) | Split warm/cool shadow hues, soft subsurface foliage glow, stylized painterly fluid ribbons, subtle canvas/oil micro-grain | Adventure, Narrative Action, Stylized Fantasy |
| **3. Tactile Miniature / Papercraft Diorama** | Physical craft tangibility: folded edges, bevel thickness, tilt-shift depth, crisp contact shadows | Studio softbox key + warm rim, subtle paper-fiber micro-normal, crisp layered depth planes, miniature dust motes | Strategy, Exploration, Puzzle-World, Cozy/Mythic Sim |
| **4. High-Craft Neo-Vector Silhouette** | Razor-clean geometric silhouettes, bold negative space, kinetic linework, high-contrast elegance | Dramatic rim lighting, clean gradient atmospheres, mathematically pure trails, surgical impact flash frames | Fast-Paced Action, Bullet-Heaven, Boss-Rush, Rhythm |
| **5. Dynamic-Lit HD-2D Pixel Craft** | Crisp low-res pixel art locked to one texel density, elevated by modern high-res lighting and physics | Per-pixel normal maps, dynamic real-time shadows, tilt-shift DOF, native-res volumetric light shafts & water reflections | Retro-Modern RPG, Metroidvania, Tactics, Sandbox |

## 2. The Master Visual Genome (Unified Parameter Architecture)

Never scatter hardcoded hex colors, random particle sizes, or conflicting alpha rules across dozens of files or functions. Centralize aesthetic identity into one compact data table/matrix (`VISUAL_GENOME`) inherited by terrain, actors, shaders, VFX, and UI:

- **Luminance Bands (0.0 - 1.0)**:
  - `farSkyBg`: `0.08 - 0.25` (or `0.65 - 0.85` for bright daylight worlds), low local contrast.
  - `playableArena`: `0.18 - 0.40` (dark) / `0.45 - 0.65` (day), medium detail, clear walkable value separation.
  - `actorsAndBosses`: High local contrast (`0.10` deep core shadows vs `0.85+` specular/rim highlights) so silhouettes read instantly.
  - `emissiveAccents`: Strictly capped to `<10%` screen coverage; HDR peaks `1.5 - 4.0` before ACES tone mapping.
- **Shared Material & Skill Matrix**: Store each faction/element's primary hue, secondary temperature shift, fluid vorticity, fracture shard style, sound/camera impulse profile, and trail taper inside one compact lookup matrix so adding 100+ bosses or skills produces rich, mathematically coherent variations with zero visual contradictions.

## 3. Combat & Skill VFX Grammar (Readability + Awe)

Great modern VFX feel massive and intricate without ever obscuring gameplay:

1. **The 4-Beat Lifecycle**:
   - **Beat 1 - Anticipation (15-25% duration)**: Energy draws inward; ground telegraph shows sharp outer boundary with clean translucent fill; silhouette contracts/coils.
   - **Beat 2 - Peak Impact (10-15% duration)**: 1-2 frame crisp contrast spike (optional brief inverted/desaturated flash on ultimate finishers), 30-70ms hitstop, expanding geometric shockwave, velocity injection into fluid/debris/foliage buffers.
   - **Beat 3 - Active Energy (30-40% duration)**: Dense, structured core surrounded by delicate high-frequency micro-sparks/arcs (never uniform blurry circles).
   - **Beat 4 - Physical Aftermath (30-40%)**: Lingering backlit smoke curling via fluid vorticity, cooling embers drifting upward, persistent scorch marks or fractured ground decals fading over 5-15 seconds.
2. **Silhouette-First Skill Differentiation**:
   - Distinguish skills by **shape language and physics**, not just color swaps:
     - *Kinetic / Slash*: Razor-sharp curved crescent ribbon + directional spark spray + clean air distortion.
     - *Tectonic / Heavy*: Radial fractured ground shards + rising dust curtain + heavy downward camera thump.
     - *Arcane / Fluid*: Swirling vorticity vortex + orbiting micro-glyph rings + refractive halo.
     - *Lightning / Precision*: Recursive midpoint-displaced jagged core + brief sharp shadow cast across terrain.
3. **Effect Priority & Collision Prevention**:
   - Assign every VFX a visual tier (`Ambient = 0`, `Basic = 1`, `Major Skill = 2`, `Ultimate / Boss Phase = 3`).
   - When a Tier-3 event fires, automatically attenuate Tier-0/1 brightness and density for 0.5-1.5s so the focal spectacle commands the screen cleanly instead of clashing with background noise.

## 4. Anti-Slop Checklist (Eliminating Childish Aesthetics and Visual Debt)

Audit and eliminate every item on this list:

- **Ban Raw Emojis and System Fonts in Game Art**: Replace emoji icons and default browser text buttons with clean, mathematically drawn vector paths or pixel-crafted icons inheriting the Master Visual Genome.
- **Ban Uncalibrated Rainbow Soup**: Never let every enemy, skill, and loot drop scream in unrelated 100%-saturation hues. Anchor the world in an analogous or split-complementary palette with deliberate temperature tension.
- **Ban Floating Unlit Shapes**: Every character, prop, tree, and rock requires grounded contact AO, directional lighting aligned to the global Key Light, and subtle environmental reflection/rim light.
- **Ban Static Dead Arenas**: Even when idle, the world should breathe softly (slow cloud shadows drifting across terrain, subtle wind ripples in grass/water, ambient dust motes catching light beams, gentle breathing animations on idle stances).
- **Ban Cluttered Desktop/Mobile HUD Overlays**:
  - Desktop: Clean, minimal, structured panels with subtle translucent glass/etched framing aligned strictly to screen edges so the center 75%+ remains pure unobstructed art.
  - Small / Mobile Screens: Collapse panels automatically into compact, translucent, centered minimal icon toggles so the live game canvas stays crisp and unobstructed.

## 5. Self-Audit Visual Quality Gates

Run these five checks mentally (or via frame inspection) after every rendering iteration:

1. **Grayscale Readability Check**: Convert the scene to luminance only. Can you identify the player, active threats, incoming hitboxes, and walls in under 200 ms?
2. **Scale Contrast Check**: Does the frame juxtapose at least three scales (massive architecture/sky backdrop, mid-scale characters/props, fine micro-sparks/surface grain/foliage blades)?
3. **Negative Space Ratio**: Does at least 30-40% of the frame act as calm visual breathing room (sky, mist, clean floor planes, deep shadow) so high-detail focal zones feel deliberate and luxurious?
4. **Physics Continuity Check**: Do explosions kick up floor-matched dust/debris? Do glowing spells illuminate nearby ground and walls? Do fast dashes leave fluid/wind wakes?
5. **Cohesion & Frame Budget Check**: Does every rendered pass share one unified coordinate/lighting/palette architecture with zero duplicate shader math, maintaining smooth 60+ FPS on target hardware?
