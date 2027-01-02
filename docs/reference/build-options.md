---
description: CMake options, generated artifacts, backends, and build configuration reference for Doriax.
---

# Build Options

Doriax uses CMake for desktop editor/runtime builds and platform tooling for mobile,
Apple, and web exports.

## Common requirements

| Requirement | Notes |
| --- | --- |
| CMake | 3.20 or newer |
| C++ compiler | MSVC, GCC, Clang, or equivalent, capable of the selected `DORIAX_CXX_STANDARD` (C++17 by default) |
| Python 3 | Used by code generation scripts |
| Platform SDK | Required for Android, iOS, macOS, and web builds |

## Editor build

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --target doriax-editor
cmake --install build --config Release --strip
```

`DORIAX_CXX_STANDARD` applies here too, building the editor and engine with it. It is
independent of the standard a project selects: the editor compiles script plugins with
the project's value regardless of how the editor itself was built.

Leave `DORIAX_PHYSICS_2D` and `DORIAX_PHYSICS_3D` on for the editor: it authors every
component, and Play links against its engine library, so the editor needs both backends.
They are meant for runtime builds. So is `DORIAX_LUA`: the editor needs Lua and does not
configure without it.

`DORIAX_PHYSICS_3D_SSE4` applies to the editor too; see [SSE 4.2 on x86](#sse-42-on-x86).
C++ script plugins are built with the same instruction set as the editor that loads them.

On Windows the build also provides `doriax-editor-cmd`, the same editor linked as a
console application for automation and terminal output. It is excluded from the default
build, so request it by name:

```bash
cmake --build build --config Release --target doriax-editor-cmd
```

See [Command-Line Tools](../editor/command-line.md).

## Runtime build

```bash
cmake -S engine -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --config Debug
```

## Scripting entry options

| Option | Effect |
| --- | --- |
| `NO_CPP_INIT` | Disable the C++ startup entry point |
| `NO_LUA_INIT` | Disable the Lua startup entry point |

## Engine/library options

| Option | Effect |
| --- | --- |
| `DORIAX_SHARED` | Build the engine as a shared library when enabled |
| `ENABLE_OPT` | Enable SPIR-V optimizer support when available |
| `EMSCRIPTEN_THREAD_SUPPORT` | Enable pthread support for Emscripten builds |
| `DORIAX_PHYSICS_3D_SSE4` | On by default: build Jolt with SSE 4.1 and 4.2 instructions on 64-bit x86. See [SSE 4.2 on x86](#sse-42-on-x86) |

### SSE 4.2 on x86

`DORIAX_PHYSICS_3D_SSE4` decides the instruction set of Jolt, the 3D physics library, on
64-bit x86. It applies to the editor build and to runtime builds alike; exported projects
keep the default unless you pass it at configure time, for example
`python3 doriax.py -D DORIAX_PHYSICS_3D_SSE4=OFF`.

With GCC and Clang (Linux, FreeBSD, MinGW, Android, a macOS build for Intel alone), the
flags reach the whole engine, the editor and the game, because they link Jolt publicly:
the compiler may use SSE 4.2 and `POPCNT` anywhere in them. With MSVC only Jolt's own code
uses those instructions. Either way the binaries need a processor that has them: Intel
since Nehalem (2008), AMD since Bulldozer (2011) and Jaguar (2013), Intel Atom since
Silvermont (2013).

`OFF` builds Jolt for SSE2 and stops Doriax from asking for more, but it does not take away
what the compiler already targets: Android x86_64 always has SSE 4.2 and `POPCNT`, which
its ABI requires, and so does a toolchain set to `x86-64-v2` or above.

Universal macOS builds (x86_64 and arm64 together), Xcode builds, ARM, the web and 32-bit
x86 ignore the option.

## Runtime project options

| Option | Default | Effect |
| --- | --- | --- |
| `DORIAX_VSYNC_ENABLED` | `ON` | Synchronize supported desktop presentation backends to the display refresh rate. Set to `OFF` to request an uncapped build. macOS Metal remains synchronized. |
| `DORIAX_WINDOW_WIDTH` | `960` | Initial window width in pixels for desktop builds |
| `DORIAX_WINDOW_HEIGHT` | `540` | Initial window height in pixels for desktop builds |
| `DORIAX_WINDOW_MODE` | `0` | Initial window state: `0` windowed, `1` maximized, `2` fullscreen. The Sokol app backend has no maximized support and treats `1` as windowed. |
| `DORIAX_WINDOW_RESIZABLE` | `ON` | Allow resizing the window. Ignored by the Sokol app backend, whose windows are always resizable. |
| `DORIAX_WINDOW_TITLE` | `"Doriax"` | Window title-bar text |
| `DORIAX_STORAGE_ID` | `APP_NAME` | Names the project's saves: their [folder](classes/system.md#getuserdatapath) on desktop and their keys on the web |
| `DORIAX_CXX_STANDARD` | `17` | C++ standard for the engine and the game target. Accepts `17`, `20` or `23` only — configuration fails on any other value. |
| `DORIAX_PHYSICS_2D` | `ON` | Build and link Box2D. `OFF` leaves out 2D bodies, joints and their Lua API. When on, the engine target also defines the `DORIAX_PHYSICS_2D` macro for the game. |
| `DORIAX_PHYSICS_3D` | `ON` | Build and link Jolt. `OFF` leaves out 3D bodies, joints and their Lua API. When on, the engine target also defines the `DORIAX_PHYSICS_3D` macro for the game. |
| `DORIAX_LUA` | `ON` | Build and link Lua. `OFF` leaves out Lua, its API and the Lua scripts of the project, for a game with C++ scripts only. When on, the engine target also defines the `DORIAX_LUA` macro for the game. |
| `DORIAX_HEADLESS` | `OFF` | Linux only: build a [dedicated server](../manual/multiplayer.md#dedicated-server) that opens no window, draws nothing and plays no sound. |
| `DORIAX_ADMOB` | `ON` | iOS only: link Google Mobile Ads and compile the AdMob adapter, defining the `DORIAX_ADMOB` macro. `OFF` leaves [`AdMob`](classes/admob.md) unavailable. |
| `DORIAX_STOREKIT` | `ON` | iOS only: compile the StoreKit 2 adapter, a Swift source that needs Swift 6.1 (Xcode 16.3 or later), defining the `DORIAX_STOREKIT` macro. `OFF` leaves [`InAppPurchase`](classes/inapppurchase.md) unavailable on iOS. |
| `DORIAX_WEB_PORTAL` | `none` | Web only: the game portal SDK built in for [`WebPortal`](classes/webportal.md): `none`, `crazygames`, `poki`, `gamedistribution`, `yandex` or `youtube`. Any other value fails configuration. A portal also defines `DORIAX_WEB_PORTAL_<NAME>`, like `DORIAX_WEB_PORTAL_POKI`. |
| `DORIAX_WEB_PORTAL_GAME_ID` | `""` | Web only: the game ID of portals that need one, which is GameDistribution. |
| `DORIAX_WEB_MAX_PIXEL_RATIO` | `2` | Web only: the most pixels drawn for each CSS pixel on phones and HiDPI screens. See [Screen density](../building/html5.md#screen-density). |
| `DORIAX_WEB_OPTIMIZE_SIZE` | `OFF` | Web only: build the engine and the game for size, with `-Oz` and link-time optimization. Debug builds ignore it. See [Smaller builds](../building/html5.md#smaller-builds). |
| `DORIAX_WEB_PROFILING_FUNCS` | `ON` | Web only: keep the function names in release builds, for stack traces and browser profiles. `OFF` makes the `.wasm` smaller. |

The editor writes these options into exported CMake projects from **Project
Settings** (VSync, the Window settings, the C++ standard, the physics backends, Lua, iOS
**Google AdMob** and **App Store Purchases**, and the web **Game Portal** and
**Max Pixel Ratio**). For a manually configured standalone runtime, override them at
configure time:

```bash
cmake -S engine -B build-runtime \
  -DPROJECT_ROOT=/path/to/project \
  -DDORIAX_VSYNC_ENABLED=OFF \
  -DDORIAX_WINDOW_MODE=2 \
  -DDORIAX_WINDOW_TITLE="My Game" \
  -DDORIAX_CXX_STANDARD=23
```

Vulkan treats `OFF` as a request for Immediate presentation, with Mailbox and then FIFO
as fallbacks according to surface support.

## Graphics backend

Set `GRAPHIC_BACKEND` when configuring a standalone runtime project. The editor's
Desktop export selector passes the corresponding value automatically; Web exports use
`gles3`.

| Option value | Target |
| --- | --- |
| `glcore` | Desktop OpenGL Core |
| `gles3` | OpenGL ES 3 / WebGL-style targets |
| `d3d11` | Windows Direct3D 11 |
| `metal` | macOS and iOS Metal |
| `vulkan` | Vulkan (Linux and Windows) |

On macOS, `vulkan` builds through MoltenVK but cannot run yet — see
[Vulkan backend](../building/macos.md#vulkan-backend).

The root **editor** build reads the same variable, but accepts only `vulkan` or `glcore`
(Linux and Windows, defaulting to `glcore`); macOS is forced to `metal`. There it is a
cached variable, so the build directory keeps the backend it was configured with until
`-DGRAPHIC_BACKEND=` is passed again.

## App backend

The target system selects the app backend, which handles the window, input, and main
loop. Configure prints it as `APP_BACKEND`, but the value is informational: setting it
has no effect.

| Target system | `APP_BACKEND` | Platform code |
| --- | --- | --- |
| Windows | `win` | `platform/win`: native Win32 window with a WGL (OpenGL), Vulkan, or D3D11 context |
| Linux, FreeBSD | `linux` | `platform/linux`: native X11 window with a GLX (OpenGL) or Vulkan context |
| macOS | `apple` | `platform/mac`: native Cocoa executable. With the Xcode generator and Metal, `platform/apple` builds an `.app` bundle instead |
| iOS | `apple` | `platform/apple` |
| Android | `android` | `platform/android`: GameActivity |
| Emscripten | `emscripten` | `platform/emscripten` |

## Generated artifacts

| Artifact | Generated from |
| --- | --- |
| `shaders.h` | Shader sources processed by CMake shader generation |
| `engine_api_suggestions.h` | Lua binding files parsed by `generate_api_suggestions.py` |
| Copied engine directory | Editor export/build support |

## Engine capacity macros

Exported CMake projects and their Xcode workspace receive compiler defines for the largest
capacities the editor measured in the project's scenes and bundles, each floored at the
engine default in `engine/core/Engine.h`. Growing past the default lets large authored
content compile; the floor keeps dynamically spawned content inside the known-safe
baseline.

| Macro | Default | Controls |
| --- | --- | --- |
| `MAX_SUBMESHES` | 4 | Submeshes per mesh |
| `MAX_TILEMAP_TILESRECT` | 64 | Tilemap rectangle tiles |
| `MAX_TILEMAP_TILES` | 512 | Tiles per tilemap |
| `MAX_TILEMAP_FRAMES` | 64 | Frames of the animated tiles per tilemap |
| `MAX_CONTAINER_BOXES` | 30 | Children with a layout per `Container` |
| `MAX_SPRITE_FRAMES` | 32 | Atlas frames per sprite or `Points` object |
| `MAX_SPRITE_ANIMATION_FRAMES` | `MAX_SPRITE_FRAMES` | Frames per sprite animation. The **Sprite Frames** capacity of the project raises both |
| `MAX_EXTERNAL_BUFFERS` | 20 | External vertex/index buffers per mesh |
| `MAX_BONES` | 96 | Bone matrices per skinned mesh, held in its `SkinComponent` |
| `MAX_SHAPES_2D` | 4 | Shapes per 2D body |
| `MAX_SHAPE_POINTS_2D` | 8 | Points per 2D polygon or chain shape |
| `MAX_SHAPES_3D` | 4 | Shapes per 3D body |
| `MAX_SHAPE_VERTICES_3D` | 64 | Vertices per 3D convex hull or mesh shape. A larger mesh that a script makes is kept outside the component |
| `MAX_SHAPE_INDICES_3D` | 192 | Indices per 3D mesh shape, as above |

`MAX_EXTERNAL_BUFFERS` is counted from the glTF files the models and foliage layers use
(an FBX through its imported `.glb`), including the buffers the loader generates, so it
is right even in a [command line](../editor/command-line.md) export that never loads them.

`MAX_BONES` is the size of the matrix array in each skinned mesh's `SkinComponent`;
meshes without a skin don't carry it. Skinned shaders bind those matrices
through a storage buffer or a bone texture and do not embed this count. The editor can
load skins larger than 96; export writes the raised value so the standalone build
matches.

Export only sees what the scenes and bundles hold, while Play grows these arrays as needed.
Content a script builds at runtime, like a skin it loads or a body it gives six shapes, needs
its capacity raised in [Project Settings → Build → Capacities](../editor/project-settings.md#capacities)
(`capacities` in `project.yaml`); export takes the larger of that and what it measured, in
the CMake project and the Xcode workspace alike. In a standalone engine build, pass the
compiler define instead. The engine and the game must be built with the same value.

Export measures only the macros above. These other limits keep their engine values in
every build:

| Macro | Value | Controls |
| --- | --- | --- |
| `MAX_MESH_LODS` | 4 | Detail levels per submesh, the source plus three simplified ones (see [Mesh detail](../manual/rendering-pipeline.md#mesh-detail-lod)) |
| `MAX_MORPHTARGETS` | 8 | Morph targets per mesh, fewer when they carry normals or tangents (see [GLTF limits](../manual/3d-graphics.md#gltf-compatibility-and-limits)) |
| `MAX_TEXT_FONTS` | 4 | Font slots per text, the main font and three fallbacks |
| `MAX_BROADPHASELAYER_3D` | 6 | 3D broad-phase layers |
| `MAX_BODIES_3D` | 10240 | 3D bodies in one scene, soft bodies, ragdoll parts and the inner bodies of 3D characters included |
| `MAX_BODY_PAIRS_3D` | 65536 | Pairs of 3D bodies whose bounds touch in one step |
| `MAX_CONTACT_CONSTRAINTS_3D` | 20480 | Pairs of 3D bodies in contact in one step |
| `MAX_TERRAINGRID` | 16 | Root nodes per terrain, so `rootGridSize` goes up to 4 |
| `MAX_WATER_EXCLUSIONS` | 8 | Water exclusions per water draw, the ones nearest the camera |

Past `MAX_BODIES_3D` a new 3D body, or a 3D character's inner body, is not created and the log
says so. Past the two pair limits, Jolt ignores the extra contacts of that step and bodies sink
into each other; the log warns the first time in each run. At these values a scene's 3D world
reserves about 12 MB, most of it untouched until bodies meet. It is made at the scene's first 3D
body, soft body, character or ragdoll, so 2D and UI scenes reserve nothing; a 3D ray cast before
that hits nothing. These three have no project setting: raise them with a compiler define, as
`-DMAX_BODIES_3D=20480` in a standalone engine build, an `add_definitions` line in an exported
CMake project, or the project-level **Preprocessor Macros** of an exported Xcode workspace. The
next export writes those projects again, so add it after each one.

The light and shadow limits are listed under
[Shadow maps](../manual/rendering-pipeline.md#shadow-maps) and
[2D lighting and shadows](../manual/rendering-pipeline.md#2d-lighting-and-shadows) in
Rendering Pipeline. The editor compiles them into the shaders it builds, so an exported
project can't change them.

## Platform guides

See [Building Overview](../building/overview.md), then use the guide for your target
platform.
