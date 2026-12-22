---
description: Fog API reference (C++ and Lua).
---

# Fog

**Inherits:** [EntityHandle](entityhandle.md)  
**C++ type:** `Fog`

## Description

Applies atmospheric fog to a scene. Fog blends the scene's rendered colour towards a fog colour based on the depth of each fragment from the camera, simulating haze, mist, or distance-based visibility falloff.

Linear, exponential and squared-exponential fog all support [height fog](../../manual/rendering-pipeline.md#height-fog) and [volumetric fog](../../manual/rendering-pipeline.md#volumetric-fog).

### Properties

| Type | Name | Default | Langs |
| --- | --- | --- | --- |
| [FogType](#fogtype) | [type](#type) | `LINEAR` | C++ \| Lua |
| Vector3 | [color](#color) | `(0.8, 0.8, 0.8)` | C++ \| Lua |
| float | [density](#density) | `0.01` | C++ \| Lua |
| float | [linearStart](#linearstart-linearend) | `10.0` | C++ \| Lua |
| float | [linearEnd](#linearstart-linearend) | `60.0` | C++ \| Lua |
| float | [skyBlend](#skyblend) | `0.0` | C++ \| Lua |
| bool | [heightEnabled](#heightenabled) | `false` | C++ \| Lua |
| float | [baseHeight](#baseheight) | `0.0` | C++ \| Lua |
| float | [heightFalloff](#heightfalloff) | `0.1` | C++ \| Lua |
| bool | [volumetricEnabled](#volumetricenabled) | `false` | C++ \| Lua |
| bool | [volumetricTemporal](#volumetrictemporal) | `true` | C++ \| Lua |
| float | [volumetricDistance](#volumetricdistance) | `100.0` | C++ \| Lua |
| float | [volumetricAnisotropy](#volumetricanisotropy) | `0.5` | C++ \| Lua |
| [FogQuality](#fogquality) | [volumetricQuality](#volumetricquality) | `LOW` | C++ \| Lua |

### Methods

| Type | Name | Langs |
| --- | --- | --- |
| void | [setType](#type) | C++ |
| void | [setColor](#color) | C++ \| Lua |
| void | [setDensity](#density) | C++ |
| void | [setLinearStart](#linearstart-linearend) | C++ |
| void | [setLinearEnd](#linearstart-linearend) | C++ |
| void | [setLinearStartEnd](#linearstart-linearend) | C++ \| Lua |
| void | [setSkyBlend](#skyblend) | C++ |
| void | [setHeightEnabled](#heightenabled) | C++ |
| void | [setBaseHeight](#baseheight) | C++ |
| void | [setHeightFalloff](#heightfalloff) | C++ |
| void | [setVolumetricEnabled](#volumetricenabled) | C++ |
| void | [setVolumetricTemporal](#volumetrictemporal) | C++ |
| void | [setVolumetricDistance](#volumetricdistance) | C++ |
| void | [setVolumetricAnisotropy](#volumetricanisotropy) | C++ |
| void | [setVolumetricQuality](#volumetricquality) | C++ |
| [FogComponent](fogcomponent.md) | `getFogComponent` | Lua |

## Enumerations

### FogType

* **LINEAR** — Fog increases linearly between `linearStart` and `linearEnd` distances. Full opacity at `linearEnd`.
* **EXPONENTIAL** — Fog uses the formula `exp(-density * d)`. Grows gradually regardless of distance bounds.
* **EXPONENTIALSQUARED** — Fog uses `exp(-(density * d)²)`. More concentrated near objects, faster roll-off.

### FogQuality

* **LOW** — 128 × 72 × 64 volume cells, 4.5 MiB.
* **MEDIUM** — 192 × 108 × 96 cells, 15.2 MiB.
* **HIGH** — 256 × 144 × 128 cells, 36 MiB.

---

## Property details

### type

* *Setter*: void **setType**([FogType](#fogtype) type)
* *Getter*: [FogType](#fogtype) **getType**() const

The fog calculation model.

=== "C++"
    ```cpp
    Fog fog(&scene);
    fog.setType(FogType::LINEAR);
    fog.setColor(Vector3(0.7f, 0.8f, 0.9f));
    fog.setLinearStartEnd(50.0f, 200.0f);
    ```

=== "Lua"
    ```lua
    local fog = Fog(scene)
    fog.type = FogType.LINEAR
    fog.color = Vector3(0.7, 0.8, 0.9)
    fog:setLinearStartEnd(50, 200)
    ```

---

### color

* *Setter*: void **setColor**(Vector3 color)
* *Setter*: void **setColor**(float red, float green, float blue)
* *Getter*: Vector3 **getColor**() const

The fog colour in sRGB. Match this to your sky colour for a natural-looking effect, or let [skyBlend](#skyblend) take the sky's own.

---

### density

* *Setter*: void **setDensity**(float density)
* *Getter*: float **getDensity**() const

The density coefficient for `EXPONENTIAL` and `EXPONENTIALSQUARED` modes. Larger values produce thicker fog.

---

### linearStart / linearEnd

* *Setter*: void **setLinearStart**(float start) / **setLinearEnd**(float end)
* *Setter*: void **setLinearStartEnd**(float start, float end)
* *Getter*: float **getLinearStart**() / **getLinearEnd**() const

The distances where `LINEAR` fog begins and reaches full opacity. With height fog enabled, the shader weights the distance by the density along the ray.

---

### skyBlend

* *Setter*: void **setSkyBlend**(float skyBlend)
* *Getter*: float **getSkyBlend**() const

How much the fog takes the color of the sky behind each point, from 0 (the fog color only) to 1 (the sky's only). Far things then fade into the sky behind them: blue at noon, gold toward a low sun. It reads the sky's lighting maps, so it needs a Sky with a cube map or a [shader file](../../manual/shader-files.md#sky); without one the fog keeps its color.

---

### heightEnabled

* *Setter*: void **setHeightEnabled**(bool heightEnabled)
* *Getter*: bool **getHeightEnabled**() const

Enables distance weighting by height. The path starts at the eye for perspective
cameras and at the near plane for orthographic cameras. Disabling this option
preserves the height settings. Active volumetric fog still uses world distances.

---

### baseHeight

* *Setter*: void **setBaseHeight**(float baseHeight)
* *Getter*: float **getBaseHeight**() const

World Y where the density starts to decrease. At and below this level, the
relative density is 1.

---

### heightFalloff

* *Setter*: void **setHeightFalloff**(float heightFalloff)
* *Getter*: float **getHeightFalloff**() const

Exponential decay per world unit. At height `h` above the base, the relative
density is `exp(-heightFalloff * h)`. The renderer treats negative values as
zero. At zero the density is uniform and distances remain in world units while
`heightEnabled` is true.

---

### volumetricEnabled

* *Setter*: void **setVolumetricEnabled**(bool volumetricEnabled)
* *Getter*: bool **getVolumetricEnabled**() const

Enables light scattering in the fog: from the first active directional light with positive
intensity, whose shadows shape the shafts, and from the point and spot lights that light
the view, as halos and beams with their shadows and masks. See [volumetric fog](../../manual/rendering-pipeline.md#volumetric-fog)
for camera support, examples and export requirements.

---

### volumetricTemporal

* *Setter*: void **setVolumetricTemporal**(bool volumetricTemporal)
* *Getter*: bool **getVolumetricTemporal**() const

Enables [temporal reprojection](../../manual/rendering-pipeline.md#temporal-reprojection)
for directional shadows when `volumetricEnabled` is true. Defaults to `true`.
Setting it to `false` releases the two history textures and keeps volumetric
fog active.

---

### volumetricDistance

* *Setter*: void **setVolumetricDistance**(float volumetricDistance)
* *Getter*: float **getVolumetricDistance**() const

Depth of the volume along the camera axis in world units, limited by the far
plane. Values at or below zero disable the volume. Beyond the last slice,
analytic fog continues with the accumulated light from that slice.

---

### volumetricAnisotropy

* *Setter*: void **setVolumetricAnisotropy**(float volumetricAnisotropy)
* *Getter*: float **getVolumetricAnisotropy**() const

Controls the angular distribution of scattered light. Zero scatters equally in
all directions. Higher values concentrate the light toward its source. The
renderer clamps this value to the range from 0 to 0.95.

---

### volumetricQuality

* *Setter*: void **setVolumetricQuality**([FogQuality](#fogquality) volumetricQuality)
* *Getter*: [FogQuality](#fogquality) **getVolumetricQuality**() const

Cells of the volume. More of them show finer shafts, through leaves or the bars of a
window, for more GPU time and memory. A change creates the fog textures again, so the
scene shows analytic fog for a moment.
