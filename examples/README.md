# ArtisticAnything Examples & Master Visual Genome Templates

Ready-to-use visual parameter genomes and prompt recipes for upgrading 2D, 2.5D, and 3D games.

## 1. Master Visual Genome Template (Compact JS/JSON Matrix)

Drop this compact parameter table into any HTML5 Canvas, WebGL2, or WebGPU project to drive lighting, materials, fluid simulation, and skill VFX from one conflict-free source of truth:

```javascript
export const VISUAL_GENOME = {
  pillar: "ATMOSPHERIC_REALISM_DARK_EPIC",
  lighting: {
    keyDir: [-0.55, -0.72, 0.42],
    keyColor: [1.0, 0.90, 0.74],
    skyFill: [0.11, 0.16, 0.26],
    groundBounce: [0.22, 0.17, 0.14],
    rimColor: [0.58, 0.78, 1.0],
    fogColor: [0.07, 0.10, 0.16],
    fogDensity: 0.0018,
    exposure: 1.15
  },
  // Unified Skill Matrix: [hue, hdrPeak, vorticity, fractureForce, hitstopMs, impulse]
  skills: {
    kineticSlash:   [38,  2.4, 18.0, 0.25, 35,  6.0],
    tectonicSlam:   [22,  3.2, 26.0, 1.00, 60, 14.0],
    arcaneVortex:   [205, 3.6, 34.0, 0.40, 40,  8.0],
    lightningLance: [192, 4.2, 22.0, 0.55, 45, 10.0]
  }
};
```

## 2. Prompt Recipes

### Upgrade an Existing Single-File HTML5 / WebGL Game

```text
Apply artisticanything:
1. Audit visual debt and strip any uncalibrated neon clutter, emoji icons, or conflicting skill overlays.
2. Lock an Atmospheric Realism Master Visual Genome with night-default split-temperature lighting and ACES Filmic tone mapping.
3. Upgrade magic/fire/wind skills to Eulerian fluid advection with vorticity confinement and Voronoi ground fracture decals.
4. Keep code compact via shared parameter matrices and preserve clean responsive desktop/mobile HUD controls.
```

### Build a Tactile 2.5D / HD-2D Diorama World

```text
Apply artisticanything using Pillar 3 (Tactile Miniature / Papercraft Diorama) or Pillar 5 (Dynamic-Lit HD-2D Pixel Craft):
- Enforce texel-locked micro-surfaces with native-resolution normal-mapped key/rim lighting and contact AO shadows.
- Add wind-driven and shockwave-reactive tall grass blades, drifting atmospheric motes, and volumetric light shafts.
```
