---
description: Build Doriax from source on macOS.
---

# Building for macOS

## 1. Install dependencies

- **Xcode** with the Command Line Tools (`xcode-select --install`)
- **CMake** — install via [the official installer](https://cmake.org/download/) or
  Homebrew:
- Python 3 for generated editor API suggestion files

```bash
brew install cmake ninja
```

## 2. Clone the repository

```bash
git clone https://github.com/doriaxengine/doriax.git
cd doriax
```

## 3. Configure and build

Using Ninja (single-config):

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -G "Ninja"
cmake --build build --config Release --target doriax-editor
```

The build produces `build/Doriax.app`. The executable inside it is
`Doriax.app/Contents/MacOS/Doriax`, the engine runtime sits beside it as
`libdoriax.dylib`, and the engine SDK is copied to `Contents/Resources/engine-sdk`.

The editor targets macOS 12.0. To change that, pass
`-DCMAKE_OSX_DEPLOYMENT_TARGET=<version>` when configuring.

!!! note "Why the SDK is in `Contents/Resources`"
    `codesign` treats everything under `Contents/MacOS` as code and refuses to sign a
    bundle that has plain files there. The editor resolves the SDK through
    `FileUtils::getEngineDir()`, which checks `Contents/Resources/engine-sdk` first and
    falls back to `engine-sdk/` next to the executable, as on the other platforms.

!!! tip "Using the Xcode generator"
    To work inside Xcode, generate an Xcode project instead:

    ```bash
    cmake -S . -B build -G "Xcode"
    cmake --build build --config Release --target doriax-editor
    ```

    Xcode is a **multi-config** generator, so the bundle is placed under a configuration
    subdirectory such as `build/Release/Doriax.app`.

## Runtime project build

macOS runtime builds default to Metal. The Xcode generator with Metal builds an `.app`
bundle on the native Apple backend (`platform/apple`). Every other generator or backend
builds a plain executable on the native Cocoa backend (`platform/mac`).

```bash
cmake -S engine -B build-runtime \
  -DPROJECT_ROOT=/path/to/project \
  -DCMAKE_BUILD_TYPE=Release \
  -G "Ninja"
cmake --build build-runtime --config Release --target doriax-project
```

For Xcode:

```bash
cmake -S engine -B build-xcode -DPROJECT_ROOT=/path/to/project -G "Xcode"
cmake --build build-xcode --config Release --target doriax-project
```

The Xcode app bundle gets the project's `assets/` and `lua/` folders in
`Contents/Resources`, copied after each build. Plain executables get them copied next
to the executable instead. See [Build Script](build-script.md) for building a Source Code
export.

The engine sets the macOS deployment target to 12.0 for runtime builds.

### Plugins

The [`macos` part](../manual/plugins-apple.md) of plugins goes into the app bundle on
`platform/apple`: the Xcode generator on Metal, as `python3 doriax.py -p macos-xcode`
builds, and the Xcode workspace of Source Code exports. Plain executables leave it out.
The [`cpp` part](../manual/plugins-cpp.md) builds in every macOS build.

!!! note "VSync"
    The project **VSync** setting applies to editor Play mode and supported desktop
    backends, but macOS Metal runtime builds currently remain synchronized. Configuring
    an exported Metal project with VSync disabled prints a CMake warning instead of
    selecting an unsafe zero swap interval.

## Vulkan backend

macOS has no native Vulkan driver. Vulkan runs through **MoltenVK**, a translation layer
over Metal that ships with the [Vulkan SDK](https://vulkan.lunarg.com/). Passing
`-DGRAPHIC_BACKEND=vulkan` builds the runtime against it, presenting to a `CAMetalLayer`
through `VK_EXT_metal_surface`:

```bash
cmake -S engine -B build-vulkan \
  -DPROJECT_ROOT=/path/to/project \
  -DGRAPHIC_BACKEND=vulkan \
  -DCMAKE_BUILD_TYPE=Release \
  -G "Ninja"
cmake --build build-vulkan --config Release --target doriax-project
```

If `VULKAN_SDK` is not set, the build looks for the SDK where its installer unpacks it
(`~/VulkanSDK/<version>/macOS`), so an editor launched from the Dock — which inherits no
shell environment — still finds it.

!!! warning "Not runnable yet"
    The renderer binds its resources through `VK_EXT_descriptor_buffer`, and MoltenVK does
    not implement that extension. A macOS Vulkan build compiles and links, then exits at
    startup with a message saying so, and the configure step prints a warning up front.
    **Metal is the supported macOS backend**; Vulkan is here for the day a driver provides
    the extension. This is also why Vulkan is not offered in the editor's Desktop export.

Shaders for Vulkan projects are compiled to SPIR-V by the editor's shader builder.
