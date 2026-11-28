# Visual Physics and Next-Gen Shader Playbook

Concrete mathematical recipes and rendering patterns to achieve cinema-grade lighting, physical VFX, surface micro-detail, and large-scale visual depth in HTML5 Canvas, WebGL2, WebGPU, and 3D engines without external library bloat.

## 1. Cinema Colorimetry and Filmic Tone Mapping

Never output raw clamped RGB (`min(1.0, color)`). Clamping destroys hue saturation under bright light and makes magic, fire, and sunlight look like flat plastic.

### ACES Filmic Approximation (Fast Real-Time Shader)

Apply in linear HDR space right before final gamma encoding (`pow(c, 1.0/2.2)`):

```glsl
vec3 acesFilm(vec3 x) {
    const float a = 2.51;
    const float b = 0.03;
    const float c = 2.43;
    const float d = 0.59;
    const float e = 0.14;
    return clamp((x * (a * x + b)) / (x * (c * x + d) + e), 0.0, 1.0);
}
```

- **Why it works**: High-intensity colored energy (e.g., deep arcane blue `[0.3, 0.9, 4.5]` or molten gold `[5.0, 1.8, 0.2]`) automatically desaturates cleanly toward incandescent white at the core while keeping rich luminous halos around the edge.
- **Canvas 2D / CPU Equivalent**: Composite emissive cores in two passes: an outer medium-saturation radial halo (`screen` / `lighter` at 0.35-0.55 alpha) plus a tighter high-luminance desaturated core (`#fff8ee` / `#eef9ff`), avoiding raw `#ff0000` / `#00ff00` primaries.

### Split-Temperature Light Rig and Aerial Perspective

- **Key vs Shadow Temperature**: If Key Light is warm (`[1.0, 0.92, 0.78]`), tint ambient shadows cool (`[0.14, 0.20, 0.32]`). If Key Light is cold moonlight (`[0.65, 0.80, 1.0]`), warm up interior/ground bounce accents (`[0.45, 0.28, 0.16]`). Never shade with pure black (`#000000`) or muddy gray.
- **Exponential Distance Fog with Sun In-Scattering**:

```glsl
float fogFactor = 1.0 - exp(-dist * fogDensity);
float sunAmt = max(dot(rayDir, sunDir), 0.0);
vec3 fogColor = mix(horizonCoolColor, sunWarmColor, pow(sunAmt, 6.0));
vec3 finalColor = mix(surfaceColor, fogColor, clamp(fogFactor, 0.0, 0.92));
```

## 2. Real-Time Physical Simulation VFX

Replace flat billboard circles and disconnected particle arrays with unified physical fields that respond to player velocity, skill forces, and terrain obstacles.

### Eulerian 2D/2.5D Fluid Advection (Smoke, Magic, Fire, Water Wakes)

Run a compact grid at 1/4 to 1/2 screen resolution (`128x128` to `256x256` RGBA16F ping-pong textures or `Float32Array` grid):

1. **Force Injection (Splat)**: Inject directional velocity + temperature/dye along weapon swing arcs, dashes, shockwaves, and boss trails.
2. **Vorticity Confinement**: Compute scalar curl $\omega = \frac{\partial v_y}{\partial x} - \frac{\partial v_x}{\partial y}$ and add force $\mathbf{f} = \varepsilon (\mathbf{N} \times \omega)$ where $\mathbf{N} = \nabla |\omega| / \|\nabla |\omega|\|$. Restores crisp, swirling fine-scale curls instead of dull blurry smoke.
3. **Multigrid / Projection**: Solve pressure projection across a 3-level Multigrid V-cycle and subtract $\nabla p$ from velocity so fluids billow around obstacles cleanly.
4. **BFECC / Semi-Lagrangian Advection & Dissipation**: Advect velocity and dye with error compensation so wisps stay crisp while decaying naturally.
5. **Shading the Fluid**: Compute pseudo-normals from dye density gradient (`vec3(dFdx(d), dFdy(d), slope)`) and shade with the scene's Key Light + Rim Light for volumetric self-shadowing.

### Real-Time Environmental Destruction and Fracture

- **Voronoi / SDF Fracture Partitioning**: Generate Voronoi cell seeds around the impact locus. Split geometry or offscreen terrain sprites into angular shards with beveled lit edges (bright fracture faces vs weathered outer faces).
- **Impulse Physics & Persistent Aftermath**: Launch inner shards with radial + upward velocity, angular spin, gravity, and ground bounce damping. Bake permanent scorch decals, cracked radial fissures, and dust rings onto a persistent arena decal layer.
- **Shockwave Refraction Pass**: Render expanding thin pressure rings into a screen-space normal offset to warp background pixels along the shockwave wavefront for 180-300 ms.

### Interactive Foliage, Tall Grass, and Cloth Physics

- **Wind Field + Entity Displacement**: Sample a coherent 2D simplex/sine wind wave (`sin(x * k + t * speed)`) combined with radial bend vectors from nearby actors and active shockwaves.
- **Fake-3D Layered Blades / Sprite Stacking**: Render blades or diorama props in stacked depth slices with subtle vertical color gradient (dark cool root occlusion -> vibrant sunlit tip) and specular catch-lights when blades bend toward the Key Light.
- **Verlet Ribbons and Capes**: Simulate 6-12 point Verlet chains pinned to shoulders/weapons with aerodynamic drag and velocity-scaled width tapering.

## 3. Procedural Surface Craft and Micro-Detail

- **Schlick Fresnel**: `F = F0 + (1.0 - F0) * pow(1.0 - max(dot(N, V), 0.0), 5.0)`. Gives armor edges, water, wet stone, and silk instant next-gen tangibility.
- **Dual-Scale Procedural Normals**: Combine low-frequency macro-form normals (silhouette readability) with high-frequency subtle micro-grain (brushed metal, chiseled stone, woven fabric, paper fiber) attenuated with distance to prevent aliasing.
- **Subsurface Scattering (SSS) Shortcut**: For foliage, crystal, skin, or translucent magic, add a view-dependent wrap back-light term: `pow(clamp(dot(V, -L + N * distortion), 0.0, 1.0), power) * thickness * sssTint`.
- **Pixel-Locked Precision (for HD-2D / Pixel Craft)**: Lock all sprite texels to a unified virtual pixel grid (zero rotated non-integer mixels), while running lighting, normal-mapped speculars, volumetric fog, and fluid wisps at native display resolution.
