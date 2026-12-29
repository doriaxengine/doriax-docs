---
description: Water API reference (C++ and Lua) — a water surface with Gerstner waves, ripples, reflections, refraction, foam, an underwater view, and height queries.
---

# Water

**Inherits:** [Object](object.md)  
**C++ type:** `Water`

## Description

A water surface: a flat grid at the entity's height, displaced by waves and
shaded with scrolling ripples, sky or planar reflections, refraction of the scene behind
it, shore and crest foam, and a fade seen from below the surface. Constructing a `Water`
attaches a `WaterComponent` to the entity. Water has its own render path, so it is not a
[Mesh](mesh.md) and needs no material, texture, or camera wiring.

The waves are computed in world space, so moving, rotating, or scaling the entity changes
the area the water covers but never stretches the waves. The surface always stays level at
the entity's world height, even when the entity is tilted.

See [Rendering Pipeline — Water](../../manual/rendering-pipeline.md#water) for how the
surface is drawn and what each feature costs.

=== "C++"

    ```cpp
    Water water(&scene);
    water.setPosition(0.0f, -0.5f, 0.0f);
    water.setSize(80.0f, 80.0f);
    water.setWaveHeight(0.4f);
    water.setWaveDirection(30.0f);
    water.setPlanarReflection(true);
    ```

=== "Lua"

    ```lua
    local water = Water(scene)
    water:setPosition(0, -0.5, 0)
    water:setSize(80, 80)
    water.waveHeight = 0.4
    water.waveDirection = 30
    water.planarReflection = true
    ```

A dynamic [Body3D](body3d.md#buoyancy) with a **buoyancy** above `0` floats on the waves
without any script, while the water's own [buoyancy](#buoyancy-buoyancydepth) is on; see
[Physics — Buoyancy](../../manual/physics.md#buoyancy). A [WaterExclusion](waterexclusion.md)
keeps the water out of a boat, a cabin, or a cave.

### Properties

| Type | Name | Default | Langs |
| --- | --- | --- | --- |
| [Vector2](vector2.md) | [size](#size-subdivisions) | `Vector2(50, 50)` | C++ \| Lua |
| unsigned int | [subdivisions](#size-subdivisions) | `128` | C++ \| Lua |
| bool | [adaptiveGrid](#adaptivegrid) | `false` | C++ \| Lua |
| [Vector3](vector3.md) | [shallowColor](#shallowcolor-deepcolor-depthfade) | `Vector3(0.20, 0.62, 0.62)` | C++ \| Lua |
| [Vector3](vector3.md) | [deepColor](#shallowcolor-deepcolor-depthfade) | `Vector3(0.02, 0.13, 0.22)` | C++ \| Lua |
| float | [depthFade](#shallowcolor-deepcolor-depthfade) | `3.0` | C++ \| Lua |
| float | [waveHeight](#waves) | `0.2` | C++ \| Lua |
| float | [waveLength](#waves) | `6.0` | C++ \| Lua |
| float | [waveSpeed](#waves) | `1.0` | C++ \| Lua |
| float | [waveDirection](#waves) | `0.0` | C++ \| Lua |
| float | [waveSteepness](#waves) | `0.6` | C++ \| Lua |
| [WaterWaveType](../enums.md) | [waveType](#wavetype-wavespread-waveresolution) | `WaterWaveType::SIMPLE` | C++ \| Lua |
| float | [maxWaveLength](#maxwavelength) | `0.0` | C++ \| Lua |
| float | [waveSpread](#wavetype-wavespread-waveresolution) | `0.5` | C++ \| Lua |
| unsigned int | [waveResolution](#wavetype-wavespread-waveresolution) | `128` | C++ \| Lua |
| float | [surfHeight](#surfheight-surfperiod-groundmask) | `0.0` | C++ \| Lua |
| float | [surfPeriod](#surfheight-surfperiod-groundmask) | `6.0` | C++ \| Lua |
| uint32_t | [groundMask](#surfheight-surfperiod-groundmask) | `0` | C++ \| Lua |
| float | [normalScale](#ripples) | `4.0` | C++ \| Lua |
| float | [normalStrength](#ripples) | `0.4` | C++ \| Lua |
| float | [rippleSpeed](#ripples) | `0.3` | C++ \| Lua |
| float | [reflectivity](#reflectivity-specularintensity-roughness) | `1.0` | C++ \| Lua |
| float | [specularIntensity](#reflectivity-specularintensity-roughness) | `1.0` | C++ \| Lua |
| float | [roughness](#reflectivity-specularintensity-roughness) | `0.06` | C++ \| Lua |
| bool | [receiveShadows](#receiveshadows) | `true` | C++ \| Lua |
| bool | [planarReflection](#planarreflection-reflectiondistortion-reflectioncullmask) | `false` | C++ \| Lua |
| float | [reflectionDistortion](#planarreflection-reflectiondistortion-reflectioncullmask) | `0.04` | C++ \| Lua |
| uint32_t | [reflectionCullMask](#planarreflection-reflectiondistortion-reflectioncullmask) | `DEFAULT_CULL_MASK` | C++ \| Lua |
| bool | [refraction](#refraction-refractiondistortion) | `true` | C++ \| Lua |
| float | [refractionDistortion](#refraction-refractiondistortion) | `0.03` | C++ \| Lua |
| float | [caustics](#caustics-causticsscale) | `0.5` | C++ \| Lua |
| float | [causticsScale](#caustics-causticsscale) | `2.0` | C++ \| Lua |
| bool | [underwater](#underwater) | `true` | C++ \| Lua |
| bool | [buoyancy](#buoyancy-buoyancydepth) | `true` | C++ \| Lua |
| float | [buoyancyDepth](#buoyancy-buoyancydepth) | `0.0` | C++ \| Lua |
| float | [wakeArea](#wakearea-wakefade) | `64.0` | C++ \| Lua |
| float | [wakeFade](#wakearea-wakefade) | `8.0` | C++ \| Lua |
| bool | [depthEffects](#deptheffects) | `true` | C++ \| Lua |
| [Vector3](vector3.md) | [foamColor](#foamcolor-shorefoam-crestfoam) | `Vector3(1, 1, 1)` | C++ \| Lua |
| float | [foamScale](#setfoamtexture-foamscale) | `1.0` | C++ \| Lua |
| float | [shoreFoam](#foamcolor-shorefoam-crestfoam) | `0.4` | C++ \| Lua |
| float | [crestFoam](#foamcolor-shorefoam-crestfoam) | `0.15` | C++ \| Lua |
| string | [shader](#shader) | `""` | C++ \| Lua |

### Methods

| Type | Name | Langs |
| --- | --- | --- |
| bool | [load](#load) | C++ \| Lua |
| void | [setSize](#size-subdivisions) | C++ \| Lua |
| void | [setShallowColor](#shallowcolor-deepcolor-depthfade) | C++ \| Lua |
| void | [setDeepColor](#shallowcolor-deepcolor-depthfade) | C++ \| Lua |
| void | [setFoamColor](#foamcolor-shorefoam-crestfoam) | C++ \| Lua |
| void | [setFoamTexture](#setfoamtexture-foamscale) | C++ \| Lua |
| void | [setNormalTexture](#ripples) | C++ \| Lua |
| void | [setShaderUniform](#setshaderuniform) | C++ \| Lua |
| Vector4 | [getShaderUniform](#setshaderuniform) | C++ \| Lua |
| bool | [removeShaderUniform](#setshaderuniform) | C++ \| Lua |
| void | [setShaderTexture](#setshadertexture) | C++ \| Lua |
| Texture | [getShaderTexture](#setshadertexture) | C++ \| Lua |
| float | [getHeight](#getheight-getnormal) | C++ \| Lua |
| Vector3 | [getNormal](#getheight-getnormal) | C++ \| Lua |
| [WaterComponent](watercomponent.md) | `getWaterComponent` | Lua |

---

## Property details

### size / subdivisions

* *Setter*: void **setSize**([Vector2](vector2.md) size)
* *Setter*: void **setSize**(const float width, const float depth)
* *Getter*: [Vector2](vector2.md) **getSize**() const
* *Setter*: void **setSubdivisions**(unsigned int subdivisions)
* *Getter*: unsigned int **getSubdivisions**() const

`size` is the width (X) and depth (Z) of the surface, centered on the entity and scaled by
its transform. `subdivisions` is the number of grid cells along each side, capped at
`512`. A wave needs about four cells to move the surface at its full height; below that it
moves it less, down to two cells, where it only shades it. The grid has
`(subdivisions + 1)²` vertices, so raise it only as far as the waves need. Changing either
rebuilds the grid. A lake or a sea that is wide for its waves takes the
[adaptive grid](#adaptivegrid) instead.

---

### adaptiveGrid

* *Setter*: void **setAdaptiveGrid**(bool adaptiveGrid)
* *Getter*: bool **isAdaptiveGrid**() const

Draws the surface as rings of cells around each camera instead of one even grid: the ones
near it are small enough for the shortest wave, and each ring has cells twice as large as
the one inside it. The number of vertices stays about the same however large the water is,
so a sea of kilometres has real waves in front of the camera. `subdivisions` becomes the
cells across each ring: with more of them the waves reach farther and cost more, as the
triangles get thin toward the horizon, where some pixels are shaded more than once.

The water covers the same area, and each camera, mirror, and capture gets its own rings.
On a large water the even grid leaves out the waves shorter than about four of its cells, also
for [getHeight](#getheight-getnormal) and buoyancy, so turning this on can change the heights.

=== "C++"

    ```cpp
    water.setSize(4000.0f, 4000.0f);
    water.setAdaptiveGrid(true);
    ```

=== "Lua"

    ```lua
    water:setSize(4000, 4000)
    water.adaptiveGrid = true
    ```

---

### shallowColor / deepColor / depthFade

* *Setter*: void **setShallowColor**(Vector3 color)
* *Setter*: void **setShallowColor**(const float r, const float g, const float b)
* *Getter*: Vector3 **getShallowColor**() const
* *Setter*: void **setDeepColor**(Vector3 color)
* *Setter*: void **setDeepColor**(const float r, const float g, const float b)
* *Getter*: Vector3 **getDeepColor**() const
* *Setter*: void **setDepthFade**(float depthFade)
* *Getter*: float **getDepthFade**() const

The water colour, in sRGB (stored linear, so the value read back is the sRGB form of the
stored one). Shallow water takes `shallowColor` and turns to `deepColor` as it deepens;
`depthFade` is the depth in world units where the deep colour takes over. Shallower water
is lighter and clearer.

With [refraction](#refraction-refractiondistortion) or the [underwater](#underwater) view,
`shallowColor` is also the tint of the scene seen through the water: its clearest channel
fades out over `depthFade`, and the other channels fade faster, while `deepColor` fills
in the light scattered by the water.

---

### waves

* *Setter*: void **setWaveHeight**(float waveHeight)
* *Setter*: void **setWaveLength**(float waveLength)
* *Setter*: void **setWaveSpeed**(float waveSpeed)
* *Setter*: void **setWaveDirection**(float waveDirection)
* *Setter*: void **setWaveSteepness**(float waveSteepness)
* *Getters*: **getWaveHeight**(), **getWaveLength**(), **getWaveSpeed**(), **getWaveDirection**(), **getWaveSteepness**()

The surface is the sum of four Gerstner waves derived from these values, or thousands of
waves with the [ocean](#wavetype-wavespread-waveresolution) type:

| Property | Meaning |
| --- | --- |
| `waveHeight` | How far the crests rise above the water level, in world units. |
| `waveLength` | Length of the longest wave. The other three are shorter and turned a little away from it. Longer waves also travel faster, as on deep water. |
| `waveSpeed` | Multiplier on the wave travel speed. `0` freezes the waves; a negative value runs them backwards. |
| `waveDirection` | Angle around Y the waves travel toward, `0` = `+X`. Degrees, or radians when [Engine::useDegrees](engine.md#usedegrees) is off. |
| `waveSteepness` | `0` gives round waves, `1` sharp crests. It is lowered automatically where the waves would fold over. |

Wave changes take effect on the next frame without a reload.

---

### waveType / waveSpread / waveResolution

* *Setter*: void **setWaveType**(WaterWaveType waveType)
* *Getter*: WaterWaveType **getWaveType**() const
* *Setter*: void **setWaveSpread**(float waveSpread)
* *Getter*: float **getWaveSpread**() const
* *Setter*: void **setWaveResolution**(unsigned int waveResolution)
* *Getter*: unsigned int **getWaveResolution**() const

`waveType` is how the waves are made, from the same [height, length, speed, direction, and
steepness](#waves):

| Value | Waves |
| --- | --- |
| `WaterWaveType::SIMPLE` | The sum of four waves. It costs almost nothing, and suits lakes, rivers, and stylized seas. |
| `WaterWaveType::OCEAN` | Thousands of waves of every length, as the wind raises them on the open sea. |

In an ocean `waveHeight` is how far the highest crests rise, `waveLength` the length of the
main waves, and `waveDirection` where the wind blows. [crestFoam](#foamcolor-shorefoam-crestfoam)
whitens the crests where the water is squeezed the most, so the foam rides on them.
`waveSpread` turns the waves away from the direction: `0` gives long even crests, `1` waves
that run every way.

The waves are Fourier transforms done on the worker threads, for what is drawn, the
[heights](#getheight-getnormal), and what floats. `waveResolution` is the texels across
their three maps: `64`, `128`, or `256`. More of them repeat farther away and keep finer
waves, and each step costs four times the one before: at `128`, about 3 ms of one core per
frame. A web build without threads does it on the main thread, so prefer `64` there. An
ocean is best with the [adaptive grid](#adaptivegrid).

=== "C++"

    ```cpp
    water.setWaveType(WaterWaveType::OCEAN);
    water.setWaveHeight(1.2f);
    water.setWaveLength(18.0f);
    ```

=== "Lua"

    ```lua
    water.waveType = WaterWaveType.OCEAN
    water.waveHeight = 1.2
    water.waveLength = 18
    ```

---

### maxWaveLength

* *Setter*: void **setMaxWaveLength**(float maxWaveLength)
* *Getter*: float **getMaxWaveLength**() const

The longest `waveLength` an [ocean](#wavetype-wavespread-waveresolution) will have. With it the
length can change while the game runs, as when a storm raises the sea, and the waves grow or
shrink where they are. With `0`, the default, the maps of the waves fit `waveLength` itself, and a
new length makes the surface jump to other waves. The height, speed, and steepness never do.

The maps then keep the finest waves of the longest length, so set it no higher than the game
needs. Each new length works the waves out again: change it in small steps, not on every frame.

=== "C++"

    ```cpp
    water.setMaxWaveLength(30.0f);
    water.setWaveLength(12.0f + 18.0f * storm); // storm goes from 0 to 1
    ```

=== "Lua"

    ```lua
    water.maxWaveLength = 30
    water.waveLength = 12 + 18 * storm -- storm goes from 0 to 1
    ```

---

### surfHeight / surfPeriod / groundMask

* *Setter*: void **setSurfHeight**(float surfHeight)
* *Getter*: float **getSurfHeight**() const
* *Setter*: void **setSurfPeriod**(float surfPeriod)
* *Getter*: float **getSurfPeriod**() const
* *Setter*: void **setGroundMask**(uint32_t groundMask)
* *Getter*: uint32_t **getGroundMask**() const

The waves that come in on a beach: they rise, break into foam, run up the sand, and slide
back, leaving it wet. `surfHeight` is the height they break with, `0` for none, and
`surfPeriod` the seconds between two of them. High waves come from farther away and take
longer, so their period has a minimum: 3.6 seconds for half a unit, 5.1 for one.

The water follows the ground of the scene's [terrains](terrain.md) by itself.
`groundMask` adds the meshes of these [layers](object.md#layers), as a beach that is a
model. It is for what stands still, not for boats or characters.

The surf comes to a shore with about 66 times its height of open water in front of it, and
goes out where the ground is steep: cliffs, ponds, and narrow rivers have none. In shallow
water it takes the place of the waves of the open sea. It is part of the
[heights](#getheight-getnormal), so what floats rides on it. The wet sand and the water
over it look best with [depthEffects](#deptheffects) and
[refraction](#refraction-refractiondistortion). See
[Rendering Pipeline — Surf](../../manual/rendering-pipeline.md#surf).

=== "C++"

    ```cpp
    water.setSurfHeight(0.5f);
    water.setGroundMask(1 << 3); // the beach is a mesh of layer 4
    ```

=== "Lua"

    ```lua
    water.surfHeight = 0.5
    water.groundMask = 1 << 3 -- the beach is a mesh of layer 4
    ```

---

### ripples

* void **setNormalTexture**(const std::string& path)
* *Setter*: void **setNormalScale**(float normalScale)
* *Setter*: void **setNormalStrength**(float normalStrength)
* *Setter*: void **setRippleSpeed**(float rippleSpeed)
* *Getters*: **getNormalScale**(), **getNormalStrength**(), **getRippleSpeed**()

Small ripples come from a tiling normal map, sampled twice in two layers that drift across
each other. An empty path restores the built-in ripple map. A custom map left at the
default Linear filter is sampled with mipmaps, so distant ripples do not shimmer; the
detail they lose there widens the sun highlight instead.

`normalScale` is the world size of one tile, `normalStrength` how much the ripples bend
the lighting and reflections, and `rippleSpeed` how fast the layers drift (world units per
second).

---

### reflectivity / specularIntensity / roughness

* *Setter*: void **setReflectivity**(float reflectivity)
* *Setter*: void **setSpecularIntensity**(float specularIntensity)
* *Setter*: void **setRoughness**(float roughness)
* *Getters*: **getReflectivity**(), **getSpecularIntensity**(), **getRoughness**()

`reflectivity` scales the reflection (sky, or the scene with
[planarReflection](#planarreflection-reflectiondistortion-reflectioncullmask)), `specularIntensity` scales
the sun glints, and `roughness` (`0`–`1`) spreads the highlight: low values give sharp
glints.

Without planar reflection the water reflects the scene's [Sky](skybox.md) (its texture,
colour, and rotation), or the background colour when the scene has no sky, and takes its
ambient light from the sky's environment when IBL is available.

---

### receiveShadows

* *Setter*: void **setReceiveShadows**(bool receiveShadows)
* *Getter*: bool **isReceiveShadows**() const

Shadows of the scene lights darken the sun glints and the light under the surface. Takes
effect only when the scene has a shadow-casting light. Deep, clear water shows shadows
only faintly, because most of its colour is reflected sky.

---

### planarReflection / reflectionDistortion / reflectionCullMask

* *Setter*: void **setPlanarReflection**(bool planarReflection)
* *Getter*: bool **isPlanarReflection**() const
* *Setter*: void **setReflectionDistortion**(float reflectionDistortion)
* *Getter*: float **getReflectionDistortion**() const
* *Setter*: void **setReflectionCullMask**(uint32_t cullMask)
* *Getter*: uint32_t **getReflectionCullMask**() const

Reflects the scene, not only the sky, like a [Mirror](mirror.md): the scene is drawn a
second time, at half resolution, from a camera reflected across the water plane.
`reflectionDistortion` is how much the ripples bend the reflection, and
`reflectionCullMask` the [layers](object.md#layers) it draws: take some out to make it
cheaper.

Only the scene's main camera sees the planar reflection; render-to-texture cameras,
mirrors, and other waters' reflection passes see the water reflect the sky.

---

### refraction / refractionDistortion

* *Setter*: void **setRefraction**(bool refraction)
* *Getter*: bool **isRefraction**() const
* *Setter*: void **setRefractionDistortion**(float refractionDistortion)
* *Getter*: float **getRefractionDistortion**() const

Shows the scene behind the water, bent by the ripples and tinted by the water it crosses
(see [shallowColor](#shallowcolor-deepcolor-depthfade)). The engine copies the scene once
per frame for it. `refractionDistortion` is how much the ripples bend what is seen
through.

Refraction is drawn for the main camera. Other cameras show the water alpha-blended over
the scene instead, as does a water with refraction off.

---

### caustics / causticsScale

* *Setter*: void **setCaustics**(float caustics)
* *Getter*: float **getCaustics**() const
* *Setter*: void **setCausticsScale**(float causticsScale)
* *Getter*: float **getCausticsScale**() const

Brightness of the sunlight patterns on the floor seen through the water; `0` turns them
off. `causticsScale` is the world size of one cell of the pattern. They need
[refraction](#refraction-refractiondistortion) and [depthEffects](#deptheffects), are
brightest in shallow water, and scale with the directional lights reaching the surface.

=== "Lua"

    ```lua
    local water = Water(self.scene, self.entity)
    water.caustics = 0.9
    water.causticsScale = 1.6
    ```

---

### underwater

* *Setter*: void **setUnderwater**(bool underwater)
* *Getter*: bool **isUnderwater**() const

When the main camera goes below the surface, inside the water's area, the scene fades into
the water with distance, using the same [colours and depth fade](#shallowcolor-deepcolor-depthfade),
unless the camera is in a [WaterExclusion](waterexclusion.md).
With [depthEffects](#deptheffects) off the fade is even, as if everything were
`depthFade` away.

With [refraction](#refraction-refractiondistortion) and depth effects on, the surface seen
from below shows a boat or a pier above the water, and mirrors the bottom outside the
window overhead, as far as the camera has them on screen. See
[Rendering Pipeline — Underwater](../../manual/rendering-pipeline.md#underwater).

---

### buoyancy / buoyancyDepth

* *Setter*: void **setBuoyancy**(bool buoyancy)
* *Getter*: bool **isBuoyancy**() const
* *Setter*: void **setBuoyancyDepth**(float buoyancyDepth)
* *Getter*: float **getBuoyancyDepth**() const

`buoyancy` lets the water float the dynamic bodies whose [Body3D buoyancy](body3d.md#buoyancy)
is above `0`; turn it off for water that is only for show. `buoyancyDepth` gives the water
a bottom: a body whose centre of mass goes deeper than that below the surface no longer
floats in it. `0` has no bottom.

Where waters overlap, a body floats in the one with the highest bottom that it is still
above, so a pool with a `buoyancyDepth` over a lake floats only the bodies inside it and the
lake floats the rest. The bottom is not a floor: a body that plunges below it sinks
through, so give a pool a collider too.

=== "Lua"

    ```lua
    local pool = Water(self.scene, self.entity)
    pool.buoyancyDepth = 1.5
    ```

---

### wakeArea / wakeFade

* *Setter*: void **setWakeArea**(float wakeArea)
* *Getter*: float **getWakeArea**() const
* *Setter*: void **setWakeFade**(float wakeFade)
* *Getter*: float **getWakeFade**() const

The wakes of the [Water Exclusions](waterexclusion.md#wakefoam-wakewaves) moving across the
water are kept in a square around what the main camera looks at, `wakeArea` world units on
a side, in 256 × 256 texels: the default 64 resolves a quarter of a unit, enough for the
foam along a small boat. A larger area reaches farther with coarser foam. The square moves
with the camera without moving what it holds; a wake that leaves it is dropped.
`wakeFade` is the seconds a wake takes to fade, foam and waves alike.

On devices that support compute shaders and RGBA16F storage images, the GPU
updates foam and wave crests once per rendered frame while the wake changes.
Each active water uses two 256 × 256 RGBA16F maps (1 MiB total) plus buffers
for the wake shapes. The CPU still tracks each moving object.

If the device lacks support or the `waterwake` shader is unavailable, the CPU
updates the wake and uploads a single RGBA8 map. Both paths use the same
settings. Stopping Play in the editor clears the wake.

---

### depthEffects

* *Setter*: void **setDepthEffects**(bool depthEffects)
* *Getter*: bool **isDepthEffects**() const

Uses the scene depth for shore foam, soft edges where the water meets geometry, and the
shallow-to-deep tint. The depth comes from SSR or GTAO when the scene already has one of
them on; otherwise the engine adds a depth pre-pass for the water. Only the main camera
has the scene depth.

---

### foamColor / shoreFoam / crestFoam

* *Setter*: void **setFoamColor**(Vector3 color)
* *Setter*: void **setFoamColor**(const float r, const float g, const float b)
* *Getter*: Vector3 **getFoamColor**() const
* *Setter*: void **setShoreFoam**(float shoreFoam)
* *Setter*: void **setCrestFoam**(float crestFoam)
* *Getters*: **getShoreFoam**(), **getCrestFoam**()

`foamColor` is in sRGB. `shoreFoam` is the water depth the shore foam covers (needs
[depthEffects](#deptheffects)); `crestFoam` (`0`–`1`) is how much of the surface breaks
into whitecaps, `0` for none. See
[Rendering Pipeline — Foam](../../manual/rendering-pipeline.md#foam) for how the foam is
drawn.

---

### setFoamTexture / foamScale

* *Setter*: void **setFoamTexture**(const std::string& path)
* *Setter*: void **setFoamScale**(float foamScale)
* *Getter*: float **getFoamScale**() const

A tiling texture that shapes the foam in place of the built-in cells: where it is white the
foam stays the longest, and dark parts are covered only where the foam is dense. Red times
alpha is read, so white strokes on a transparent image work too. An empty path brings the
cells back. `foamScale` is the world size of one tile, or of three built-in cells. In an
exported project, a water that only gets its texture from a script needs the
[`Foa` shader variant](../../manual/shader-variants.md#water).

=== "C++"

    ```cpp
    water.setFoamTexture("textures/foam.png");
    water.setFoamScale(4.0f);
    ```

=== "Lua"

    ```lua
    water:setFoamTexture("textures/foam.png")
    water.foamScale = 4
    ```

---

### shader

* *Setter*: void **setShader**(const std::string& path)
* *Getter*: std::string **getShader**() const

Project-relative path of the `water` [shader file](../../manual/shader-files.md#water)
(`.glsl`) or [shader graph](../../editor/shader-graphs.md) (`.shader`). One file fills both
hooks of the water: `getColor` on the surface, and `getUnderwaterColor` on the fade of the
[underwater](#underwater) view. An empty path uses the scene's
[default water shader](scene.md#defaultwatershader), then the built-in. Changing it reloads
the water, and a shader that fails to build draws as the built-in one. The waves stay the
engine's, so [getHeight](#getheight-getnormal) and buoyancy still match the surface. See
[Custom Shaders — Water shaders](../../editor/custom-shaders.md#water-shaders).

---

## Method details

### load

* bool **load**()

Builds the grid and loads the shaders now instead of on the next frame. Not needed in
normal use: the render system loads a water the first time it updates.

---

### setShaderUniform

* `void setShaderUniform(const std::string& name, const Vector4& value)`
* `void setShaderUniform(const std::string& name, const Vector3& value)`
* `void setShaderUniform(const std::string& name, const Vector2& value)`
* `void setShaderUniform(const std::string& name, float value)`
* `Vector4 getShaderUniform(const std::string& name) const`
* `bool removeShaderUniform(const std::string& name)`

Values of the parameters the [shader](#shader) declares with `#pragma param`, by name. The
surface and the underwater fade read the same values. Setting a value only rewrites the
uploaded block, so it can run every frame. Same semantics as
[Mesh.setShaderUniform](mesh.md#setshaderuniform); see
[Custom Shaders — Shader parameters](../../editor/custom-shaders.md#shader-parameters).

---

### setShaderTexture

* `void setShaderTexture(const std::string& name, const Texture& texture)`
* `Texture getShaderTexture(const std::string& name) const`

Sets a texture parameter the [shader](#shader) declares with `#pragma param texture2D` or
`textureCube`, by name (see [Textures](../../manual/shader-files.md#textures)); the surface
and the underwater fade both bind it. An empty [Texture](texture.md) draws the declared
default. Changing it reloads the water. `getShaderTexture` returns the texture set, empty
when none.

=== "C++"

    ```cpp
    water.setShaderTexture("flowMap", Texture("textures/river_flow.png"));
    ```

=== "Lua"

    ```lua
    water:setShaderTexture("flowMap", Texture("textures/river_flow.png"))
    ```

---

### getHeight / getNormal

* float **getHeight**(float x, float z) const
* Vector3 **getNormal**(float x, float z) const

The world height and the unit normal of the surface over the world point `(x, z)`, waves
included. The result matches the surface the next frame draws, so calling it in
`onUpdate` keeps a buoy, a boat without physics, or a camera on the waves:

=== "C++"

    ```cpp
    Vector3 pos = buoy.getPosition();
    pos.y = water.getHeight(pos.x, pos.z);
    buoy.setPosition(pos);
    ```

=== "Lua"

    ```lua
    local pos = buoy.position
    pos.y = water:getHeight(pos.x, pos.z)
    buoy:setPosition(pos)
    ```

Neither call checks the water's area: a point outside it gets the waves as if the water
went on. Both follow the engine's waves, which a [shader file](#shader) does not change.
