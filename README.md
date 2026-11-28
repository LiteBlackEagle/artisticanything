# ArtisticAnything

> **Next-Generation Game Art Direction & Visual Engineering Framework for AI Agents**
> Elevate any 2D, 2.5D, or 3D game from generic programmer art into cohesive, physics-grounded, cinema-grade visual artistry across HTML5 Canvas, WebGL2, WebGPU, and 3D engines.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Targets](https://img.shields.io/badge/Targets-Canvas%20%7C%20WebGL2%20%7C%20WebGPU%20%7C%203D-purple.svg)](#)
[![Dependencies](https://img.shields.io/badge/Dependencies-Zero%20Bloat-brightgreen.svg)](#)

---

## Philosophy

Great modern game visuals are **not** random particle spam, uncalibrated neon glow, or pasted tech-demo effects. They are the disciplined synthesis of:

1. **Lighting & Value Hierarchy First** - Every frame must read cleanly in pure grayscale before color is introduced.
2. **Physical Grounding** - Contact AO shadows, environmental bounce light, and persistent world aftermath (fluid wakes, scorch marks, cracked ground, shock-bent grass).
3. **Coherence Over Clutter** - One unified **Master Visual Genome** controls palette temperature, lighting angle, VFX scale, and HUD geometry so effects never collide or break readability.
4. **Multi-Scale Contrast** - Monumental architectural scale and atmospheric depth paired with crisp micro-surface detail and deliberate negative space.
5. **Mathematical Craft** - Compact procedural shaders, SDFs, parametric vector silhouettes, and shared parameter matrices instead of bloated assets or emoji placeholders.

---

## What's Inside

| File | Role |
| :--- | :--- |
| `SKILL.md` | Core AI Agent Skill protocol (4-phase workflow: Aesthetic Forensics, Cinema Lighting, Living World Physics, Diegetic UI & Verification Gates). |
| `references/visual-physics-and-shader-playbook.md` | Concrete GPU/Canvas math recipes: ACES Filmic tone mapping, split-temperature lighting, Eulerian fluid advection + vorticity confinement, Voronoi/SDF fracture, interactive foliage/Verlet cloth, analytic PBR/Fresnel/SSS, and Dual-Kawase bloom. |
| `references/art-direction-and-coherence-spec.md` | The 5 Next-Gen Aesthetic Pillars, Master Visual Genome parameter architecture, 4-Beat VFX Grammar, Anti-Slop checklist, and 5 Visual Quality Gates. |
| `examples/README.md` | Prompt recipes and Master Visual Genome templates for HTML5 Canvas, WebGL2/WebGPU, and 3D engines. |

---

## The 5 Next-Gen Aesthetic Pillars

1. **Atmospheric Realism / Dark-Epic** - Monumental scale, weathered surfaces, volumetric fog, ACES incandescent energy, fluid smoke & real-time destruction.
2. **Painterly Stylized Film** - Sculpted silhouettes, warm/cool shadow separation, soft subsurface foliage glow, painterly fluid ribbons.
3. **Tactile Miniature / Papercraft Diorama** - Folded bevel depth, paper-fiber micro-normals, studio softbox lighting, tilt-shift depth.
4. **High-Craft Neo-Vector Silhouette** - Razor-clean geometric curves, dramatic rim lighting, surgical impact frames, pure negative space.
5. **Dynamic-Lit HD-2D Pixel Craft** - Texel-locked pixel craft combined with native-res normal maps, real-time shadows, and volumetric light shafts.

---

## The 4-Beat VFX Grammar

Every skill, strike, and boss ability is choreographed across four distinct beats:

1. **Anticipation (15-25%)** - Inward energy gather, crisp telegraph boundary, silhouette coil.
2. **Peak Impact (10-15%)** - 30-70 ms hitstop, contrast flash frame, shockwave refraction, velocity injection into fluid/debris/foliage fields.
3. **Active Energy (30-40%)** - Structured geometric core + fine high-frequency micro-sparks.
4. **Physical Aftermath (30-40%)** - Backlit curling smoke, cooling embers, persistent scorch & fracture decals.

---

## The 5 Aesthetic Verification Gates

- **Grayscale / Squint Test**: Player, hazards, and terrain stay readable in pure luminance.
- **Freeze-Frame Silhouette Test**: Any random combat frame holds up as a clean, poster-worthy composition.
- **Physical Grounding**: Contact AO + environmental reactivity on every entity and skill.
- **Zero Aesthetic Debt**: No emojis/system-font placeholders, no mixels, no clipped neon mud.
- **Sustained Performance**: Disciplined 60+ FPS via half-res fluid/bloom buffers, offscreen caching, and compact shader math.

---

## Usage as an AI Agent Skill

Drop `SKILL.md` and `references/` into your agent skill directory (Gemini Skills, Claude Skills, Cursor Rules, or Codex Agents), then prompt:

```text
Apply artisticanything to upgrade this HTML5 Canvas / WebGPU game:
- Lock an Atmospheric Realism Master Visual Genome with ACES Filmic lighting
- Upgrade skill VFX to Eulerian fluid smoke + Voronoi ground fracture
- Remove visual clutter and replace emoji/text HUD with crisp procedural vector icons
```

---

## Companion Framework

- **`speedupeverything`** - Extreme bare-metal acceleration framework for running AI models and heavy compute workloads at raw silicon speed.
