---
description: Camera API reference — orthographic and perspective projection, target, navigation, render-to-texture.
---

# Camera

## Description

`Camera` defines the viewpoint from which the scene is rendered. It supports both orthographic (2D) and perspective (3D) projection, a look-at target, manual navigation helpers (walk, slide, orbit), and render-to-texture via an internal `Framebuffer`.

**Inherits:** [Object](object.md) → [EntityHandle](entityhandle.md)

=== "C++"

    ```cpp
    #include "Doriax.h"
    using namespace doriax;

    Camera cam(&scene);
    cam.setPerspective(60.0f, 1.333f, 0.1f, 1000.0f);
    cam.setPosition(0.0f, 2.0f, 10.0f);
    cam.setTarget(Vector3(0.0f, 0.0f, 0.0f));
    cam.activate();
    ```

=== "Lua"

    ```lua
    local cam = Camera(scene)
    cam:setPerspective(60, 1.333, 0.1, 1000)
    cam.position = Vector3(0, 2, 10)
    cam.target = Vector3(0, 0, 0)
    cam:activate()
    ```

### Properties

| Type | Name | Default | Languages |
| --- | --- | --- | --- |
| [CameraType](#cameratype) | [type](#type) | `CAMERA_PERSPECTIVE` | C++ \| Lua |
| bool | [autoResize](#autoresize) | `true` | C++ \| Lua |
| float | [nearClip](#nearclip-farclip) | `0.2` | C++ \| Lua |
| float | [farClip](#nearclip-farclip) | `200.0` | C++ \| Lua |
| float | [leftClip](#leftclip-rightclip-bottomclip-topclip) | — | C++ \| Lua |
| float | [rightClip](#leftclip-rightclip-bottomclip-topclip) | — | C++ \| Lua |
| float | [bottomClip](#leftclip-rightclip-bottomclip-topclip) | — | C++ \| Lua |
| float | [topClip](#leftclip-rightclip-bottomclip-topclip) | — | C++ \| Lua |
| float | [aspect](#aspect) | — | C++ \| Lua |
| float | [yfov](#yfov) | `42.97°` (0.75 radians) | C++ \| Lua |
| Vector3 | [target](#target) | `(0,0,0)` | C++ \| Lua |
| Vector3 | [up](#up) | `(0,1,0)` | C++ \| Lua |
| bool | [renderToTexture](#rendertotexture) | `false` | C++ \| Lua |
| bool | [transparentSort](#transparentsort) | `true` | C++ \| Lua |
| bool | [depthTest](#depthtest) | `true` | C++ \| Lua |
| uint32_t | [cullMask](#cullmask) | `DEFAULT_CULL_MASK` (layers 1 to 20) | C++ \| Lua |
| bool | [snapToPixel](#snaptopixel-snaptransformstopixel-snapverticestopixel) | `false` | C++ \| Lua |
| bool | [snapTransformsToPixel](#snaptopixel-snaptransformstopixel-snapverticestopixel) | `false` | C++ \| Lua |
| bool | [snapVerticesToPixel](#snaptopixel-snaptransformstopixel-snapverticestopixel) | `false` | C++ \| Lua |

### Methods

| Returns | Name | Languages |
| --- | --- | --- |
| void | [activate](#activate) | C++ \| Lua |
| void | [setOrtho](#setortho) | C++ \| Lua |
| void | [setPerspective](#setperspective) | C++ \| Lua |
| void | [setAutoResize](#autoresize) | C++ |
| bool | [isAutoResize](#autoresize) | C++ |
| void | [setNearClip](#nearclip-farclip) | C++ |
| float | [getNearClip](#nearclip-farclip) | C++ |
| void | [setFarClip](#nearclip-farclip) | C++ |
| float | [getFarClip](#nearclip-farclip) | C++ |
| void | [setLeftClip](#leftclip-rightclip-bottomclip-topclip) | C++ |
| float | [getLeftClip](#leftclip-rightclip-bottomclip-topclip) | C++ |
| void | [setRightClip](#leftclip-rightclip-bottomclip-topclip) | C++ |
| float | [getRightClip](#leftclip-rightclip-bottomclip-topclip) | C++ |
| void | [setBottomClip](#leftclip-rightclip-bottomclip-topclip) | C++ |
| float | [getBottomClip](#leftclip-rightclip-bottomclip-topclip) | C++ |
| void | [setTopClip](#leftclip-rightclip-bottomclip-topclip) | C++ |
| float | [getTopClip](#leftclip-rightclip-bottomclip-topclip) | C++ |
| void | [setAspect](#aspect) | C++ |
| float | [getAspect](#aspect) | C++ |
| void | [setYFov](#yfov) | C++ |
| float | [getYFov](#yfov) | C++ |
| void | [setType](#type) | C++ \| Lua |
| CameraType | [getType](#type) | C++ |
| void | [setTarget](#settarget-disabletarget-isusingtarget) | C++ \| Lua |
| Vector3 | [getTarget](#target) | C++ |
| void | [disableTarget](#settarget-disabletarget-isusingtarget) | C++ \| Lua |
| bool | [isUsingTarget](#settarget-disabletarget-isusingtarget) | C++ \| Lua |
| void | [setUp](#up) | C++ \| Lua |
| Vector3 | [getUp](#up) | C++ \| Lua |
| Vector3 | [getDirection](#getdirection-getright) | C++ \| Lua |
| Vector3 | [getRight](#getdirection-getright) | C++ \| Lua |
| Vector3 | [getWorldTarget](#target) | C++ \| Lua |
| Vector3 | [getWorldDirection](#getdirection-getright) | C++ \| Lua |
| Vector3 | [getWorldUp](#getdirection-getright) | C++ \| Lua |
| Vector3 | [getWorldRight](#getdirection-getright) | C++ \| Lua |
| Matrix4 | [getViewMatrix](#getviewmatrix-getprojectionmatrix-getviewprojectionmatrix) | C++ \| Lua |
| Matrix4 | [getProjectionMatrix](#getviewmatrix-getprojectionmatrix-getviewprojectionmatrix) | C++ \| Lua |
| Matrix4 | [getViewProjectionMatrix](#getviewmatrix-getprojectionmatrix-getviewprojectionmatrix) | C++ \| Lua |
| void | [rotateView](#rotateview) | C++ \| Lua |
| void | [rotatePosition](#rotateposition) | C++ \| Lua |
| void | [elevateView](#elevateview) | C++ \| Lua |
| void | [elevatePosition](#elevateposition) | C++ \| Lua |
| void | [walkForward](#walkforward) | C++ \| Lua |
| void | [zoom](#zoom) | C++ \| Lua |
| void | [slide](#slide-slideforward-slideup) | C++ \| Lua |
| void | [slideForward](#slide-slideforward-slideup) | C++ \| Lua |
| void | [slideUp](#slide-slideforward-slideup) | C++ \| Lua |
| void | [setRenderToTexture](#setrendertotexture-getframebuffer-setframebuffersize-setframebufferfilter) | C++ |
| bool | [isRenderToTexture](#setrendertotexture-getframebuffer-setframebuffersize-setframebufferfilter) | C++ |
| Framebuffer* | [getFramebuffer](#setrendertotexture-getframebuffer-setframebuffersize-setframebufferfilter) | C++ \| Lua |
| void | [setFramebufferSize](#setrendertotexture-getframebuffer-setframebuffersize-setframebufferfilter) | C++ \| Lua |
| void | [setFramebufferFilter](#setrendertotexture-getframebuffer-setframebuffersize-setframebufferfilter) | C++ \| Lua |
| void | [setTransparentSort](#transparentsort) | C++ |
| bool | [isTransparentSort](#transparentsort) | C++ |
| void | [setDepthTest](#depthtest) | C++ |
| bool | [isDepthTest](#depthtest) | C++ |
| void | [setCullMask](#cullmask) | C++ |
| uint32_t | [getCullMask](#cullmask) | C++ |
| void | [setSnapToPixel](#snaptopixel-snaptransformstopixel-snapverticestopixel) | C++ |
| bool | [isSnapToPixel](#snaptopixel-snaptransformstopixel-snapverticestopixel) | C++ |
| void | [setSnapTransformsToPixel](#snaptopixel-snaptransformstopixel-snapverticestopixel) | C++ |
| bool | [isSnapTransformsToPixel](#snaptopixel-snaptransformstopixel-snapverticestopixel) | C++ |
| void | [setSnapVerticesToPixel](#snaptopixel-snaptransformstopixel-snapverticestopixel) | C++ |
| bool | [isSnapVerticesToPixel](#snaptopixel-snaptransformstopixel-snapverticestopixel) | C++ |
| Ray | [screenToRay](#screentoray) | C++ \| Lua |
| Vector3 | [worldToScreen](#worldtoscreen) | C++ \| Lua |
| float | [getDistanceFromTarget](#getdistancefromtarget) | C++ \| Lua |
| void | [updateCamera](#updatecamera) | C++ \| Lua |
| void | [setShaderParameter](#shader-parameters) | C++ \| Lua |
| Vector4 | [getShaderParameter](#shader-parameters) | C++ \| Lua |
| bool | [clearShaderParameter](#shader-parameters) | C++ \| Lua |
| [CameraComponent](cameracomponent.md) | `getCameraComponent` | Lua |

## Enumerations

### CameraType

* **CAMERA_UI** — Parallel projection over the canvas, with the origin at the top-left and Y pointing down. Used for UI scenes, and by the camera a scene creates for itself when none is set.
* **CAMERA_ORTHO** — Parallel projection with Y pointing up; objects do not shrink with distance. Used for 2D games.
* **CAMERA_PERSPECTIVE** — Frustum projection; objects appear smaller with distance. Used for 3D scenes.

## Property details

### type

* *Setter:* `void setType(CameraType type)`
* *Getter:* `CameraType getType() const`

Switches the projection. A new type starts with its default values for the canvas; use [setOrtho](#setortho) or [setPerspective](#setperspective) to set your own.

---

### autoResize

* *Setter:* `void setAutoResize(bool autoResize)`
* *Getter:* `bool isAutoResize() const`

When `true` (default), the projection is automatically recalculated when the canvas size changes. Disable if you manage the projection matrix manually.

An orthographic camera resized this way keeps where it sits in its view: with `leftClip` and `bottomClip` at `0` (the 2D default) it stays at the bottom-left corner, and with centered clips (the default for cameras the editor adds to a 3D scene) it stays in the middle.

`setOrtho` and `setPerspective` turn it off. `setAspect` and the four orthographic extent setters (`setLeftClip`, `setRightClip`, `setBottomClip` and `setTopClip`) turn it off only when they change the value, and `setNearClip` and `setFarClip` never do. To keep the projection a camera has now, call `setAutoResize(false)`. With it off, the camera keeps its values when the canvas changes shape, so a canvas of another aspect stretches the image: a camera whose clips span 16:9 is drawn squeezed into a square letterboxed canvas.

---

### nearClip / farClip

* *Setters:* `void setNearClip(float nearValue)` / `void setFarClip(float farValue)`
* *Getters:* `float getNearClip() const` / `float getFarClip() const`

Near and far clip plane distances. Objects closer than `nearClip` or further than `farClip` are not rendered. Tighten these bounds to maximise depth-buffer precision.

A perspective camera needs `nearClip` above zero and `farClip` above `nearClip`. Other values are clamped when rendering, but the getters return what you set. An orthographic camera can use a negative `nearClip` to see behind its position, like the default 2D camera (`-10` to `10`).

---

### leftClip / rightClip / bottomClip / topClip

Orthographic frustum extents. Set via [setOrtho](#setortho) or individually. In auto-resize mode the engine keeps these aligned to the canvas.

---

### aspect

* *Setter:* `void setAspect(float aspect)`
* *Getter:* `float getAspect() const`

Width-to-height ratio for perspective projection. In auto-resize mode the engine updates this automatically.

---

### yfov

* *Setter:* `void setYFov(float yfov)`
* *Getter:* `float getYFov() const`

Vertical field-of-view in degrees (when `Engine::useDegrees` is `true`). Affects how wide the perspective frustum opens.

---

### target

* *Setter:* `void setTarget(Vector3 target)` / `void setTarget(float x, float y, float z)`
* *Getter:* `Vector3 getTarget() const`

Look-at point in local space. When set, the camera orientation is computed each frame so the camera always faces this point. Disable with [disableTarget](#settarget-disabletarget-isusingtarget).

!!! warning "In Lua, `setTarget` only takes three numbers"
    Lua binds the `Vector3` form as the **`target` property** and `setTarget` as the
    three-float overload only. Passing a `Vector3` to `setTarget` fails with
    *"Error decoding argument #1: The lua object can't be cast to desired type"*.

    ```lua
    cam.target = Vector3(0, 3, 0)   -- Vector3 form
    cam:setTarget(0, 3, 0)          -- three numbers
    ```

---

### up

* *Setter:* `void setUp(Vector3 up)` / `void setUp(float x, float y, float z)`
* *Getter:* `Vector3 getUp() const`

Local up vector used when computing the view matrix from a target. Defaults to `(0, 1, 0)`.

---

### renderToTexture

* *Setter:* `void setRenderToTexture(bool renderToTexture)`
* *Getter:* `bool isRenderToTexture() const`

When `true`, the camera renders to an internal [Framebuffer](#setrendertotexture-getframebuffer-setframebuffersize-setframebufferfilter) instead of the main window surface. Retrieve the framebuffer with `getFramebuffer()` and pass it to a `Mesh::setTexture` call to create render-to-texture effects.

---

### transparentSort

* *Setter:* `void setTransparentSort(bool transparentSort)`
* *Getter:* `bool isTransparentSort() const`

Enables back-to-front depth sorting for transparent objects from this camera's viewpoint, by their depth along the view direction: at a mesh's bounds center, and at the position of billboards and [Points](points.md). A mesh's [sortOffset](mesh.md#sortoffset) moves it in that order, and objects at the same depth keep their scene order. Disable for orthographic UI cameras where order is determined by hierarchy. It only applies while [depthTest](#depthtest) is on — without a depth buffer the camera already draws in submission order.

---

### depthTest

* *Setter:* `void setDepthTest(bool depthTest)`
* *Getter:* `bool isDepthTest() const`

When `false`, the camera ignores the depth buffer entirely — no depth test, no depth write — and composites every renderable in submission order, like a 2D canvas: what is drawn later appears on top, regardless of its distance. Distance sorting is skipped as well, so [transparentSort](#transparentsort) has no effect.

Keep it `true` for 3D scenes, where geometry has to occlude by depth. A `Camera` you create defaults to `true`; the canvas camera a scene creates for itself when none is set, and the cameras the editor adds to a 2D scene, have it off, so entity order decides what covers what.

!!! note "Instances and points follow the main camera"
    Instanced meshes and point clouds share one GPU buffer across every camera, so their
    batch order is fixed once per frame by the scene's active camera. A render-to-texture
    camera whose `depthTest` differs from the main camera's reuses that order instead of
    computing its own.

---

### cullMask

* *Setter:* `void setCullMask(uint32_t cullMask)`
* *Getter:* `uint32_t getCullMask() const`

The [layers](object.md#layers) the camera draws, one bit each, bit 0 being layer 1: it draws an object when they share a bit. The default, `DEFAULT_CULL_MASK` (`0xFFFFF`), draws the 20 layers the editor shows; the 12 above them are reserved: the editor keeps its own gizmos on one, and an object only on reserved layers casts no shadow and stays out of reflection probes. A [Mirror](mirror.md#cullmask) and a water's [planar reflection](water.md#planarreflection-reflectiondistortion-reflectioncullmask) have masks of their own. See [Render layers](../../manual/rendering-pipeline.md#render-layers).

=== "C++"

    ```cpp
    minimapCam.setCullMask(1 << 1); // layer 2 only
    ```

=== "Lua"

    ```lua
    minimapCam.cullMask = 1 << 1 -- layer 2 only
    ```

---

### snapToPixel / snapTransformsToPixel / snapVerticesToPixel

* *Setters:* `void setSnapToPixel(bool snapToPixel)`, `void setSnapTransformsToPixel(bool snapTransformsToPixel)`, `void setSnapVerticesToPixel(bool snapVerticesToPixel)`
* *Getters:* `bool isSnapToPixel() const`, `bool isSnapTransformsToPixel() const`, `bool isSnapVerticesToPixel() const`

Draw on whole pixels of what the camera draws into: the [fixed resolution](../../manual/multiple-resolutions.md#fixed-resolution) buffer, the view, or the camera's own texture. Only the drawing is rounded; every position keeps its fraction. `snapToPixel` moves the view in whole pixels and `snapTransformsToPixel` draws each entity on whole pixels of the world, a child at a whole number of pixels from its parent; both need an orthographic or UI camera. `snapVerticesToPixel` rounds every vertex, with any camera. All three are off by default. See [Pixel snapping](../../manual/multiple-resolutions.md#pixel-snapping).

With `snapToPixel` the [view and projection matrices](#getviewmatrix-getprojectionmatrix-getviewprojectionmatrix) include the snap. With the scene's [Smooth Scroll](scene.md#fixedresolutionintegerscale-fixedresolutionsmoothscroll), the main camera's are those of the render, a pixel larger on each side; [screenToRay](#screentoray) maps through what is shown either way.

=== "C++"

    ```cpp
    camera.setSnapToPixel(true);
    camera.setSnapTransformsToPixel(true);
    ```

=== "Lua"

    ```lua
    camera.snapToPixel = true
    camera.snapTransformsToPixel = true
    ```

## Method details

### activate

* `void activate()`

Makes this camera the active camera in its scene. Equivalent to calling `scene.setCamera(this)`.

---

### setOrtho

* `void setOrtho(float left, float right, float bottom, float top, float nearValue, float farValue)`

Configures the camera for orthographic projection with explicit clip planes. All objects within the box `(left, right, bottom, top, near, far)` are rendered.

=== "C++"

    ```cpp
    cam.setOrtho(0.0f, 800.0f, 0.0f, 600.0f, -100.0f, 100.0f);
    ```

=== "Lua"

    ```lua
    cam:setOrtho(0, 800, 0, 600, -100, 100)
    ```

---

### setPerspective

* `void setPerspective(float yfov, float aspect, float nearValue, float farValue)`

Configures the camera for perspective (3D) projection.

* **yfov** — Vertical field-of-view in degrees.
* **aspect** — Width ÷ height ratio.
* **nearValue** — Near clip plane distance, above zero (keep as large as possible).
* **farValue** — Far clip plane distance.

=== "C++"

    ```cpp
    cam.setPerspective(60.0f, (float)Engine::getCanvasWidth() / Engine::getCanvasHeight(), 0.1f, 500.0f);
    ```

=== "Lua"

    ```lua
    cam:setPerspective(60, Engine.canvasWidth / Engine.canvasHeight, 0.1, 500)
    ```

---

### setTarget / disableTarget / isUsingTarget

* `void setTarget(Vector3 target)` — Sets the look-at point. Activates target mode. In Lua this form is the [`target`](#target) property; `setTarget` there takes three numbers.
* `void disableTarget()` — Removes the look-at constraint and allows free rotation.
* `bool isUsingTarget() const` — Returns `true` while target mode is active.

---

### getDirection / getRight

* `Vector3 getDirection() const` — Local axis that points away from the view, `(0, 0, 1)` for a camera looking down -Z. Negate it for the way the camera looks.
* `Vector3 getRight() const` — Local right vector in camera space.

Use `getWorldDirection()`, `getWorldUp()`, `getWorldRight()` for world-space equivalents.

---

### getViewMatrix / getProjectionMatrix / getViewProjectionMatrix

Computed matrices ready to pass to shaders or custom render pipelines.

---

### rotateView

* `void rotateView(float angle)`

Rotates the camera's *look direction* around the up axis by `angle` degrees (yaw). The camera position stays fixed.

---

### rotatePosition

* `void rotatePosition(float angle)`

Orbits the camera's *position* around the current [target](#target) by `angle` degrees. Useful for orbit camera controllers.

=== "C++"

    ```cpp
    // Orbit controller driven by mouse delta
    cam.rotatePosition(mouseDelta.x * 0.3f);
    cam.elevatePosition(-mouseDelta.y * 0.3f);
    ```

---

### elevateView

* `void elevateView(float angle)`

Tilts the camera's look direction up or down (pitch) by `angle` degrees. Position stays fixed.

---

### elevatePosition

* `void elevatePosition(float angle)`

Moves the camera position up or down along a sphere centered at [target](#target). Useful for orbit elevation.

---

### walkForward

* `void walkForward(float distance)`

Moves the camera forward along its look direction by `distance` units.

---

### zoom

* `void zoom(float distance)`

Moves the camera position along the direction toward [target](#target) by `distance` units. A positive value zooms in; negative zooms out.

---

### slide / slideForward / slideUp

* `void slide(float distance)` — Strafes along the local right vector.
* `void slideForward(float distance)` — Moves along the local forward vector.
* `void slideUp(float distance)` — Moves along the local up vector.

---

### screenToRay

* `Ray screenToRay(float x, float y)`

Converts a screen-space position (in canvas pixels) to a world-space [Ray](ray.md) for mouse picking.

=== "C++"

    ```cpp
    // Pick on mouse click
    Engine::onMouseDown.add("pick", [&](int btn, float x, float y, int mods) {
        Ray ray = cam.screenToRay(x, y);
        // test ray against physics or scene objects
    });
    ```

=== "Lua"

    ```lua
    Engine.onMouseDown = function(btn, x, y, mods)
        local ray = cam:screenToRay(x, y)
    end
    ```

---

### worldToScreen

* `Vector3 worldToScreen(const Vector3& position) const`

Where the camera shows a world position, the way back of [screenToRay](#screentoray): `x`
and `y` are canvas pixels from the top left, and `z` is the distance ahead of the camera
along its view, in world units. Behind the camera `z` is negative and the place is mirrored
through the middle of the screen, so check it before drawing anything there. It follows the
camera as the last frame left it. The place is a position for a UI object
[without anchors](uilayout.md#usinganchors), the default.

=== "C++"

    ```cpp
    // a name over a character's head
    Vector3 head = character.getWorldPosition() + Vector3(0, 2, 0);
    Vector3 place = cam.worldToScreen(head);
    label.setVisible(place.z > 0);
    label.setPosition(place.x, place.y);
    ```

=== "Lua"

    ```lua
    -- a name over a character's head
    local place = cam:worldToScreen(character:getWorldPosition() + Vector3(0, 2, 0))
    label.visible = place.z > 0
    label:setPosition(place.x, place.y)
    ```

---

### getDistanceFromTarget

* `float getDistanceFromTarget() const`

Returns the distance between the camera position and the current [target](#target) point. Useful for zoom limits in orbit controllers.

---

### setRenderToTexture / getFramebuffer / setFramebufferSize / setFramebufferFilter

Configure render-to-texture mode.

* `void setRenderToTexture(bool renderToTexture)` — Enable/disable off-screen rendering.
* `Framebuffer* getFramebuffer()` — Returns the internal framebuffer; valid only after `setRenderToTexture(true)`.
* `void setFramebufferSize(int width, int height)` — Overrides the framebuffer resolution (defaults to 512×512).
* `void setFramebufferFilter(TextureFilter filter)` — Sets the sampling filter for the output texture.

The size and filter are also editable in the editor's **Render Target** section on a render-to-texture camera and are saved with the scene.

=== "C++"

    ```cpp
    Camera rtCam(&scene);
    rtCam.setPerspective(60.0f, 1.0f, 0.1f, 100.0f);
    rtCam.setRenderToTexture(true);
    rtCam.setFramebufferSize(512, 512);

    Sprite screen(&scene);
    screen.setTexture(rtCam.getFramebuffer());
    screen.setSize(512, 512);
    screen.createSprite();
    ```

---

### updateCamera

* `void updateCamera()`

Forces an immediate recalculation of view and projection matrices. Called automatically each frame; call manually only when you need a fresh matrix outside the normal update cycle.

---

### Shader parameters

* `void setShaderParameter(const std::string& collection, const std::string& name, const Vector4& value)`
* `Vector4 getShaderParameter(const std::string& collection, const std::string& name) const`
* `bool clearShaderParameter(const std::string& collection, const std::string& name)`

The setter also takes a `Vector3`, a `Vector2` or a `float`.

Values for the view parameters (`#pragma view`) of [shader files](../../manual/shader-files.md#declaring-parameters)
while this camera renders. `setShaderParameter` is a runtime value: it is not saved and
is dropped when the scene reloads. The value saved with the camera is the one the editor
shows in the camera's **Shader Parameters** section; C++ code sets saved values in
[CameraComponent](cameracomponent.md)`::shaderParameters`.
`getShaderParameter` returns the value this camera renders with, or zero when nothing
sets it; the shader then uses the default from the declaration.

These calls are shortcuts for the same functions on [Scene](scene.md#view-shader-parameters).
Use `Scene::setMainViewShaderParameter` for values that should follow whichever camera
is the main one.

=== "C++"

    ```cpp
    // each player camera keeps its own see-through opening
    leftCamera.setShaderParameter("SeeThrough", "target", playerOne.getWorldPosition());
    rightCamera.setShaderParameter("SeeThrough", "target", playerTwo.getWorldPosition());
    leftCamera.setShaderParameter("SeeThrough", "radius", 1.5f);
    rightCamera.setShaderParameter("SeeThrough", "radius", 1.5f);
    ```

=== "Lua"

    ```lua
    leftCamera:setShaderParameter("SeeThrough", "target", playerOne:getWorldPosition())
    leftCamera:setShaderParameter("SeeThrough", "radius", 1.5)
    ```
