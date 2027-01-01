---
description: Light API reference (C++ and Lua).
---

# Light

**Inherits:** [Object](object.md)  
**C++ type:** `Light`

## Description

Represents a light source in a 3D scene. Doriax supports three light types — directional, point, and spot — all sharing the same `Light` class. The light type determines which properties have effect: a directional light uses `direction` and lights everything however far it is, a point light radiates in all directions with a finite `range`, and a spot light uses `direction` with either cone angles or an optional projected mask.

Shadows are opt-in per-light and render via a shadow map. Cascaded shadow maps (CSM) are available for directional lights to spread shadow quality across a large view distance.

The standard path has `MAX_LIGHTS` (6) slots. When more lights compete for those slots, the renderer selects directional lights first, then the point and spot lights that light the most of the camera's view. See [Rendering Pipeline — More lights than `MAX_LIGHTS`](../../manual/rendering-pipeline.md#more-lights-than-max_lights). [Clustered lighting](../../manual/rendering-pipeline.md#clustered-lighting) adds up to 32 local lights for lit meshes in the main camera.

### Properties

| Type | Name | Default | Langs |
| --- | --- | --- | --- |
| [LightType](#lighttype) | [type](#type) | `DIRECTIONAL` | C++ \| Lua |
| Vector3 | [direction](#direction) | `(0,0,0)` | C++ \| Lua |
| Vector3 | [color](#color) | `(1,1,1)` | C++ \| Lua |
| float | [range](#range) | `0` | C++ \| Lua |
| float | [intensity](#intensity) | `1.0` | C++ \| Lua |
| float | [innerConeAngle](#innerconeangle-outerconeangle) | `80°` | C++ \| Lua |
| float | [outerConeAngle](#innerconeangle-outerconeangle) | `100°` | C++ \| Lua |
| [Texture](texture.md) | [spotMask](#spotmask) | empty | C++ \| Lua (read-only) |
| bool | [shadows](#shadows) | `false` | C++ \| Lua |
| float | [bias](#bias) | `0.002` | C++ \| Lua |
| float | [normalBias](#normalbias) | `2.0` | C++ \| Lua |
| unsigned int | [shadowMapSize](#shadowmapsize) | `2048` | C++ \| Lua |
| float | [cameraNear](#cameranear-camerafar) | `0.1` | C++ \| Lua |
| float | [cameraFar](#cameranear-camerafar) | `10.0` | C++ \| Lua |
| bool | [automaticShadowCamera](#automaticshadowcamera) | `true` | C++ \| Lua |
| unsigned int | [numCascades](#numcascades) | `3` | C++ \| Lua |
| bool | [cascadeBlend](#cascadeblend) | `false` | C++ \| Lua |

### Methods

| Type | Name | Langs |
| --- | --- | --- |
| void | [setType](#type) | C++ \| Lua |
| LightType | [getType](#type) | C++ |
| void | [setDirection](#direction) | C++ \| Lua |
| Vector3 | [getDirection](#direction) | C++ |
| void | [setColor](#color) | C++ \| Lua |
| Vector3 | [getColor](#color) | C++ |
| void | [setRange](#range) | C++ \| Lua |
| float | [getRange](#range) | C++ |
| void | [setIntensity](#intensity) | C++ \| Lua |
| float | [getIntensity](#intensity) | C++ |
| void | [setConeAngle](#innerconeangle-outerconeangle) | C++ \| Lua |
| void | [setInnerConeAngle](#innerconeangle-outerconeangle) | C++ \| Lua |
| float | [getInnerConeAngle](#innerconeangle-outerconeangle) | C++ |
| void | [setOuterConeAngle](#innerconeangle-outerconeangle) | C++ \| Lua |
| float | [getOuterConeAngle](#innerconeangle-outerconeangle) | C++ |
| void | [setSpotMask](#spotmask) | C++ \| Lua |
| void | [clearSpotMask](#spotmask) | C++ \| Lua |
| [Texture](texture.md) | [getSpotMask](#spotmask) | C++ |
| void | [setShadows](#shadows) | C++ \| Lua |
| bool | [isShadows](#shadows) | C++ |
| void | [setBias](#bias) | C++ \| Lua |
| float | [getBias](#bias) | C++ |
| void | [setNormalBias](#normalbias) | C++ \| Lua |
| float | [getNormalBias](#normalbias) | C++ |
| void | [setShadowMapSize](#shadowmapsize) | C++ \| Lua |
| unsigned int | [getShadowMapSize](#shadowmapsize) | C++ |
| void | [setShadowCameraNearFar](#cameranear-camerafar) | C++ \| Lua |
| void | [setCameraNear](#cameranear-camerafar) | C++ \| Lua |
| float | [getCameraNear](#cameranear-camerafar) | C++ |
| void | [setCameraFar](#cameranear-camerafar) | C++ \| Lua |
| float | [getCameraFar](#cameranear-camerafar) | C++ |
| void | [setAutomaticShadowCamera](#automaticshadowcamera) | C++ |
| bool | [isAutomaticShadowCamera](#automaticshadowcamera) | C++ |
| void | [setNumCascades](#numcascades) | C++ \| Lua |
| float | [getNumCascades](#numcascades) | C++ |
| void | [setCascadeBlend](#cascadeblend) | C++ |
| bool | [isCascadeBlend](#cascadeblend) | C++ |
| [LightComponent](lightcomponent.md) | `getLightComponent` | Lua |

## Enumerations

### LightType

* **DIRECTIONAL** - A light that shines uniformly in one direction from infinitely far away, like the sun. Position is irrelevant; only `direction` matters.
* **POINT** - A light that radiates equally in all directions from its world-space position, like a light bulb. Use `range` and `intensity` to control reach.
* **SPOT** - A projected light emanating from its world-space position in the given `direction`. Use `innerConeAngle` and `outerConeAngle` for the default circular cone, or assign a [spotMask](#spotmask) for an arbitrary shape.

---

## Property details

### type

* *Setter*: void **setType**([LightType](#lighttype) type)
* *Getter*: [LightType](#lighttype) **getType**() const

The light model to use. See [LightType](#lighttype) for the available values. Changing the type at run-time is supported.

=== "C++"
    ```cpp
    Light sun(&scene);
    sun.setType(LightType::DIRECTIONAL);
    sun.setDirection(Vector3(-0.5f, -1.0f, -0.5f));
    ```

=== "Lua"
    ```lua
    local sun = Light(scene)
    sun:setType(LightType.DIRECTIONAL)
    sun.direction = Vector3(-0.5, -1.0, -0.5)
    ```

---

### direction

* *Setter*: void **setDirection**(Vector3 direction)
* *Setter*: void **setDirection**(float x, float y, float z)
* *Getter*: Vector3 **getDirection**() const

The normalised direction vector the light shines *towards*. Used by `DIRECTIONAL` and `SPOT` lights.

---

### color

* *Setter*: void **setColor**(Vector3 color)
* *Setter*: void **setColor**(float r, float g, float b)
* *Getter*: Vector3 **getColor**() const

The RGB color of the emitted light, in sRGB. Each channel ranges from `0.0` to `1.0` for standard colours, though values above `1.0` are valid for HDR scenes. It is stored linear internally, so the value read back is the sRGB form of the stored one.

---

### range

* *Setter*: void **setRange**(float range)
* *Getter*: float **getRange**() const

The maximum distance (in world units) at which a `POINT` or `SPOT` light has any effect. `0` sets no limit.

A `DIRECTIONAL` light reaches everything. There, `range` is how far from the camera its shadows are drawn while [automaticShadowCamera](#automaticshadowcamera) is on, and `0` draws them up to the camera's far plane. A shorter distance gives sharper shadows, because the same shadow maps cover less ground.

---

### intensity

* *Setter*: void **setIntensity**(float intensity)
* *Getter*: float **getIntensity**() const

A multiplier applied to the light's [color](#color). `1.0` is the default. Higher values create a brighter light without altering the hue. At `0` the light is off and leaves its slot to another light.

---

### innerConeAngle / outerConeAngle

* *Setter*: void **setConeAngle**(float inner, float outer)
* *Setter*: void **setInnerConeAngle**(float inner)
* *Getter*: float **getInnerConeAngle**() const
* *Setter*: void **setOuterConeAngle**(float outer)
* *Getter*: float **getOuterConeAngle**() const

Define the shape of a `SPOT` light. Each angle is the whole opening of its cone, in degrees (or radians if `Engine::useDegrees` is `false`).

* **innerConeAngle** — the full-brightness cone. Everything inside this angle receives 100 % of the light.
* **outerConeAngle** — the penumbra edge. Light fades to zero between the inner and outer angle.

`setConeAngle()` sets both values at once.

When a [spotMask](#spotmask) is assigned, `outerConeAngle` controls the mask's vertical projection angle and the image aspect ratio controls its width. `innerConeAngle` is ignored until the mask is cleared.

=== "C++"
    ```cpp
    Light torch(&scene);
    torch.setType(LightType::SPOT);
    torch.setConeAngle(15.0f, 40.0f);
    ```

=== "Lua"
    ```lua
    local torch = Light(scene)
    torch:setType(LightType.SPOT)
    torch:setConeAngle(15.0, 40.0)
    ```

---

### spotMask

* *Setter*: void **setSpotMask**(const std::string& path)
* *Setter*: void **setSpotMask**(const std::string& id, [TextureData](texturedata.md) data)
* *Clearer*: void **clearSpotMask**()
* *Getter*: [Texture](texture.md) **getSpotMask**() const

An optional image projected by a `SPOT` light. It replaces the default circular cone attenuation, allowing shapes such as windows, logos, arrows, and soft-edged patterns without a separate spot-shape setting. The `spotMask` property only reads the current mask in either language; `setSpotMask` and `clearSpotMask` are the write path, Lua included.

The light takes the colors of the image, multiplied by its own color: black produces no light, white produces full light. For an image with transparency, alpha alone controls the light intensity. The source aspect ratio is preserved, and spot-light shadows use the same projection frame and aspect ratio.

Camera/framebuffer textures are not supported as spot masks. Call `clearSpotMask()` to return to the normal inner/outer circular cone.

=== "C++"
    ```cpp
    Light projector(&scene);
    projector.setType(LightType::SPOT);
    projector.setOuterConeAngle(50.0f);
    projector.setSpotMask("textures/window-mask.png");

    // Restore the default circular cone.
    projector.clearSpotMask();
    ```

=== "Lua"
    ```lua
    local projector = Light(scene)
    projector:setType(LightType.SPOT)
    projector:setOuterConeAngle(50.0)
    projector:setSpotMask("textures/window-mask.png")

    -- Restore the default circular cone.
    projector:clearSpotMask()
    ```

---

### shadows

* *Setter*: void **setShadows**(bool shadows)
* *Getter*: bool **isShadows**() const

Enables shadow map generation for this light. Shadow casting also requires the caster mesh to have `castShadows` enabled and the receiver mesh to have `receiveShadows` enabled. See the [Mesh](mesh.md) documentation.

---

### bias

* *Setter*: void **setBias**(float bias)
* *Getter*: float **getBias**() const

The shadow-map depth bias added to prevent self-shadowing artefacts (shadow acne). Increase this value if you see acne on surfaces; decrease it if you see shadows detaching from geometry (Peter-panning). A good starting value is `0.005`.

---

### normalBias

* *Setter*: void **setNormalBias**(float normalBias)
* *Getter*: float **getNormalBias**() const

Moves the shadow lookup along the surface normal, in shadow-map texels. It removes the stripes that surfaces almost parallel to the light show, where [bias](#bias) alone would need a value high enough to detach the shadows. Used by `DIRECTIONAL` and `SPOT` lights.

---

### shadowMapSize

* *Setter*: void **setShadowMapSize**(unsigned int size)
* *Getter*: unsigned int **getShadowMapSize**() const

The resolution of the shadow map texture in pixels (e.g. `512`, `1024`, `2048`). Higher values produce sharper shadows at the cost of GPU memory and fillrate. Must be a power of two.

---

### cameraNear / cameraFar

* *Setter*: void **setShadowCameraNearFar**(float nearValue, float farValue)
* *Setter*: void **setCameraNear**(float nearValue)
* *Getter*: float **getCameraNear**() const
* *Setter*: void **setCameraFar**(float farValue)
* *Getter*: float **getCameraFar**() const

The near and far clip planes of the shadow-map camera. Tighten these around the scene geometry to maximise shadow-map precision. `setShadowCameraNearFar()` sets both at once.

The shadows of a `DIRECTIONAL` light reach as far as `cameraFar`. With a perspective camera they start at its near plane, whatever `cameraNear` is.

Setting a new value turns [automaticShadowCamera](#automaticshadowcamera) off, because the automatic camera replaces both planes every frame.

---

### automaticShadowCamera

* *Setter*: void **setAutomaticShadowCamera**(bool automatic)
* *Getter*: bool **isAutomaticShadowCamera**() const

When `true`, the near plane of the shadow-map camera comes from the scene camera and the far plane from the light's [range](#range), or from the scene camera when the range is `0`. Turn it off to set [cameraNear / cameraFar](#cameranear-camerafar) yourself.

---

### numCascades

* *Setter*: void **setNumCascades**(unsigned int numCascades)
* *Getter*: float **getNumCascades**() const

Number of cascades for Cascaded Shadow Maps (CSM). Only relevant for `DIRECTIONAL` lights. More cascades distribute shadow-map resolution more evenly across the view frustum, reducing the "blurry distant shadows" artefact at the cost of additional render passes. From `1` (off) to `4`, the engine's limit.

---

### cascadeBlend

* *Setter*: void **setCascadeBlend**(bool cascadeBlend)
* *Getter*: bool **isCascadeBlend**() const

Fades each cascade into the next over a short band past its split, which hides the line where the shadow resolution changes. Only relevant for `DIRECTIONAL` lights with more than one cascade. It is off by default because the band samples two cascades and the finer one draws more casters.
