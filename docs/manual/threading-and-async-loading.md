---
description: Async loading, thread pool, queued work, and web threading caveats in Doriax.
---

# Threading & Async Loading

Doriax includes thread utilities and async loading support for resource-heavy work such
as loading large models, generating terrain, or pre-warming audio pools in the
background. Threading support depends on the target platform and build options.

## Why async loading?

Synchronous loading freezes the game loop for the duration of the load. For large
assets (multi-megabyte models, terrain heightmaps, audio files), this produces
noticeable hitches. Async loading moves the heavy work to a worker thread while the
main thread continues rendering a loading screen or animating a progress indicator.

## Automatic async resource loading

The simplest way to use threading is **async loading**: the resource pools (textures,
models, sounds, shaders) load data on a worker thread pool and the engine handles the rest.
New projects have it on for their exported games, set by **Async Loading** in
[Project Settings → General → Loading](../editor/project-settings.md#loading). In a game
built without the editor, turn it on at startup:

=== "Lua"

    ```lua
    Engine.asyncLoading = true   -- property in Lua
    Engine.setMaxResourceLoadingThreads(4)
    ```

=== "C++"

    ```cpp
    Engine::setAsyncLoading(true);
    Engine::setMaxResourceLoadingThreads(4);
    ```

While resources load, the entity is created immediately and the resource appears when
its data is ready. An object on screen that gets other textures keeps the old ones until all
the new ones of its material are ready. One that gets its first texture or its first normal
map is hidden until it loads. Pixels that a script gives to a texture show in that same frame.
`Engine.getQueuedResourceCount()` tells how many loads still wait for a worker, without the ones
being read or on their way to the GPU. It counts files, and the
[detail levels](rendering-pipeline.md#mesh-detail-lod) that meshes still have to build. To know
when a scene is ready, use [onSceneLoaded](../reference/classes/engine.md#onsceneloaded).

A script that sets another file in every frame is faster than the loading, and the object
shows only the files that had time to load. Pack the images of such an animation in a
[sprite sheet](../editor/sprite-sheets.md).

Decoding runs on the workers, but the main thread still creates textures on the GPU and builds
the entities of parsed models. When many finish together, as when a part of the world spawns,
they share a slice of each frame and the rest wait for the next frames, so they appear one
after another instead of in one long frame. The slice is a quarter of the frame time the
game runs at, between 1 and 4 ms, and 12 ms while
[loadScene](../reference/classes/scenemanager.md#loadscene) loads a stack. With worker
threads, most image files whose pixels take over 8 MiB are sent to the GPU in parts, which can
take several frames. The slice is not a hard limit: a single large model or cube map can still
take longer, and so can a large image that keeps its pixels on the CPU, that is read again, or
that loads in a web build without threads. Set
[Engine.resourceLoadingBudget](../reference/classes/engine.md#resourceloadingbudget) to choose
the slice in milliseconds. Without async loading everything is created as soon as it is needed.

A file that nothing needs any more while it loads, such as one of a deleted scene or an
unloaded bundle, stops without making the game wait: if it was still queued it never starts,
and if a worker was already reading it the result is thrown away. A file something else also
asked for keeps loading.

### Web builds without threads

A web build without thread support has no workers, so `Engine.asyncLoading` reads `false`
there. Async loading still works, on the main thread: reading and decoding files
also goes into the frame's slice, so the textures, sounds and models of a scene, a preload
or a bundle load a few per frame while the game keeps rendering and taking input. A sound
that is asked to play goes ahead of them, one per frame, so it is not heard late. A file that
replaces the texture of an object on screen does not wait either: it is read in that same frame.
`Engine::isDeferredLoading()` (C++) tells whether loads wait for later frames this way.

Each file is still read and decoded in one go, so these can take longer than a frame:

- one large texture, sound or model, which is parsed and built in the same frame;
- a shader the first time a material with it is drawn;
- the entities and scripts of a scene that `loadScene` builds, as on every platform.

`Engine::getFrameStats()`, in Lua `Engine.frameStats`, reports the time the last frame spent loading and its longest
single load, so you can find the file that blocks a frame.

## Async thread scope (manual background work, C++)

For your own background work, bracket it with `Engine::AsyncThreadScope` (an RAII
helper around `Engine::startAsyncThread()` / `Engine::endAsyncThread()`). While inside
an async scope, GPU resource creation is **deferred to a commit queue** instead of
touching the graphics API from the wrong thread. When the outermost scope ends, the
queue is flushed automatically (you can also flush manually with
`Engine::commitThreadQueue()` from the main thread):

=== "C++"

    ```cpp
    #include "Engine.h"

    void loadLevelInBackground() {
        Engine::AsyncThreadScope asyncScope;

        // Heavy work on the worker thread. Engine objects created here defer
        // their GPU-side resources to the commit queue.
        model.loadGLTF("models/level.gltf");

    } // scope ends → queued GPU work is committed
    ```

Use `Engine::isAsyncThread()` to check whether the current code runs inside an async
scope.

## Thread pool

`ThreadPoolManager` is the worker pool behind async resource loading. In C++ you can
also dispatch your own tasks to it. `enqueue` is an instance method — get the singleton
first:

=== "C++"

    ```cpp
    ThreadPoolManager::getInstance().enqueue([]() {
        // parse data, decompress files, run a simulation step, etc.
    });
    ```

The pool is initialized on demand with one thread per hardware core by default;
`Engine::setMaxResourceLoadingThreads(n)` re-initializes it with a specific worker
count. The pool is shared across the engine; avoid blocking workers with long
synchronous operations. (In Lua only `initialize`, `shutdown`, and `getQueueSize` are
exposed — task dispatch is C++-only.)

## Tracking loading progress

`ResourceProgress` is a static tracker that reports per-resource and overall build
progress while async loads are running. Read the overall progress to drive a loading
bar:

=== "Lua"

    ```lua
    function LoadingScreen:onUpdate()
        if ResourceProgress.hasActiveBuilds() then
            local overall = ResourceProgress.getOverallProgress()
            progressBar.value = overall.totalProgress * 100
            statusText.text = overall.currentBuildName
        end
    end
    ```

=== "C++"

    ```cpp
    if (ResourceProgress::hasActiveBuilds()) {
        OverallBuildProgress overall = ResourceProgress::getOverallProgress();
        progressBar.setValue(overall.totalProgress * 100.0f);
    }
    ```

`OverallBuildProgress` carries `totalProgress` (0–1), `totalBuilds`,
`completedBuilds`, `currentBuildName`, `currentBuildType`, and `hasActiveBuilds`. Your
own loaders can participate by calling `ResourceProgress.startBuild(id, type, name)`,
`updateProgress(id, value)`, and `completeBuild(id)` / `failBuild(id)`.

## Platform caveats

| Platform | Threading behavior |
| --- | --- |
| Desktop (Windows, Linux, macOS) | Full `std::thread` support; thread pool fully functional |
| Android | Full thread support via POSIX threads |
| iOS | Full thread support via POSIX threads |
| HTML5 (Emscripten) | Threads require `SharedArrayBuffer` and COOP/COEP headers on the server. Without pthreads, the engine defines `NO_THREAD_SUPPORT` and runs single-threaded, and async loading [spreads the loads over frames](#web-builds-without-threads) |

For web, test async loading in the build you deploy, with or without pthreads.

## Practical rules

- Prefer the built-in async loading (`Engine.asyncLoading = true`) over manual threads —
  the resource pools already handle the thread-safety details.
- For manual background work, wrap it in `Engine::AsyncThreadScope` so GPU resource
  creation is deferred to the commit queue instead of running on the wrong thread.
- Spawn physics bodies and mutate scene hierarchies **only on the main thread**.
- Do not hold scene references or entity handles on worker threads without synchronization.
- Test async loading on the slowest target device — the loading time and race conditions
  may not reproduce on a fast desktop machine.

## Loading screens

`SceneManager` shows a loading screen for you. Pick a UI scene as the **Loading Scene**
in [Project Settings → General → Loading](../editor/project-settings.md#loading), and a
transition with `loadScene` works as follows.

1. The loading scene appears on top of the running scene, which keeps running below it but
   no longer gets UI input.
2. After the loading delay, the old scene is replaced behind it. The new scene's entities
   and scripts are built on the main thread, so the game freezes for that moment with the
   loading scene on screen.
3. The new scene's textures, sounds and models stream in on worker threads, or a few per
   frame on the web without threads, while the loading scene keeps animating. Once they are
   loaded, `Engine.onSceneLoaded` fires and the loading scene is removed, or fades out first
   if a script [holds the load](../reference/classes/scenemanager.md#holdloading-releaseloading).
   With **Async Loading** off they all load in the first frame, which stops the animation.

By default the loading scene also covers the first load. To show a logo instead at
startup, enable [Splash Screen](../editor/project-settings.md#splash-screen). Later
transitions still use the loading scene. The splash blocks gameplay input until it
has faded out.

The same settings can be made from code, at startup:

=== "Lua"

    ```lua
    Engine.asyncLoading = true
    SceneManager.setLoadingScene("Loading")
    SceneManager.loadingDelay = 0.3

    -- LoadingScreen.lua, on the Loading scene
    function LoadingScreen:onUpdate()
        if not SceneManager.loading then return end
        self.bar.width = math.floor(360 * SceneManager.loadingProgress)
    end
    ```

=== "C++"

    ```cpp
    Engine::setAsyncLoading(true);
    SceneManager::setLoadingScene("Loading");
    SceneManager::setLoadingDelay(0.3f);

    // LoadingScreen.cpp, on the Loading scene
    void LoadingScreen::onUpdate() {
        if (!SceneManager::isLoading()) return;
        bar->setWidth((unsigned int)(360 * SceneManager::getLoadingProgress()));
    }
    ```

A level script starts gameplay in
[`Engine.onSceneLoaded`](../reference/classes/engine.md#onsceneloaded): the level is loaded,
and the loading scene still covers it while it places the player and camera. See
[SceneManager.setLoadingScene](../reference/classes/scenemanager.md#setloadingscene-getloadingsceneid).

## Preloading the next scene

A loading screen hides the wait; preloading removes most of it.
[`SceneManager.preloadScene`](../reference/classes/scenemanager.md#preloadscene-getpreloadprogress-cancelpreload)
loads the next scene's textures, sounds and models on worker threads while the player is
still in the current one. When `loadScene` runs later, only the scene's entities are
built, and the loading screen closes almost at once.

A preload waits behind the files the running scenes ask for. With two or more worker threads,
one of them never takes its files, so a large preload does not delay what appears in the game
now. Its models also decode their images on a single thread. A file of the preload that a
scene asks for, such as one `loadScene` needs, moves ahead in the queue, and every file of the
scene being loaded goes first. On the web without threads, a preload reads its files on the
main thread in what is left of each frame's slice, after the running scenes, and parses
its models too, so `1` means the files are ready.

=== "Lua"

    ```lua
    SceneManager.preloadScene("Level2")          -- near the end of Level1
    if SceneManager.getPreloadProgress("Level2") == 1 then
        -- everything is loaded
    end
    ```

=== "C++"

    ```cpp
    SceneManager::preloadScene("Level2");        // near the end of Level1
    if (SceneManager::getPreloadProgress("Level2") == 1.0f) {
        // everything is loaded
    }
    ```

## See also

- [ThreadPoolManager](../reference/classes/threadpoolmanager.md)
- [ResourceProgress](../reference/classes/resourceprogress.md)
- [Data](../reference/classes/data.md)
- [File](../reference/classes/file.md)
