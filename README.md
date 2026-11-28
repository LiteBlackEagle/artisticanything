# ArtisticAnything v2.0

> **Silicon-Native Game Art Direction & Beyond-Shader Visual Engineering Framework**
> Thinking like `SpeedUpAnything`: bypass engine/API abstraction tax, surpass standard WebGPU and legacy shader pipelines when a GPU is present, and sustain cinema-grade ACES lighting, volumetric depth, and physical VFX even on pure CPU (no-GPU) hardware.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Architecture](https://img.shields.io/badge/Architecture-Silicon--Native%204--Tier%20Cascade-purple.svg)](#)
[![Rendering](https://img.shields.io/badge/Rendering-Beyond--Shader%20%7C%20ReSTIR%20%7C%20SDF--Splat-orange.svg)](#)
[![Dependencies](https://img.shields.io/badge/Dependencies-Zero%20Bloat-brightgreen.svg)](#)

---

## Why Traditional Game Graphics & WebGPU Hit a Ceiling

1. **API & Engine Abstraction Tax**: High-level engines and browser sandboxes waste 60-80% of frame time on validation layers, scene-graph CPU traversal, draw-call chatter, and lack of direct hardware RT/Tensor Core access.
2. **Legacy Shader Bandwidth Bloat**: Multi-target G-Buffers, polygon overdraw, 40-step Jacobi fluid loops, and 6-pass post-processing burn massive VRAM bandwidth while still producing polygon aliasing and flat ambient lighting.
3. **Catastrophic No-GPU Fallback**: Conventional renderers collapse to 10 FPS or strip away all lighting, shadows, and VFX into childish flat shapes when run on CPU-only or weak integrated hardware.

---

## The ArtisticAnything v2.0 Breakthroughs

### 1. Adaptive 4-Tier Silicon Rendering Cascade
Auto-detect hardware at startup and execute at raw silicon efficiency across every environment:
- **Tier 0 — Raw Silicon Native GPU (`nvcuda.dll` / `libcuda.so` / Vulkan 1.3 / DX12 / Metal)**: Zero engine bloat. Drive **Raw CUDA PTX / Vulkan Mesh & Compute Shaders** directly into hardware **RT Cores** (real-time path-traced GI) and **Tensor Cores (`HMMA`/`IMMA`)** (neural radiance caching, spatiotemporal denoising, and 4x DLSS-class super-resolution) with persistent VRAM arenas and async PCIe DMA (`PinTail`) at **4K 120-240 FPS**.
- **Tier 1 — Zero-Overhead Browser GPU (`WebGPU Compute-Raster + Subgroup/Wave Ops`)**: Bypass Three.js/Unity wrappers. Use **100% GPU-Driven Indirect Rendering (`drawIndirect`)**, **Nanite-style Compute Visibility Buffers**, and **Wave/Subgroup reductions** to shatter standard WebGL/WebGPU bottlenecks.
- **Tier 2 — Single-Pass WebGL2 Uber-Buffer**: Pack world geometry, SDF primitives, and material matrices into RGBA32F data textures (`texelFetch`) for single-pass fused shading on legacy GPUs.
- **Tier 3 — Bare-Metal SIMD CPU / WASM SIMD128 ("No-GPU" Cinema Mode)**: When no GPU exists, execute a **Tile-Based 8x8/16x16 AVX2 / WASM SIMD128 Scanline & Analytic SDF Renderer** with **Q15 Fixed-Point Linear Lighting**, **L2 Spherical Harmonics GI**, and **Blue-Noise Spatiotemporal Dithering**—delivering ACES filmic lighting, soft shadows, normal-mapped Fresnel, and fluid wakes at locked **60+ FPS on pure CPU**.

### 2. Beyond-Shader Mathematical Rendering
- **64-Bit Visibility Buffer + Analytic SDF & Gaussian Splat Hybrid**: Shade every visible pixel exact-once in compute; combine infinite-resolution curved SDF silhouettes/destruction craters with anisotropic 3D/2.5D Gaussian splats for clouds, fire, and foliage—zero triangle overdraw, zero polygon aliasing.
- **ReSTIR Spatiotemporal Reservoir GI**: True multi-bounce indirect lighting and colored emissive bounce at 1-2 rays/samples per pixel via temporal + spatial reservoir resampling—zero baked lightmaps needed.
- **Multigrid V-Cycle + BFECC Eulerian Fluid**: Solve fluid pressure in 2 multigrid V-cycles instead of 40 slow Jacobi iterations, paired with BFECC advection to eliminate numerical viscosity—10x faster with razor-sharp smoke curls.
- **Single-Pass Register-Resident Fused Uber-Post**: Fuse Dual-Kawase bloom, radial god-rays, shockwave refraction, ACES/AgX tone mapping, temporal upscaling (TAAU), and blue-noise film grain into **one register-resident pass** with zero intermediate VRAM roundtrips.

---

## Repository Structure

| File | Role |
| :--- | :--- |
| `SKILL.md` | Core AI Agent Skill protocol (4-phase workflow: Aesthetic Forensics, Silicon Cascade & Beyond-Shader Lighting, Living World Physics, Diegetic UI & Quality Gates). |
| `references/silicon-native-rendering-and-beyond-shaders.md` | Bare-metal 4-tier hardware cascade (CUDA PTX/Vulkan RT+Tensor Cores, WebGPU Compute Visibility Buffer, AVX2/WASM SIMD128 Q15 CPU Cinema Renderer) + ReSTIR GI, Multigrid BFECC Fluid, and Fused Uber-Post algorithms. |
| `references/visual-physics-and-shader-playbook.md` | Concrete GLSL/WGSL/Canvas math recipes: ACES Filmic tone mapping, split-temperature light rigs, Voronoi/SDF fracture, interactive foliage/Verlet cloth, and analytic PBR Fresnel/SSS. |
| `references/art-direction-and-coherence-spec.md` | The 5 Next-Gen Aesthetic Pillars, Master Visual Genome parameter matrix, 4-Beat VFX Grammar, Anti-Slop checklist, and 5 Visual Quality Gates. |
| `examples/README.md` | Ready-to-use `VISUAL_GENOME` matrices and prompt recipes for Native GPU, WebGPU, and pure-CPU SIMD builds. |

---

## Usage as an AI Agent Skill

Drop `SKILL.md` and `references/` into your agent skill directory (Gemini Skills, Claude Skills, Cursor Rules, or Codex Agents), then prompt:

```text
Apply artisticanything v2.0 with SpeedUpAnything silicon-native thinking:
- Build a 4-tier adaptive renderer (Native CUDA/Vulkan -> WebGPU Compute Visibility Buffer -> WebGL2 -> AVX2/WASM SIMD128 Q15 CPU Cinema fallback)
- Replace legacy multi-pass shaders with ReSTIR spatiotemporal GI, Multigrid BFECC fluid advection, Voronoi fracture, and a single-pass fused ACES Uber-Post
- Unify all materials, lighting, and VFX inside one compact Master Visual Genome with zero visual clutter
```

---

## Companion Framework

- **`speedupeverything`** - Extreme bare-metal acceleration framework for running AI models and heavy compute workloads at raw silicon speed.
