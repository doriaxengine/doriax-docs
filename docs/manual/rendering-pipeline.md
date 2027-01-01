---
description: Cameras, render systems, PBR materials, lighting, shadows, reflections, water, mesh LOD, depth prepass, sprite batching, instancing, shaders, framebuffers, and backend support in Doriax.
---

# Rendering Pipeline

Doriax renders through a flexible pipeline that supports 2D, 3D, UI, and
render-to-texture workflows. The same codebase targets OpenGL, OpenGL ES, Metal,
Direct3D 11, and WebGPU through a backend abstraction layer.

## High-level render flow

Each frame, the engine runs the following phases in order:

1. **Camera update** — The active scene camera computes the view matrix and projection
   matrix.
2. **Frustum culling** — Renderables outside the camera frustum are excluded. Terrain
   and tilemaps cull below entity level: only the terrain nodes and tilemap chunks that
   the camera can see are submitted, and to the shadow maps the terrain nodes that can
   cast into its view. [Terrain foliage](terrain.md#foliage) is batched into
   chunks around the camera and culled the same way, with instances scaling in over the
   last quarter of the layer's draw distance instead of popping. Instanced meshes keep a
   [per-view instance list](#culling-granularity) for the main camera and each shadow
   atlas slot, so instances outside a view are not submitted to it.
3. **Depth prepass** *(optional)* — When [depth prepass](#depth-prepass) is enabled, opaque
   meshes write depth only so the colour pass can shade each pixel once. Off by default.
4. **Opaque pass** — Opaque geometry is drawn with depth testing, nearest first in
   distance bands (one per doubling of the distance) so early-Z rejects most hidden
   surfaces. Inside a band, meshes that share a pipeline, vertex buffer, and texture are
   drawn one after another, so the GPU state changes less. With
   [mesh detail](#mesh-detail-lod) on, each mesh picks a detail level from its projected
   geometric error.
5. **Lighting and shadows** — Shadow maps are rendered for each shadow-casting light,
   then the lighting pass applies directional, point, and spot lights.
6. **Skybox and IBL** — The sky cubemap is drawn (when visible). Environment maps derived
   from the sky feed **image-based lighting (IBL)** on meshes that opt in.
7. **Transparent pass** — Objects with blending enabled are sorted back-to-front and
   drawn after opaque geometry. Blended submeshes still depth-test, but they do **not**
   write depth in the colour pass, so overlapping translucent surfaces composite instead
   of punching holes in each other. A mesh marked transparent (including by
   `autoTransparency`) is skipped by the GTAO depth pre-pass and the SSR G-buffer;
   shadow maps still render it. A [Water](#water) surface is drawn inside this pass:
   transparencies on the far side of it first, then the water, then the rest.
   The order is by depth along the camera's view direction, at a mesh's bounds center
   and at the position of billboards and points, so the layers of a parallax background
   keep their order while the camera moves; a mesh's
   [sortOffset](../reference/classes/mesh.md#sortoffset) moves it in that order.
8. **UI pass** — UI entities are rendered in screen-space canvas coordinates, on top of
   the 3D or 2D scene.
9. **Post-processing** — Screen-space effects run over the finished image: SSR composites
   its reflections, [bloom](#bloom) adds its glow, [tone mapping](#hdr-and-tone-mapping)
   brings the brightness to the screen, then the scene's
   [post-process chain](#post-processing) applies each enabled user pass in order. Mesh and water shaders apply [fog](#fog) as they draw each surface.
   With [volumetric fog](#volumetric-fog), a compute pass prepares the light
   scattered along each sightline before the main camera draws the scene.

Cameras that render to a texture (minimaps, [mirrors](#mirrors-and-planar-reflections),
[water reflections](#water), portals) run this same flow into their own framebuffer before
the main view is drawn.

## Cameras

Three camera projection modes are available:

| Projection | Use | Object |
| --- | --- | --- |
| **Perspective** | 3D games | `Camera` with `setType(CameraType::CAMERA_PERSPECTIVE)` |
| **Orthographic** | 2D games, isometric | `Camera` with `setType(CameraType::CAMERA_ORTHO)` |
| **UI** | Screen-space canvas | `Camera` with `setType(CameraType::CAMERA_UI)` |

Use `Camera::setNearClip()` and `Camera::setFarClip()` to tune depth precision. Set a
tight near/far range — a large ratio (e.g. 0.1 to 100 000) causes depth fighting on
distant surfaces. You can also configure the projection in one call with
`setPerspective(yfov, aspect, near, far)` or `setOrtho(left, right, bottom, top, near, far)`.

Each camera also decides whether it uses the depth buffer at all.
`Camera::setDepthTest(false)` drops depth testing and depth writes from its colour pass,
so the camera composites renderables in submission order — later draws land on top,
whatever their distance — and the back-to-front sorting of `setTransparentSort()` is
skipped with it. That is the canvas behaviour a 2D or UI scene wants, so the camera a scene
creates for itself and the ones the editor adds to a 2D scene already have it off; a 3D
camera keeps it on so geometry occludes by depth.

A camera can render to its own texture instead of the screen — see
[Framebuffers and render-to-texture](#framebuffers-and-render-to-texture) below.

## PBR materials

Doriax uses a **Physically Based Rendering** (PBR) material model with the following
texture slots and scalar properties:

| Slot / Property | Controls |
| --- | --- |
| `baseColorTexture` + `baseColorFactor` | Base surface color (albedo) |
| `alphaMode` | Alpha handling: `AUTO`, `ALPHA_OPAQUE`, `MASK`, or `BLEND` |
| `alphaCutoff` | Cutout threshold for `MASK` materials (default `0.5`) |
| `normalTexture` | Surface micro-detail |
| `metallicRoughnessTexture` + `metallicFactor` | Surface reflectivity (0 = dielectric, 1 = metal) |
| `metallicRoughnessTexture` + `roughnessFactor` | Highlight spread (0 = mirror-smooth, 1 = fully rough) |
| `occlusionTexture` | Ambient occlusion darkening in crevices |
| `emissiveTexture` + `emissiveFactor` | Self-illuminated areas that ignore lighting |

Metallic and roughness share one texture, following the GLTF convention (roughness in
the green channel, metallic in the blue channel).

Alpha is the product of `baseColorFactor.a` and the base-colour texture's alpha.
`ALPHA_OPAQUE` forces the result opaque, `MASK` discards pixels below `alphaCutoff`, and
`BLEND` preserves partial alpha for transparent rendering. `AUTO` keeps the historical
Doriax texture-alpha detection used by editor-created materials. Imported GLTF/GLB
materials preserve their explicit alpha mode. A blended submesh (`BLEND`, or `AUTO` when
the texture or factor is translucent) disables depth writes on its colour pipeline.

The `MASK` test is identical in the lit, shadow/depth, and SSR G-buffer passes. A cutout
therefore casts and contributes to screen-space effects with the same silhouette that
is visible in the colour pass.

```cpp
Material mat;
mat.baseColorTexture = Texture("textures/rock_albedo.png");
mat.normalTexture    = Texture("textures/rock_normal.png");
mat.roughnessFactor  = 0.85f;
mat.metallicFactor   = 0.0f;

mesh.setMaterial(0, mat);   // submesh index, material
```

## Lighting

The engine supports three light types plus global illumination:

| Type | Use |
| --- | --- |
| **Directional** | Sun / moon — affects the entire scene |
| **Point** | Omni-directional bulbs, torches |
| **Spot** | Flashlights, stage lighting, headlights |

**Scene ambient light** (`Scene::setGlobalIllumination`) fills shadowed areas with a flat
tint. It is separate from IBL — ambient light affects all lit meshes uniformly, while IBL
adds directional reflections and diffuse fill derived from the sky environment.

```cpp
Light sun(&scene);
sun.setType(LightType::DIRECTIONAL);
sun.setDirection(Vector3(-0.5f, -1.0f, -0.5f));
sun.setColor(Vector3(1.0f, 0.95f, 0.8f));
sun.setIntensity(3.0f);
sun.setShadows(true);
```

### More lights than `MAX_LIGHTS`

The standard lighting path has `MAX_LIGHTS` (6) slots, but a scene can hold more. Each frame
the lights with an intensity above zero fill those slots: directional lights first, then
the point and spot lights whose **Range** reaches what the main camera sees, starting with
those that light the most of it, then the others. A light is taken as bright up to half its
range, so a lamp ahead goes before a farther one of the same range, and one beside or behind
the camera counts less the farther it is outside the view. Among equals the nearest goes
first. The intensity does not count, so a flickering torch keeps its slot. A light already in
a slot counts as 10% nearer, so two similar lights don't swap back and forth as the camera
moves. A light at intensity `0` takes no slot, so switching it off frees one for another
light.

When more than six reach the view, a light that loses its slot fades out in a quarter of a
second before the next one fades in, so no lamp jumps on or off. Set the **Range** of each
lamp to what it really lights: a light with no range reaches every view, and is chosen as if
its range were 10.

Shadow atlas slots then go to the shadow-casting lights among the selected ones. The
shader variants still follow every light in the scene, so a light moving in or out of the
selection never rebuilds a shader.

Render-to-texture cameras, mirrors, reflecting water and reflection probes pick the lights
for their own view and position the same way, favouring the ones the main camera uses. A
light that only such a view picks has no shadow or spot mask there.

### Clustered lighting

Enable **Scene → Advanced Settings → Clustered Lighting** for scenes with many local
lights. This option is off by default. It keeps the standard slots and adds
up to 32 more lights to built-in lit mesh materials in the main camera.
Water, custom materials and secondary views use the standard slots.

The renderer takes the nearest remaining point and spot lights whose range
spheres intersect the camera frustum. They need positive intensity and a
finite range greater than zero. To reduce flicker near the 32-light limit,
the renderer treats lights selected for the previous grid as 10% closer
when ranking eligible candidates. Masked spots require a standard slot.
Extra lights cast no shadows. For example, a light can start casting shadows
when it moves close enough to enter a standard slot.

A compute shader divides the view into 16 × 9 tiles and 16 depth slices
(logarithmic for perspective, linear for orthographic). Each cell stores a
32-bit mask of lights that could reach it. A fragment checks only the extra
lights in its cell. Small ranges reduce the number of lights per fragment.

All lit meshes share a 32 × 3 RGBA32F texture containing the light data.
The renderer uploads it once when building the grid. Each clustered draw
uses an 80-byte uniform block for projection and grid parameters.
If compute, RGBA8 storage images or the required shader variants are
unavailable, meshes keep their standard lighting.

### Shadow maps

Each shadow-casting light renders a depth map. Engine limits, which the editor compiles
into the shaders it builds, so an exported project can't change them:

| Constant | Default | Controls |
| --- | --- | --- |
| `MAX_LIGHTS` | 6 | Standard light slots per view |
| `MAX_SHADOW_ATLAS_SLOTS` | 9 | Projective atlas slots (one per spot light or directional cascade) |
| `MAX_POINT_SHADOW_ATLAS_SLOTS` | 24 | Point atlas slots, `SHADOW_CUBE_FACES` (6) per light |
| `MAX_POINT_SHADOW_LIGHTS` | 4 | Shadow-casting point lights (derived from the two above) |
| `MAX_SHADOWCASCADES` | 4 | Cascades for directional CSM |

Like Unity, Unreal, and Godot, directional cascades are **stable**: each one covers the
bounding sphere of its slice of the view and moves in whole texels, so shadow edges keep
their width when the camera turns and stay put when it moves, at the cost of some
resolution. An orthographic camera uses a single cascade fitted to its view.

A cascade ends at its split by default, which can show as a line where the shadow
resolution changes. Turn on **Cascade Blend** on the light (`Light::setCascadeBlend`) to
fade each cascade into the next over a short band past the split. It is off by default,
as in Godot, because it costs frame time: the pixels in the band sample two cascades, and
the finer cascade also draws the casters of the band. Lost Slime 3D, with four cascades,
runs about 4% slower with it on.

Shadow edge smoothness is a per-scene setting, `Scene::setShadowQuality`, with
**Percentage Closer Filtering (PCF)** kernels of `NONE` (1 tap), `LOW`
(3x3, default), `MEDIUM` (5x5), or `HIGH` (7x7). The kernel size is uniform-driven, so
changing it applies instantly without shader rebuilds:

```cpp
scene.setShadowQuality(ShadowQuality::MEDIUM);
```

Directional and spot shadows sample a depth atlas through a hardware comparison
sampler, so every tap is already filtered across a 2x2 neighbourhood: `NONE` still
softens edges slightly rather than producing hard ones. The PCF kernel then pairs those
bilinear taps along each axis, so a 3×3 / 5×5 / 7×7 filter costs about a quarter of the
naïve tap count while matching the same weighted result. Point lights keep a packed
colour depth map and stay hard-edged at `NONE`.

A [billboard](../reference/classes/object.md#billboard) casts its shadow turned to the
light, so the shadow keeps the billboard's full shape from any view. Turn off its
[shadowsBillboard](../reference/classes/mesh.md#shadowsbillboard) (**Shadow Faces Light**
in the editor) to cast the shadow of the billboard as the main camera draws it, as Godot
does: a character sprite's shadow then turns with the camera.

## 2D lighting and shadows

2D scenes use a **dedicated forward light path** instead of the PBR model: each
[Light2D](../reference/classes/light2d.md) contributes
`color · intensity · falloff(distance)` and all contributions add on top of the scene's
**2D ambient light** (`Scene::setAmbientLight2D`). The result multiplies the sprite's
base color, so the unlit fast path is preserved — a 2D-lit sprite costs far less than a
PBR-lit mesh. Both paths can coexist: a mesh lit by 3D lights in the same scene simply
adds the 2D contribution on top.

A light's optional `height` places it on a virtual Z above the 2D plane, giving normal
maps a direction to respond to. Sprites, tilemaps, and mesh polygons generate tangents
automatically, so assigning a normal texture to their material is enough.

2D lights ignore the scene's `lightState` flag — that switch controls only the 3D
lighting pass.

### 1D polar shadow maps

Shadows from [Occluder2D](../reference/classes/occluder2d.md) components use per-light
**1D polar shadow maps**: all occluder outlines in the scene are merged into one segment
buffer and rendered into a one-pixel-tall atlas row per shadow-casting light, where the
X axis is the angle around the light and the stored value is the distance to the nearest
occluder. Lit fragments compare their own angle and distance against the row, with a PCF
filter along it for soft edges: the light's `shadowSoftness` sets the penumbra width and
the scene's `shadow2DQuality` (`NONE` / `LOW` / `MEDIUM` / `HIGH` — 1 to 13 taps) sets
how smoothly it is sampled. The tap count is uniform-driven, so quality changes apply
instantly without shader rebuilds.

| Constant | Default | Controls |
| --- | --- | --- |
| `MAX_LIGHTS_2D` | 16 | Max simultaneous 2D lights (and shadow atlas rows) |

The shadow pass renders line segments only (no scene geometry), so it stays cheap even
with many occluders; each shadow-enabled light adds one atlas row at the light's
`mapResolution` width. Each light's shadow attenuates only that light's own
contribution — ambient light is never shadowed. See
[2D Graphics — 2D lighting](2d-graphics.md#2d-lighting) for the usage guide.

## Fog

![Linear fog fading a distant castle and cliffs, with the FogComponent settings](../assets/screenshots/editor-fog.png)

The [Fog](../reference/classes/fog.md) component supports three distance models.

| Mode | Effect |
| --- | --- |
| `LINEAR` | Fog blends from `linearStart` to full density at `linearEnd` |
| `EXPONENTIAL` | Density increases exponentially with distance |
| `EXPONENTIALSQUARED` | Steeper exponential falloff |

```cpp
Fog fog(&scene);
fog.setType(FogType::EXPONENTIAL);
fog.setColor(Vector3(0.7f, 0.7f, 0.8f));
fog.setDensity(0.02f);
// For LINEAR mode use fog.setLinearStartEnd(start, end) instead of density
```

A single fog color only matches the sky in one direction. **Sky Blend** (`skyBlend`, 0 to 1)
gives the fog the color of the sky behind each point instead, so distant hills fade into
the blue of the horizon at noon and into the gold on the sun's side at sunset. The thicker
the fog, the sharper the sky it shows, so the farthest things blend into exactly what is
drawn behind them. Looking down, where there is ground instead of sky, the fog takes the
sky mirrored above the horizon, more blurred the steeper the view, and an orthographic
camera takes one color for its whole view. It needs a Sky with a cube map or a
[shader file](shader-files.md#sky), such as the physical sky; without one the fog keeps
its color.

Meshes the sky lights, and water, need nothing more for it. The others, unlit ones or
those with **Receive IBL** off, build a shader variant with one more texture. An export of
a scene with fog and a sky has those meshes with the variant and without it, so a script
can turn Sky Blend on and off. A [shader file](shader-files.md#limits) with no texture
left for it keeps the plain fog color, and the build says so.

```cpp
fog.setSkyBlend(1.0f);
```

### Height fog

To fill a valley with mist while keeping the peaks clear, enable **Height Fog** in
the Fog component. Set **Base Height** to the world Y where the mist should start
to thin. Below that level the density stays constant. Above it, **Height Falloff**
controls how quickly density drops. With a falloff of `0.1`, the density 10 units
above the base is about 37% of the density at the base.

=== "C++"
    ```cpp
    Fog fog(&scene);
    fog.setType(FogType::EXPONENTIAL);
    fog.setDensity(0.02f);
    fog.setHeightEnabled(true);
    fog.setBaseHeight(5.0f);
    fog.setHeightFalloff(0.1f);
    ```

=== "Lua"
    ```lua
    local fog = Fog(scene)
    fog.type = FogType.EXPONENTIAL
    fog.density = 0.02
    fog.heightEnabled = true
    fog.baseHeight = 5
    fog.heightFalloff = 0.1
    ```

Height fog works with all three distance models and **Sky Blend**. The shader
integrates density along the sightline, so a hilltop seen through a valley can
still look hazy. Perspective rays start at the eye. Orthographic rays start on
the near plane, including when the near clip distance is negative. In planar
reflections, the reflected view accounts for the path from the surface to the
reflected object. The mirror or water accounts for the path to the viewer.

Set **Height Falloff** to zero for uniform fog measured in world units. Turn
both **Height Fog** and **Volumetric Fog** off to restore the original depth
calculation. Both are off by default.

### Volumetric fog

To see shafts of light between columns or through a window, a halo around a lamp or the
beam of a spot light, enable **Volumetric Fog** on the
[Fog](../reference/classes/fog.md) component. For shafts, add a directional light and
enable its shadows. Place an object that casts shadows between the light and the
visible fog. Without shadows the light scatters evenly through regions of equal
density along parallel rays.

These captures use the same camera, lights and fog density. Switch tabs to see
how the shadows shape the light between the columns.

=== "Analytic fog"
    ![Bands of sunlight on the floor and columns of a hazy hall](../assets/screenshots/fog-analytic.png)

=== "Volumetric fog · single frame"
    ![Sunbeams cross the air above the same bands of light on the floor](../assets/screenshots/fog-volumetric.png)

=== "Volumetric fog · temporal"
    ![Smoother edges along the sunbeams after temporal accumulation](../assets/screenshots/fog-temporal.png)

To enable the effect in code, configure the scene's Fog component while a
directional light is active.

=== "C++"
    ```cpp
    Fog fog(&scene);
    fog.setType(FogType::EXPONENTIAL);
    fog.setDensity(0.02f);
    fog.setVolumetricEnabled(true);
    fog.setVolumetricTemporal(true);
    fog.setVolumetricDistance(60.0f);
    fog.setVolumetricAnisotropy(0.4f);
    fog.setVolumetricQuality(FogQuality::MEDIUM);
    ```

=== "Lua"
    ```lua
    local fog = Fog(scene)
    fog.type = FogType.EXPONENTIAL
    fog.density = 0.02
    fog.volumetricEnabled = true
    fog.volumetricTemporal = true
    fog.volumetricDistance = 60
    fog.volumetricAnisotropy = 0.4
    fog.volumetricQuality = FogQuality.MEDIUM
    ```

- **Volume Distance** sets the depth of the grid in world units along the camera
  axis. Shorten it to put more slices near the camera. Beyond the grid, the last
  slice's light contribution stays constant and analytic fog continues.
- **Anisotropy** controls how much brighter the light looks when facing its
  source. At zero, scattering is equal in every direction. The renderer clamps
  the value to the range from 0 to 0.95.
- **Volume Quality** sets how many cells the grid has. Shafts cut by leaves, ribs or the
  bars of a window need the finer ones.

The first active directional light with positive intensity supplies the color
and brightness of the shafts.

Point and spot lights light the fog too: a lamp gets a halo, a spot light a beam in
the shape of its cone or of its [mask](3d-graphics.md#projected-spot-light-masks), with the
colors of the mask. Their shadows cut the beam when the light casts them. The fog takes
the lamps that [light the main camera's view](#more-lights-than-max_lights), and with
[Clustered Lighting](#clustered-lighting) all of its lamps. Within a cell the light of a
lamp is averaged along the sightline, so a small lamp far away keeps its brightness.
How much a lamp shows depends on its intensity, its range and the density around it.

Setting the scene's `LightState` to `OFF` removes the shafts and halos and preserves the
haze. **Fog Color** and **Sky Blend** control the
background haze independently. [Height fog](#height-fog) affects both the
haze and the shafts. All three distance models use world units in the main
volumetric pass, including materials that fall back to an analytic shader.

The main camera uses a grid of volume cells called *froxels*:

| Volume Quality | Cells | RGBA16F texture |
| --- | --- | ---: |
| Low (default) | 128 × 72 × 64 | 4.5 MiB |
| Medium | 192 × 108 × 96 | 15.2 MiB |
| High | 256 × 144 × 128 | 36 MiB |

The work of the compute pass grows with the number of cells: Medium has 3.4 times the
cells of Low, High eight times. Changing the quality at runtime creates the textures
again, so set it when a scene loads. The pass integrates light from the
eye for perspective views or the near plane for orthographic views. Secondary
cameras and planar reflections use analytic fog. UI and underwater views skip
the volume. Devices without compute or compatible 3D storage images keep analytic fog.

#### Temporal reprojection

**Temporal Reprojection** (`volumetricTemporal`) is on by default when
**Volumetric Fog** is enabled. It smooths the edges of light shafts cast by
directional shadows. The renderer allocates the two history textures when
it first uses directional shadows for fog and releases them after 60 unused
frames. Turning temporal reprojection off releases them immediately.

| Fog textures at Low quality | Format | GPU memory |
| --- | --- | ---: |
| Integrated volume | RGBA16F | 4.5 MiB |
| Two visibility histories | RGBA8 | 2 × 2.25 MiB |
| **Total with temporal reprojection** | | **9 MiB** |

With a stationary camera, each froxel combines a repeating cycle of eight
offset shadow samples with a sample at its center. As the camera moves, the
renderer projects each froxel into the previous view. It reuses the shadow
visibility there and reduces its weight where shadows change. Fog density,
light color and intensity still come from the current frame.

A camera switch, a large camera jump, a projection change or a change to
**Volume Distance** resets the history. The first frame uses the center
sample alone. Without directional shadows, the renderer uses single-frame
fog. It also falls back to single-frame fog if RGBA8 storage images or the
temporal shader are unavailable.

!!! tip "Enabling the effect from a script"
    If the saved scene has **Volumetric Fog** or **Temporal Reprojection**
    off, include the corresponding [shader variants](shader-variants.md#volumetric-fog)
    in the export before enabling them at runtime.

## Skybox

Add a **Sky** entity (Skybox component) and assign either a single cubemap texture or six
cube-face textures. The sky is rendered as an infinite background behind opaque geometry.

```cpp
SkyBox sky(&scene);
sky.setTexture("textures/sky_cubemap.png");

// or per-face:
sky.setTextures("daysky",
    "sky/px.png", "sky/nx.png",
    "sky/py.png", "sky/ny.png",
    "sky/pz.png", "sky/nz.png");
```

A sky can also be drawn by a [shader file](shader-files.md#sky) instead of a texture. The
engine ships two, listed in the Sky's Shader row: `shaders/gradient_sky.glsl`, three colors
that meet at the horizon, and `shaders/physical_sky.glsl`, the scene's sun scattered by the
air, for blue days and red sunsets. See [Sky files](shader-files.md#sky-files).

In the editor, the Sky component also exposes **Visible**. When disabled, the sky is not
drawn in the viewport but still generates IBL environment maps for meshes that use them.
Use this when you want reflections and indirect lighting from an environment without
showing the sky dome itself (for example, an interior level with a hidden outdoor HDR
environment).

## Image-based lighting (IBL)

When a scene contains a Sky entity with a valid cubemap texture, or with a
[shader file](shader-files.md#sky) that draws it, the engine builds two environment maps
from that sky:

| Map | Purpose |
| --- | --- |
| **Irradiance** | Diffuse ambient fill — soft colour bounced from every direction |
| **Prefiltered specular** | Glossy reflections — sharper highlights on smooth (low-roughness) surfaces |

These maps follow the glTF-style split-sum approximation used in modern PBR pipelines.
Rough surfaces sample blurrier mips; mirror-like surfaces pick up crisp sky detail.

IBL is **per mesh**. Each mesh has a **Receive IBL** flag (default `false` in new scenes).
Only meshes with this enabled combine punctual lights (directional/point/spot) with the
sky environment. Meshes also need **Receive Lights** enabled and a valid normal (tangent
space for normal maps).

Typical workflow:

1. Add a Sky entity and assign a cubemap or a panorama (`.hdr` or 8-bit), or a sky shader
   file. A shader sky is drawn into a cube map first, and again whenever what it reads
   changes.
2. Select meshes that should reflect the environment (metal, glass, wet stone, etc.).
3. Enable **Receive IBL** on those meshes in the Properties window, or call
   `setReceiveIBL(true)` (Lua: `mesh.receiveIBL = true`) in code.
4. Tune **Roughness** and **Metallic** on the material — low roughness makes reflections
   more obvious.

The material preview sphere in the Properties window updates when **Receive IBL** is
toggled, so you can compare lit-only vs environment-lit looks before play mode.

**Sky Lighting**, in the scene's Properties, scales and tints the light the sky gives: the
diffuse fill and the reflections of meshes, and the light inside water. The sky as drawn, the
sky that water mirrors and the color the [fog](#fog) takes with Sky Blend stay as they are, so
it can brighten the shade at dusk, as an eye opening up, or warm the skylight indoors, as a
camera's white balance does, without touching the sky. Reflection probes keep their own
intensity.

```cpp
scene.setSkyLighting(1.4f, Vector3(1.0f, 0.97f, 0.9f));
```

```lua
scene.skyLightingIntensity = 1.4
scene.skyLightingColor = Vector3(1.0, 0.97, 0.9)
```

!!! note "One sky per scene"
    The render system uses the first Sky component in the scene for both drawing and IBL
    generation. Keep a single active sky environment unless you know you are replacing it.

## Reflection probes

[IBL](#image-based-lighting-ibl) reflects one sky environment everywhere, which reads as
"outdoors" on every surface. A **Reflection Probe** captures the environment *at a point
in the scene* and applies it to meshes inside a box-shaped influence volume — chrome in a
garage reflects the garage, not the sky. Probe reflections are **box-projected**
(parallax-corrected): reflection rays are projected onto the influence box, so the
reflection stays anchored to the room's walls as objects and the camera move, instead of
floating at infinity.

The simplest way to add one is the **Reflection Probe** entry in the Structure panel's
create menu. Size its **Box Size** to the room or area it represents, and enable
**Receive IBL** (plus **Receive Lights**) on the meshes inside — probes use the same
per-mesh opt-in as sky IBL. A Sky is not required: probes supply the specular
(reflection) term on their own, while diffuse ambient still comes from the sky
irradiance when one is present.

### Static and dynamic probes

| Mode | Behaviour |
| --- | --- |
| **Static** | Uses an authored cubemap when one is assigned; otherwise captures the scene once at load (or when **Refresh Probe** is pressed) and keeps that result. |
| **Dynamic** | Re-captures the scene at runtime according to its update policy. |

An authored cubemap is the cheapest option: it is GGX-prefiltered once and cached like
the sky environment. Runtime captures are GGX-prefiltered on the GPU each time they
finish, so rough surfaces get correct blurry reflections from both.

Dynamic probes choose when to re-capture with **Update**:

| Update | When it captures |
| --- | --- |
| **On Load** | Once when the scene starts |
| **On Move** | Whenever the probe entity moves |
| **Interval** | Every **Update Interval** seconds |
| **Manual** | Only when requested — the **Refresh Probe** button in the editor, or setting `needUpdate = true` from code |

Runtime captures share a strict budget of **one cubemap face per frame**: a full refresh
takes six frames, and multiple pending probes take turns. Even several dynamic probes
therefore cost a fraction of a [mirror's](#mirrors-and-planar-reflections) full extra
scene render per frame — the trade-off is latency, not throughput.

### Influence volume and blending

| Property | Purpose |
| --- | --- |
| **Box Size** | The influence volume's size, scaled by the entity's world scale. The box is world-axis-aligned and centred on the entity. |
| **Box Offset** | Moves the influence box in the entity's local space. The cubemap is still captured at the entity origin (shown as a gold marker in the viewport when they differ). |
| **Blend Distance** | Fade band inside the box edges where the probe blends into the sky IBL, hiding the seam at the volume boundary. Runtime blending is limited to the box's smallest half-extent. |
| **Intensity** | Multiplier on the probe's reflection contribution. |
| **Priority** | When influence boxes overlap, the higher-priority probe wins; on a tie, the probe whose centre is nearest the mesh wins. |

The engine picks **one probe per mesh** (using the mesh's world-bounds centre), so keep
volumes room-sized rather than object-sized: a mesh is either inside a probe's box or it
falls back to the sky environment.

### Capture settings

| Property | Purpose |
| --- | --- |
| **Cubemap** | *(static only)* Authored six-face cubemap. Leave empty to capture at load instead. |
| **Resolution** | Capture cubemap face size (16–1024, default 128). The capture is prefiltered into 128-pixel faces, so sizes above 128 make reflections smoother, not sharper. |
| **Near / Far** | Clip planes of the capture cameras. |
| **Include Sky** | Whether the sky (and scene background colour) appears in the capture. |

Individual meshes stay out of captures with **Render in Probes** on the Mesh component
(`renderInReflectionProbes`). Turn it off for geometry wrapped around a probe — a car
body with a probe at its centre, say — which would otherwise fill its own reflection.
The mesh still renders normally everywhere else. Toggling it re-captures every probe in
the scene, because static and non-interval probes keep their baked cubemap until
something invalidates it.

```cpp
// C++: a dynamic probe covering a 12x6x12 room
ReflectionProbe probe(&scene);
probe.setPosition(0.0f, 2.0f, 0.0f);
probe.setBoxSize(12.0f, 6.0f, 12.0f);
probe.setMode(ReflectionProbeMode::DYNAMIC);
probe.setUpdateMode(ReflectionProbeUpdateMode::MANUAL);
probe.refresh();   // manual re-capture from code
```

```lua
local probe = ReflectionProbe(scene)
probe:setPosition(0, 2, 0)
probe:setBoxSize(12, 6, 12)
probe.mode = ReflectionProbeMode.DYNAMIC
probe.updateMode = ReflectionProbeUpdateMode.MANUAL
probe:refresh()   -- manual re-capture from code
```

With [SSR](#screen-space-reflections-ssr) enabled, a ray that finds a hit replaces the
probe's reflection, as it does the sky's. The composite rebuilds up to four probes a
frame, the first ones used by visible objects that receive IBL (two probes sharing a
cubemap take two); an object lit by any other probe keeps its probe reflection, with SSR
added on top.

!!! note "Capture scope and limitations"
    Runtime captures render opaque meshes and (optionally) the sky. Transparent meshes,
    UI, and particles are skipped. Point and spot shadows are reused in captures, but
    directional shadow cascades are fitted to the main camera, so their coverage inside a
    capture can be partial. A probe never appears in its own capture, and captures do not
    include other probes' reflections (no recursion).

## Ambient occlusion (GTAO)

Ambient occlusion darkens creases, corners, and contact areas where ambient
light is naturally blocked. Like Godot, Unity, and Unreal, it modulates only the
**ambient/indirect** term (IBL or global illumination) — direct light from your sun, point,
and spot lights is left untouched — so it reads as soft contact shading rather than a
second shadow.

Doriax computes it in screen space as ground truth ambient occlusion (GTAO). Each frame the
render system runs a small depth pre-pass for the main camera. Along two screen directions per pixel, it finds
the highest surface on each side within the radius, and the part of the hemisphere above
those horizons, weighted toward the surface normal, is what stays lit. A 4×4 pattern turns
the directions from pixel to pixel and a 4×4 blur combines them, leaving out samples across
a depth edge, so occlusion stays on its own surface instead of haloing around silhouettes.
The lit mesh shader multiplies the result into its ambient term.

With compute shaders and RGBA8 storage images, each group of 8 × 8 pixels
shares an 11 × 11 region of depth and occlusion samples for the blur.
If compute is unavailable or the shader is still loading, the engine uses a
fullscreen fragment shader with the same depth weighting. Both paths support
full and half resolution. On Linux, **Auto** prefers the fragment filter at
both resolutions when the OpenGL renderer string contains
`Mesa Intel(R) Graphics (ARL)`. This preference is specific to the tested
renderer. Arc-branded strings that omit this substring and Vulkan devices
use the usual compute selection rules.

Set the GTAO filter in the scene inspector or with `scene.setGTAOFilterPath(FilterPath::COMPUTE)`.
**Compute** overrides the driver preference when supported. **Fragment** always
uses the fullscreen filter. This choice only affects the blur.

GTAO is a scene setting:

```cpp
scene.setGTAOEnabled(true);
scene.setGTAORadius(0.5f);     // how far occluders count (world units)
scene.setGTAOIntensity(1.0f);  // exponent on the visibility
scene.setGTAOThinOccluders(1.0f); // occluders far in front count less
scene.setGTAOHalfResolution(true); // a quarter of the pixels, a little softer
```

```lua
scene.gtaoEnabled = true
scene.gtaoRadius = 0.5
scene.gtaoIntensity = 1.0
scene.gtaoThinOccluders = 1.0
scene.gtaoHalfResolution = true
```

The older SSAO names of these settings (`setSSAOEnabled`, `scene.ssaoEnabled` and the
others) and the `ssao*` keys of older scene files still work, but they are deprecated and
will be removed in a later version.

In the editor, the same controls live under **Scene → Ambient Occlusion (GTAO)** in the
Properties window, including a **Debug View** toggle that renders the raw AO buffer so you
can tune radius and intensity directly.

| Parameter | Effect |
| --- | --- |
| **Radius** | How far occluders count, in world units; they fade out over the last 30% of it. Larger is broader and softer, smaller stays in tight creases. Close to the camera its reach on screen stops at a quarter of the image height |
| **Intensity** | Exponent on the visibility; raise it to make occlusion more pronounced. Around `2` comes closer to ray-traced AO |
| **Thin Occluders** | How soon occluders far in front of a surface stop counting. `0` treats every occluder as solid, which suits dense grass; around `1` keeps chair legs and railings from casting dark halos |
| **Half Resolution** | Computes and blurs the occlusion at half width and height, for about a quarter of the cost, and lit meshes upsample it. The depth pre-pass stays full size |

Because the effect only touches ambient light, it is most visible with a strong ambient
source — raise **Global Illumination Intensity** or use IBL if GTAO looks too subtle in a
scene lit mainly by direct light.

!!! note "Scope and limitations"
    GTAO is computed for the main camera only; other cameras and reflection probe captures
    draw without it, and only what is on screen occludes, so an occluder just past the edge
    of the view casts nothing. Normals are
    reconstructed from depth when GTAO runs alone; when
    [SSR](#screen-space-reflections-ssr) is also enabled GTAO reuses the SSR G-buffer's
    depth **and** geometric normals — a single shared geometry pass, and sharper at
    silhouettes. Enabling GTAO recompiles lit mesh shaders. The depth buffer has no
    thickness, so GTAO cannot tell a chair leg standing in front of the floor from a wall:
    **Thin Occluders** decides how much such occluders count.

## Screen-space reflections (SSR)

![A scene with GTAO and SSR enabled in its settings](../assets/screenshots/editor-gtao-ssr.png)

Screen-space reflections add real-time reflections of on-screen geometry — wet floors,
polished metal, glossy surfaces — by marching the camera depth buffer in screen space and
sampling the lit scene colour where a reflected ray hits. Like Godot and Unity, SSR is
*energy-conserving*: where a ray finds a hit it **replaces** the surface's environment
reflection — the [IBL](#image-based-lighting-ibl) sky or a
[reflection probe](#reflection-probes) — rather than adding on top of it, and where a ray
misses (off-screen or occluded) that reflection remains as the fallback. So SSR refines
what IBL and probes already provide instead of double-counting it.

When SSR is enabled the main camera first renders a small **G-buffer** geometry pre-pass —
packed depth, view-space normal, roughness/metallic, base colour, and the material's
ambient occlusion — then runs three fullscreen passes. [Terrain](terrain.md#pbr-layers) evaluates its painted layers in this
pass too, so a reflective wet patch reflects like one:

1. **March** — reflect the view ray about the G-buffer normal and step it across the
   screen, the same number of pixels each time, until it passes behind on-screen geometry
   (with a binary-search refine). A hit on the back of a surface does not count.
2. **Glossy blur** — blurs the reflection by the surface roughness, so rough materials get
   soft reflections while mirrors stay sharp. Surfaces with a roughness of 0.6 or more get
   none and keep their environment reflection.
3. **Composite** — recomputes the surface's environment specular (the sky, or its probe
   blended over it) and blends the reflection over it with the correct GGX reflectance
   (including metal tint), darkened by the material's ambient occlusion and GTAO as the
   colour pass darkens it, writing the final image. Pixels with nothing reflected skip it.

The opaque colour pass is rendered into an offscreen buffer first so the march has a full
scene-colour image to sample. SSR therefore requires a framebuffer destination — the editor
viewport, a [render-to-texture](#framebuffers-and-render-to-texture) camera, or an engine
framebuffer.

SSR is a scene setting:

```cpp
scene.setSSREnabled(true);
scene.setSSRMaxDistance(8.0f);   // max ray length in view-space units
scene.setSSRThickness(0.5f);     // depth-compare tolerance (view-space units)
scene.setSSRMaxSteps(48);        // most steps of a ray (quality vs cost)
scene.setSSRIntensity(1.0f);     // reflection strength multiplier
scene.setSSRBlur(0.0f);          // extra glossy blur [0..1]
```

```lua
scene.ssrEnabled = true
scene.ssrMaxDistance = 8.0
scene.ssrThickness = 0.5
scene.ssrMaxSteps = 48
scene.ssrIntensity = 1.0
scene.ssrBlur = 0.0
```

In the editor the same controls live under **Scene → Reflections (SSR)** in the Properties
window, plus a **Debug View** dropdown for tuning. **Max Steps** is only set in code.

| Parameter | Effect |
| --- | --- |
| **Max Distance** | How far a reflection ray travels in view space before giving up |
| **Thickness** | Depth tolerance for accepting a hit — smaller is stricter; larger fills gaps but can smear at contacts |
| **Max Steps** | Most steps a ray takes, spread over the pixels it crosses. Raise it if reflections miss thin objects, at more cost. The shader stops at 128 |
| **Intensity** | Overall reflection strength |
| **Glossy Blur** | Blurs reflections beyond what the surface roughness asks for. At `0` the roughness alone decides |

The roughness spreads a reflection by about 1 pixel at 0.1, 4 at 0.2, 9 at 0.3 and 24 at 0.5.
The filter runs across the screen and then down it, so a wide spread stays cheap.
Its compute version checks regions of 16 × 8 pixels.
It includes nearby reflections that can spread into the region, then skips the
Gaussian filter where no reflection can contribute.

The fragment filter runs while the editor builds the compute shader, if the
shader or storage format is unavailable, if the compute pass fails, or if a
script sets **Glossy Blur** above 1. Debug views skip both filters.

**Debug View** renders one G-buffer channel full-screen: `Reflection` (the raw reflection
buffer), `Normal`, `Roughness`, `Metallic`, `Albedo`, or `IBL Specular` (the recomputed
environment term SSR blends against — compare it with the in-scene reflections to confirm
the energy match). `Off` shows the normal render. Per-pixel roughness, metallic, and base
colour come from the material factors and the metallic-roughness / base-colour textures.

!!! note "Scope and limitations"
    SSR is screen-space, so it only reflects what is currently on screen: reflections fade
    out near the screen edges and cannot show off-screen or occluded geometry (IBL fills
    those in). Thin contact lines where an object meets a reflective surface can leave a
    small seam — raise **Max Steps** or lower **Thickness** to tighten it. SSR runs for the
    main camera only and is skipped when there is no framebuffer destination.

## Bloom

Bloom adds a soft glow around the bright parts of the image, such as lamps, emissive
materials and sunlit white walls. It is a scene setting, under **Bloom** in the scene's
Properties:

| Parameter | Effect |
| --- | --- |
| **Threshold** | Brightness where the glow starts, in linear colour: `1` is white. Lower it to make more of the image glow |
| **Knee** | Softens the start below the threshold, as a share of it. `0` cuts hard at the threshold |
| **Intensity** | Strength of the glow |
| **Radius** | How far the glow spreads: `0` keeps it close to the bright parts, `1` spreads it wide |

```cpp
scene.setBloomEnabled(true);
scene.setBloomThreshold(0.8f);
scene.setBloomKnee(0.5f);
scene.setBloomIntensity(1.0f);
scene.setBloomRadius(0.7f);
```

```lua
scene.bloomEnabled = true
scene.bloomThreshold = 0.8
scene.bloomIntensity = 1.0
```

The engine keeps what passes the threshold, blurs it down a chain of half-size images and
back up, and adds the result over the scene. The chain goes down until the smallest image
is about 8 pixels high, so the glow covers the same share of the view at any window size,
and with a fixed game resolution it runs at that resolution. Bloom runs on the scene's
active camera after SSR and before the [post-process passes](#post-processing), which see
the glow. Like them, it renders the scene offscreen, and it skips secondary cameras and
scenes drawn as layers.

!!! note "Brightness range"
    Without [HDR](#hdr-and-tone-mapping) the scene colour is stored with 8 bits per
    channel, so nothing on screen is brighter than white: an emissive material at full
    strength and a white wall in the sun both reach 1. With a threshold near 1 only the
    brightest pixels glow; lower it, or raise **Intensity**, for a stronger glow. With HDR
    on, lights and emissive materials go above 1, and a threshold of about 1 makes only
    those glow.

In **Auto** mode, for render targets with at least 2,073,600 pixels (1920 × 1080), bloom can
use compute shaders for the first reductions. Each 8 × 8 group shares samples
when halving the image. At the first source level with an odd width or height
or fewer than 65,536 pixels, the rest of the chain uses fragment shaders.

Smaller render targets use the fragment filter throughout. This also applies
while the compute shader is loading or if the device lacks the required
storage format. On Linux, **Auto** uses fragment filters for the entire
chain when the OpenGL renderer string contains `Mesa Intel(R) Graphics (ARL)`.
This improved frame throughput on the tested device. Other renderer strings
and Vulkan keep compute for eligible levels.
Both paths use the same threshold, knee and colour conversion.

The bloom filter has its own scene setting. **Fragment** disables compute.
**Compute** skips the driver preference and both pixel thresholds. Odd dimensions,
missing storage support and unavailable shaders still trigger fragment filtering.
For example, in Lua use `scene.bloomFilterPath = FilterPath.COMPUTE` while
leaving `scene.gtaoFilterPath = FilterPath.AUTO`.

An export always ships the bloom shaders, so a script can turn bloom on at any time.

## HDR and tone mapping

With **HDR** on, the main camera draws into a float buffer, so lights and emissive materials
keep the brightness they have above white instead of clipping. Bloom then sees how bright
each part really is, and a **tone curve** brings the result to the screen before the
post-process passes. These are scene settings, under **Tone Mapping** in the scene's
Properties:

| Parameter | Effect |
| --- | --- |
| **HDR** | Float scene colour, 16 bits per channel |
| **Exposure** | Multiplies the brightness before the curve |
| **Curve** | `None` clips at white; `Reinhard` compresses gently and pales bright colours; `ACES` gives film-like contrast and rolls highlights off; `AgX` keeps bright colours neutral as they near white |

```cpp
scene.setHDREnabled(true);
scene.setExposure(1.0f);
scene.setToneMapping(ToneMapping::ACES);
```

```lua
scene.hdrEnabled = true
scene.exposure = 1.0
scene.toneMapping = ToneMapping.ACES
```

The order is the scene, SSR, bloom, then exposure and the curve, then the
[post-process passes](#post-processing), which receive the 0 to 1 image they always did.
Without HDR, exposure and the curve still run on the 8-bit image, and a curve then darkens
pure white a little, since nothing reaches above it. HDR off, exposure 1 and no curve leave
the image as before.

An emissive material goes above white when its Emissive Factor does: the colour picker
takes values above 1, and glTF models bring theirs from `KHR_materials_emissive_strength`.

An export always ships the tone mapping shader, so a script can change HDR, exposure or the
curve at any time.

!!! note "Devices and scope"
    HDR needs float render targets that blend and filter. The desktop backends have
    them; WebGL 2 and older GLES devices may not, and there the scene keeps the 8-bit
    buffer while exposure and the curve still apply. Only the main camera of the main
    scene draws in HDR: secondary cameras, mirrors, probes and scenes drawn as layers stay
    8-bit. UI drawn in the same scene goes through the curve like the rest, so keep a HUD
    in a child scene.

## Post-processing

A scene can run an ordered chain of user **fullscreen passes** over its finished image.
Each pass runs a post-process [shader file](shader-files.md#post-process) or graph picked in
the editor's **Post-processing** scene settings; see
[Custom Shaders — Post-process passes](../editor/custom-shaders.md#post-process-passes).

![A post-process pass drawing outlines and posterized colour over a 3D scene](../assets/screenshots/editor-postprocess.png)

The chain runs on the scene's active camera, after the opaque, transparent, UI, and SSR
passes, [bloom](#bloom) and [tone mapping](#hdr-and-tone-mapping), and before the
fixed-resolution upscale. Enabling it redirects the colour
pass into an offscreen buffer, exactly like SSR does, and the passes ping-pong between two
buffers so a chain of any length costs two render targets. The last pass writes the real
destination — the camera framebuffer, the fixed-resolution target, or the screen.

A pass reads the previous pass's output with `sceneColor()` and may also read depth
(`sceneDepth()`), the normals of the SSR G-buffer (`sceneNormal()`), and ambient occlusion
(`sceneOcclusion()`), as [Shader Files — Post-process](shader-files.md#post-process) shows.
When a pass reads depth while SSR and GTAO are both off, the engine runs the depth pre-pass
for it, so depth-driven effects work on their own.

Values the pass declares with `#pragma param` lines become fields in the scene settings, and
a pass that reads `Engine.resolution` or `Engine.time` gets them from the engine. Scripts
set the values with `Scene.setPostProcessUniform`, which rewrites them without rebuilding
the chain. Component shaders declare their values the same way; see
[Custom Shaders — Shader parameters](../editor/custom-shaders.md#shader-parameters).

!!! note "Scope"
    The chain runs for the scene's active camera only — secondary cameras such as mirrors
    and minimaps skip it, and so does a scene drawn as a layer, where a fullscreen pass
    would overwrite the scene below. Disabled passes are still exported, so a pass can be
    turned back on without recompiling.

## Framebuffers and render-to-texture

A camera can capture its output to a texture instead of the screen — for minimaps,
portals, mirrors, security monitors, or dynamic UI previews. Enable render-to-texture
on the camera and pass its framebuffer wherever a texture is accepted (`Mesh`, `Image`,
`Polygon`, and others have a `setTexture(Framebuffer*)` overload):

```cpp
Camera minimapCam(&scene);
minimapCam.setRenderToTexture(true);
minimapCam.setFramebufferSize(512, 512);

// Use the camera's output as a texture on a UI image
Image preview(&uiScene);
preview.setTexture(minimapCam.getFramebuffer());
```

Pass `nil` (`nullptr` in C++) to these overloads to clear the texture.

In the editor, any **Texture** field can use a camera as its source instead of an image
file: click the camera button on the field (or drag a camera entity from the Structure
panel onto it). The chosen camera is switched to render-to-texture and its output feeds
the slot — the basis for the manual mirror setup below. A camera used this way cannot
also be the scene's main camera.

A texture cannot be read by the pass that draws into it, so a camera leaves out what shows
its own output: the submesh, UI element, points, lines, water or sky whose shader samples
it, while the rest of a mesh still draws. With screen-space reflections, post-processing
or a fixed resolution the scene is drawn into another buffer first, and those objects draw
showing the frame before.

A related mechanism lets the **main camera itself** render offscreen at a fixed
internal resolution that is then upscaled to the window — for pixel-art rendering or
GPU performance scaling. That is a scene setting rather than a camera one; see
[Multiple Resolutions — Fixed resolution](multiple-resolutions.md#fixed-resolution).

### Render layers

Every object is on one or more of 20 render layers, and every camera draws only the layers of its
cull mask. Objects start on layer 1 and cameras draw all 20, so nothing changes until you set
them: put the icons of a minimap on a layer the main camera leaves out, and give the minimap
camera that layer and the ground's.

=== "C++"

    ```cpp
    const uint32_t icons = 1 << 1; // layer 2

    playerIcon.setLayers(icons);
    mainCamera.setCullMask(DEFAULT_CULL_MASK & ~icons);
    minimapCam.setCullMask(icons | 1); // the icons and layer 1
    ```

=== "Lua"

    ```lua
    local icons = 1 << 1 -- layer 2

    playerIcon.layers = icons
    mainCamera.cullMask = 0xFFFFF & ~icons
    minimapCam.cullMask = icons | 1 -- the icons and layer 1
    ```

An object with no [layers](../reference/classes/object.md#layers) of its own follows its
parent, so the layers of a model or a group reach its parts and children, and a child can still
set its own.

Layers choose only what a camera draws:

* **Mirrors and water reflections** have a mask of their own
  ([Mirror.cullMask](../reference/classes/mirror.md#cullmask),
  [Water.reflectionCullMask](../reference/classes/water.md#planarreflection-reflectiondistortion-reflectioncullmask)),
  so a first-person body the main camera leaves out still shows in a mirror. A mirror or water
  the main camera leaves out renders no reflection, which saves its pass.
* **Shadow maps** are shared by every camera: an object a camera leaves out still casts its
  shadow there. Turn off its [castShadows](../reference/classes/mesh.md#castshadows-receiveshadows)
  to remove it.
* **Reflection probes** capture every layer; a mesh stays out with
  [renderInReflectionProbes](../reference/classes/mesh.md#renderinreflectionprobes).
* **UI** the scene's camera does not draw takes no pointer, keyboard or gamepad input.

## Mirrors and planar reflections

A **Mirror** turns a flat surface into a true planar reflection — the kind used for
mirrors, still water, and polished floors. It is built on render-to-texture: the engine
renders the scene a second time from the viewpoint *reflected across the mirror plane*,
then maps that image back onto the surface. For an animated water surface, use
[Water](#water) instead, which has a planar reflection option of its own. While the main
camera does not draw the mirror, hidden or on a [layer](#render-layers) it leaves out, that
second pass is skipped.

The simplest way to add one is the **Mirror** entry in the Structure panel's create menu
(or **Basic shape → Wall** plus a **Mirror** component). This creates an upright
[Wall](../reference/classes/shape.md) whose surface normal faces the camera, with a
`MirrorComponent` already attached. No camera or texture wiring is required — the
component manages its own reflection camera internally.

In code, the [Mirror](../reference/classes/mirror.md) class is the same thing: it derives
from `Shape`, so it builds its own surface and attaches the component in one step.

=== "C++"

    ```cpp
    Mirror mirror(&scene);
    mirror.createWall(10.0f, 10.0f);   // vertical quad, +Z normal (faces the camera)
    mirror.setReceiveLights(false);    // optional: show the reflection unshaded
    ```

=== "Lua"

    ```lua
    local mirror = Mirror(scene)
    mirror:createWall(10.0, 10.0)
    mirror.receiveLights = false
    ```

To make an **existing** mesh reflective instead of creating a new one, use
`Mesh::setAsMirror()`, which works on any flat mesh; pass a normal —
`setAsMirror(Vector3(0, 1, 0))` — when the surface isn't a Wall (for example a floor
created with `createPlane`). Use `removeMirror()` / `isMirror()` to toggle or query it.

### How it works

| Stage | What happens |
| --- | --- |
| Reflected camera | Each frame the active camera is mirrored across the surface plane (entity position + normal). This preserves the handedness flip a real mirror has, so reflected geometry is rendered with **reversed face winding** to stay front-facing. |
| Projective sampling | The surface samples the reflection texture by screen position, not by mesh UVs, so the reflection stays correctly aligned regardless of the surface's size or placement. |
| Oblique clipping | The reflection camera's near plane is bent onto the mirror plane (Lengyel oblique projection), so geometry **behind** the mirror cannot leak into the reflection. The sky is excluded from this clip and reflects normally. |

### Lighting in the reflection

A mirror shows the side of an object that **faces the mirror** — usually not the side
your key light hits. That side is lit only by whatever indirect lighting the scene has,
so a single directional light plus a flat global illumination colour renders it as a
washed-out silhouette: with a white ambient, a pale grey ghost of the object.

This is not a mirror artefact — the reflection is rendered with the same lights as the
main view. The fix is the scene's indirect lighting:

- Enable [**Receive IBL**](../reference/classes/mesh.md#receiveibl) on the reflected
  meshes so their shaded sides take colour from the sky environment instead of a flat
  ambient. This is the closest match to how objects look in the main view.
- Or add a low-intensity fill light pointing back toward the mirror, so the reflected
  side gets some direct light of its own.

The same applies to the mirror surface itself: leaving **Receive Lights** on shades the
reflection with the mirror's own material, while turning it off shows the reflected image
directly.

### The Normal field

`MirrorComponent` exposes a single **Normal** — the reflecting surface direction in the
mesh's local space (default `+Z`, matching a Wall), reachable in scripts as
[`Mirror::normal`](../reference/classes/mirror.md#normal). It is transformed by the
entity's rotation to build the world mirror plane, so rotating the mirror entity orients
the reflection automatically.

!!! tip "If the reflection looks wrong"
    The reflection image is the same whichever way the normal points, but the
    behind-the-mirror clipping depends on its sign. If the reflection is clipped on the
    wrong side (showing geometry that should be hidden, or going mostly empty), flip the
    sign of the **Normal**.

### Cost

A mirror renders the visible scene **one additional time per frame** into its own
off-screen target — the same inherent cost planar reflections have in every engine. Use
them deliberately:

- Prefer one hero mirror / water plane over many.
- A mirror never reflects itself, and reflections of other mirrors are not recursive.
- The reflection target matches the canvas resolution by default; lowering it trades
  sharpness for performance.

## Water

A **Water** entity draws an animated water surface: waves, ripples, reflections,
refraction, foam, and a view from below the surface, all from one component. It has its
own render path, like the sky, so it needs no mesh, material, or camera wiring. Add one
with the **Water** entry of the Structure panel's create menu, or in code with the
[Water](../reference/classes/water.md) class:

=== "C++"

    ```cpp
    Water water(&scene);
    water.setSize(80.0f, 80.0f);
    water.setWaveHeight(0.4f);
    water.setPlanarReflection(true);
    ```

=== "Lua"

    ```lua
    local water = Water(scene)
    water:setSize(80, 80)
    water.waveHeight = 0.4
    water.planarReflection = true
    ```

Every field is listed in [Properties — Water component](../editor/properties.md#water-component).

### Waves and ripples

The surface is a grid **Size** wide (X) and deep (Z), centred on the entity at its
height, with **Subdivisions** cells along each side. It stays level even when the entity is tilted;
moving, rotating, or scaling the entity changes the area it covers. Four **Gerstner
waves** displace the grid, all derived from the wave **Height**, **Length**, **Direction**,
and **Steepness**. They are computed in world space, so scaling the entity never stretches
them, and longer waves travel faster, as they do on deep water. Steepness is lowered
automatically where the crests would fold over.

A wave has to span about four cells of the grid to move it. On a large water with few cells
the shorter waves only shade the surface, as the ripples do, instead of showing up as a
longer wave that flickers. The properties of the Water say so when it happens.

**Adaptive Grid** is the answer for a lake or a sea. The surface becomes rings of cells
around each camera: the inner ones are small enough for the shortest wave, and every ring
has cells twice as large as the one inside it. Kilometres of water take about as many
vertices as a pond, and the waves in front of the camera keep their shape. The rings stand
still in the world while the camera moves, and change from one size to the next little by
little, so nothing jumps.

Small **ripples** come from a tiling normal map (a built-in one unless you assign your
own), sampled in two layers that drift across each other.

#### Ocean

With **Type** set to **Ocean** the surface is no longer four waves but thousands, with the
lengths and directions a wind raises on the open sea. The same Height, Length, Direction,
and Steepness shape it, **Spread** turns the waves away from the wind, and Crest Foam
whitens the crests where the water is squeezed the most.

Each frame the worker threads transform the waves into maps of the surface: three tiles of
different sizes and angles, the shorter waves in the smaller ones, that repeat over the
plane without a visible pattern. The vertex shader moves the grid with them and the
fragment shader lights it, both from mipmaps that match the distance, so a far sea is calm
to the eye instead of sparkling. **Resolution** is the texels across a tile. At 128 the
maps take about 3 ms of one core per frame and 1 MB of upload, at 64 a quarter of that, and
at 256 four times as much. A web build without threads has no workers, so prefer 64 there.

For a sea that changes with the weather, set **Max Length** to the longest the waves will be.
The tiles then fit that length and stay the same while Length moves below it, so the waves
grow without a jump. The finest waves are those of the longest sea.

The engine evaluates the same waves on the CPU, the ocean and the surf included, so
[Water.getHeight](../reference/classes/water.md#getheight-getnormal) and the
[buoyancy](physics.md#buoyancy) of 3D bodies follow the surface the next frame draws.

In the editor the waves hold still while the scene is stopped or paused and move during
Play. An exported game always animates them.

### Surf

**Surf Height** brings waves to the beaches: they rise as they near the shore, break into
foam, run up the sand, and slide back, leaving it wet. No two are alike, nor is one along
the beach, and the first ones reach the side the waves come from.

The water needs to know where the ground is. It looks at the terrains of the scene, and at
the meshes of its **Ground Layers**, from above, and makes three maps around the main
camera, 128, 512, and 2048 units wide: how far the shore is, how deep the water, and how
steep the beach. The maps are made on the worker threads, when the camera leaves their
middle, when the water level moves, and when the ground changes, as while a terrain is
sculpted.

What is ground is up to you, as the water cannot tell a beach from a boat. A terrain counts
by itself. A beach that is a model goes on a [layer](#render-layers) of its own, set in its
Transform, and the same layer is turned on in **Ground Layers**. Leave layer 1 off, since
every object starts on it, boats included. Piers and bridges stay out as well: seen from
above, they would be land. The water's properties warn while the scene has no ground.

Where the waves go follows from the maps. They need open water in front of the beach, about
66 times their height, and they fade where the ground is steeper than about 20 degrees,
until none is left at 40, so a cliff, a pond, or a narrow river has none. The waves of the
open sea calm down in the shallows, and leave the beach to the surf. The wet sand is drawn
by the water, which covers a few units of the beach: with **Refraction** and **Depth
Effects** it darkens the ground it finds there and leaves alone what stands on it. Without
them it works from the maps, with the color of the water alone.

### Reflection and lighting

The water reflects the sky (or the background colour when the scene has no sky), mixed by
a Fresnel term so it reflects more at grazing angles and shows its own colour when looked
into. Scene lights add sun glints and light the water body; with **Receive Shadows** on
and a shadow-casting light in the scene, shadows darken both. The water is fogged like any
mesh when the scene has [Fog](#fog).

**Planar Reflection** reflects the scene as well, through a reflection camera mirrored
across the water plane, like a [Mirror](#mirrors-and-planar-reflections), drawn at half
the canvas resolution. Only the main camera sees it; render-to-texture cameras, mirrors,
and other waters' reflection passes see the water reflect the sky.

### Depth effects

With **Depth Effects** on, the water reads the scene depth for shore foam, soft edges
where it meets geometry, and a tint that deepens with the water under each pixel. The
depth comes from the [SSR](#screen-space-reflections-ssr) G-buffer or the
[GTAO](#ambient-occlusion-gtao) / post-process depth pre-pass when one of them already
ran; otherwise the engine adds a depth pre-pass for the water. Only the main camera has
the scene depth, so other cameras draw the water without these effects.

### Foam

Foam comes from the shore, where the water is shallower than **Shore Foam** (with Depth
Effects), from the [wake](../reference/classes/waterexclusion.md#wakefoam-wakewaves) of a
moving Water Exclusion, and from whitecaps, set by **Crest Foam**. Dense foam covers the
surface; as it thins it opens into cells, leaving a web along their edges that breaks into
flecks. The cells are about a third of a meter across and blend into an even cover where
they would be smaller than a pixel. A shore line narrower than two pixels, as along a hull
seen from afar, spreads over them and gets fainter.

**Foam Scale** sizes the cells: `2` makes them twice as wide, for a stylized look or a large
scene. A **Foam Texture** takes their place on the shore, the wake, the surf, and the
whitecaps alike. It is a tiling grayscale pattern, white where the foam stays the longest as
it thins, and Foam Scale is then the world size of one tile. Most foam textures hold many
bubbles, so they need a few meters.

Whitecaps are short streaks along the crests. They run with the longest wave, come and go,
leave thinner foam behind them, and gather where rougher patches drift through. Their size
follows **Length**, and higher water breaks a little sooner. Far away, where the streaks
would be smaller than a pixel, they blend into the even cover they would leave. A Crest
Foam of `0.05` to `0.15` gives a breezy sea; towards `1` most of the surface is white.

A water's [shader file](../editor/custom-shaders.md#water-shaders) receives its color with
the foam on it.

### Refraction

With **Refraction** on, the scene behind the water shows through it, bent by the ripples
and absorbed by the water it crosses: the clearest channel of the shallow colour fades
over **Depth Fade**, the others faster, and the deep colour fills in the scattered light.
For it, the main camera splits its colour pass in two:

1. Opaque geometry, the sky, and the transparencies on the far side of the water.
2. A copy of that image into a scene-copy target.
3. The water, sampling the copy, then the remaining transparencies.

With [SSR](#screen-space-reflections-ssr) on and a water in view, SSR is composited into
the copy, so its reflections land under the water and the water is drawn over them. An
exported game drawing straight to the screen renders into an offscreen target while a
refracting water is drawn, then copies it to the screen.

Other cameras, and a water with refraction off, show the water alpha-blended over the
scene instead.

#### Caustics

With refraction and **Depth Effects** on, the floor seen through the water carries
**Caustics**: drifting webs of sunlight focused by the waves. The water places them on the
floor it finds in the scene depth, so they follow any geometry under it. They are brightest
in shallow water, fade as it deepens, and scale with the directional light reaching the
surface, so an overcast or night scene shows little of them. **Caustics Scale** is the
world size of one cell of the pattern; set **Caustics** to 0 to turn them off.

### Transparent objects and water

The water writes depth, so a wave hides the trough behind it. Transparent objects —
blended meshes, particles, points, and the texts and images of a 3D scene — are therefore
split per camera: an object entirely on the far side of the surface from the eye, within
the water's area, is drawn before the water and seen through it; everything else,
including an object that crosses the surface, is drawn after it. From under the surface,
texts and images are drawn before the water, so its fade covers them.

### Underwater

When the main camera goes below the surface, inside the water's area, the surface seen
from below shows what is above it through a bright window overhead. Outside that window it
is a mirror: it reflects the bottom, fading into the deep colour with the water in between.
Both read the scene copy of the [refraction](#refraction) with **Depth Effects** on, so they
show what the camera has on screen, and the sky or the deep colour elsewhere. The rest of the scene
fades into the water with distance, using the same shallow colour, deep colour, and
**Depth Fade**. With Depth Effects off the fade is even, as if everything were Depth Fade
away. The fade is a fullscreen pass, which the water's shader file can recolor with
[`getUnderwaterColor`](shader-files.md#water). Turn **Underwater** off on a water to
skip it; while editing, the viewport's **Disable underwater** setting keeps the editor
camera's view clear.

### Water exclusions

A [WaterExclusion](../reference/classes/waterexclusion.md) keeps the water out of a volume,
like a boat floating with its floor below the waterline. The water shader tests the world
position of each fragment against the volumes over the water, so the cut follows the waves,
shows in every view, including reflections and render-to-texture cameras, and leaves the
waves in front of the boat drawn. A box or sphere is tested exactly. A hull, the convex hull
of the entity's meshes, is kept as a 128 × 128 map of its bottom and top seen from above,
one layer per hull in a shared texture array: sloped sides come out within a few
millimetres and straight walls within a texel. Each water draw takes the 8 visible volumes
nearest to the camera.

The same volumes stop the underwater fade for a camera inside them and the buoyancy of the
bodies inside them.

### Cost

| Feature | Extra work |
| --- | --- |
| Grid | `(Subdivisions + 1)²` vertices, displaced in the vertex shader. Adaptive Grid: about as many however large the water is, in a few draws per ring that skip what is out of view. Its triangles get thin toward the horizon, where some pixels are shaded more than once: fewer Subdivisions make it cheaper |
| Ocean | The Fourier transforms on the worker threads and the upload of their maps, once per frame |
| Surf | The shore maps when the camera or the ground moves, and a wave sum per vertex and fragment near a beach |
| Planar Reflection | The visible scene drawn once more, at half resolution |
| Refraction | One copy of the scene per frame, and the main pass split around it |
| Depth Effects | A depth pre-pass, only when GTAO, SSR, and post-process depth are all off |
| Underwater | One fullscreen pass while the camera is below the surface |
| Water Exclusion | A volume test per water fragment, with one texture lookup inside a hull's bounds |

Each water compiles its own [shader variant](shader-variants.md#water) from the features
it uses, and the scene can set a default water shader like it does for other types.

Surf and volumetric fog together take 229 uniform vectors in the fragment shader, and
OpenGL ES 3 and WebGL 2 guarantee only 224: test a scene with both on the phones it is
made for.

## Shaders

Shaders are authored in GLSL and transpiled by the shader builder for each supported
backend. Shader data files are generated at export time.

Each renderable type (Mesh, UI, Points, Lines, Sky, Water) has a built-in shader. A
[shader file](shader-files.md) or [graph](../editor/shader-graphs.md) of the project fills
hooks the built-in shader calls, per material or component, or as a scene-wide default for
that type; the engine keeps driving the variant system, lighting, and the shadow, depth and
G-buffer passes, which run the same hooks, so a mesh that moves vertices or cuts fragments
keeps its shadows in step. A shader set on the material or component wins over the scene
default, which wins over the built-in. The scene's [post-process passes](#post-processing)
run shader files too. See [Custom Shaders](../editor/custom-shaders.md).

By default, built-in skinned variants bind bone matrices through a **storage buffer** (`sbo_skinning`)
on Vulkan, Metal, and Direct3D 11, or through an **unfilterable RGBA32F bone texture**
sampled with `texelFetch` on OpenGL / OpenGL ES. The colour, depth/shadow, and G-buffer
passes share that path, so large skeletons are not capped by a uniform-block size. Shader
reflection keeps the backend-specific storage-buffer bindings, which Metal requires for
validation. The matrices come from the mesh's `SkinComponent`, an array sized by
`MAX_BONES` (default 96); see
[3D Graphics — GLTF compatibility and limits](3d-graphics.md#gltf-compatibility-and-limits).
The editor revisions its compiled shader cache when this built-in shader interface
changes, so an updated editor does not reuse incompatible older skinned variants.

GPU pipeline creation can be deferred by the graphics backend. If a pipeline variant
fails creation or validation, Doriax skips that draw instead of submitting its uniform,
binding, and draw commands against the failed handle. Diagnose the original pipeline
creation message in the Output panel; the dependent validation-error cascade is
suppressed.

Objects with the same shader variant, vertex layout, and render state share one GPU
pipeline, and equal static vertex and index data is uploaded once and shared, so many
copies of a mesh cost one set of GPU resources.

Supported graphics backends (`GraphicBackend` enum):

| Backend constant | Target |
| --- | --- |
| `GLCORE` | Desktop OpenGL 3.3+ |
| `GLES3` | OpenGL ES 3 (Android, WebGL2) |
| `D3D11` | Windows Direct3D 11 |
| `METAL` | macOS and iOS Metal |
| `WGPU` | WebGPU |

## Sprite batching

Sprites drawn one after another share one draw call when they use the same texture,
shader, and blending. A sprite qualifies when it is a single quad drawn unlit: no light
reaches it (the scene has none, or its Mesh has **Receive Lights** off), and its texture
is an image rather than a [framebuffer](#framebuffers-and-render-to-texture). Instanced
meshes, tilemaps, and terrains are drawn on their own and never join a sprite batch.

A batch draws its sprites in world space, with their texture regions and colors in the
vertices. Sprites with a [shader file](shader-files.md) batch with sprites of the same
file, the same parameter values and the same **Max Offset**, unless the file's hooks read
something that changes there: the local position, the object's position or scale, or the
normal; the scene behind; `uv1`, on a sprite with a texture region;
or the vertex color, on a sprite with a color. Those sprites draw one by one.

Batches follow draw order. Without a depth test, as in most 2D scenes, objects draw in
hierarchy order, so keep sprites that share a texture or atlas next to each other: an
object with another texture between them splits the batch.

A sprite that nothing changes keeps a copy of its batch data from frame to frame, so
drawing it costs very little, and moving it only moves its corners. Changing it through
the Sprite or Mesh API, such as a new texture region, color, or flip, makes it take the
copy again on the next update. Only sprites keep a copy: other quads still batch but are
rebuilt every frame, and so are sprites with a shader file, billboards, and sprites whose
entity also has a camera, light, sound, model, or bone component. C++ code that writes a sprite's `MeshComponent`
directly sets `SpriteComponent::needUpdateBatch`, see
[Writing components directly](entity-component-system.md#writing-components-directly).

## GPU instancing

Draw large numbers of identical objects (trees, rocks, enemies) efficiently with mesh
instancing. Each instance has its own transform (and optional color and texture region)
stored in a GPU buffer, eliminating per-draw CPU overhead:

```cpp
mesh.createInstancedMesh();
mesh.setMaxInstances(500);

for (int i = 0; i < 500; i++) {
    mesh.addInstance(Vector3(i * 2.0f, 0, 0), Quaternion(), Vector3(1, 1, 1));
}
```

Instances can be modified later with `updateInstance(index, ...)` and read back with
`getInstance(index)`. Instance transforms may rotate, mirror, and scale non-uniformly;
normals and tangents are transformed correctly, so a tree stretched taller is still lit
as a tree.

Instancing uses geometry on the **same entity** as the instanced mesh. Multi-node GLTF
models that keep child mesh entities will not draw instances until you
[merge static model meshes](3d-graphics.md#merging-static-model-meshes) into the root
(or build instances on a single-mesh entity / basic shape). In the editor, the Instanced
Mesh panel warns when a model still uses the child-mesh layout.

### Distance fade

**Distance Fade** shrinks instances to nothing between **Fade Start** and **Fade End**,
both measured from the camera in the entity's model space. It is a vertex-shader scale,
not a dither: the engine has no temporal anti-aliasing, so a stipple fade reads as dots
on thin foliage. Turning it on selects a different shader variant (`Ifd`), while the two
distances are plain uniforms that can be dragged freely.

On triangle meshes with [SSR](#screen-space-reflections-ssr) off, instances past
**Fade End** are also dropped from the draw list, so they cost neither vertices nor a
fragment. The list keeps a small margin past it and is cut again only once the camera has
moved beyond that margin, not on every frame it moves. The SSR G-buffer still draws every
instance and relies on the vertex scale alone.

Fade is what keeps a field of instances from popping at the edge of its draw distance;
the terrain's [foliage layers](terrain.md#foliage) set it up for themselves from each
layer's draw distance. From script, `Mesh::setDistanceFade` / `setFadeRange` expose the
same controls as the Instanced Mesh panel.

### Culling granularity

An instanced entity is culled as a whole: its bounds are rebuilt from its instances, so
one entity holding a whole forest has a bounding box covering the map and is drawn in
full every frame. Splitting the same instances into one entity per region — the terrain
foliage uses chunks around the camera — gives the frustum something to reject.

That trades against batch size, because instancing batches per model and per entity. A
region that offers every model variation ends up with two or three instances per draw
call. Picking a small subset of the palette per region, deterministically from its
coordinates, keeps the batches large while the whole map still uses every model.

**Cull Instances** (default on) then filters *inside* the entity. The main camera and each
projective shadow atlas slot keep their own instance list. By default the CPU
selects instances inside each frustum, sorts them nearest first and groups them
by [detail level](#mesh-detail-lod). A directional light's list leaves out the ones
whose shadow cannot reach the view.
Mirrors and other render-to-texture cameras still draw the full batch. Turn culling off
when a shader moves instances away from the bounds the CPU computed — those instances
would otherwise vanish as soon as their authored positions leave the frustum. With it off
the entity is not frustum-culled as a whole either, so the batch always reaches the GPU.

**Cull Distance** (default `0` = unlimited) drops instances farther than that many world
units from the main camera from the same culled views, shadow slots included. Unlike
[distance fade](#distance-fade) it is a hard cut that keeps instances full-sized until
they disappear, and it works with custom shaders and the SSR G-buffer. Hide the pop with
[fog](#fog) or a distant representation. It follows **Cull Instances**, so turning that
off disables the distance too.

### GPU culling

For large, opaque, single-submesh batches, enable **GPU Culling** in the
Instanced Mesh panel and leave **Cull Instances** on. This option defaults
to off. In a distance-sorted camera, compute shaders select visible instances
and detail levels for the main camera and projective shadows. The GPU draws
each group with an [indirect command](compute-shaders.md#indirect-drawing).
Within a group the order is unspecified.

When only the camera moves, the renderer reuses the uploaded transforms and
bounds. Editing instances or rebuilding a billboard or fade selection can
require a new upload. The CPU still computes the bounds of the batch as a
whole. Additional cameras such as mirrors draw the full batch.

The output buffer reserves 96 bytes per instance, view and available detail
level, up to 128 MiB per batch. For example, 10,000 instances with four
levels, one main view and three shadow views reserve about 14.6 MiB before
growth headroom. Batches exceeding this budget or one million instances
use CPU selection. The same fallback applies to transparent meshes, meshes
with multiple submeshes, unsupported draws and missing compute shaders.
If buffer allocation or compute dispatch fails, the renderer retries GPU
culling when the instances or their view settings change. Moving the camera
alone does not trigger a retry. Profile representative scenes before enabling
this on many small batches.

### Occlusion culling

Enable **Occlusion Culling** on an instanced mesh with **Cull Instances**
and **GPU Culling** enabled. It defaults to off. The main camera needs
depth testing and a packed depth texture from GTAO, SSR or a water depth
pass in the current frame. The regular **Depth Prepass** alone writes into
the color pass depth attachment and does not provide this texture.

The renderer builds a two-level hierarchical depth buffer (Hi-Z) once for
the main camera. Each 4×4 and 32×32 tile stores the farthest depth. The
compute shader projects an instance's bounding sphere and drops it only
when the nearest possible depth lies behind every overlapping tile.
Near-plane crossings and large footprints stay visible. The depth pass,
shadow maps and other cameras keep their original draw lists.

Use this for opaque, rigid triangle batches with many instances hidden
behind solid surfaces. Skinned or morphed meshes, custom shader files,
distance fades, billboard transforms and pixel snapping can bypass this
step. A missing depth texture, unavailable compute shader or unsupported
R32F storage image keeps the usual [GPU culling](#gpu-culling) result.

Profile before enabling it. Building the hierarchy and testing visibility
adds work even if nothing is hidden. At 1920×1080 the hierarchy uses about
0.56 MiB for a full-resolution depth source. Each batch also needs a separate
color draw list of 96 bytes per instance per active detail level. When the list
grows, the renderer reserves about 50% extra capacity within the remaining
128 MiB batch budget. If the list itself does not fit, the renderer skips
occlusion culling for that batch.

## Wind

Wind is a [shader file](shader-files.md#wind). The scene parameter `Wind.velocity` is
an air velocity in meters per second, set under **Shader Parameters** in the scene
properties once a mesh or a soft body uses it, or from scripts. Meshes sway in it through the engine's
`shaders/wind.glsl` [vertex offset](shader-files.md#vertex-offsets). The lean grows
faster than the wind: against 10 m/s it is about a sixth at 3 m/s and nearly twice at
15 m/s, so light air barely stirs a plant and a gale lays it over. Gusts roll downwind at
the wind's speed, in fronts broken across it. The plant springs and shivers at a pace set
by the air going past, and stays still in calm air. It moves the color, depth and G-buffer
passes alike, so shadows, GTAO and SSR follow, and it moves no physics body. A
[soft body](physics.md#cloth-in-the-wind) with a wind **Factor** feels the same wind and gusts.

```cpp
scene->setShaderParameter("Wind", "velocity", Vector3(5.0f, 0.0f, -2.0f));

grass.setShader("shaders/wind.glsl");
grass.setShaderUniform("windSway", 0.3f);
grass.setShaderUniform("windSwayHeight", 0.5f); // tips bend, the base at y = 0 stays put
grass.setVertexOffsetMax(0.8f);                  // its reach in 15 m/s of wind
```

Terrain [foliage layers](terrain.md) have a **Wind sway** of their own: it runs the same
offset on the layer's instances, bending them up to their tips, with the culling reach set
for winds up to 20 m/s. The sway runs on the scene's update time, so it stops when the game
pauses, and in the editor it holds while the scene is stopped or paused.

## See-through

See-through is a [shader file](shader-files.md#see-through): a mesh whose material uses
`shaders/see_through.glsl` dithers away where it stands between a camera and a target, so a
character behind a tree or a roof stays in view. A script writes the target into the
camera's `SeeThrough` view parameters, usually each frame from the player. The depth
pre-pass and the SSR G-buffer drop the same pixels as the color pass, and shadow maps keep
the whole mesh.

```cpp
house.setShader("shaders/see_through.glsl");

// each frame, round the player's chest, for whichever camera renders the scene
scene->setMainViewShaderParameter("SeeThrough", "target", player.getWorldPosition() + Vector3(0, 0.9f, 0));
scene->setMainViewShaderParameter("SeeThrough", "radius", 2.5f);
```

## Compute skinning

By default the vertex shader blends four bone matrices and deforms each vertex
in every pass. **Scene → Advanced Settings → Compute Skinning** runs that work once per
distinct set of eligible vertex streams when the bone palette changes. Color, depth, shadow and G-buffer
passes reuse the deformed positions, normals and tangents. Depth and shadow
shaders can read positions alone. The CPU still updates bones and bounds.

Hidden meshes and meshes outside all active camera and shadow frusta skip
the compute pass. An off-screen shadow caster can still need skinning.
If the pose changes while culled, the next visible frame uses the latest
pose even if animation has stopped. The CPU still uploads the bone palette.

Try this on characters drawn in several passes and measure frame times on the
target device. The option defaults to off. Even with a simpler detail level,
a compute dispatch processes all vertices in the submesh. Blending in the
vertex shader can be faster, especially with few passes or a small palette.

The extra GPU buffers store four joint indices and weights (32 bytes) and both
the original and deformed vertex data (32 bytes per attribute). This adds 64
bytes per vertex for positions alone, 96 with normals, or 128 with normals and
tangents. At 100,000 vertices the last case costs about 12.2 MiB. Submeshes
of the same mesh that share these attributes, joint indices, weights and
normalization share one allocation and dispatch, even across materials.
Switching off the option releases the buffers at the next draw.

Compute skinning requires a storage buffer for the bone palette. OpenGL and
OpenGL ES use a bone texture and keep vertex shader skinning. The same fallback
applies to morph targets, dynamic vertex data, unsupported attribute formats,
submeshes above one million vertices, a missing or pending shader, and allocation
or dispatch failures. If a script alone enables the option, include the
[skinning shader](shader-variants.md#compute-skinning) in the export.

## Mesh detail (LOD)

Meshes can drop geometric detail as they recede, so a distant prop costs fewer triangles
than the same mesh at the camera. It is **off by default**: every mesh draws its full
geometry and no levels are built. Turning the scene's **Enabled** switch on is the only
step needed; each mesh then follows it unless its **Detail Levels** is turned off.

While the switch is on, the engine builds extra index ranges with
[meshoptimizer](https://github.com/zeux/meshoptimizer) for each mesh —
asynchronously on the thread pool, keyed by a hash of the geometry so identical meshes
share the result — and turning it off frees their GPU buffers. Level 0 is the source;
up to three simplified levels keep roughly 50%, 25%, and 12.5% of the source triangles,
stopping early when a mesh cannot shrink further. `MAX_MESH_LODS` (default 4) is the
compile-time cap.

A detail level is chosen from **projected geometric error**: the simplification's
deviation from the source, in mesh units, is compared with how many world units one
screen pixel spans at that distance. The scene's **Threshold** is how many pixels of
error a simplified mesh may show (default `1`). In the shadow map of a directional or spot
light it is two texels for each of those pixels: with the default, casters stay sharp
enough for the PCF filter.

| Control | Default | Effect |
| --- | --- | --- |
| `Scene::setMeshLodEnabled` | `false` | Master switch; while off no levels are built |
| `Scene::setMeshLodThreshold` | `1.0` | Allowed screen-space error in pixels; lower keeps more detail |
| `Mesh::setLodEnabled` | `true` | Per-mesh opt-out (follows the scene switch); toggling it reloads the mesh |
| `Mesh::setLodBias` | `1.0` | Above 1 keeps detail longer; below 1 drops it sooner |

Terrain and tilemaps keep their own LOD and are not simplified this way. Detail levels
apply to the main camera and to the shadow maps of directional and spot lights; the
shadow maps of point lights, mirrors and other render-to-texture cameras draw the source
mesh. Instanced meshes pick a level *per instance* in those same views.

In the editor the scene controls live under **Scene → Mesh Detail (LOD)** when nothing
is selected, and each mesh has **Detail Levels** / **Detail Bias** on the Mesh component.

```cpp
scene.setMeshLodEnabled(true);
scene.setMeshLodThreshold(1.0f);

mesh.setLodBias(1.5f);       // keep this hero prop sharper than the default
statue.setLodEnabled(false); // this silhouette must never change
```

```lua
scene.meshLodEnabled = true
scene.meshLodThreshold = 1.0

mesh.lodBias = 1.5
statue.lodEnabled = false
```

## Depth prepass

An optional **depth-only pass** runs on the main camera before the opaque colour draws,
writing the same depth the colour pass will test. Later fragments fail the depth test
instead of running the lit mesh shader, so each pixel is shaded once. That pays off when
many opaque surfaces overlap in screen space — dense foliage, layered interiors — and
costs an extra geometry pass when they do not.

The setting is off by default. Toggling it reloads meshes, because the prepass pipelines
are built with each mesh. It runs only for the main camera and only while that camera
has depth testing on; 2D and UI cameras skip it. Shader files run the same hooks in the
prepass as in the color pass, so a mesh that moves its vertices stays consistent; a mesh
that reads the [scene color or depth](shader-files.md#scene-color-and-depth) draws after
the scene and is left out of the prepass.

This is separate from the small depth target GTAO (and some post-process passes) already
build when they need a depth texture. Enabling the scene prepass does not replace those.

In the editor the toggle is **Scene → Depth Prepass**. From script:

```cpp
scene.setDepthPrepassEnabled(true);
```

```lua
scene.depthPrepassEnabled = true
```

## Performance guidelines

| Area | Guideline |
| --- | --- |
| Draw calls | Reduce with instancing, atlases, and shared `.material` files; keep sprites that share a texture next to each other so they [batch](#sprite-batching) |
| Mesh LOD | Turn scene Mesh Detail on for triangle-heavy scenes; raise **Threshold** or lower a mesh's **Detail Bias** to drop triangles sooner |
| Instance culling | Keep **Cull Instances** on unless a shader moves instances off their bounds; split huge batches into regional entities |
| Depth prepass | Enable for heavy opaque overdraw (forests, interiors); leave off when most pixels are shaded once already |
| IBL cost | Environment maps are rebuilt when the sky texture changes, and when a shader sky's light changes by about 1% or one of its parameters at all, at most ten times a second and over a few frames; disable **Receive IBL** on distant or unimportant meshes |
| Shadow casters | Limit shadow-casting lights; cascade only when needed; turn off **Cast Shadows** on grass-scale [terrain foliage](terrain.md#foliage) |
| Transparent objects | Keep transparent draw counts low; sort correctly |
| Tilemaps | Chunk culling is automatic, so map size costs little; a tilemap is capped at 16 383 tiles |
| Mobile shaders | Simplify PBR (skip normal maps, lower cascade count) |
| Render targets | Minimize framebuffer resolution for off-screen effects |
| Mirrors | Each mirror re-renders the scene once per frame; keep one hero reflection and lower its target resolution if needed |
| Water | Keep **Subdivisions** as low as the waves allow; Planar Reflection re-renders the scene and Refraction copies it once per frame |
| GTAO | Adds a depth pre-pass (or reuses the SSR G-buffer) plus an occlusion pass and a depth-aware blur. **Half Resolution** runs them on a quarter of the pixels, the usual choice on integrated and mobile GPUs |
| SSR | Adds a G-buffer geometry pass plus ray marching, a blur by roughness and compositing. Lower **Max Steps** for cost, and it shares its geometry pass with GTAO when both are on |
| Textures | Use compressed formats (ETC2/BC) on mobile/desktop respectively |

The editor footer reports FPS, frame time, draw calls, and triangles for the last drawn
frame. `Engine::getFrameStats()`, in Lua `Engine.frameStats`, returns the same counters. For a repeatable
capture with VSync forced off, use the
[`benchmark`](../editor/command-line.md#benchmark-measure-scene-fps) command.

## See also

- [Camera](../reference/classes/camera.md)
- [Light](../reference/classes/light.md)
- [Material](../reference/classes/material.md)
- [Texture](../reference/classes/texture.md)
- [Fog](../reference/classes/fog.md)
- [Skybox](../reference/classes/skybox.md)
- [ReflectionProbe](../reference/classes/reflectionprobe.md)
- [Water](../reference/classes/water.md)
- [Mesh](../reference/classes/mesh.md)
- [RenderSystem](../reference/classes/rendersystem.md)
