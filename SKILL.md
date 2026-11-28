---
name: artisticanything
description: Next-generation game art direction and visual engineering framework to elevate any 2D, 2.5D, or 3D game to top-tier modern aesthetic quality using physical simulation, cinematic lighting, coherent VFX grammar, multi-scale detail, and procedural shader craft. Use when the user asks for artisticanything, wants to upgrade game graphics from childish or generic programmer art to breathtaking realistic or high-craft stylized visuals, design large-scale environmental VFX (fluid simulation, destruction, shockwaves, lighting, volumetrics, interactive foliage, dioramas), establish cohesive art direction, silhouettes, colorimetry (ACES/AgX), tactile game feel, or eliminate visual clutter and mismatched effects across HTML5 Canvas, WebGL/WebGPU, or 3D engines (artisticanything, nang tam tham my game, lam dep moi thu, do hoa the he moi, hieu ung chan thuc quy mo lon, thiet ke tham my game dinh cao).
---
# ArtisticAnything

## Summary

Elevate any game from flat, childish, or fragmented programmer art into top-tier next-generation visual artistry. Great modern game aesthetics are not random particle spam or bright neon clutter: they are the disciplined fusion of physical light transport, real-time environmental simulation, unmistakable silhouette grammar, multi-scale surface detail, and cohesive diegetic UI. This skill enforces an art-directed, physics-grounded rendering pipeline that works seamlessly across zero-dependency HTML5 Canvas, WebGL2/WebGPU, and modern 3D engines while eliminating visual conflicts, redundancy, and stylistic debt.

## When to Use

- The user wants to apply `artisticanything` or elevate a game's visual quality to modern AAA or prestige-indie aesthetic standards.
- The user flags current visuals as childish, flat, noisy, cluttered, or suffering from mismatched effects that break gameplay clarity.
- The user wants large-scale, intricate, physically reactive visuals: real-time fluid/smoke/fire advection, environmental fracture and destruction, volumetric lighting, interactive foliage, dynamic shadows, or tactile diorama/stylized rendering.
- The user wants to design a unified art bible, lighting rig, colorimetry pipeline, procedural material system, custom vector/pixel iconography, or diegetic HUD for a new or existing game.

## Core Principles

1. **Lighting and Value Hierarchy First**: Every scene must read clearly in pure grayscale before color is added. Enforce strict tonal separation across Background (low contrast, atmospheric fog), Midground/Arena (medium value, rich micro-texture), and Foreground/Actors (high silhouette contrast, focused specular/rim highlights).
2. **Physical Grounding Over Floating Graphics**: Nothing floats in a void. Every entity must cast grounded contact shadows/ambient occlusion, receive bounce light from its environment, and leave physical aftermath (scorch marks, dust wakes, fluid turbulence, cracked terrain, bent grass).
3. **Coherence Beats Clutter**: Every skill, particle, shader, and UI element must obey one unified physical grammar, palette temperature, and scale law. Delete conflicting or overlapping effects rather than stacking more glow on top of muddy visuals.
4. **Multi-Scale Contrast (Macro Majesty + Micro Precision)**: Pair monumental architectural scale, sweeping atmospheric depth, and expansive environmental vistas with crisp sub-pixel/micro-surface detail, tactile weathering, and intentional negative space (areas of visual rest).
5. **Mathematical Craft Over Bloated Assets**: Replace verbose, duplicated drawing loops and crude text/emoji placeholders with compact procedural shaders, signed distance fields (SDFs), parametric vector silhouettes, shared material/palette matrices, and GPU-driven simulation kernels.

## Steps

### Phase 1: Aesthetic Forensics and Visual Debt Audit

Before writing rendering code or adding effects, audit the scene and eliminate root aesthetic flaws:

1. **Diagnose visual immaturity and debt**:

   - Identify childish defaults: uncalibrated 100% saturation primaries, raw linear gradients, floating circles/rectangles with no contact shadows, emoji/text placeholders, and uniform noise without scale hierarchy.
   - Detect effect collisions and contradictions: skills whose glow blinds silhouettes, competing particle palettes, mismatched art resolutions (mixels), or independent draw routines that overwrite each other's blend modes.

2. **Lock the Target Aesthetic Pillar**:

   - Read `references/art-direction-and-coherence-spec.md` and select one clear visual pillar (Photorealistic Dark-Fantasy/Sci-Fi, Painterly Stylized Film, Tactile Miniature/Papercraft Diorama, High-Craft Neo-Vector Silhouette, or Dynamic-Lit HD-2D Pixel Craft). Never mix incompatible pillars inside the same world.
   - Define a compact **Master Visual Genome**: a single structured parameter/weight table encoding key-light angle, atmospheric scatter tint, 60-30-10 tonal palette (60% dominant moody/neutral base, 30% structural secondary, 10% high-energy emissive focal accent), material roughness curve, and camera projection rules.

### Phase 2: Cinema Lighting, Colorimetry, and Depth Architecture

Read `references/visual-physics-and-shader-playbook.md` for concrete Canvas, WebGL2, and WebGPU shader equations and implementations.

1. **Build a physically plausible light rig**:

   - Establish a directional Key Light (warm or cold dominant source), Hemisphere Sky/Ground Fill (subtle opposing temperature), and Silhouette Rim Light to separate characters and bosses cleanly from complex backgrounds.
   - Ground every actor and prop with soft directional shadows plus a tight dark Contact Ambient Occlusion anchor directly underneath.

2. **Construct multi-layer atmospheric depth**:

   - Separate the world into depth planes with exponential distance fog / Rayleigh-Mie aerial perspective so distant monoliths shift toward horizon sky luminance and lose high-frequency contrast.
   - Add subtle parallax, volumetric god-ray shafts, drifting ambient motes, and directional depth-of-field cues to sell massive world scale.

3. **Apply filmic tone mapping and disciplined post-processing**:

   - Render high-energy lighting and emissives in linear HDR space (or clamped high-dynamic buffers) and compress to display sRGB using **ACES Filmic** or **AgX** tone mapping so bright impacts shift naturally toward warm incandescent white instead of clipping into harsh flat neon.
   - Apply physically thresholded dual-Kawase bloom strictly to true energy peaks, paired with subtle edge vignette and kinetic-only chromatic aberration or heat-haze distortion.

### Phase 3: Living World Physics and Coherent Skill VFX

Transform static arenas and generic particles into tactile, reactive worlds:

1. **Upgrade VFX from static sprites to physical simulations**:

   - Drive magic, plasma, fire, mist, and impact wakes through lightweight **2D/3D Eulerian fluid advection with vorticity confinement** or curl-noise velocity fields so trails swirl, dissipate, and interact with movement organically.
   - Drive heavy impacts and environmental skills through **real-time Voronoi/SDF fracture, shockwave displacement, persistent craters, flying debris, and shock-bent foliage/tall grass** so combat visibly transforms the battlefield.

2. **Enforce the 4-Beat Kinetic Feel and Silhouette Grammar**:

   - Choreograph every action and boss ability across four readable beats: **Anticipation** (telegraphed gather/silhouette shift + negative-space tension), **Impact** (micro hitstop 30-70ms, crisp flash frame, directional shockwave, damped spring camera impulse), **Follow-Through** (cloth/ribbon/fluid inertia), and **Aftermath** (lingering smoke, embers, scorch decals, settling dust).
   - Give every skill a distinct geometric silhouette and physical behavior (e.g., razor-clean vector arcs, crystalline shards, dense fluid vortexes, tectonic fissures) so players identify abilities instantaneously without UI labels.

3. **Synthesize rich micro-surfaces cleanly**:

   - Inject procedural micro-normal grain, edge wear, metallic Fresnel reflections, subsurface scattering approximations, or crisp multi-layered origami/papercraft bevels directly in shaders or pre-baked offscreen material atlases.
   - Keep visual math compact: store per-material and per-skill parameters inside unified data tables/matrices rather than copy-pasted imperative drawing code.

### Phase 4: High-Craft Diegetic UI and Unified Visual Architecture

1. **Eliminate visual friction in the HUD**:

   - Replace raw text labels and system emojis with crisp procedural vector paths or custom pixel-rendered iconography that inherits the game's exact stroke weight, lighting, and palette.
   - Anchor status feedback diegetically in the world whenever possible (charge auras, weapon glow, cracked armor, subtle ground telegraph rings).
   - Maintain responsive elegance: preserve full structured controls on desktop viewports while collapsing controls on compact mobile screens into minimal, translucent, centered icons so the artwork owns the viewport.

2. **Consolidate the rendering pipeline**:

   - Execute rendering through one deterministic pass order: `Background/Sky -> Atmospheric Far Layer -> Terrain & Persistent Decals -> Ground Shadows/AO -> Interactive Foliage & Entities (Depth-Sorted) -> Physical Fluid/Destruction & Coherent VFX -> Volumetric Lighting & Tone-Mapped Post -> Crisp Diegetic HUD`.
   - Ensure visual fidelity coexists with locked 60+ FPS performance via offscreen static layer caching, instanced GPU draws, half-res fluid/bloom buffers, and adaptive quality scaling.

## Verification Criteria

Confirm all five aesthetic gates before finishing any visual design or refactor:

1. **The Squint / Grayscale Test**: Desaturating the frame into grayscale still preserves instant readability of the player, enemies, hazards, and navigable terrain through luminance contrast alone.
2. **The Freeze-Frame Silhouette Test**: Pausing at any random combat frame yields a strong, iconic, poster-worthy composition where silhouettes and skill trajectories read cleanly without visual mud.
3. **Physical Grounding and World Reactivity**: Every entity sits firmly on its surface via contact shadows/AO, and player actions visibly disturb the environment (fluid wakes, debris, grass bend, scorch marks, lighting bounce).
4. **Zero Aesthetic Debt**: Zero emoji/placeholder UI, zero mixels (inconsistent pixel density), zero blinding uncalibrated neon clipping, and zero conflicting or broken skill effects.
5. **Coherent Palette and Sustained Smoothness**: At least 85% of the frame breathes in disciplined base/secondary tones so the 10% focal accents command attention, running smoothly at target frame rate with clean, compact, non-redundant code.

## Gotchas

- **Glow and Bloom Inflation**: Cranking additive bloom on every particle turns combat into an unreadable white blob. Restrict bloom to pixels strictly above an energy threshold (`luminance > 1.0`) and reserve max emissive intensity for brief peak impact frames.
- **Over-Detailing Everything (Zero Visual Rest)**: Packing high-frequency texture noise across the entire background destroys figure-ground separation and looks amateurish. Keep backgrounds broader, lower-contrast, and atmospherically softened so foreground micro-detail pops.
- **Linear-Space Color Mud**: Blending lights or fog directly in gamma-encoded sRGB creates dark muddy fringes around bright colors. Convert inputs to linear space for lighting/blending and apply ACES/AgX tone mapping + sRGB encoding at the final output pass.
- **Disjointed "Tech Demo" Effects**: Bolting a gorgeous fluid sim or fracture shader onto a game without matching its palette, lighting direction, and scale makes the effect look pasted on and breaks immersion. Bind every simulation buffer directly to the scene's Master Visual Genome.
- **Uncalibrated Screen Shake and Hitstop**: Violent random camera shake or overly long freezes feel broken instead of weighty. Use directional damped-spring camera impulses aligned to the impact vector and keep hitstop crisp (2-4 frames for light strikes, 4-6 frames for heavy finishers).
