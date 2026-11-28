---
name: artisticanything
description: Silicon-native next-generation game art direction and visual engineering framework that surpasses standard WebGPU and legacy shader pipelines when a GPU is available—and sustains cinema-grade ACES lighting, volumetric depth, and physical VFX even on pure CPU (no-GPU) hardware. Use when the user asks for artisticanything, wants ultra-fast ultra-artistic game graphics beyond WebGPU/traditional shaders, needs native CUDA PTX/Vulkan RT+Tensor Core rendering, WebGPU compute visibility buffers, bare-metal AVX2/WASM SIMD128 CPU cinema rendering, ReSTIR GI, Multigrid BFECC fluid simulation, Voronoi destruction, ACES/AgX colorimetry, or cohesive Master Visual Genome art direction (artisticanything, nang tam tham my game, lam dep moi thu, do hoa the he moi, vuot troi webgpu, sieu toc sieu art).
---
# ArtisticAnything (Silicon-Native & Beyond-Shader Edition)

## Summary

Elevate any 2D, 2.5D, or 3D game into top-tier cinema-grade visual artistry at raw silicon speed. Combining disciplined next-gen art direction with bare-metal systems engineering (`SpeedUpAnything` DNA), this framework surpasses conventional WebGPU/WebGL and legacy multi-pass shader engines when hardware GPUs are present—while executing an ultra-fast SIMD fixed-point analytical renderer so even GPU-less (CPU-only) environments run rich ACES lighting, volumetric fog, normal-mapped micro-surfaces, and physical VFX at locked 60+ FPS.

## When to Use

- The user wants to apply `artisticanything` or push game graphics far beyond standard WebGPU, Three.js, or legacy multi-pass shader limits.
- The user needs an adaptive rendering architecture that exploits raw native GPU primitives (CUDA PTX, Vulkan/DX12/Metal RT & Tensor Cores) when available, zero-overhead WebGPU compute pipelines in browsers, and bare-metal AVX2/WASM SIMD128 rendering when no GPU is available.
- The user flags current visuals as childish, flat, noisy, cluttered, or bottlenecked by slow shaders, overdraw, or heavy post-processing passes.
- The user wants real-time ReSTIR global illumination, Multigrid BFECC fluid smoke/fire/magic, Voronoi/SDF environmental destruction, interactive foliage, ACES/AgX colorimetry, or cohesive diegetic UI.

## Core Principles

1. **Silicon-Native Cascade Over API Tax**: Never settle for lowest-common-denominator graphics APIs. Probe hardware at startup and cascade across **Tier 0 (Raw CUDA PTX / Vulkan RT & Tensor Cores) -> Tier 1 (WebGPU Compute Visibility Buffer & Subgroup Ops) -> Tier 2 (WebGL2 Single-Pass Uber-Buffer) -> Tier 3 (Bare-Metal AVX2 / WASM SIMD128 Q15 CPU Cinema Renderer)**.
2. **Beyond-Shader Mathematical Rendering**: Eliminate G-buffer bandwidth bloat, polygon overdraw, and slow iterative shaders. Shade visible pixels exact-once via **64-bit Visibility Buffers**, hybridize **Analytic SDFs + 3D/2.5D Gaussian Splats**, compute indirect bounce via **ReSTIR Spatiotemporal Reservoirs**, solve fluids in **2 Multigrid V-Cycles**, and fuse all post-processing into **one register-resident pass**.
3. **Lighting and Value Hierarchy First**: Every scene must read instantaneously in pure grayscale before color is added. Enforce strict luminance separation across Far Atmospheric Backdrop, Playable Arena, and High-Contrast Actor/Boss Silhouettes.
4. **Physical Grounding Over Floating Graphics**: Nothing floats in a void. Every entity casts grounded Contact Ambient Occlusion, receives real-time indirect bounce light, and leaves persistent world aftermath (fluid wakes, scorch marks, cracked Voronoi terrain, shock-bent foliage).
5. **Coherence Beats Clutter (Master Visual Genome)**: Centralize lighting angles, 60-30-10 tonal palettes, material curves, and skill VFX physics inside one compact unified parameter matrix (`VISUAL_GENOME`) so 100+ bosses and abilities never clash or create visual mud.

## Steps

### Phase 1: Aesthetic Forensics & Hardware Cascade Selection

1. **Eliminate visual immaturity and structural debt**:
   - Strip childish defaults: uncalibrated 100% neon primaries, raw linear gradients, floating unshadowed primitives, system emojis/text placeholders, and inconsistent texel densities (mixels).
   - Remove redundant draw calls, conflicting blend modes, and multi-pass post-processing chains that burn VRAM bandwidth.
2. **Lock the Target Aesthetic Pillar & Master Visual Genome**:
   - Read `references/art-direction-and-coherence-spec.md` and select ONE dominant visual pillar (Atmospheric Realism / Dark-Epic, Painterly Stylized Film, Tactile Papercraft Diorama, High-Craft Neo-Vector Silhouette, or Dynamic-Lit HD-2D Pixel Craft).
   - Encode the entire world's lighting rig, temperature split, roughness curve, and skill physics into one compact `VISUAL_GENOME` matrix.
3. **Select the Optimal Silicon Execution Tier**:
   - Read `references/silicon-native-rendering-and-beyond-shaders.md` and bind the pipeline to the strongest available hardware path (Native RT+Tensor Cores, WebGPU Compute-Raster, WebGL2 Uber-Texture, or AVX2/WASM SIMD128 Q15 CPU) within strict memory budgets.

### Phase 2: Beyond-Shader Lighting, Global Illumination & Colorimetry

Read `references/visual-physics-and-shader-playbook.md` and `references/silicon-native-rendering-and-beyond-shaders.md` for exact algorithms:

1. **Exact-Once Visibility Shading & Analytic Micro-Surfaces**:
   - Write a compact 64-bit Visibility ID (`PrimitiveID + Barycentrics`) or tile-binned SDF list, then evaluate PBR Schlick Fresnel, dual-scale procedural micro-normals, and subsurface scattering (SSS) once per pixel in registers.
2. **Real-Time Multi-Bounce Indirect Light (ReSTIR / L2 Spherical Harmonics)**:
   - On GPU tiers, run **ReSTIR Spatiotemporal Reservoir Resampling** (1-2 samples/pixel + temporal history + spatial neighbor reuse) so glowing skills, fire, and sky domes cast true colored bounce light onto armor, smoke, and terrain.
   - On CPU/lightweight tiers, evaluate pre-convolved **9-coefficient L2 Spherical Harmonics** + analytic directional key/rim lights in Q15 fixed-point SIMD.
3. **Single-Pass Register-Resident Fused Uber-Post**:
   - Fuse Dual-Kawase Bloom reconstruction, jittered volumetric god-rays, screen-space shockwave refraction, **ACES Filmic / AgX** tone mapping, temporal subpixel accumulation (TAAU), and blue-noise micro-grain into **one single pass** with zero intermediate VRAM roundtrips.

### Phase 3: Living World Physics & Coherent 4-Beat Skill VFX

1. **High-Speed Physical Simulation**:
   - Drive smoke, fire, magic trails, and air wakes via **Multigrid V-Cycle Pressure Projection + BFECC Advection + Vorticity Confinement** (10x faster and sharper than legacy 40-step Jacobi shaders), shaded with density-gradient pseudo-normals so clouds have volumetric self-shadowing.
   - Drive heavy impacts and environmental skills via **Voronoi/SDF fracture**, impulse debris physics, persistent scorch/fissure decal layers, and wind/shockwave-reactive layered foliage and Verlet cloth.
2. **Enforce the 4-Beat Kinetic Feel & Silhouette Grammar**:
   - Choreograph every action across **Anticipation** (inward energy gather + crisp ground telegraph), **Peak Impact** (30-70ms hitstop, contrast flash frame, shockwave refraction, directional damped-spring camera impulse), **Active Energy** (distinct geometric silhouette: crescent slash, crystalline shards, vorticity vortex, recursive lightning), and **Physical Aftermath** (curling backlit smoke, cooling embers, persistent craters).

### Phase 4: High-Craft Diegetic UI & Deterministic Pipeline

1. **Zero-Friction Diegetic HUD**:
   - Replace emojis and generic text buttons with crisp procedural vector paths or pixel-crafted icons inheriting the `VISUAL_GENOME`.
   - Anchor charge states, armor cracks, and danger telegraphs diegetically in the world. Preserve clean edge-aligned panels on desktop while collapsing controls into compact, translucent, centered minimal icons on mobile viewports.
2. **Execute One Deterministic Zero-Stall Pipeline**:
   - Run `Visibility/SDF Cull -> Lighting + ReSTIR/SH GI -> Multigrid Fluid & Voronoi Destruction -> Analytic Sky/Volumetric Aerial Perspective -> Single-Pass Fused ACES Uber-Post -> Crisp Vector HUD` at locked 60-240 FPS.

## Verification Criteria

Confirm all five gates before concluding any visual architecture or implementation:

1. **Silicon Efficiency & Frame Budget**: Zero redundant G-buffer/post-process passes; locked 60-240 FPS on GPU tiers and locked 60+ FPS on pure CPU SIMD fallback.
2. **The Squint / Grayscale Test**: Desaturating the frame preserves instant readability of player, threats, hitboxes, and terrain through luminance hierarchy alone.
3. **The Freeze-Frame Silhouette Test**: Pausing at any random combat frame yields a clean, poster-worthy composition with unmistakable silhouettes and zero neon mud.
4. **Physical Grounding & World Reactivity**: Every entity sits firmly on Contact AO, receives environmental bounce light, and visibly transforms the arena (fluid wakes, fracture debris, bent grass, scorch decals).
5. **Zero Aesthetic Debt**: Zero emojis/system-font placeholders, zero mixels, zero uncalibrated RGB clipping, and 30-40% calm negative space framing the focal action.

## Gotchas

- **Multi-Pass Post-Processing Bandwidth Traps**: Chaining 6-8 separate fullscreen fragment passes (`BloomDown -> BloomUp -> GodRays -> Refraction -> ToneMap -> Grain`) kills mobile/iGPU and 4K framerates. Fuse reconstruction and grading into one register-resident shader pass.
- **Jacobi Fluid Viscosity & Cost**: Running 40 Jacobi pressure iterations in a naive fragment shader is both slow and overly blurry. Use a 3-level Multigrid V-cycle (2 iterations per level) + BFECC advection for crisp, fast curls.
- **Naive CPU Fallback Degradation**: Never drop shadows, bounce lighting, or ACES tone mapping when no GPU is present; execute tiled AVX2/WASM SIMD128 scanlines with L2 Spherical Harmonics and blue-noise dithering so CPU rendering retains cinema aesthetics.
- **Glow & Bloom Inflation**: Restrict bloom strictly to linear HDR peaks (`luminance > 1.0`) and attenuate Tier-0/1 ambient particles automatically whenever a Tier-3 Ultimate fires.
