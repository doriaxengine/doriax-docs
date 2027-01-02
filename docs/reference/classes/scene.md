---
description: Scene API reference — camera, background, lighting, UI events, and subsystems.
---

# Scene

## Description

A `Scene` is the root container for all objects, systems, and resources in a project. It manages the active camera, background color, global illumination, shadow settings, mesh detail levels, the optional depth prepass, and the update/draw lifecycle. You typically create one or more scenes at startup and set the active one with `Engine::setScene`.

**Inherits:** [EntityRegistry](entityregistry.md)

=== "C++"

    ```cpp
    #include "Doriax.h"
    using namespace doriax;

    Scene scene;

    void MySystem::onUpdate() {
        scene.setBackgroundColor(0.1f, 0.1f, 0.2f);
    }
    ```

=== "Lua"

    ```lua
    local scene = Scene()
    scene:setBackgroundColor(0.1, 0.1, 0.2)
    Engine.setScene(scene)
    ```

### Properties

| Type | Name | Default | Languages |
| --- | --- | --- | --- |
| Vector4 | [backgroundColor](#backgroundcolor) | `(0,0,0,1)` | C++ \| Lua |
| [ShadowQuality](#shadowquality) | [shadowQuality](#shadowquality_1) | `LOW` | C++ \| Lua |
| bool | [clusteredLighting](#clusteredlighting) | `false` | C++ \| Lua |
| bool | [computeSkinning](#computeskinning) | `false` | C++ \| Lua |
| bool | [meshLodEnabled](#meshlodenabled-meshlodthreshold) | `false` | C++ \| Lua |
| float | [meshLodThreshold](#meshlodenabled-meshlodthreshold) | `1.0` | C++ \| Lua |
| bool | [depthPrepassEnabled](#depthprepassenabled) | `false` | C++ \| Lua |
| [LightState](#lightstate) | [lightState](#lightstate_1) | `AUTO` | C++ \| Lua |
| float | [globalIlluminationIntensity](#globalilluminationintensity) | `1.0` | C++ \| Lua |
| Vector3 | [globalIlluminationColor](#globalilluminationcolor) | `(1,1,1)` | C++ \| Lua |
| float | [skyLightingIntensity](#skylightingintensity) | `1.0` | C++ \| Lua |
| Vector3 | [skyLightingColor](#skylightingcolor) | `(1,1,1)` | C++ \| Lua |
| float | [ambientLight2DIntensity](#ambientlight2dintensity) | `1.0` | C++ \| Lua |
| Vector3 | [ambientLight2DColor](#ambientlight2dcolor) | `(1,1,1)` | C++ \| Lua |
| [ShadowQuality](#shadowquality) | [shadow2DQuality](#shadow2dquality) | `LOW` | C++ \| Lua |
| Vector2 | [gravity2D](#gravity2d) | `(0,-9.81)` | C++ \| Lua |
| float | [timeScale](#timescale) | `1.0` | C++ \| Lua |
| bool | [wind2DEnabled](#wind2denabled-wind2dvelocity) | `false` | C++ \| Lua |
| Vector2 | [wind2DVelocity](#wind2denabled-wind2dvelocity) | `(0,0)` | C++ \| Lua |
| Vector3 | [gravity3D](#gravity3d) | `(0,-9.81,0)` | C++ \| Lua |
| bool | [gtaoEnabled](#gtaoenabled) | `false` | C++ \| Lua |
| float | [gtaoRadius](#gtaoradius) | `0.5` | C++ \| Lua |
| float | [gtaoIntensity](#gtaointensity) | `1.0` | C++ \| Lua |
| float | [gtaoThinOccluders](#gtaothinoccluders) | `1.0` | C++ \| Lua |
| bool | [gtaoHalfResolution](#gtaohalfresolution) | `false` | C++ \| Lua |
| bool | [gtaoDebug](#gtaodebug) | `false` | C++ \| Lua |
| bool | [ssrEnabled](#ssrenabled) | `false` | C++ \| Lua |
| float | [ssrMaxDistance](#ssrmaxdistance) | `8.0` | C++ \| Lua |
| float | [ssrThickness](#ssrthickness) | `0.5` | C++ \| Lua |
| int | [ssrMaxSteps](#ssrmaxsteps) | `48` | C++ \| Lua |
| float | [ssrIntensity](#ssrintensity) | `1.0` | C++ \| Lua |
| float | [ssrBlur](#ssrblur) | `0.0` | C++ \| Lua |
| int | [ssrDebugMode](#ssrdebugmode) | `0` | C++ \| Lua |
| bool | [bloomEnabled](#bloomenabled) | `false` | C++ \| Lua |
| float | [bloomThreshold](#bloomthreshold) | `0.8` | C++ \| Lua |
| float | [bloomKnee](#bloomknee) | `0.5` | C++ \| Lua |
| float | [bloomIntensity](#bloomintensity) | `1.0` | C++ \| Lua |
| float | [bloomRadius](#bloomradius) | `0.7` | C++ \| Lua |
| bool | [hdrEnabled](#hdrenabled) | `false` | C++ \| Lua |
| float | [exposure](#exposure) | `1.0` | C++ \| Lua |
| [FilterPath](#filterpath) | [bloomFilterPath](#bloomfilterpath) | `AUTO` | C++ \| Lua |
| [FilterPath](#filterpath) | [gtaoFilterPath](#gtaofilterpath) | `AUTO` | C++ \| Lua |
| [ToneMapping](#tonemapping) | [toneMapping](#tonemapping_1) | `NONE` | C++ \| Lua |
| bool | [fixedResolutionEnabled](#fixedresolutionenabled) | `false` | C++ \| Lua |
| unsigned int | [fixedResolutionWidth](#fixedresolutionwidth-fixedresolutionheight) | `640` | C++ \| Lua |
| unsigned int | [fixedResolutionHeight](#fixedresolutionwidth-fixedresolutionheight) | `360` | C++ \| Lua |
| TextureFilter | [fixedResolutionFilter](#fixedresolutionfilter) | `NEAREST` | C++ \| Lua |
| bool | [fixedResolutionIntegerScale](#fixedresolutionintegerscale-fixedresolutionsmoothscroll) | `false` | C++ \| Lua |
| bool | [fixedResolutionSmoothScroll](#fixedresolutionintegerscale-fixedresolutionsmoothscroll) | `false` | C++ \| Lua |
| float | [fixedResolutionScale](#fixedresolutionscale) | `0` | C++ \| Lua |
| string | [defaultMeshShader](#defaultmeshshader) | `""` | C++ \| Lua |
| string | [defaultUIShader](#defaultuishader) | `""` | C++ \| Lua |
| string | [defaultSkyShader](#defaultskyshader) | `""` | C++ \| Lua |
| string | [defaultPointsShader](#defaultpointsshader) | `""` | C++ \| Lua |
| string | [defaultLinesShader](#defaultlinesshader) | `""` | C++ \| Lua |
| string | [defaultWaterShader](#defaultwatershader) | `""` | C++ \| Lua |
| vector&lt;[PostProcessPass](postprocesspass.md)&gt; | [postProcessPasses](#postprocesspasses) | `{}` | C++ \| Lua |
| [UIEventState](#uieventstate) | [enableUIEvents](#enableuievents) | `NOT_SET` | C++ \| Lua |

### Methods

| Returns | Name | Languages |
| --- | --- | --- |
| void | [load](#load) | C++ \| Lua |
| void | [destroy](#destroy) | C++ \| Lua |
| void | [draw](#draw) | C++ \| Lua |
| void | [update](#update) | C++ \| Lua |
| void | [fixedUpdate](#fixedupdate) | C++ |
| void | [setCamera](#setcamera) | C++ \| Lua |
| Entity | [getCamera](#getcamera) | C++ |
| void | [setViewCamera](#setviewcamera) | C++ |
| Entity | [getRenderCamera](#getrendercamera) | C++ |
| void | [setBackgroundColor](#setbackgroundcolor) | C++ \| Lua |
| Vector4 | [getBackgroundColor](#setbackgroundcolor) | C++ |
| void | [setShadowQuality](#shadowquality_1) | C++ |
| ShadowQuality | [getShadowQuality](#shadowquality_1) | C++ |
| void | [setComputeSkinning](#computeskinning) | C++ |
| bool | [isComputeSkinning](#computeskinning) | C++ |
| void | [setMeshLodEnabled](#meshlodenabled-meshlodthreshold) | C++ |
| bool | [isMeshLodEnabled](#meshlodenabled-meshlodthreshold) | C++ |
| void | [setMeshLodThreshold](#meshlodenabled-meshlodthreshold) | C++ |
| float | [getMeshLodThreshold](#meshlodenabled-meshlodthreshold) | C++ |
| void | [setDepthPrepassEnabled](#depthprepassenabled) | C++ |
| bool | [isDepthPrepassEnabled](#depthprepassenabled) | C++ |
| void | [setLightState](#setlightstate) | C++ |
| LightState | [getLightState](#setlightstate) | C++ |
| void | [setGlobalIllumination](#setglobalillumination) | C++ \| Lua |
| float | [getGlobalIlluminationIntensity](#setglobalillumination) | C++ |
| Vector3 | [getGlobalIlluminationColor](#setglobalillumination) | C++ |
| void | [setSkyLighting](#setskylighting) | C++ \| Lua |
| float | [getSkyLightingIntensity](#setskylighting) | C++ |
| Vector3 | [getSkyLightingColor](#setskylighting) | C++ |
| void | [setAmbientLight2D](#setambientlight2d) | C++ \| Lua |
| float | [getAmbientLight2DIntensity](#setambientlight2d) | C++ |
| Vector3 | [getAmbientLight2DColor](#setambientlight2d) | C++ |
| void | [setShadow2DQuality](#shadow2dquality) | C++ |
| ShadowQuality | [getShadow2DQuality](#shadow2dquality) | C++ |
| void | [setGravity2D](#gravity2d) | C++ \| Lua |
| Vector2 | [getGravity2D](#gravity2d) | C++ |
| void | [setWind2DEnabled](#wind2denabled-wind2dvelocity) | C++ |
| bool | [isWind2DEnabled](#wind2denabled-wind2dvelocity) | C++ |
| void | [setWind2DVelocity](#wind2denabled-wind2dvelocity) | C++ \| Lua |
| Vector2 | [getWind2DVelocity](#wind2denabled-wind2dvelocity) | C++ |
| void | [setGravity3D](#gravity3d) | C++ \| Lua |
| Vector3 | [getGravity3D](#gravity3d) | C++ |
| void | [setShaderParameter](#shader-parameters) | C++ \| Lua |
| Vector4 | [getShaderParameter](#shader-parameters) | C++ \| Lua |
| bool | [clearShaderParameter](#shader-parameters) | C++ \| Lua |
| void | [setShaderParameterDefaults](#shader-parameters) | C++ |
| const ShaderUniformValues& | [getShaderParameterDefaults](#shader-parameters) | C++ |
| void | [setViewShaderParameter](#view-shader-parameters) | C++ \| Lua |
| Vector4 | [getViewShaderParameter](#view-shader-parameters) | C++ \| Lua |
| bool | [clearViewShaderParameter](#view-shader-parameters) | C++ \| Lua |
| void | [setMainViewShaderParameter](#view-shader-parameters) | C++ \| Lua |
| Vector4 | [getMainViewShaderParameter](#view-shader-parameters) | C++ \| Lua |
| bool | [clearMainViewShaderParameter](#view-shader-parameters) | C++ \| Lua |
| void | [setGTAOEnabled](#gtaoenabled) | C++ |
| bool | [isGTAOEnabled](#gtaoenabled) | C++ |
| void | [setGTAORadius](#gtaoradius) | C++ |
| float | [getGTAORadius](#gtaoradius) | C++ |
| void | [setGTAOIntensity](#gtaointensity) | C++ |
| float | [getGTAOIntensity](#gtaointensity) | C++ |
| void | [setGTAOThinOccluders](#gtaothinoccluders) | C++ |
| float | [getGTAOThinOccluders](#gtaothinoccluders) | C++ |
| void | [setGTAOHalfResolution](#gtaohalfresolution) | C++ |
| bool | [isGTAOHalfResolution](#gtaohalfresolution) | C++ |
| void | [setGTAODebug](#gtaodebug) | C++ |
| bool | [isGTAODebug](#gtaodebug) | C++ |
| void | [setSSREnabled](#ssrenabled) | C++ |
| bool | [isSSREnabled](#ssrenabled) | C++ |
| void | [setSSRMaxDistance](#ssrmaxdistance) | C++ |
| float | [getSSRMaxDistance](#ssrmaxdistance) | C++ |
| void | [setSSRThickness](#ssrthickness) | C++ |
| float | [getSSRThickness](#ssrthickness) | C++ |
| void | [setSSRMaxSteps](#ssrmaxsteps) | C++ |
| int | [getSSRMaxSteps](#ssrmaxsteps) | C++ |
| void | [setSSRIntensity](#ssrintensity) | C++ |
| float | [getSSRIntensity](#ssrintensity) | C++ |
| void | [setSSRBlur](#ssrblur) | C++ |
| float | [getSSRBlur](#ssrblur) | C++ |
| void | [setSSRDebugMode](#ssrdebugmode) | C++ |
| int | [getSSRDebugMode](#ssrdebugmode) | C++ |
| void | [setFixedResolutionEnabled](#fixedresolutionenabled) | C++ |
| bool | [isFixedResolutionEnabled](#fixedresolutionenabled) | C++ |
| void | [setFixedResolutionWidth](#fixedresolutionwidth-fixedresolutionheight) | C++ |
| unsigned int | [getFixedResolutionWidth](#fixedresolutionwidth-fixedresolutionheight) | C++ |
| void | [setFixedResolutionHeight](#fixedresolutionwidth-fixedresolutionheight) | C++ |
| unsigned int | [getFixedResolutionHeight](#fixedresolutionwidth-fixedresolutionheight) | C++ |
| void | [setFixedResolutionSize](#fixedresolutionwidth-fixedresolutionheight) | C++ \| Lua |
| void | [setFixedResolutionFilter](#fixedresolutionfilter) | C++ |
| TextureFilter | [getFixedResolutionFilter](#fixedresolutionfilter) | C++ |
| void | [setFixedResolutionIntegerScale](#fixedresolutionintegerscale-fixedresolutionsmoothscroll) | C++ |
| bool | [isFixedResolutionIntegerScale](#fixedresolutionintegerscale-fixedresolutionsmoothscroll) | C++ |
| void | [setFixedResolutionSmoothScroll](#fixedresolutionintegerscale-fixedresolutionsmoothscroll) | C++ |
| bool | [isFixedResolutionSmoothScroll](#fixedresolutionintegerscale-fixedresolutionsmoothscroll) | C++ |
| void | [setFixedResolutionScale](#fixedresolutionscale) | C++ |
| float | [getFixedResolutionScale](#fixedresolutionscale) | C++ |
| void | [setDefaultCustomShader](#defaultmeshshader) | C++ |
| const std::string& | [getDefaultCustomShader](#defaultmeshshader) | C++ |
| void | [setDefaultShaderUniform](#setdefaultshaderuniform) | C++ \| Lua |
| Vector4 | [getDefaultShaderUniform](#setdefaultshaderuniform) | C++ \| Lua |
| bool | [removeDefaultShaderUniform](#setdefaultshaderuniform) | C++ \| Lua |
| void | [setDefaultShaderUniforms](#setdefaultshaderuniform) | C++ |
| const ShaderUniformValues& | [getDefaultShaderUniforms](#setdefaultshaderuniform) | C++ |
| void | [setPostProcessPasses](#postprocesspasses) | C++ |
| vector&lt;PostProcessPass&gt; | [getPostProcessPasses](#postprocesspasses) | C++ |
| void | [setPostProcessUniform](#setpostprocessuniform) | C++ \| Lua |
| Vector4 | [getPostProcessUniform](#setpostprocessuniform) | C++ \| Lua |
| bool | [removePostProcessUniform](#setpostprocessuniform) | C++ \| Lua |
| void | [setPostProcessTexture](#setpostprocesstexture) | C++ \| Lua |
| Texture | [getPostProcessTexture](#setpostprocesstexture) | C++ \| Lua |
| void | [setPostProcessPassEnabled](#setpostprocesspassenabled) | C++ \| Lua |
| bool | [isPostProcessPassEnabled](#setpostprocesspassenabled) | C++ \| Lua |
| void | [enableUIEvents](#enableuievents_1) | C++ |
| bool | [isEnableUIEvents](#isenableuievents) | C++ |
| bool | [canReceiveUIEvents](#canreceiveuievents) | C++ \| Lua |
| void | [updateCameraSize](#updatecamerasize) | C++ \| Lua |
| void | [removeSubscriptionsByTag](#removesubscriptionsbytag) | C++ |

Entity and hierarchy methods — `createEntity`, `destroyEntity`,
[`destroyEntities`](entityregistry.md#destroyentities), `setEntityName` /
`getEntityName`, [`findEntity`](entityregistry.md#findentity),
[`findScript`](entityregistry.md#findscript), `addEntityChild`,
`getEntityList` — are inherited from [EntityRegistry](entityregistry.md).

## Enumerations

### LightState

* **OFF** — Disables all lights in the scene; objects are rendered with no dynamic lighting.
* **ON** — Forces dynamic lighting on regardless of light objects present.
* **AUTO** — Activates lighting automatically when at least one light entity exists in the scene (default).

---

### UIEventState

* **NOT_SET** — Inherits UI event behaviour from the engine default.
* **ENABLED** — This scene receives UI pointer events.
* **DISABLED** — This scene ignores UI pointer events.

---

### ShadowQuality

PCF filter quality of shadow edges, shared by [shadowQuality](#shadowquality) (3D shadow maps) and [shadow2DQuality](#shadow2dquality) (2D lights).

* **NONE** — 1 tap, no filtering (hard edges)
* **LOW** — 3×3 taps in 3D / 5 taps in 2D (default)
* **MEDIUM** — 5×5 taps in 3D / 9 taps in 2D
* **HIGH** — 7×7 taps in 3D / 13 taps in 2D

---

### FilterPath

`AUTO` selects a filter based on the renderer and resolution. `FRAGMENT` forces
fragment filtering. `COMPUTE` requests compute with a fragment fallback for
unsupported levels or unavailable shaders.

### ToneMapping

The curve [toneMapping](#tonemapping_1) brings the scene brightness to the screen with.

* **NONE** — Clips at white (default)
* **REINHARD** — Compresses gently and pales bright colours
* **ACES** — Film-like contrast that rolls highlights off
* **AGX** — Keeps bright colours neutral as they near white

---

### ShaderType

The shader types that can have a scene default, as taken by [setDefaultShaderUniform](#setdefaultshaderuniform). The C++ enum has more values, for the engine's internal passes; Lua exposes only these.

* **MESH** — Mesh components ([defaultMeshShader](#defaultmeshshader))
* **UI** — UI components ([defaultUIShader](#defaultuishader))
* **SKYBOX** — the Sky component ([defaultSkyShader](#defaultskyshader))
* **POINTS** — Points components ([defaultPointsShader](#defaultpointsshader))
* **LINES** — Lines components ([defaultLinesShader](#defaultlinesshader))
* **WATER** — the water surface ([defaultWaterShader](#defaultwatershader))

## Property details

### backgroundColor

* *Setter:* `void setBackgroundColor(Vector4 color)`
* *Getter:* `Vector4 getBackgroundColor() const`

Background clear color for the scene, in RGBA [0, 1] range. Convenience overloads accept `(r, g, b)` or `(r, g, b, a)` floats directly.

---

### shadowQuality

* *Setter:* `void setShadowQuality(ShadowQuality quality)`
* *Getter:* `ShadowQuality getShadowQuality() const`

Filter quality of 3D shadow map edges (PCF kernel size, applied instantly with no shader rebuild):

* **NONE** — 1 tap, hard edges (or performance savings on mobile)
* **LOW** — 3×3 taps (default)
* **MEDIUM** — 5×5 taps
* **HIGH** — 7×7 taps

The same [ShadowQuality](#shadowquality) enum also drives [shadow2DQuality](#shadow2dquality) for 2D lights.

Lua exposes this setting as the `shadowQuality` property:

```lua
scene.shadowQuality = ShadowQuality.MEDIUM
```

There is no separate `shadow3DQuality` Lua property; `shadowQuality` is the 3D shadow quality setting.

---

### clusteredLighting

* *Setter:* `void setClusteredLighting(bool enabled)`
* *Getter:* `bool isClusteredLighting() const`

Set `scene.clusteredLighting = true` in Lua to request [clustered lighting](../../manual/rendering-pipeline.md#clustered-lighting).
Call `scene:isClusteredLightingActive()` in Lua or `scene.isClusteredLightingActive()` in C++
to check whether the last draw built a light grid for the main camera. This
returns false when no extra lights qualified. Individual materials can still
use the standard lighting shader.

---

### computeSkinning

* *Setter:* `void setComputeSkinning(bool enabled)`
* *Getter:* `bool isComputeSkinning() const`

Set `scene.computeSkinning = true` in Lua to request [compute skinning](../../manual/rendering-pipeline.md#compute-skinning).
The getter reports the scene preference. Each submesh can fall back to vertex
shader skinning independently.

---

### meshLodEnabled / meshLodThreshold

* *meshLodEnabled Setter:* `void setMeshLodEnabled(bool enabled)`
* *meshLodEnabled Getter:* `bool isMeshLodEnabled() const`
* *meshLodThreshold Setter:* `void setMeshLodThreshold(float pixels)`
* *meshLodThreshold Getter:* `float getMeshLodThreshold() const`

Scene-wide [mesh detail levels](../../manual/rendering-pipeline.md#mesh-detail-lod). `meshLodEnabled` (default `false`) turns them on: each mesh gets simplified index ranges and draws one once its geometric error projects below `meshLodThreshold` screen pixels (default `1`). While it is off no levels are built, and turning it off frees their GPU buffers. The threshold is clamped to `≥ 0`. Changing either takes effect immediately; a mesh can opt out with [lodEnabled](mesh.md#lodenabled-lodbias).

In the editor these are **Scene → Mesh Detail (LOD)** when nothing is selected.

=== "C++"

    ```cpp
    scene.setMeshLodEnabled(true);
    scene.setMeshLodThreshold(2.0f);
    ```

=== "Lua"

    ```lua
    scene.meshLodEnabled = true
    scene.meshLodThreshold = 2.0
    ```

---

### depthPrepassEnabled

* *Setter:* `void setDepthPrepassEnabled(bool enabled)`
* *Getter:* `bool isDepthPrepassEnabled() const`

Writes a [depth-only pass](../../manual/rendering-pipeline.md#depth-prepass) for the main camera before the opaque colour draws, so overlapping pixels fail the depth test instead of running the lit shader. Off by default. Toggling it reloads meshes (the prepass pipelines are built with each mesh).

=== "C++"

    ```cpp
    scene.setDepthPrepassEnabled(true);
    ```

=== "Lua"

    ```lua
    scene.depthPrepassEnabled = true
    ```

---

### lightState

* *Setter:* `void setLightState(LightState state)`
* *Getter:* `LightState getLightState() const`

Controls whether the render system activates the lighting pass. See [LightState](#lightstate).

---

### globalIlluminationIntensity

Part of [setGlobalIllumination](#setglobalillumination). Controls the brightness of the ambient light applied uniformly across the scene.

---

### globalIlluminationColor

Part of [setGlobalIllumination](#setglobalillumination). Controls the tint of the ambient light (linear color, [0,1] per channel).

---

### skyLightingIntensity

Part of [setSkyLighting](#setskylighting). Scales the ambient light and reflections the sky gives to meshes, and the light inside water.

---

### skyLightingColor

Part of [setSkyLighting](#setskylighting). Tints the ambient light and reflections the sky gives to meshes, and the light inside water, as the sRGB color the Properties picker shows.

---

### ambientLight2DIntensity

Part of [setAmbientLight2D](#setambientlight2d). Controls the brightness of the 2D ambient light applied to 2D-lit objects. Defaults to `1.0` (fully lit), so a scene looks unchanged until you dim it.

---

### ambientLight2DColor

Part of [setAmbientLight2D](#setambientlight2d). Controls the tint of the 2D ambient light.

---

### shadow2DQuality

* *Setter:* `void setShadow2DQuality(ShadowQuality quality)`
* *Getter:* `ShadowQuality getShadow2DQuality() const`

Filter quality of 2D light shadows (PCF taps along the 1D polar shadow map). More taps smooth the **same** penumbra width (set per light by [Light2D — shadowSoftness](light2d.md#shadowsoftness)), removing banding on wide penumbras. Changing it takes effect immediately (no shader rebuild).

* **NONE** — 1 tap, no filtering (hard edges regardless of softness)
* **LOW** — 5 taps (default)
* **MEDIUM** — 9 taps
* **HIGH** — 13 taps

=== "C++"

    ```cpp
    scene.setShadow2DQuality(ShadowQuality::MEDIUM);
    ```

=== "Lua"

    ```lua
    scene.shadow2DQuality = ShadowQuality.MEDIUM
    ```

---

### gravity2D

* *Setters:* `void setGravity2D(Vector2 gravity)`, `void setGravity2D(float x, float y)`
* *Getter:* `Vector2 getGravity2D() const`

Gravity of the **2D physics world** (Box2D), in meters per second squared. Affects every dynamic [Body2D](body2d.md) in the scene, scaled per body by [gravityScale](body2d.md#gravityscale). Independent from [gravity3D](#gravity3d). Changing it at runtime does not wake sleeping bodies. Forwards to the scene's [PhysicsSystem](physicssystem.md). Default `(0, -9.81)`.

=== "C++"

    ```cpp
    scene.setGravity2D(Vector2(0, -20));
    ```

=== "Lua"

    ```lua
    scene.gravity2D = Vector2(0, -20)
    ```

---

### timeScale

* *Setter:* `void setTimeScale(float timeScale)`
* *Getter:* `float getTimeScale() const`

Speed of the time of the scene: `1` by default, `0.2` for slow motion, `2` for twice as fast
and `0` to hold it. It scales the physics, the actions, animations and particles, the water,
the wind and the time of shaders. Each scene has its own, so a HUD in a child scene keeps its
speed. It is never saved, and Stop takes it back to `1`.

The frames and fixed steps come as often as before, and each step covers less time, so slow
motion stays smooth. Scripts, UI and audio keep their time: a script that moves something by
`Engine::getDeltatime()` multiplies it by the time scale to slow down too. At `0` the physics
does not step, and forces applied meanwhile are dropped. A scale under `0.00001` becomes `0`.

=== "C++"

    ```cpp
    scene->setTimeScale(0.2f);
    angle += speed * Engine::getDeltatime() * scene->getTimeScale();
    ```

=== "Lua"

    ```lua
    scene.timeScale = 0.2
    angle = angle + speed * Engine.deltatime * scene.timeScale
    ```

---

### wind2DEnabled / wind2DVelocity

* *Setters:* `void setWind2DEnabled(bool enabled)`, `void setWind2DVelocity(Vector2 velocity)`, `void setWind2DVelocity(float x, float y)`
* *Getters:* `bool isWind2DEnabled() const`, `Vector2 getWind2DVelocity() const`

Air that blows on the **2D physics world**. While it is enabled, every fixed step blows this
velocity, in points per second, on each [Body2D](body2d.md) with
[affectedByWind](body2d.md#affectedbywind-winddrag-windlift-windwake) on, with that body's drag
and lift. A zero velocity is still air: bodies with a drag above zero slow down as they move
through it. Changes apply from the next fixed step, so a script can blow gusts by changing the
velocity. In the editor they are **Wind Enabled** and **Wind Velocity** in the **Physics**
section of a 2D scene's properties. Default off, `(0, 0)`.

Only dynamic bodies move with it, and [Character2D](character2d.md) characters never do. For a
wind that only some bodies feel, or one that changes from place to place, call
[applyWind](body2d.md#applywind) on those bodies instead. It is not the
[wind that sways meshes](../../manual/shader-files.md#wind).

=== "C++"

    ```cpp
    scene.setWind2DEnabled(true);
    scene.setWind2DVelocity(Vector2(256, 0));
    ```

=== "Lua"

    ```lua
    scene.wind2DEnabled = true
    scene.wind2DVelocity = Vector2(256, 0)
    ```

---

### gravity3D

* *Setters:* `void setGravity3D(Vector3 gravity)`, `void setGravity3D(float x, float y, float z)`
* *Getter:* `Vector3 getGravity3D() const`

Gravity of the **3D physics world** (Jolt), in meters per second squared. Affects every dynamic [Body3D](body3d.md) in the scene, scaled per body by [gravityFactor](body3d.md#gravityfactor). Independent from [gravity2D](#gravity2d). Changing it at runtime does not wake sleeping bodies. Forwards to the scene's [PhysicsSystem](physicssystem.md). Default `(0, -9.81, 0)`.

=== "C++"

    ```cpp
    scene.setGravity3D(Vector3(0, -3.7f, 0)); // Mars
    ```

=== "Lua"

    ```lua
    scene.gravity3D = Vector3(0, -3.7, 0) -- Mars
    ```

---

### Shader parameters

* `void setShaderParameter(const std::string& collection, const std::string& name, value)`, where value is a `float`, `Vector2`, `Vector3` or `Vector4`
* `Vector4 getShaderParameter(const std::string& collection, const std::string& name) const`
* `bool clearShaderParameter(const std::string& collection, const std::string& name)`
* `void setShaderParameterDefaults(const ShaderUniformValues& values)` (C++ only)
* `const ShaderUniformValues& getShaderParameterDefaults() const` (C++ only)

Scene values that every shader declaring `#pragma scene <type> Collection.name` reads, such as
the `Wind.velocity` of `shaders/wind.glsl`. `setShaderParameter` sets a runtime value: it
overrides the one saved with the scene and is never saved, and clearing it brings the saved
one back. The saved values are edited in the scene's **Shader Parameters**; the editor and
exported scenes write the whole list, keyed by `Collection.name`, with
`setShaderParameterDefaults`. `getShaderParameter` returns the runtime value, else the
saved one, else zero, in which case a shader reads its declared default. Changing a value
rebuilds no shader. Collection and name take letters, digits and
underscores. See [Shader Files — Declaring parameters](../../manual/shader-files.md#declaring-parameters).

=== "C++"

    ```cpp
    scene.setShaderParameter("Wind", "velocity", Vector3(4.0f, 0, -3.0f)); // 5 m/s
    scene.setShaderParameter("Clip", "height", 2.5f);
    ```

=== "Lua"

    ```lua
    scene:setShaderParameter("Wind", "velocity", Vector3(12, 0, 0))
    scene:clearShaderParameter("Wind", "velocity")
    ```

---

### View shader parameters

* *Setters:* `void setViewShaderParameter(Entity camera, collection, name, value)`, `void setMainViewShaderParameter(collection, name, value)`
* *Getters:* `Vector4 getViewShaderParameter(Entity camera, collection, name) const`, `Vector4 getMainViewShaderParameter(collection, name) const`
* *Removers:* `bool clearViewShaderParameter(Entity camera, collection, name)`, `bool clearMainViewShaderParameter(collection, name)`

Runtime values of `#pragma view <type> Collection.name` parameters, which belong to one camera,
such as the target of `shaders/see_through.glsl`. The main view values go to whichever
camera renders the scene. A camera reads its own runtime value, then the main view's while
it renders the scene, then the value saved on its
[CameraComponent](cameracomponent.md). See
[Shader Files — Where values come from](../../manual/shader-files.md#where-values-come-from).

=== "C++"

    ```cpp
    scene.setMainViewShaderParameter("SeeThrough", "target", player.getWorldPosition() + Vector3(0, 0.9f, 0));
    scene.setMainViewShaderParameter("SeeThrough", "radius", 2.5f);
    ```

=== "Lua"

    ```lua
    scene:setMainViewShaderParameter("SeeThrough", "target", player:getWorldPosition() + Vector3(0, 0.9, 0))
    scene:setViewShaderParameter(minimapCamera.entity, "SeeThrough", "radius", 0)
    ```

---

### gtaoEnabled

* *Setter:* `void setGTAOEnabled(bool enabled)`
* *Getter:* `bool isGTAOEnabled() const`

Enables ambient occlusion, computed in screen space as ground truth ambient occlusion (GTAO). It darkens the ambient/indirect lighting (IBL or global illumination) in creases and contact areas; it does not affect direct light. Toggling it recompiles lit mesh shaders. Applies to the main camera.

---

### gtaoRadius

* *Setter:* `void setGTAORadius(float radius)`
* *Getter:* `float getGTAORadius() const`

How far occluders count, in world units; they fade out over the last 30% of it. Larger values gather occlusion from farther surfaces (broader, softer AO); smaller values keep it to tight contact creases. Close to the camera its reach on screen stops at a quarter of the image height. Default `0.5`.

---

### gtaoIntensity

* *Setter:* `void setGTAOIntensity(float intensity)`
* *Getter:* `float getGTAOIntensity() const`

Strength of the effect, applied as an exponent on the visibility; higher values darken occluded areas more, and around `2` comes closer to ray-traced AO. Default `1.0`.

---

### gtaoThinOccluders

* *Setter:* `void setGTAOThinOccluders(float thinOccluders)`
* *Getter:* `float getGTAOThinOccluders() const`

How soon occluders far in front of a surface stop counting. The depth buffer has no thickness, so a chair leg in front of the floor looks like a wall to GTAO and leaves a dark halo behind it; higher values treat such occluders as thin. `0` treats every occluder as solid, which suits dense grass and foliage; around `1` suits furniture and railings. Default `1.0`.

---

### gtaoHalfResolution

* *Setter:* `void setGTAOHalfResolution(bool halfResolution)`
* *Getter:* `bool isGTAOHalfResolution() const`

Computes and blurs the occlusion at half the width and height, for about a quarter of the cost, and lit meshes upsample it. The depth pre-pass stays at full size. AO comes out a little softer. Default `false`.

---

### gtaoDebug

* *Setter:* `void setGTAODebug(bool debug)`
* *Getter:* `bool isGTAODebug() const`

Debug aid: when enabled, lit meshes output the raw screen-space AO buffer as grayscale instead of their shaded color, so you can inspect and tune the occlusion directly. Not serialized.

---

### ssaoEnabled / ssaoRadius / ssaoIntensity / ssaoHalfResolution / ssaoDebug / ssaoBias

Deprecated names of [gtaoEnabled](#gtaoenabled), [gtaoRadius](#gtaoradius), [gtaoIntensity](#gtaointensity), [gtaoHalfResolution](#gtaohalfresolution) and [gtaoDebug](#gtaodebug), from when the effect was called SSAO; they will be removed in a later version. `ssaoBias` is kept only so older scripts run: GTAO has no bias, so setting it does nothing. In C++ they are `setSSAOEnabled`, `isSSAOEnabled` and so on, marked `[[deprecated]]`. Scene files saved with the `ssao*` keys still load.

---

### ssrEnabled

* *Setter:* `void setSSREnabled(bool ssrEnabled)`
* *Getter:* `bool isSSREnabled() const`

Enables screen-space reflections. SSR reflects on-screen geometry by marching the camera depth/G-buffer, and where it finds a hit it *replaces* the surface's environment reflection (the IBL sky or a reflection probe) rather than adding to it, falling back to that reflection where the ray misses. Requires a framebuffer destination (editor viewport, render-to-texture camera, or engine framebuffer) and applies to the main camera. Toggling it reloads meshes to build the G-buffer shaders.

---

### ssrMaxDistance

* *Setter:* `void setSSRMaxDistance(float maxDistance)`
* *Getter:* `float getSSRMaxDistance() const`

Maximum reflection ray length in view-space units. Longer rays catch more distant reflections at higher cost. Default `8.0`.

---

### ssrThickness

* *Setter:* `void setSSRThickness(float thickness)`
* *Getter:* `float getSSRThickness() const`

Depth-compare tolerance (view-space units) for accepting a ray hit. Smaller is stricter; larger fills gaps but can smear at object contacts. Default `0.5`.

---

### ssrMaxSteps

* *Setter:* `void setSSRMaxSteps(int maxSteps)`
* *Getter:* `int getSSRMaxSteps() const`

Most steps a ray takes across the screen, spread evenly over the pixels it crosses. With fewer steps than pixels, a ray can jump over thin objects; more of them cost more. The shader stops at 128. Default `48`.

---

### ssrIntensity

* *Setter:* `void setSSRIntensity(float intensity)`
* *Getter:* `float getSSRIntensity() const`

Overall reflection strength multiplier applied in the composite. Default `1.0`.

---

### ssrBlur

* *Setter:* `void setSSRBlur(float blur)`
* *Getter:* `float getSSRBlur() const`

Extra glossy blur in `[0..1]`, in proportion to each surface's roughness. At `0` the roughness alone decides: a mirror stays sharp and the reflection softens as the surface gets rougher. Default `0.0`.

---

### ssrDebugMode

* *Setter:* `void setSSRDebugMode(int mode)`
* *Getter:* `int getSSRDebugMode() const`

Debug visualization of the SSR G-buffer, rendered full-screen: `0` off, `1` reflection buffer, `2` normal, `3` roughness, `4` metallic, `5` albedo, `6` IBL specular. Not serialized.

---

### bloomEnabled

* *Setter:* `void setBloomEnabled(bool bloomEnabled)`
* *Getter:* `bool isBloomEnabled() const`

Adds a glow around the bright parts of the image, on the main camera, before the post-process passes. See [Bloom](../../manual/rendering-pipeline.md#bloom). Default `false`.

---

### bloomThreshold

* *Setter:* `void setBloomThreshold(float threshold)`
* *Getter:* `float getBloomThreshold() const`

Linear brightness of the brightest colour channel where the glow starts; `1` is white. Default `0.8`.

---

### bloomKnee

* *Setter:* `void setBloomKnee(float knee)`
* *Getter:* `float getBloomKnee() const`

Soft start below the threshold, as a share of it, in `[0..1]`. `0` cuts hard at the threshold. Default `0.5`.

---

### bloomIntensity

* *Setter:* `void setBloomIntensity(float intensity)`
* *Getter:* `float getBloomIntensity() const`

Strength of the glow added over the image. Default `1.0`.

---

### bloomRadius

* *Setter:* `void setBloomRadius(float radius)`
* *Getter:* `float getBloomRadius() const`

How far the glow spreads, in `[0..1]`: `0` keeps it close to the bright parts, `1` spreads it wide. Default `0.7`.

---

### hdrEnabled

* *Setter:* `void setHDREnabled(bool hdrEnabled)`
* *Getter:* `bool isHDREnabled() const`

Draws the main camera into a float buffer that keeps brightness above white until the tone curve, on devices with float render targets. See [HDR and tone mapping](../../manual/rendering-pipeline.md#hdr-and-tone-mapping). Default `false`.

---

### exposure

* *Setter:* `void setExposure(float exposure)`
* *Getter:* `float getExposure() const`

Linear multiplier of the scene brightness before the tone curve. Default `1.0`.

---

### bloomFilterPath

* *Setter:* `void setBloomFilterPath(FilterPath path)`
* *Getter:* `FilterPath getBloomFilterPath()`

Selects the bloom downsampling filter independently of GTAO.

### gtaoFilterPath

* *Setter:* `void setGTAOFilterPath(FilterPath path)`
* *Getter:* `FilterPath getGTAOFilterPath()`

Selects the GTAO blur filter. Neither setting enables the effect itself.

### toneMapping

* *Setter:* `void setToneMapping(ToneMapping toneMapping)`
* *Getter:* `ToneMapping getToneMapping() const`

The [ToneMapping](#tonemapping) curve from the scene brightness to the screen, applied before the post-process passes. Default `NONE`.

```lua
scene.toneMapping = ToneMapping.ACES
```

---

### fixedResolutionEnabled

* *Setter:* `void setFixedResolutionEnabled(bool fixedResolutionEnabled)`
* *Getter:* `bool isFixedResolutionEnabled() const`

Renders the main camera into an internal buffer of [fixedResolutionWidth × fixedResolutionHeight](#fixedresolutionwidth-fixedresolutionheight) and upscales the result to the view rect, instead of rendering at the window's native resolution. Takes effect only when this scene is the Engine main scene; scenes added as layers always render at native resolution. Letterboxing, input mapping, and object coordinates keep following the canvas and scaling mode. In the editor, the fixed resolution is applied during play mode only. Toggling at runtime rebuilds the scene's render pipelines, which may cause a brief hitch — prefer changing the size instead. See [Multiple Resolutions](../../manual/multiple-resolutions.md#fixed-resolution).

=== "C++"

    ```cpp
    scene.setFixedResolutionSize(320, 180);
    scene.setFixedResolutionFilter(TextureFilter::NEAREST);
    scene.setFixedResolutionEnabled(true);
    ```

=== "Lua"

    ```lua
    scene:setFixedResolutionSize(320, 180)
    scene.fixedResolutionFilter = TextureFilter.NEAREST
    scene.fixedResolutionEnabled = true
    ```

---

### fixedResolutionWidth / fixedResolutionHeight

* *Setters:* `void setFixedResolutionWidth(unsigned int width)`, `void setFixedResolutionHeight(unsigned int height)`, `void setFixedResolutionSize(unsigned int width, unsigned int height)`
* *Getters:* `unsigned int getFixedResolutionWidth() const`, `unsigned int getFixedResolutionHeight() const`

The internal render resolution in pixels used when [fixedResolutionEnabled](#fixedresolutionenabled) is on. Can be changed at any time — the internal buffer is recreated on the next frame with no interruption, which makes render-scale options and dynamic resolution scaling cheap. Keep the aspect ratio equal to the canvas aspect ratio to avoid non-square pixels. Defaults `640 × 360`.

---

### fixedResolutionFilter

* *Setter:* `void setFixedResolutionFilter(TextureFilter filter)`
* *Getter:* `TextureFilter getFixedResolutionFilter() const`

Sampling filter used when the fixed-resolution image is upscaled to the view rect: `TextureFilter::NEAREST` (default) keeps hard pixel edges for a pixel-art look; `TextureFilter::LINEAR` interpolates smoothly, which suits fixed resolution used purely as a performance measure.

---

### fixedResolutionIntegerScale / fixedResolutionSmoothScroll

* *Setters:* `void setFixedResolutionIntegerScale(bool integerScale)`, `void setFixedResolutionSmoothScroll(bool smoothScroll)`
* *Getters:* `bool isFixedResolutionIntegerScale() const`, `bool isFixedResolutionSmoothScroll() const`

With [fixedResolutionEnabled](#fixedresolutionenabled) on. `fixedResolutionIntegerScale` upscales by whole multiples only, so every pixel has the same size. The [scaling mode](engine.md#scalingmode) decides the rest: `FITWIDTH` and `FITHEIGHT` keep that side of the resolution and render more or less of the scene on the other to fill the window, `EXPAND` keeps the whole resolution and renders more of the scene around it, `CROP` covers the window, and the others center the image with bars in the background color. The view rect becomes that image, and [Engine.integerScaleRenderSize](engine.md#integerscalerendersize) gives the size rendered. `fixedResolutionSmoothScroll` renders a 2D main camera on whole pixels, one more on each side, and the upscale shifts the image by what that took away, so the art keeps its grid while scrolling stays smooth. Both are off by default. See [Integer scale](../../manual/multiple-resolutions.md#integer-scale) and [Smooth scroll](../../manual/multiple-resolutions.md#smooth-scroll).

```lua
scene.fixedResolutionIntegerScale = true
scene.fixedResolutionSmoothScroll = true
```

---

### fixedResolutionScale

* *Setter:* `void setFixedResolutionScale(float scale)`
* *Getter:* `float getFixedResolutionScale() const`

With [fixedResolutionEnabled](#fixedresolutionenabled) on. Above `0`, renders that share of the width and of the height of the view, up to `1`, in place of [fixedResolutionWidth and fixedResolutionHeight](#fixedresolutionwidth-fixedresolutionheight). See [A share of the view](../../manual/multiple-resolutions.md#a-share-of-the-view).

---

### defaultMeshShader

* *Setter:* `void setDefaultMeshShader(const std::string& path)`
* *Getter:* `const std::string& getDefaultMeshShader() const`

Scene default `mesh` [shader file](../../manual/shader-files.md) (`.glsl`) or [shader graph](../../editor/shader-graphs.md) (`.shader`), as a project-relative path such as `"shaders/toon.glsl"`. Every submesh whose material has no shader of its own uses it; an empty string (default) means the engine built-in. A shader set on the material with [Mesh.setShader](mesh.md#shader) always takes priority. Changing the value reloads the meshes. Its parameter values can be set for the whole scene with [setDefaultShaderUniform](#setdefaultshaderuniform). In C++, `setDefaultCustomShader(ShaderType type, path)` and `getDefaultCustomShader(type)` reach this and the other five defaults by [type](#shadertype). See [Custom Shaders — Scene default shaders](../../editor/custom-shaders.md#scene-default-shaders).

=== "C++"

    ```cpp
    scene.setDefaultMeshShader("shaders/toon.glsl");
    ```

=== "Lua"

    ```lua
    scene.defaultMeshShader = "shaders/toon.glsl"
    ```

---

### defaultUIShader

* *Setter:* `void setDefaultUIShader(const std::string& path)`
* *Getter:* `const std::string& getDefaultUIShader() const`

Scene default `ui` shader for UI components without a [shader](uicomponent.md#shader) of their own. Same semantics as [defaultMeshShader](#defaultmeshshader).

---

### defaultSkyShader

* *Setter:* `void setDefaultSkyShader(const std::string& path)`
* *Getter:* `const std::string& getDefaultSkyShader() const`

Scene default `sky` shader for a Sky component without a [shader](skybox.md#shader) of its own. Same semantics as [defaultMeshShader](#defaultmeshshader).

---

### defaultPointsShader

* *Setter:* `void setDefaultPointsShader(const std::string& path)`
* *Getter:* `const std::string& getDefaultPointsShader() const`

Scene default `points` shader for Points components without a [shader](points.md#shader) of their own. Same semantics as [defaultMeshShader](#defaultmeshshader).

---

### defaultLinesShader

* *Setter:* `void setDefaultLinesShader(const std::string& path)`
* *Getter:* `const std::string& getDefaultLinesShader() const`

Scene default `lines` shader for Lines components without a [shader](lines.md#shader) of their own. Same semantics as [defaultMeshShader](#defaultmeshshader).

---

### defaultWaterShader

* *Setter:* `void setDefaultWaterShader(const std::string& path)`
* *Getter:* `const std::string& getDefaultWaterShader() const`

Scene default `water` shader for [Water](water.md) components without a [shader](water.md#shader) of their own. Same semantics as [defaultMeshShader](#defaultmeshshader). Such a water uses it for both hooks, the surface and the underwater fade.

---

### postProcessPasses

* *Setter:* `void setPostProcessPasses(const std::vector<PostProcessPass>& passes)`
* *Getter:* `const std::vector<PostProcessPass>& getPostProcessPasses() const`

Ordered chain of fullscreen post-process passes run over the scene's finished image, on the main camera only. Each entry is a [PostProcessPass](postprocesspass.md) with the shader file to run, an enable flag, and the values and textures of the parameters it declares. In Lua the property is a 1-based sequence of `PostProcessPass` values (a copy — assign it back to apply changes); build the chain as a sequence (a `{...}` literal or `table.insert`), whose array order is the pass order, and note that `pass_index` arguments such as [setPostProcessUniform](#setpostprocessuniform) count from 0.

Setting the chain rebuilds the passes on the next frame, unless only uniform values changed (same shaders, enable flags and textures), in which case the compiled chain is kept and just the values are rewritten. For a single value or pass on a live chain, [setPostProcessUniform](#setpostprocessuniform) and [setPostProcessPassEnabled](#setpostprocesspassenabled) are the direct route. See [Custom Shaders — Post-process passes](../../editor/custom-shaders.md#post-process-passes).

=== "C++"

    ```cpp
    PostProcessPass sharpen;
    sharpen.shader = "shaders/sharpen.glsl";
    sharpen.setUniform("strength", 0.5f);

    scene.setPostProcessPasses({sharpen});
    ```

=== "Lua"

    ```lua
    local sharpen = PostProcessPass()
    sharpen.shader = "shaders/sharpen.glsl"
    sharpen:setUniform("strength", 0.5)

    scene.postProcessPasses = {sharpen}
    ```

---

### enableUIEvents

* *Setter:* `void setEnableUIEvents(UIEventState enableUIEvents)`
* *Getter:* `UIEventState getEnableUIEvents() const`

Per-scene override for UI event routing. See [UIEventState](#uieventstate).

## Method details

### load

* `void load()`

Initializes the scene subsystems. Called automatically by the engine when the scene is added via `Engine::setScene` or `Engine::addSceneLayer`. Only call manually when managing scenes outside the engine lifecycle.

---

### destroy

* `void destroy()`

Tears down all subsystems and destroys every entity in the scene. Called automatically by the engine when the scene is removed from the stack.

---

### draw

* `void draw()`

Triggers a render pass for this scene. Normally called by the engine each frame; use only for custom render pipelines.

---

### update

* `void update(double dt)`

Runs one variable-step update for all subscribed systems. `dt` is the frame delta in seconds. Normally called by the engine.

---

### fixedUpdate

* `void fixedUpdate(double dt)`

Runs one fixed-step update for physics and other time-sensitive systems. `dt` equals [Engine::updateTime](engine.md#updatetime). Normally called by the engine.

---

### setCamera

* `void setCamera(Camera* camera)`
* `void setCamera(Entity camera)`

Sets the active camera for this scene. Only one camera can be active at a time. Pass the `Camera` object or its underlying `Entity` handle.

=== "C++"

    ```cpp
    Camera cam(&scene);
    cam.activate();           // equivalent shortcut
    // or:
    scene.setCamera(&cam);
    ```

=== "Lua"

    ```lua
    local cam = Camera(scene)
    scene:setCamera(cam)
    ```

---

### getCamera

* `Entity getCamera() const`

Returns the entity handle of the currently active camera.

---

### setViewCamera

* `void setViewCamera(Entity camera)`

Draws the scene from `camera` instead of the active camera, while [getCamera](#getcamera) keeps returning the active one, so scripts, audio, and UI events are unaffected. Effects tied to the main camera (shadows, GTAO, SSR, post-processing, terrain and mesh detail) follow the view camera. Pass `NULL_ENTITY` to draw from the active camera again. The editor uses it for its [detached camera](../../editor/scene-view.md#detached-camera).

---

### getRenderCamera

* `Entity getRenderCamera() const`

Returns the camera the scene is drawn from: the view camera when one is set, otherwise the active camera.

---

### setBackgroundColor

* `void setBackgroundColor(Vector4 color)`
* `void setBackgroundColor(float red, float green, float blue)`
* `void setBackgroundColor(float red, float green, float blue, float alpha)`

Sets the clear color used before rendering the scene each frame.

=== "C++"

    ```cpp
    scene.setBackgroundColor(0.05f, 0.05f, 0.1f, 1.0f);
    ```

=== "Lua"

    ```lua
    scene:setBackgroundColor(0.05, 0.05, 0.1, 1.0)
    ```

---

### setLightState

* `void setLightState(LightState state)`
* `LightState getLightState() const`

Overrides automatic lighting detection. See [LightState](#lightstate).

---

### setGlobalIllumination

* `void setGlobalIllumination(float intensity, Vector3 color)`
* `void setGlobalIllumination(float intensity)`
* `void setGlobalIllumination(Vector3 color)`

Sets the ambient (global illumination) light for the scene. Intensity scales brightness; color tints the light. Flat-shaded or unlit materials are not affected.

=== "C++"

    ```cpp
    scene.setGlobalIllumination(0.3f, Vector3(1.0f, 0.95f, 0.9f));
    ```

=== "Lua"

    ```lua
    scene:setGlobalIllumination(0.3, Vector3(1.0, 0.95, 0.9))
    ```

---

### setSkyLighting

* `void setSkyLighting(float intensity, Vector3 color)`
* `void setSkyLighting(float intensity)`
* `void setSkyLighting(Vector3 color)`

Scales and tints the light a [sky](skybox.md) gives through [image-based lighting](../../manual/rendering-pipeline.md#image-based-lighting-ibl): the diffuse fill and the reflections of meshes, and the light inside water. The sky as drawn, the sky that water mirrors and the color the fog takes with Sky Blend stay as they are, so it suits an eye that opens up at dusk or a camera's white balance indoors. Reflection probes keep their own intensity. The defaults, intensity 1 and white, leave the lighting as the sky gives it.

=== "C++"

    ```cpp
    scene.setSkyLighting(1.4f, Vector3(1.0f, 0.97f, 0.9f));
    ```

=== "Lua"

    ```lua
    scene:setSkyLighting(1.4, Vector3(1.0, 0.97, 0.9))
    ```

---

### setAmbientLight2D

* `void setAmbientLight2D(float intensity, Vector3 color)`
* `void setAmbientLight2D(float intensity)`
* `void setAmbientLight2D(Vector3 color)`

Sets the ambient light for the **2D lighting path** (see [Light2D](light2d.md)). Every [Light2D](light2d.md) adds on top of this base level, so dim the ambient to make 2D lights visible. Separate from [setGlobalIllumination](#setglobalillumination), which drives the 3D PBR ambient.

=== "C++"

    ```cpp
    scene.setAmbientLight2D(0.15f, Vector3(0.9f, 0.9f, 1.0f)); // dark, blueish night
    ```

=== "Lua"

    ```lua
    scene:setAmbientLight2D(0.15, Vector3(0.9, 0.9, 1.0)) -- dark, blueish night
    ```

---

### enableUIEvents

* `void enableUIEvents()`

Shorthand for `setEnableUIEvents(UIEventState::ENABLED)`.

---

### isEnableUIEvents

* `bool isEnableUIEvents() const`

Returns `true` if UI events are enabled for this scene (either via explicit `ENABLED` state or engine default).

---

### canReceiveUIEvents

* `bool canReceiveUIEvents()`

Returns `true` if this scene is currently the topmost scene that is able to receive UI pointer events. The engine calls this internally to route events to the correct scene layer.

---

### updateCameraSize

* `void updateCameraSize()`

Recalculates the active camera's projection to match the current canvas size. Called automatically when the canvas changes; call manually after resizing the viewport from script.

---

### setDefaultShaderUniform

* `void setDefaultShaderUniform(ShaderType type, const std::string& name, const Vector4& value)`
* `void setDefaultShaderUniform(ShaderType type, const std::string& name, const Vector3& value)`
* `void setDefaultShaderUniform(ShaderType type, const std::string& name, const Vector2& value)`
* `void setDefaultShaderUniform(ShaderType type, const std::string& name, float value)`
* `Vector4 getDefaultShaderUniform(ShaderType type, const std::string& name) const`
* `bool removeDefaultShaderUniform(ShaderType type, const std::string& name)`
* `void setDefaultShaderUniforms(ShaderType type, const ShaderUniformValues& values)` (C++ only)
* `const ShaderUniformValues& getDefaultShaderUniforms(ShaderType type) const` (C++ only)

Scene values for the parameters the scene default shader of `type` declares (see [ShaderType](#shadertype)), by name. Every material or component that inherits that default reads them for the parameters it does not set itself; a value set on it with [setShaderUniform](mesh.md#setshaderuniform) wins. Setting a value only rewrites the uploaded blocks, so it can run every frame. A narrower value leaves the remaining components at zero, and a parameter with no value on either side reads its declared default. A type without a scene default is ignored. `getDefaultShaderUniform` returns the scene's stored value, zero when unset; `removeDefaultShaderUniform` drops it and returns whether it existed. The values stay when the default shader changes, so a shader with the same parameter names picks them up. See [Custom Shaders — Scene default shaders](../../editor/custom-shaders.md#scene-default-shaders).

=== "C++"

    ```cpp
    scene.setDefaultShaderUniform(ShaderType::MESH, "exposure", 0.5f);
    scene.setDefaultShaderUniform(ShaderType::MESH, "rimColor", Vector4(0.2f, 0.6f, 1.0f, 1.0f));
    ```

=== "Lua"

    ```lua
    scene:setDefaultShaderUniform(ShaderType.MESH, "exposure", 0.5)
    scene:setDefaultShaderUniform(ShaderType.MESH, "rimColor", Vector4(0.2, 0.6, 1, 1))
    ```

---

### setPostProcessUniform

* `void setPostProcessUniform(unsigned int index, const std::string& name, const Vector4& value)`
* `void setPostProcessUniform(unsigned int index, const std::string& name, const Vector3& value)`
* `void setPostProcessUniform(unsigned int index, const std::string& name, const Vector2& value)`
* `void setPostProcessUniform(unsigned int index, const std::string& name, float value)`
* `Vector4 getPostProcessUniform(unsigned int index, const std::string& name) const`
* `bool removePostProcessUniform(unsigned int index, const std::string& name)`

Sets one parameter of the pass at `index` (0 = first pass of [postProcessPasses](#postprocesspasses)), by the name its shader declares with `#pragma param`. Only the uploaded block is rewritten, and the chain is not rebuilt, so it can run every frame. A narrower value leaves the remaining components at zero; a parameter with no value reads its declared default. An index past the chain logs an error and is ignored. `getPostProcessUniform` returns the stored value, zero when unset; `removePostProcessUniform` drops it (the parameter reads its declared default again) and returns whether it existed.

=== "C++"

    ```cpp
    scene.setPostProcessUniform(0, "amount", 0.8f);
    scene.setPostProcessUniform(0, "tintColor", Vector4(1.0f, 0.9f, 0.8f, 1.0f));
    ```

=== "Lua"

    ```lua
    scene:setPostProcessUniform(0, "amount", 0.8)
    scene:setPostProcessUniform(0, "tintColor", Vector4(1, 0.9, 0.8, 1))
    ```

---

### setPostProcessTexture

* `void setPostProcessTexture(unsigned int index, const std::string& name, const Texture& texture)`
* `Texture getPostProcessTexture(unsigned int index, const std::string& name) const`

Sets a texture parameter of the pass at `index` (0 = first pass of [postProcessPasses](#postprocesspasses)), by the name its shader declares with `#pragma param texture2D` or `textureCube`. An empty texture draws the declared default. A change rebuilds the chain on the next frame, so it is not something to call every frame. An index past the chain logs an error and is ignored. `getPostProcessTexture` returns the stored texture, empty when none or when the index is past the chain.

=== "C++"

    ```cpp
    scene.setPostProcessTexture(0, "lut", Texture("textures/grade_lut.png"));
    ```

=== "Lua"

    ```lua
    scene:setPostProcessTexture(0, "lut", Texture("textures/grade_lut.png"))
    ```

---

### setPostProcessPassEnabled

* `void setPostProcessPassEnabled(unsigned int index, bool enabled)`
* `bool isPostProcessPassEnabled(unsigned int index) const`

Turns the pass at `index` on or off. A change rebuilds the chain on the next frame (the compiled shader is kept, so it is cheap, but not something to toggle every frame). An index past the chain logs an error; `isPostProcessPassEnabled` returns `false` for it.

=== "C++"

    ```cpp
    scene.setPostProcessPassEnabled(1, false);
    ```

=== "Lua"

    ```lua
    scene:setPostProcessPassEnabled(1, false)
    ```

---

### removeSubscriptionsByTag

* `void removeSubscriptionsByTag(const std::string& substring)`

Removes all event subscriptions whose tag string contains `substring`. Used to clean up callbacks belonging to a destroyed script or component.
