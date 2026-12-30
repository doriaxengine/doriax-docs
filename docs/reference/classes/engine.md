---
description: Engine API reference — canvas, scenes, timing, input events, and platform state.
---

# Engine

## Description

Control engine properties and define defaults used across the whole project. `Engine` is entirely static — never instantiated. It manages the scene stack, canvas size and scaling, the update loop, platform queries, and all frame/input callback events.

=== "C++"

    ```cpp
    #include "Doriax.h"
    using namespace doriax;

    Scene scene;

    DORIAX_INIT void init() {
        Engine::setCanvasSize(1000, 480);
        Engine::setScalingMode(Scaling::FITWIDTH);
        Engine::setScene(&scene);
    }
    ```

=== "Lua"

    ```lua
    scene = Scene()
    Engine.setCanvasSize(1000, 480)
    Engine.scalingMode = Scaling.FITWIDTH
    Engine.setScene(scene)
    ```

### Properties

| Type | Name | Default | Languages |
| --- | --- | --- | --- |
| static [Scaling](#scaling) | [scalingMode](#scalingmode) | `FITWIDTH` | C++ \| Lua |
| static [TextureStrategy](#texturestrategy) | [textureStrategy](#texturestrategy_1) | `NONE` | C++ \| Lua |
| static int | [vulkanUploadBudgetMiB](#vulkanuploadbudgetmib) | `32` | C++ \| Lua |
| static int | [maxAnisotropy](#maxanisotropy) | `4` | C++ \| Lua |
| static bool | [callMouseInTouchEvent](#callmouseintouchevent) | `false` | C++ \| Lua |
| static bool | [callTouchInMouseEvent](#calltouchinmouseevent) | `false` | C++ \| Lua |
| static bool | [useDegrees](#usedegrees) | `true` | C++ \| Lua |
| static bool | [allowEventsOutCanvas](#alloweventsoutcanvas) | `false` | C++ \| Lua |
| static bool | [ignoreEventsHandledByUI](#ignoreeventshandledbyui) | `true` | C++ \| Lua |
| static float | [updateTime](#updatetime) | `0.03` | C++ \| Lua |
| static double | [interpolationAlpha](#interpolationalpha) | — | C++ \| Lua |
| static int | [canvasWidth](#canvaswidth-canvasheight) | — | C++ \| Lua |
| static int | [canvasHeight](#canvaswidth-canvasheight) | — | C++ \| Lua |
| static int | [preferredCanvasWidth](#preferredcanvaswidth-preferredcanvasheight) | — | C++ \| Lua |
| static int | [preferredCanvasHeight](#preferredcanvaswidth-preferredcanvasheight) | — | C++ \| Lua |
| static Rect | [viewRect](#viewrect) | — | C++ \| Lua |
| static Rect | [safeArea](#safearea) | — | C++ \| Lua |
| static Vector2 | [integerScaleRenderSize](#integerscalerendersize) | — | C++ \| Lua |
| static float | [deltatime](#deltatime) | — | C++ \| Lua |
| static float | [maxDeltatime](#maxdeltatime) | `0.25` | C++ \| Lua |
| static float | [framerate](#framerate) | — | C++ \| Lua |
| static [FrameStats](#framestats) | [frameStats](#framestats) | — | C++ \| Lua |
| static double | [systemTime](#systemtime) | — | C++ \| Lua |
| static [Platform](#platform) | [platform](#platform_1) | — | C++ \| Lua |
| static [GraphicBackend](#graphicbackend) | [graphicBackend](#graphicbackend_1) | — | C++ \| Lua |
| static bool | [openGL](#opengl) | — | C++ \| Lua |
| static bool | [asyncLoading](#asyncloading) | `false` | C++ \| Lua |
| static float | [resourceLoadingBudget](#resourceloadingbudget) | `0` | C++ \| Lua |
| static [CursorType](#cursortype) | [mouseCursor](#mousecursor) | `ARROW` | C++ \| Lua |
| static [MouseMode](#mousemode) | [mouseMode](#mousemode_1) | `NORMAL` | C++ \| Lua |
| static Framebuffer* | [framebuffer](#framebuffer) | — | C++ \| Lua |

### Methods

| Returns | Name | Languages |
| --- | --- | --- |
| static void | [setScene](#setscene) | C++ \| Lua |
| static Scene* | [getScene](#getscene) | C++ \| Lua |
| static void | [addSceneLayer](#addscenelayer) | C++ \| Lua |
| static void | [executeSceneOnce](#executesceneonce) | C++ \| Lua |
| static void | [removeScene](#removescene) | C++ \| Lua |
| static void | [removeAllSceneLayers](#removeallscenelayers) | C++ \| Lua |
| static void | [removeAllScenes](#removeallscenes) | C++ \| Lua |
| static bool | [isSceneRunning](#isscenerunning) | C++ \| Lua |
| static bool | [hasScenesToExecuteOnce](#hasscenestoexecuteonce) | C++ \| Lua |
| static Scene* | [getMainScene](#getmainscene) | C++ \| Lua |
| static Scene* | [getLastScene](#getlastscene) | C++ \| Lua |
| static void | [pauseGameEvents](#pausegameevents) | C++ \| Lua |
| static void | [setCanvasSize](#setcanvassize) | C++ \| Lua |
| static Rect | [getViewRect](#getviewrect) | C++ |
| static Vector2 | [getIntegerScaleRenderSize](#getintegerscalerendersize) | C++ |
| static void | [setMousePosition](#setmouseposition) | C++ \| Lua |
| static void | [setUpdateTimeMS](#setupdatetimems) | C++ \| Lua |
| static bool | [isUIEventReceived](#isuieventreceived) | C++ \| Lua |
| static bool | [isViewLoaded](#isviewloaded) | C++ \| Lua |
| static const FrameStats& | [getFrameStats](#framestats) | C++ |
| static void | [setMaxResourceLoadingThreads](#setmaxresourceloadingthreads) | C++ \| Lua |
| static size_t | [getQueuedResourceCount](#getqueuedresourcecount) | C++ \| Lua |
| static bool | [isDeferredLoading](#asyncloading) | C++ |
| static void | [clearPools](#clearpools) | C++ |
| static void | [clearUnusedPools](#clearunusedpools) | C++ |
| static void | [clearAllSubscriptions](#clearallsubscriptions) | C++ \| Lua |
| static void | [clearComponentSubscriptions](#clearcomponentsubscriptions) | C++ \| Lua |
| static void | [startAsyncThread](#startasyncthread-committhreadqueue-endasyncthread-isasyncthread) | C++ \| Lua |
| static void | [commitThreadQueue](#startasyncthread-committhreadqueue-endasyncthread-isasyncthread) | C++ \| Lua |
| static void | [endAsyncThread](#startasyncthread-committhreadqueue-endasyncthread-isasyncthread) | C++ \| Lua |
| static bool | [isAsyncThread](#startasyncthread-committhreadqueue-endasyncthread-isasyncthread) | C++ \| Lua |

### Callback events

| Callback | Name | Languages |
| --- | --- | --- |
| void() | [onViewLoaded](#onviewloaded) | C++ \| Lua |
| void() | [onCanvasChanged](#oncanvaschanged) | C++ \| Lua |
| void() | [onViewDestroyed](#onviewdestroyed) | C++ \| Lua |
| void() | [onDraw](#ondraw) | C++ \| Lua |
| void() | [onUpdate](#onupdate) | C++ \| Lua |
| void() | [onFixedUpdate](#onfixedupdate) | C++ \| Lua |
| void() | [onPostUpdate](#onpostupdate) | C++ \| Lua |
| void() | [onPause](#onpause) | C++ \| Lua |
| void() | [onResume](#onresume) | C++ \| Lua |
| void() | [onShutdown](#onshutdown) | C++ \| Lua |
| void() | [onSceneLoaded](#onsceneloaded) | C++ \| Lua |
| void(int,float,float) | [onTouchStart](#ontouchstart) | C++ \| Lua |
| void(int,float,float) | [onTouchEnd](#ontouchend) | C++ \| Lua |
| void(int,float,float) | [onTouchMove](#ontouchmove) | C++ \| Lua |
| void(int,float,float) | [onTouchCancel](#ontouchcancel) | C++ \| Lua |
| void(int,float,float,int) | [onMouseDown](#onmousedown) | C++ \| Lua |
| void(int,float,float,int) | [onMouseUp](#onmouseup) | C++ \| Lua |
| void(float,float,int) | [onMouseMove](#onmousemove) | C++ \| Lua |
| void(float,float,int) | [onMouseScroll](#onmousescroll) | C++ \| Lua |
| void() | [onMouseEnter](#onmouseenter) | C++ \| Lua |
| void() | [onMouseLeave](#onmouseleave) | C++ \| Lua |
| void(int,bool,int) | [onKeyDown](#onkeydown) | C++ \| Lua |
| void(int,bool,int) | [onKeyUp](#onkeyup) | C++ \| Lua |
| void(wchar_t) | [onCharInput](#oncharinput) | C++ \| Lua |
| void(int) | [onGamepadConnect](#ongamepadconnect) | C++ \| Lua |
| void(int) | [onGamepadDisconnect](#ongamepaddisconnect) | C++ \| Lua |
| void(int,int) | [onGamepadButtonDown](#ongamepadbuttondown) | C++ \| Lua |
| void(int,int) | [onGamepadButtonUp](#ongamepadbuttonup) | C++ \| Lua |
| void(int,int,float) | [onGamepadAxisMove](#ongamepadaxismove) | C++ \| Lua |
| void(std::string) | [onActionDown](#onactiondown) | C++ \| Lua |
| void(std::string) | [onActionUp](#onactionup) | C++ \| Lua |

## Enumerations

### Scaling

* **FITWIDTH** — Keeps canvas width fixed; height floats to match aspect ratio.
* **FITHEIGHT** — Keeps canvas height fixed; width floats.
* **LETTERBOX** — Keeps both dimensions; empty bars appear on screen edges.
* **CROP** — Keeps both dimensions; parts of the canvas may be cropped off screen.
* **STRETCH** — Stretches to fill the screen; objects may deform.
* **NATIVE** — Uses the native window resolution as-is.
* **EXPAND** — Shows the whole canvas and fills the window: `FITWIDTH` in a window narrower than the canvas, `FITHEIGHT` in a wider one. With [Integer Scale](scene.md#fixedresolutionintegerscale-fixedresolutionsmoothscroll) both sides can grow.

---

### TextureStrategy

* **FIT** — *Deprecated, removed in a later version.* Works as `RESIZE`. It padded non-power-of-two textures to the next power of two without scaling them, and texture coordinates did not follow the padding, so those textures showed shrunk.
* **RESIZE** — Scales textures to the next power of two. The resampling blurs the edges of atlas tiles, which can show as seams in tilemaps.
* **NONE** — Keeps textures at their size. Every supported backend handles non-power-of-two textures.

---

### Platform

* **MacOS** — Running on macOS.
* **iOS** — Running on iOS.
* **Web** — Running in WebGL/HTML5.
* **Android** — Running on Android.
* **Linux** — Running on Linux.
* **Windows** — Running on Windows.

---

### GraphicBackend

* **GLCORE** — OpenGL Core (desktop).
* **GLES3** — OpenGL ES 3 (mobile/web).
* **D3D11** — Direct3D 11 (Windows).
* **METAL** — Metal (Apple platforms).
* **WGPU** — WebGPU.
* **VULKAN** — Vulkan (Linux and Windows; macOS builds through MoltenVK).

---

### CursorType

`ARROW`, `IBEAM`, `CROSSHAIR`, `POINTING_HAND`, `RESIZE_EW`, `RESIZE_NS`, `RESIZE_NWSE`, `RESIZE_NESW`, `RESIZE_ALL`, `NOT_ALLOWED`

---

### MouseMode

| Value | Cursor | Movement |
| --- | --- | --- |
| `NORMAL` | visible | moves freely (default) |
| `HIDDEN` | hidden | moves freely; absolute position still reported |
| `CAPTURED` | hidden | locked to the window; relative motion only (mouse-look) |
| `CONFINED` | visible | cannot leave the window bounds |

---

### NavigationDirection

`NONE`, `UP`, `DOWN`, `LEFT`, `RIGHT`, `NEXT`, `PREVIOUS`

Where [UISystem.eventOnNavigate](uisystem.md) moves the button focus. `NEXT` and
`PREVIOUS` follow reading order, like Tab and Shift+Tab.

## Property details

### scalingMode

* *Setter:* `static void setScalingMode(Scaling scalingMode)`
* *Getter:* `static Scaling getScalingMode()`

Controls how the logical canvas is mapped to the physical window. See [Scaling](#scaling) for each mode. Like [setCanvasSize](#setcanvassize), a change applies immediately to the running scenes.

---

### textureStrategy

* *Setter:* `static void setTextureStrategy(TextureStrategy textureStrategy)`
* *Getter:* `static TextureStrategy getTextureStrategy()`

Controls automatic resizing of non-power-of-two textures on hardware that requires it. It applies to textures loaded after it is set. Setting the deprecated `FIT` sets `RESIZE`.

---

### vulkanUploadBudgetMiB

* *Setter:* `static void setVulkanUploadBudgetMiB(int mib)`
* *Getter:* `static int getVulkanUploadBudgetMiB()`

Sets the Vulkan upload budget in MiB per in-flight frame, for buffers and
textures updated in the frame and for new textures and meshes. The
engine clamps the value to 16–256. The default of 32 MiB reserves 64 MiB
across two frames. Other graphics backends ignore this value.

Configure it in [Project Settings → Canvas](../../editor/project-settings.md#canvas)
or before graphics initialization. For example, call
`Engine::setVulkanUploadBudgetMiB(128)` in the C++ startup function or set
`Engine.vulkanUploadBudgetMiB = 128` in the exported game's `main.lua`.
The project value is applied before `main.lua`. Once the view is loaded,
the setter logs a warning and leaves the current value unchanged.

---

### maxAnisotropy

* *Setter:* `static void setMaxAnisotropy(int maxAnisotropy)`
* *Getter:* `static int getMaxAnisotropy()`

Samples taken by textures whose minification filter is [LINEAR_MIPMAP_ANISOTROPIC](texture.md#texturefilter), from 1 (off, plain trilinear) to 16. More samples keep surfaces seen at a low angle sharp and cost GPU time; a device that supports fewer uses its own limit. It applies to textures loaded after it is set, so set it before the first scene loads. Exports set it from the project's **Anisotropic Filtering** setting, which the editor reads when the project opens.

---

### callMouseInTouchEvent

* *Setter:* `static void setCallMouseInTouchEvent(bool callMouseInTouchEvent)`
* *Getter:* `static bool isCallMouseInTouchEvent()`

When `true`, receiving a touch event also fires the equivalent mouse event. Useful for cross-platform testing. With several fingers, the left button stays pressed until the last one is lifted.

---

### callTouchInMouseEvent

* *Setter:* `static void setCallTouchInMouseEvent(bool callTouchInMouseEvent)`
* *Getter:* `static bool isCallTouchInMouseEvent()`

When `true`, receiving a mouse event also fires the equivalent touch event.

---

### useDegrees

* *Setter:* `static void setUseDegrees(bool useDegrees)`
* *Getter:* `static bool isUseDegrees()`

When `true` (default), angle parameters in the API expect degrees. Set to `false` to use radians throughout.

---

### allowEventsOutCanvas

* *Setter:* `static void setAllowEventsOutCanvas(bool allowEventsOutCanvas)`
* *Getter:* `static bool isAllowEventsOutCanvas()`

When `true`, mouse move and scroll events are delivered even when the cursor is outside the canvas bounds.

---

### ignoreEventsHandledByUI

* *Setter:* `static void setIgnoreEventsHandledByUI(bool ignoreEventsHandledByUI)`
* *Getter:* `static bool isIgnoreEventsHandledByUI()`

When `true`, gameplay input callbacks are skipped for events already consumed by a UI widget. That covers pointer and touch events, and the keys, gamepad buttons, and left stick that move and press the [focused button](../../manual/user-interface.md#keyboard-and-gamepad-navigation).

---

### updateTime

* *Setter:* `static void setUpdateTime(float updateTime)`
* *Getter:* `static float getUpdateTime()`

Fixed-update interval in **seconds**. Used by `onFixedUpdate` and the physics simulation step. Also accepted in milliseconds via [setUpdateTimeMS](#setupdatetimems).

---

### interpolationAlpha

* *Getter:* `static double getInterpolationAlpha()`

Value in `[0, 1)` representing how far the current rendered frame is between the previous and next fixed-update steps. Physics bodies are already drawn with it (see [PhysicsSystem interpolation](physicssystem.md#properties)); use it to interpolate anything else you move from `onFixedUpdate`.

---

### canvasWidth / canvasHeight

* *Getter:* `static int getCanvasWidth()` / `static int getCanvasHeight()`

Logical canvas dimensions after scaling is applied. These may differ from [preferredCanvasWidth](#preferredcanvaswidth-preferredcanvasheight) when a non-NATIVE scaling mode is active.

---

### preferredCanvasWidth / preferredCanvasHeight

* *Getter:* `static int getPreferredCanvasWidth()` / `static int getPreferredCanvasHeight()`

The dimensions originally passed to [setCanvasSize](#setcanvassize), unaffected by scaling.

---

### viewRect

* *Getter:* `static Rect getViewRect()`

Viewport rectangle computed from canvas size, screen size, and scaling mode.

---

### safeArea

* *Getter:* `static Rect getSafeArea()`

The part of the canvas that no notch or system bar of a phone covers, in canvas units. It is the whole canvas on a desktop and in the editor, except the edges that the `CROP` scaling mode leaves out of the screen. It changes when the player turns the device, so read it when you use it. [UILayout](uilayout.md#safearea) anchors to it.

=== "C++"

    ```cpp
    Rect safe = Engine::getSafeArea();
    minimap.setPosition(safe.getX() + safe.getWidth() - 200, safe.getY(), 0);
    ```

=== "Lua"

    ```lua
    local safe = Engine.safeArea
    minimap.position = Vector3(safe.x + safe.width - 200, safe.y, 0)
    ```

---

### integerScaleRenderSize

* *Getter:* `static Vector2 getIntegerScaleRenderSize()`

The size the main scene's fixed resolution renders at while its [Integer Scale](scene.md#fixedresolutionintegerscale-fixedresolutionsmoothscroll) is on: the typed size, or with `FITWIDTH`, `FITHEIGHT` and `EXPAND` the one that fills the window. Zero when Integer Scale does not apply. Read-only.

---

### deltatime

* *Getter:* `static float getDeltatime()`

Time elapsed in **seconds** since the last draw frame. Multiply movement speeds by `deltatime` inside `onUpdate` to make motion frame-rate independent.

The value is **clamped** to [maxDeltatime](#maxdeltatime). After a long stall — the first frame of a scene (which includes load time), a debugger break, or an alt-tab — the real elapsed time can be several seconds. Returning that unclamped would teleport anything driven by `deltatime` in a single step (and could trigger a physics "spiral of death"). Clamping makes the simulation skip the lost time instead. This matches Unity's `Time.deltaTime` / `Time.maximumDeltaTime` and Godot's max-step behaviour.

> **Tip:** Even with clamping, prefer [`moveTowards`](vector3.md#movetowards) over `direction * speed * deltatime` for "move to a target" logic. It clamps the step to the remaining distance, so it can never overshoot, whatever the frame time.

---

### maxDeltatime

* *Getter:* `static float getMaxDeltatime()`
* *Setter:* `static void setMaxDeltatime(float seconds)`
* *Default:* `0.25`

Upper bound, in **seconds**, for the value returned by [deltatime](#deltatime) and used by the update loop. Lower it for stricter clamping; raise it to allow larger single steps. Must be greater than `0`. Equivalent to Unity's `Time.maximumDeltaTime`.

---

### framerate

* *Getter:* `static float getFramerate()`

Current frames-per-second estimate. Computed from the **raw** (unclamped) frame time, so it stays accurate even on stalled frames where [deltatime](#deltatime) is clamped.

---

### frameStats

* *Getter:* `static const FrameStats& getFrameStats()`

Draw counters for the last completed `systemDraw`, GPU submissions, and the main thread's loading time of the last frame.

| Field | Type | Meaning |
| --- | --- | --- |
| `drawCalls` | `uint32_t` | `draw` submissions issued that frame |
| `instances` | `uint32_t` | Sum of the instance counts passed to those draws |
| `triangles` | `uint64_t` | Triangle estimate from the primitive type and the index/vertex count, multiplied by the instance count (`1` when the draw is not instanced) |
| `loadingTime` | `float` | Milliseconds the main thread spent loading resources in the last frame, the time the [loading budget](#resourceloadingbudget) counts |
| `longestLoad` | `float` | Milliseconds of the longest single load in it, such as one model built or one texture created |

The editor footer shows `drawCalls` and `triangles` next to FPS. The
[`benchmark`](../../editor/command-line.md#benchmark-measure-scene-fps) command averages
the same counters over a measured run.

=== "C++"

    ```cpp
    const Engine::FrameStats& stats = Engine::getFrameStats();
    Log::print("draws %u  tris %llu", stats.drawCalls,
               (unsigned long long)stats.triangles);
    ```

=== "Lua"

    ```lua
    local stats = Engine.frameStats
    Log.print("draws " .. stats.drawCalls .. "  tris " .. stats.triangles)
    ```

---

### systemTime

* *Getter:* `static double getSystemTime()`

Monotonic wall-clock time in **seconds**, independent of scene pausing and update loop throttling.

---

### platform

* *Getter:* `static Platform getPlatform()`

Returns the [Platform](#platform) the engine is currently running on.

---

### graphicBackend

* *Getter:* `static GraphicBackend getGraphicBackend()`

Returns the active [GraphicBackend](#graphicbackend).

---

### openGL

* *Getter:* `static bool isOpenGL()`

Returns `true` when any OpenGL backend (GLCORE, GLES3) is active.

---

### asyncLoading

* *Setter:* `static void setAsyncLoading(bool enable)`
* *Getter:* `static bool isAsyncLoading()`

Enable background resource loading. When active, GPU resource creation must be committed on the main thread via [commitThreadQueue](#startasyncthread-committhreadqueue-endasyncthread-isasyncthread).

The editor always loads asynchronously, Play included. An exported game turns it on at startup unless **Async Loading** is off in [Project Settings](../../editor/project-settings.md#loading), so both behave the same and a [loading screen](scenemanager.md#setloadingscene-getloadingsceneid) keeps animating. A game built without the editor starts with it off.

A web build without thread support has no workers: the getter returns `false` there, and turning it on makes loads wait for later frames on the main thread instead. `static bool isDeferredLoading()` (C++) returns the setting itself. See [Web builds without threads](../../manual/threading-and-async-loading.md#web-builds-without-threads).

---

### resourceLoadingBudget

* *Setter:* `static void setResourceLoadingBudget(float milliseconds)`
* *Getter:* `static float getResourceLoadingBudget()`

Milliseconds of each frame the main thread spends on resources that finished loading in the background: creating textures and building models. What does not fit waits for the next frames. It is not a hard limit: with worker threads, most image files whose pixels take over 8 MiB go in parts, but each model and cube map is made whole, so a large one can take longer. So can a large image that keeps its pixels on the CPU, that is read again, or that loads on the web without threads. Only applies with [asyncLoading](#asyncloading) on. On the web without threads it also covers reading and decoding the files.

`0`, the default, picks a quarter of the frame time the game runs at, between 1 and 4 ms, and 12 ms while [loadScene](scenemanager.md#loadscene) loads a stack. A positive value is used as it is, also during `loadScene`. A negative value creates everything at once.

=== "Lua"

    ```lua
    Engine.resourceLoadingBudget = 2
    ```

=== "C++"

    ```cpp
    Engine::setResourceLoadingBudget(2.0f);
    ```

---

### mouseCursor

* *Setter:* `static void setMouseCursor(CursorType type)`
* *Getter:* `static CursorType getMouseCursor()`

Changes the OS mouse cursor shape. See [CursorType](#cursortype).

---

### mouseMode

* *Setter:* `static void setMouseMode(MouseMode mode)`
* *Getter:* `static MouseMode getMouseMode()`

Sets how the mouse cursor behaves — a single state that covers both its visibility and whether it is free, locked, or confined. See [MouseMode](#mousemode) for every value.

Use `CAPTURED` for first-person cameras, free-look controls, and any interaction that uses mouse deltas instead of an absolute pointer: the pointer is hidden and locked to the window, so it cannot escape while moving. While captured, mouse move events keep firing even when the virtual mouse position moves outside the canvas bounds. Use `CONFINED` to keep a visible cursor from leaving the window without switching to relative motion.

=== "Lua"

    ```lua
    Engine.mouseMode = MouseMode.CAPTURED
    ```

=== "C++"

    ```cpp
    Engine::setMouseMode(MouseMode::CAPTURED);
    ```

!!! note
    `CONFINED` works on Windows and Linux; macOS, browsers and mobile fall back to `NORMAL`. Browser builds implement `CAPTURED` with the Pointer Lock API, so it may only take effect after a user gesture such as a click.

---

### framebuffer

* *Setter:* `static void setFramebuffer(Framebuffer* framebuffer)`
* *Getter:* `static Framebuffer* getFramebuffer()`

Off-screen render target for the full frame output. When set, the engine renders to this framebuffer instead of the window surface.

## Method details

### setScene

* `static void setScene(Scene* scene)`

Sets the main scene. Pass `nullptr` (C++) or `nil` (Lua) to clear the main scene.

---

### getScene

* `static Scene* getScene()`

Returns the current main scene, or `nullptr`/`nil` if none is set.

---

### addSceneLayer

* `static void addSceneLayer(Scene* scene)`

Renders an additional scene as a layer on top of the main scene. Commonly used for HUDs, overlays, or pause menus.

---

### executeSceneOnce

* `static void executeSceneOnce(Scene* scene)`

Adds a scene that runs for a single draw, then is automatically removed. Useful for
rendering a scene to a texture on demand, such as a thumbnail or a preview image.
Passing `nullptr` has no effect.

The scene keeps drawing on every frame until its resources finish loading, so with
asynchronous loading it may take several frames before it is removed. Use
[hasScenesToExecuteOnce](#hasscenestoexecuteonce) to tell whether any are still pending.

---

### removeScene

* `static void removeScene(Scene* scene)`

Removes a specific scene from the active scene stack. If it was queued with
[executeSceneOnce](#executesceneonce), the pending one-shot execution is cancelled so
the scene can be destroyed safely after this method returns.

---

### removeAllSceneLayers

* `static void removeAllSceneLayers(bool removeOneTimeScenes)`

Removes all layered scenes. When `removeOneTimeScenes` is `true`, one-time scenes added via [executeSceneOnce](#executesceneonce) are also removed.

---

### removeAllScenes

* `static void removeAllScenes()`

Removes all scenes, including the main scene and all layers.

---

### isSceneRunning

* `static bool isSceneRunning(Scene* scene)`

Returns `true` if the given scene is currently in the active scene stack.

---

### hasScenesToExecuteOnce

* `static bool hasScenesToExecuteOnce()`

Returns `true` while any scene queued with [executeSceneOnce](#executesceneonce) is still
waiting to be drawn. Useful when the draw loop only runs on demand: a renderer that skips
idle frames must keep drawing while this is `true`, or the queued scenes never render.

=== "C++"

    ```cpp
    Engine::executeSceneOnce(&previewScene);
    if (Engine::hasScenesToExecuteOnce()) {
        // Keep the draw loop running this frame.
    }
    ```

=== "Lua"

    ```lua
    Engine.executeSceneOnce(previewScene)
    if Engine.hasScenesToExecuteOnce() then
        -- Keep the draw loop running this frame.
    end
    ```

---

### getMainScene

* `static Scene* getMainScene()`

Returns the scene set with [setScene](#setscene).

---

### getLastScene

* `static Scene* getLastScene()`

Returns the top-most scene in the stack (the most recently added layer, or the main scene if no layers exist).

---

### pauseGameEvents

* `static void pauseGameEvents(bool pause)`

Pauses delivery of gameplay events (onUpdate, onFixedUpdate, input callbacks) without stopping the render loop. The editor uses this when the project is not in play mode. An event that comes in the pause is lost, except for the [input actions](../../manual/input.md#input-actions): one pressed or let go in it, and still so when the events come back, gets its [onActionDown](#onactiondown) or [onActionUp](#onactionup) then.

---

### setCanvasSize

* `static void setCanvasSize(int canvasWidth, int canvasHeight)`

Sets the preferred logical canvas dimensions. The actual [canvasWidth](#canvaswidth-canvasheight)/[canvasHeight](#canvaswidth-canvasheight) reported at runtime may differ depending on the active [scalingMode](#scalingmode). It applies immediately, also while a scene runs: UI and auto-resized cameras follow the new size.

---

### getViewRect

* `static Rect getViewRect()`

Returns the viewport rectangle calculated from canvas size, window size, and scaling mode.

---

### getIntegerScaleRenderSize

* `static Vector2 getIntegerScaleRenderSize()`

Returns the size [Integer Scale](#integerscalerendersize) renders the main scene's fixed resolution at, zero when it does not apply.

---

### setMousePosition

* `static void setMousePosition(float x, float y)`

Sets the mouse position in logical canvas coordinates and updates `Input.getMousePosition()`.

On desktop builds this also moves the OS cursor. On platforms that do not expose cursor warping, the engine still updates its internal input position, and the next real mouse event may replace it with the platform-reported position.

=== "Lua"

    ```lua
    Engine.setMousePosition(Engine.canvasWidth * 0.5, Engine.canvasHeight * 0.5)
    ```

=== "C++"

    ```cpp
    Engine::setMousePosition(
        Engine::getCanvasWidth() * 0.5f,
        Engine::getCanvasHeight() * 0.5f
    );
    ```

---

### setUpdateTimeMS

* `static void setUpdateTimeMS(unsigned int updateTimeMS)`

Same as [updateTime](#updatetime) but accepts the interval in **milliseconds**.

---

### isUIEventReceived

* `static bool isUIEventReceived()`

Returns `true` inside an input callback when a UI widget consumed that event. With [ignoreEventsHandledByUI](#ignoreeventshandledbyui) turned off, gameplay code can use it to skip UI clicks and menu keys.

---

### isViewLoaded

* `static bool isViewLoaded()`

Returns `true` after the graphics surface is ready (after [onViewLoaded](#onviewloaded) fires).

---

### clearAllSubscriptions

* `static void clearAllSubscriptions(bool includeLifecycle)`

Removes all registered callbacks from all engine events. When `includeLifecycle` is `false`, lifecycle events such as `onViewLoaded` are preserved.

---

### clearComponentSubscriptions

* `static void clearComponentSubscriptions(Scene* scene)`

Removes the callbacks registered on a scene's components — [Button](button.md) `onPress`,
[UI](uicomponent.md) pointer and focus events, panel, scrollbar, text edit, sound, and action
events. [clearAllSubscriptions](#clearallsubscriptions) covers the engine's own events; this one
covers the per-component events.

Callbacks a script adds directly, as in
`getComponent<ButtonComponent>().onPress.add("pressed", ...)`, stay on the component after the
script is gone, so call this before the code behind them is unloaded — the editor does it when a
scene stops and the project library is released.

=== "Lua"
    ```lua
    Engine.clearComponentSubscriptions(scene)
    ```

=== "C++"
    ```cpp
    Engine::clearComponentSubscriptions(&scene);
    ```

---

### setMaxResourceLoadingThreads

* `static void setMaxResourceLoadingThreads(size_t maxThreads)`

Sets the maximum number of worker threads used for background asset loading.

---

### getQueuedResourceCount

* `static size_t getQueuedResourceCount()`

Returns the number of loads still waiting for a background thread: files, and the [detail levels](../../manual/rendering-pipeline.md#mesh-detail-lod) that meshes still have to build. The ones being read or on their way to the GPU are not counted, and a web build without threads always returns `0`.

---

### clearPools

* `static void clearPools()`
* C++ only

Fully clears the texture, texture-data, model, shader, sound, and font caches. This
also destroys pooled GPU textures and shaders, including entries that are still
referenced elsewhere. Use it for engine or graphics-view teardown, not routine level
unloading.

Before clearing during a project or runtime-context switch, stop work that can still
write into the pools, such as pending asynchronous model loads.

---

### clearUnusedPools

* `static void clearUnusedPools()`
* C++ only

Removes cache entries that are no longer referenced outside their pool while keeping
resources that active scenes or engine objects still own. Pending sound and decoded
texture-data work is allowed to finish before those caches are swept. Shader
missing/failed state and custom-shader registrations are also reset.

This is the safer cleanup option after destroying a scene or switching projects.

---

### startAsyncThread / commitThreadQueue / endAsyncThread / isAsyncThread

Used to safely create GPU resources from background threads:

1. Call `startAsyncThread()` at the beginning of the worker function.
2. Create textures, meshes, etc.
3. Call `commitThreadQueue()` periodically (or at the end) to flush pending GPU uploads on the main thread.
4. Call `endAsyncThread()` when the worker is finished.

`AsyncThreadScope` (C++ RAII) wraps start/end automatically.

## Callback event details

### onViewLoaded

* `static FunctionSubscribe<void()> onViewLoaded`

Called once when the graphics backend surface is ready for rendering. If the exported
game shows a [splash screen](scenemanager.md#showsplashscreen), the first callback
waits until the start scene has been built.

---

### onCanvasChanged

* `static FunctionSubscribe<void()> onCanvasChanged`
* Callback: `void()`

Called when the canvas or window size changes. Re-query [canvasWidth](#canvaswidth-canvasheight)/[canvasHeight](#canvaswidth-canvasheight) or reposition UI elements here.

---

### onViewDestroyed

* `static FunctionSubscribe<void()> onViewDestroyed`
* Callback: `void()`

Called when the graphics surface is being destroyed (e.g. app going to background on mobile).

---

### onDraw

* `static FunctionSubscribe<void()> onDraw`
* Callback: `void()`

Called every frame after the updates, right before the scenes are drawn. A minimized
Windows, Linux, or macOS game keeps updating without drawing and skips it, as does a macOS
game whose window can't be seen, so keep game logic in [onUpdate](#onupdate).

---

### onUpdate

* `static FunctionSubscribe<void()> onUpdate`
* Callback: `void()`

Called every frame for variable-step gameplay logic. Multiply movement by [deltatime](#deltatime) to ensure frame-rate independence.

---

### onFixedUpdate

* `static FunctionSubscribe<void()> onFixedUpdate`
* Callback: `void()`

Called at a fixed interval defined by [updateTime](#updatetime). Use for physics, deterministic simulation, and anything that must not depend on frame rate.

---

### onPostUpdate

* `static FunctionSubscribe<void()> onPostUpdate`
* Callback: `void()`

Called each frame after the regular and fixed-step updates and the animations, before the scenes are drawn. World positions and camera views read here are this frame's, and a camera or object moved here is drawn in the same frame, so it suits late-stage logic such as a camera that follows an animated character. Mesh bounds read here are the last frame's, and text, sprite frames and UI layout set here show in the next frame.

---

### onPause

* `static FunctionSubscribe<void()> onPause`
* Callback: `void()`

Called when the system suspends the application (e.g. phone call received, app moved to background). On the web that is the page being hidden; see [Hidden pages](../../building/html5.md#hidden-pages). It also fires while a full-screen ad covers the game and while a web portal pauses it; see [Ads pause the game](../../manual/monetization.md#ads-pause-the-game).

The engine pauses the playing sounds after this callback and resumes them before `onResume`. A sound the game paused itself, here or earlier, stays paused.

---

### onResume

* `static FunctionSubscribe<void()> onResume`
* Callback: `void()`

Called when the application returns to the foreground after a pause, including after each full-screen ad.

---

### onShutdown

* `static FunctionSubscribe<void()> onShutdown`
* Callback: `void()`

Called when the application is closing. Use to flush saves or clean up persistent state.

---

### onSceneLoaded

* `static FunctionSubscribe<void()> onSceneLoaded`
* Callback: `void()`

Called once a scene stack loaded by [`SceneManager::loadScene`](scenemanager.md#loadscene)
has loaded its resources, and once for the start scene, both in exported games and in the
editor's Play. It fires before the [loading scene](scenemanager.md#setloadingscene-getloadingsceneid)
closes, so a level can place its player and camera behind it. `SceneManager::isLoading()`
is still `true` here, and a loading scene can [hold](scenemanager.md#holdloading-releaseloading)
the load to fade out. At startup the [splash screen](scenemanager.md#showsplashscreen)
can still be visible when this event fires. `addChildScene` does not fire it.

=== "Lua"
    ```lua
    function Level:init()
        RegisterEngineEvent(self, "onSceneLoaded")
    end

    function Level:onSceneLoaded()
        self:startLevel()
    end
    ```

=== "C++"
    ```cpp
    Level::Level(Scene* scene, Entity entity): ScriptBase(scene, entity) {
        REGISTER_ENGINE_EVENT(onSceneLoaded);
    }

    Level::~Level() {
        UNREGISTER_ENGINE_EVENT(onSceneLoaded);
    }

    void Level::onSceneLoaded() {
        startLevel();
    }
    ```

---

### onTouchStart

* `static FunctionSubscribe<void(int,float,float)> onTouchStart`
* Callback: `void(int pointer, float x, float y)`
    * **pointer** — Touch identifier for multitouch tracking.
    * **x** — Horizontal position in canvas coordinates.
    * **y** — Vertical position in canvas coordinates.

Called when a new touch contact begins.

---

### onTouchEnd

* `static FunctionSubscribe<void(int,float,float)> onTouchEnd`
* Callback: `void(int pointer, float x, float y)`
    * **pointer** — Touch identifier.
    * **x** — Final horizontal position in canvas coordinates.
    * **y** — Final vertical position in canvas coordinates.

Called when a touch contact is lifted inside the canvas. One lifted outside of it, as on the bars of a letterbox, calls [`onTouchCancel`](#ontouchcancel), unless [allowEventsOutCanvas](#alloweventsoutcanvas) is `true`.

---

### onTouchMove

* `static FunctionSubscribe<void(int,float,float)> onTouchMove`
* Callback: `void(int pointer, float x, float y)`
    * **pointer** — Touch identifier.
    * **x** — Updated horizontal position.
    * **y** — Updated vertical position.

Called whenever a touch contact moves.

---

### onTouchCancel

* `static FunctionSubscribe<void(int,float,float)> onTouchCancel`
* Callback: `void(int pointer, float x, float y)`
    * **pointer** — Identifier of the canceled touch.
    * **x** — Last recorded horizontal position in logical canvas coordinates.
    * **y** — Last recorded vertical position in logical canvas coordinates.

Called when a tracked touch is interrupted, after it has been removed from `Input`.
A per-pointer cancellation preserves other active touches. A full cancellation
removes all tracked touches before emitting this callback once per touch. There is
no separate global callback, and a full cancellation with no tracked touches emits
nothing. Canceling an unknown or already removed identifier also emits nothing.
Use `Input::numTouches()` (`Input.numTouches()` in Lua) to check whether any fingers
remain; it is zero during every full-cancel callback.

Use this alongside [`onTouchEnd`](#ontouchend) to clear actions associated with a
finger. Cancellation does not call UI pointer-up, `onClick`, or `onTouchEnd`, but a
button that finger holds is released, with its `onRelease`, and a drag gets its `onDragEnd`.
Notifications follow `pauseGameEvents`, but do not depend on whether UI consumed
the original touch or whether its position is inside the canvas.

C++ scripts subscribe with `REGISTER_ENGINE_EVENT(onTouchCancel)` and
unsubscribe with `UNREGISTER_ENGINE_EVENT(onTouchCancel)`. Lua scripts use
`RegisterEngineEvent(self, "onTouchCancel")` with a handler named
`function Player:onTouchCancel(pointer, x, y)`.

---

### onMouseDown

* `static FunctionSubscribe<void(int,float,float,int)> onMouseDown`
* Callback: `void(int button, float x, float y, int mods)`
    * **button** — Mouse button index; see [Input](input.md#mouse-buttons) constants.
    * **x** — Horizontal position in canvas coordinates.
    * **y** — Vertical position in canvas coordinates.
    * **mods** — Modifier key bitmask; see [Input](input.md#modifiers).

Called when a mouse button is pressed.

---

### onMouseUp

* `static FunctionSubscribe<void(int,float,float,int)> onMouseUp`
* Callback: `void(int button, float x, float y, int mods)`
    * **button** — Mouse button index.
    * **x** — Horizontal position.
    * **y** — Vertical position.
    * **mods** — Modifier key bitmask.

Called when a mouse button is released, also outside the canvas if it was pressed inside.

---

### onMouseMove

* `static FunctionSubscribe<void(float,float,int)> onMouseMove`
* Callback: `void(float x, float y, int mods)`
    * **x** — Horizontal position in canvas coordinates.
    * **y** — Vertical position in canvas coordinates.
    * **mods** — Modifier key bitmask.

Called when the mouse cursor moves. Also called outside the canvas when [allowEventsOutCanvas](#alloweventsoutcanvas) is `true`.

When [mouseMode](#mousemode_1) is `CAPTURED`, this event keeps firing from relative mouse movement, and `x`/`y` can represent a virtual position outside the normal canvas range.

---

### onMouseScroll

* `static FunctionSubscribe<void(float,float,int)> onMouseScroll`
* Callback: `void(float xoffset, float yoffset, int mods)`
    * **xoffset** — Horizontal scroll amount (positive = scroll right).
    * **yoffset** — Vertical scroll amount (positive = scroll up).
    * **mods** — Modifier key bitmask.

Called when the mouse scroll wheel changes. One notch of a wheel is `1` on every platform, and a trackpad gives fractions of it.

A wheel over a [ScrollView](scrollview.md) moves it and doesn't come here while [ignoreEventsHandledByUI](#ignoreeventshandledbyui) is `true`.

---

### onMouseEnter

* `static FunctionSubscribe<void()> onMouseEnter`
* Callback: `void()`

Called when the mouse cursor enters the canvas boundary.

---

### onMouseLeave

* `static FunctionSubscribe<void()> onMouseLeave`
* Callback: `void()`

Called when the mouse cursor leaves the canvas boundary.

---

### onKeyDown

* `static FunctionSubscribe<void(int,bool,int)> onKeyDown`
* Callback: `void(int key, bool repeat, int mods)`
    * **key** — Key code; see [Input](input.md#keys) constants (`D_KEY_*` in C++, `Input.KEY_*` in Lua).
    * **repeat** — `true` if the key is being held and this is a repeat event.
    * **mods** — Modifier key bitmask.

Called when any keyboard key is pressed.

---

### onKeyUp

* `static FunctionSubscribe<void(int,bool,int)> onKeyUp`
* Callback: `void(int key, bool repeat, int mods)`
    * **key** — Key code.
    * **repeat** — Always `false` on key-up.
    * **mods** — Modifier key bitmask.

Called when any keyboard key is released, or let go because the window lost the focus.

---

### onCharInput

* `static FunctionSubscribe<void(wchar_t)> onCharInput`
* Callback: `void(wchar_t codepoint)`
    * **codepoint** — Unicode code point of the typed character, including composed/accented characters. Lua receives it as a one-character UTF-8 string.

Called for text input. Prefer this over [onKeyDown](#onkeydown) when implementing text fields.

On Windows, macOS, and iOS, a character past U+FFFF, such as an emoji, arrives as two calls
carrying its UTF-16 halves. A [TextEdit](textedit.md) joins them into one character, while
Lua receives each half as U+FFFD.

---

### onGamepadConnect

* `static FunctionSubscribe<void(int)> onGamepadConnect`
* Callback: `void(int gamepad)`
    * **gamepad** — Id of the controller that connected.

Called when a controller is connected (and once for each controller already connected at startup). Query its name with [Input.getGamepadName](input.md#getgamepadname).

---

### onGamepadDisconnect

* `static FunctionSubscribe<void(int)> onGamepadDisconnect`
* Callback: `void(int gamepad)`
    * **gamepad** — Id of the controller that disconnected.

Called when a controller is disconnected. After this fires, [Input.isGamepadConnected](input.md#isgamepadconnected) returns `false` for that id.

---

### onGamepadButtonDown

* `static FunctionSubscribe<void(int,int)> onGamepadButtonDown`
* Callback: `void(int gamepad, int button)`
    * **gamepad** — Id of the controller.
    * **button** — Button index; see [Input](input.md#gamepad-buttons) constants (`D_GAMEPAD_BUTTON_*` in C++, `Input.GAMEPAD_BUTTON_*` in Lua).

Called when a controller button is pressed.

---

### onGamepadButtonUp

* `static FunctionSubscribe<void(int,int)> onGamepadButtonUp`
* Callback: `void(int gamepad, int button)`
    * **gamepad** — Id of the controller.
    * **button** — Button index.

Called when a controller button is released.

---

### onGamepadAxisMove

* `static FunctionSubscribe<void(int,int,float)> onGamepadAxisMove`
* Callback: `void(int gamepad, int axis, float value)`
    * **gamepad** — Id of the controller.
    * **axis** — Axis index; see [Input](input.md#gamepad-axes) constants (`D_GAMEPAD_AXIS_*` in C++, `Input.GAMEPAD_AXIS_*` in Lua).
    * **value** — Axis value in `-1.0`…`1.0`. Sticks are down-positive on the Y axis; triggers rest at `-1` and reach `+1` when fully pressed.

Called when an analog axis (stick or trigger) changes. For always-on movement, polling [Input.getGamepadAxis](input.md#getgamepadaxis) in `onUpdate` is usually simpler than tracking this event.

---

### onActionDown

* `static FunctionSubscribe<void(std::string)> onActionDown`
* Callback: `void(std::string action)`
    * **action** — Name of the [input action](../../manual/input.md#input-actions).

Called when an input action is pressed, by any of its inputs or by [Input.setActionValue](input.md#setactionvalue).

---

### onActionUp

* `static FunctionSubscribe<void(std::string)> onActionUp`
* Callback: `void(std::string action)`
    * **action** — Name of the input action.

Called when an input action is released, also because it was given other inputs. A change made inside [onActionDown](#onactiondown) or `onActionUp` is told after every handler has heard them, by the next frame.
