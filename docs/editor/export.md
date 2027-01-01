---
description: Export modes (Source Code, Desktop, Web), settings, generated files, shader compilation, and platform builds in the Doriax editor.
---

# Export Window

The **Export Window** turns a Doriax project into something you can ship. It collects
generated scene and bundle C++, resources, scripts, engine runtime files, and compiled
shaders — and, depending on the mode, also compiles the result into a ready-to-run
build.

![The Export Project window: Source Code, Desktop, and Web modes](../assets/screenshots/export-modes.png)

## From editor data to runtime code

The engine runtime is independent of the editor. Export generates C++ that uses the
public runtime API; the resulting game builds and runs without the editor or its
internal project model.

| Project input | Exported form |
| --- | --- |
| `.scene` files | C++ factory functions that create entities and configure their components |
| `.bundle` files included in the build | C++ factory functions for reusable entity hierarchies |
| User C++ scripts | Source files copied unchanged and compiled alongside generated code, with separate generated script bindings |
| Lua scripts | Runtime resources loaded by the engine's Lua binding |
| Textures, models, audio, and other assets | Runtime resources copied or packaged for the target |
| FBX models | Their glTF conversion, shipped as `<name>.fbx.glb` beside the FBX's path (see [FBX models](#fbx-models)) |
| Sprite sheets | Their packed texture, shipped as `<name>.sheet.png` beside the sheet's path (see [Sprite sheets](#sprite-sheets)) |

Scene and bundle setup therefore runs as compiled code, without parsing the editor's
YAML scene and bundle files at runtime. Lua and external assets remain resources;
export does not convert them all into C++.

**Source Code** export lets you inspect and build this code with standard toolchains.
**Desktop** and **Web** compile it into the final application. Editor Play mode has a
separate build workflow; use export for distribution.

!!! note "Asset directory contents"
    Files inside the assets directory ship as they are, except FBX models, which ship as
    their glTF conversion, and sprite sheets, which ship as their packed texture. When that directory is left at
    the project root, that includes the `.scene`, `.bundle`, and `project.yaml` files.
    The game never reads them, so point the assets directory at a dedicated folder to
    keep authoring files out of the build.

## Opening the Export Window

Choose **File → Export Project...** from the menu bar, or press the **Export** button in
the toolbar.

## Export modes

The window opens with three modes to choose from:

| Mode | Output | Use it when |
| --- | --- | --- |
| **Source Code** | A self-contained buildable C++ project (engine source included) for Android, iOS, Web, Windows, macOS, and Linux | You want full control of the build, target mobile platforms, or integrate with CI |
| **Desktop** | A ready-to-run native executable for the machine you are on (Linux, Windows, or macOS) | You want a playable desktop build without touching a compiler |
| **Web** | HTML + JavaScript + WebAssembly via [Emscripten](https://emscripten.org/) | You want a browser build without running `emcmake` yourself |

Selecting a mode opens its settings screen; the **Back** button returns to the mode
selection.

**Desktop** and **Web** run the Source Code pipeline internally: they generate the full
project into a build cache inside your project (`.doriax/export/desktop` or
`.doriax/export/web`), compile it there, and copy only the final artifacts to your
chosen destination folder.

## Common settings

All modes share these settings:

| Setting | Meaning |
| --- | --- |
| **Target / Destination Directory** | Where the output goes. With files in it, the window asks before replacing the ones of the same name. The others stay, and a source file left by an earlier Source Code export can break the build, so an empty directory is safer there |
| **Start Scene** | Scene loaded when the exported game launches |
| **Shaders** | The shader variants compiled into the build (pre-filled from your scenes; add or remove entries as needed) |

Under the settings the window lists the files that the scenes and bundles name and that are
not there; see [Missing files](project-workflow.md#missing-files).

The output folder is remembered **per project and per export mode**, so switching from
Desktop to Source Code brings back the folder you last used for that mode rather than
overwriting one with the other. A project that has never been exported starts from the
**Default Export Directory** in [Editor Settings](editor-settings.md#general), when one
is set. Both are machine-local: they live in the project's `.doriax/user/build.yaml`,
which is not committed, not in `project.yaml`.

**Start Scene** is the same setting as [Project Settings →
General](project-settings.md#project); changing it here changes it for the project.

The assets and Lua folders that ship with the build come from
[Project Settings](project-workflow.md#assets-and-lua-directories), not from this window:
stored references are relative to those directories, so exporting a different one would
break every path in the scenes.

The experimental **Native Resource Pack** choice also comes from **Project Settings →
Directories**. It is off by default; see [Native resource pack](#native-resource-pack)
for its output and runtime restrictions. **Compress Images** is beside it; see
[Compressed images](#compressed-images).

### Application identity and platform settings

The Export Window does not ask for the application's name, identifier, version or icons:
those come from [Project Settings](project-settings.md), so every export mode and the
command line produce the same identity. What the exporter writes with them depends on
the target:

| Written into | From | Applies to |
| --- | --- | --- |
| Web page title, favicon, HTML shell, `<head>` include, and the game portal SDK | [Web settings](project-settings.md#web) | Web mode and Source Code |
| `.desktop` launcher (`Name`, `Comment`, `Categories`) and `app_icon.png` | [Linux settings](project-settings.md#linux) and the window icon | Linux builds from any mode |
| Executable icon and `VERSIONINFO` resource (`app_icon.rc`) | [Windows settings](project-settings.md#windows) and the window icon | Windows builds from any mode |
| `Info.plist`, bundle identifier, `AppIcon` asset set, and on iOS the Google Mobile Ads frameworks and the StoreKit adapter | [macOS](project-settings.md#macos) and [iOS](project-settings.md#ios) settings | Source Code exports (the generated Xcode workspaces) |
| `build.gradle` (including the AdMob and Play Billing libraries), `AndroidManifest.xml`, `strings.xml`, `styles.xml`, launcher icons | [Android settings](project-settings.md#android) | Source Code exports (the generated Android Studio workspace) |
| A Gradle module for the `android` part of each [plugin](../manual/plugins.md), its entries in `settings.gradle`, `app/build.gradle` and the manifest | The plugin folders of the project | Source Code exports (the generated Android Studio workspace) |
| The `ios` and `macos` parts of plugins in the Xcode targets, their frameworks, Swift packages and `Info.plist` keys | The plugin folders of the project | Source Code exports (the generated Xcode workspace) |
| `project/plugins/`: the `cpp` parts of plugins, and `web-plugins.js` with their `web` parts | The plugin folders of the project | Every export mode, each with the parts it builds |

The executable and CMake target are still named after the **project name**, not the
application name, so renaming the application does not rename the binary.

### Shaders

The shader list is populated automatically from every saved scene, including a live scan
of the currently open scenes — so a component added since the last save (for example a
shadow-casting 2D light) is already accounted for.

During export the editor loads closed scenes and refreshes their saved variants. For
supported 2D and UI scenes, it can determine the variants from the scene's components
even in a [command-line export](command-line.md#shader-variants-from-scenes).

If the editor cannot verify the list after a scene or one of its bundles changes, the
export warning names the affected scenes. Open each one, let it finish drawing and
save it. For objects created by scripts, run the scene in Play and make sure those
objects appear before stopping. The exported project exits if it needs a missing variant.
Changes to model or material files can go undetected. See
[Where the set comes from](../manual/shader-variants.md#where-the-set-comes-from).

Each entry shows where it came from:

| Icon | Entry | Meaning |
| --- | --- | --- |
| Cubes | Normal | Collected from the project scenes |
| Clock | Unused | Listed in an open scene that does not use it as it is: Play found it, or a setting has changed since |
| Plus | Addition | Added by hand with **Add** |
| Trash | *(Excluded)*, greyed out | Removed by hand, kept in the list so it can be restored |

Use **Add** if your game enables a feature only at runtime from scripts (say, turning on
SSR) so its shaders ship too. **Delete** on a collected shader does not remove the row —
it marks it *(Excluded)* and greys it out, so you can always see what a build is leaving
out and why the list is shorter than the scenes suggest. Selecting an excluded entry
turns the button into **Restore**, and **Reset Shader Overrides** clears every manual
addition and exclusion at once.

Scenes only add to their lists, so every setting you try leaves its variants behind, and
each one makes the export slower and larger. **Forget Unused** takes the entries with the
clock out of the open scenes. Those that only scripts turn on leave too, so save the scenes
and **Play** them afterwards, until everything has appeared, to find them again. Closed
scenes keep their lists.

Additions and exclusions are saved in `project.yaml` under `export`, and they are
**shared by all three export modes** — a shader you exclude for a Desktop test build is
excluded from the Source Code export too. A [command-line export](command-line.md#project-settings-the-command-line-uses)
applies them as well, unless `--shader` lists the shaders itself, and AI agents edit them
with the `set_export_shaders` tool, which also lists and forgets the unused ones. A variant with a [shader file](../manual/shader-files.md)
or graph names it after `@` by its project-relative path, rather than by a session id, so
the list survives reopening the project: `mesh:8@shaders/wind.glsl` is the mesh with the
engine's wind, and `mesh:8@shaders/see_through.glsl` the mesh with see-through.

## Source Code mode

Exactly the classic export: choose the **graphic backends** to include (OpenGL, OpenGL ES
3, Direct3D 11, Metal for macOS and iOS, Vulkan) — this decides which shader formats are
compiled in — and get a buildable CMake project in the target directory.

![Source Code export with the shader list and the platform presets](../assets/screenshots/export-source-code.png)

The source builds for every supported operating system regardless of this choice; only the
shaders are affected, so include every backend the project may eventually be built with.
See [Shader compilation](#shader-compilation) for which target needs which backend.

### Choosing the backends

The **Graphic Backends** section has two tabs over the same selection:

| Tab | Use it to |
| --- | --- |
| **Platform Presets** | Tick the platforms you intend to ship — Windows, Linux, macOS, iOS, Android, Web — and let the editor select the backends each one needs |
| **Custom Backends** | Tick individual backends, with the shader language of each shown in its tooltip |

Switching tabs keeps the current selection, and the line under the tabs always spells out
which backends the export will include. The two work together rather than overriding each
other: a backend you tick by hand is kept even when a preset also covers it, and turning
a platform off only clears the backends that preset added.

A project that has never configured this opens on **Platform Presets** with the platform
you are running on already ticked; once a selection is saved, the window reopens on
**Custom Backends** showing it. The selection is stored in `project.yaml` under
`export.sourceCode.graphicBackends`, so it travels with the project.

| Preset | Selects |
| --- | --- |
| **Windows** | OpenGL, Vulkan, Direct3D 11 |
| **Linux** | OpenGL, Vulkan |
| **macOS** | Metal (macOS), OpenGL |
| **iOS** | Metal (iOS) |
| **Android** | OpenGL ES 3 |
| **Web** | OpenGL ES 3 |

### Generated output structure

```
output/
├── CMakeLists.txt       ← build system entry point
├── doriax.py            ← configure and build script
├── core/  libs/  platform/  renders/  workspaces/
│                        ← engine runtime source (copied from the editor's SDK)
├── shaders/             ← compiled shader headers for the selected backends
└── project/
    ├── main.cpp         ← generated startup entry point
    ├── *.cpp            ← generated scene and bundle factory sources
    ├── assets/          ← contents of the project's assets directory
    │                    ← (or resources.pak only, when packing is enabled)
    ├── lua/             ← contents of the project's Lua directory
    │                    ← (empty directory kept when packing is enabled)
    └── scripts/         ← your registered C++ scripts
```

Those three trees are filtered rather than mirrored, which matters when the assets and Lua
directories are left at their default `<Project root>` and all three come from the same
folder:

- **C++ sources and headers** only ever reach `scripts/`, at their path relative to the
  project root — a script kept in `scripts/CharacterController.cpp` therefore exports as
  `project/scripts/scripts/CharacterController.cpp`, which is the path the generated
  `scene_scripts.cpp` includes it by.
- **Lua sources** only reach `lua/`, the root `lua://` and `require` resolve against; they
  are not copied to `assets/` as well. A Lua file outside the Lua directory has no other
  home, so it still ships as an asset. With [Lua](project-settings.md#lua) off, no Lua
  source ships.
- **Data files** a script may read through either prefix (`.json`, `.txt`, `.csv`, `.dat`
  and similar) are copied to both trees.

- **Plugin code** — the part folders of a [plugin](../manual/plugins.md) (`android`, `ios`,
  `macos`, `web`, `cpp`, `lua` and `editor`) and its `doriax-plugin.yaml` — is left out of
  these copies. Exports put each part where its platform builds it, and the `.lua` files of
  a `lua` part in `lua/<plugin name>/`.

A folder appears in the export only when a file lands in it, so a folder holding nothing
but scripts leaves no empty directory behind. The exception is a packed Source Code
export, which keeps an empty `project/lua/` directory for the generated Xcode workspace.

Export folders inside the project, such as `<project>/export`, are left out of everything
an export copies, so an export never copies itself or an earlier one. Besides its own
folder, that is any folder holding a Source Code export (`doriax.py`), a Desktop build
(`MyProject` or `MyProject.exe`) or a Web build (`MyProject.wasm`). The target can't be
the project directory itself, or its assets or Lua directory.

Build it afterwards with the appropriate [platform toolchain](#platform-toolchains), or
run `python3 doriax.py` in the export folder to configure and build it in one step. See
[Build Script](../building/build-script.md).

## Compressed images

PNG files are often a large part of a download. Enable **Project → Project Settings →
Directories → Compress Images** and every export writes the PNG, BMP, TGA and PSD images as
WebP. The files of the project stay as they are, and the exported ones keep their names, so
scenes and scripts find them as before: the engine reads what is in a file, whatever its
extension.

**Image Quality** is 100 by default, which keeps every pixel. Below 100 the colors change a
little and the files get much smaller. In a project with 36 MB of PNG files, 100 made them 17%
smaller and 85 cut them in half.

Some images keep every pixel at any quality, because their channels are no color and a small
change in them shows on the surfaces: the normal, metallic, roughness and occlusion maps of
materials, models and terrain layers, the normal and foam maps of water, the height, weight and
density maps of terrains, and the textures given to the
[parameters of a shader](../manual/shader-files.md#textures). The export finds them in the scenes
and models. For another one that must stay exact, such as a normal map that only a script names,
use a lossless WebP file of your own.

An image also keeps every pixel when the loss would not make it at least a third smaller. Icons
and other flat art are often like that, and would lose their clean edges for little.

These ship as they are: JPG, WebP and the other formats, images with 16 bits or a single
channel, those inside a GLB file, and any that would not get smaller.

## Native resource pack

Enable **Project → Project Settings → Directories → Native Resource Pack** to combine
the exported `assets/` and `lua/` trees into one `resources.pak`. This experimental,
project-wide option is intended for ready-to-run **Desktop** exports and Android builds
made from **Source Code** output. It has no effect on **Web** mode, which continues to
produce Emscripten's `.data` bundle.

The resulting layout depends on the export mode:

| Mode | Resource output when packing is enabled |
| --- | --- |
| **Desktop** | `resources.pak` beside the executable; loose `assets/` and `lua/` directories are removed |
| **Source Code** | `project/assets/resources.pak`; the loose contents are removed, while the empty `project/lua/` directory is retained for generated Xcode workspace compatibility |
| **Web** | Unchanged; Emscripten emits its normal `.data` bundle |

The pack preserves the usual logical names. High-level loaders, Lua `require()`, script
entries, and `Data::open()` can read plain asset-relative paths, `asset://` paths, and
`lua://` paths transparently; external buffers and images referenced by GLTF models work
the same way. Absolute paths, `data://`, and other schemes continue to resolve outside
the pack. Editor Play mode is unaffected: it always reads the project's loose source
files.

!!! warning "Experimental limitations"
    - `File` opens real filesystem files and cannot open a packed entry. Use `Data` (or
      an engine resource loader) for read-only packaged resources. This also means each
      opened entry is read into memory rather than exposed as a streaming file handle.
      `FileData.newFile()` follows the same rule: a packed path returns an in-memory
      `Data` object even when a file handle was requested.
    - A pack must remain below **2 GiB**. Export stops with an error if the combined
      header and resource data exceed that limit.
    - Packing only obfuscates the bytes; it does **not** encrypt or securely protect
      shipped assets.
    - `resources.pak` and `resources.pak.tmp` are reserved, case-insensitive names at
      the top level of the configured assets directory. Rename any file or directory
      with either name before exporting, even when packing is disabled.

If you disable the option and export again, the exporter removes a stale pack and ships
the loose resource directories again. Command-line exports honor the saved project
setting; there is no separate CLI switch.

## FBX models

A game never reads FBX. Export ships the glTF conversion of every FBX in the assets
directory beside it, as `<name>.fbx.glb`, and the engine loads that file wherever the
`.fbx` path is used. The `.fbx` itself is not exported. See
[3D Graphics — FBX models](../manual/3d-graphics.md#fbx-models).

Conversions that are missing or out of date, such as on a fresh clone or after an FBX or
one of its textures changed, are made during the export, so a clean checkout exports
without opening the editor first. Models in open scenes are reloaded before their scenes
are saved for the export.

A scene that is not open keeps the model parts it was saved with, and only the editor can
rebuild them for a changed file. Each scene therefore records which version of an FBX its
models came from, and export stops when that no longer matches the file on disk: open the
scene, let its models reload, save it, and export again. A changed texture does not count.

Export also stops when an FBX cannot be converted, or when an asset already has the path a
conversion ships as (`hero.fbx.glb` beside `hero.fbx`). A texture that a conversion links
but that is now missing is reported as a warning, and the model is exported without it.

A model links its textures by path, so they must ship too. Export stops when a model,
converted or not, links an image the export leaves out (in a hidden, build or linked folder,
or outside the assets directory), and when an FBX a scene or bundle uses is in such a folder.

With another assets directory chosen for the export (`--assets` on the
[command line](command-line.md)), an FBX a scene or bundle uses must be in that directory,
as the same file as in the project. It ships as the project's conversion, which the scenes
and bundles were saved with, so their models and shaders match it; its textures ship from
that directory. Export stops when the file is missing or different there. Other FBX files
are converted from that directory, so one the project does not have exports too.

## Sprite sheets

Export packs every [sprite sheet](sprite-sheets.md) in the assets directory that is missing
or out of date, and ships its packed texture as `<name>.sheet.png` beside the sheet's path,
which is the path textures use for it. The `.sheet` file is not exported. The frames of each
sprite are written into the scene and bundle code, as the rects of that texture.

The images a sheet lists ship too, like any other asset, unless its **Export Images** setting
is off and no other sheet with it on lists them. With it off, the export stops when one of
those images is used on its own: by a texture in a scene or bundle, by a `.material` file in
the assets directory, or by a glTF, OBJ or FBX model there. Turn the setting on, or use the
sheet's frame instead.

The export also stops, with the reason in the Output panel, when:

- a sheet cannot be packed;
- a texture names the packed texture of a sheet that no longer exists;
- a sprite has a frame its sheet no longer has, or shows a part of the sheet that is none of
  its frames (see [Frames in a sprite](sprite-sheets.md#frames-in-a-sprite));
- a [UI image](sprite-sheets.md#frames-in-a-ui-image), a state of a button or a Sprite Animation
  of one shows a frame its sheet no longer has;
- an asset already has the path of a packed texture, such as a `hero.sheet.png` next to
  `hero.sheet`: rename it.

With another assets directory chosen for the export, the sheets are packed from that
directory. A sheet the project also has must pack the same frames there, since the scenes
were written with the project's.

## Desktop mode

Builds a native executable for the operating system the editor is running on, using
CMake and the **compiler kit configured in [Editor
Settings](editor-settings.md#desktop)** (or the system default toolchain when none is
selected).

![Desktop export with its graphic backend, compiler, and build jobs](../assets/screenshots/export-desktop.png)

| Setting | Meaning |
| --- | --- |
| **Compiler** | Read-only. Shows the kit this project builds with; change it in **Edit → Editor Settings → Desktop** |
| **Build Jobs** | How many compiler processes run in parallel. Shared with Play-mode script builds — see [Parallel builds](../manual/cpp-build-setup.md#parallel-builds) |
| **Graphic Backend** | The API the executable is built against, and the only shader format compiled |

Both the compiler and the job count are machine-local: they are stored per project in
`.doriax/user/build.yaml`, not in `project.yaml`, so a teammate on another machine keeps
their own toolchain.

Choose the **Graphic Backend** before exporting. The available choices follow the host
operating system:

| Host | Backends |
| --- | --- |
| **Linux** | OpenGL *(default)*, Vulkan |
| **Windows** | OpenGL *(default)*, Vulkan, Direct3D 11 |
| **macOS** | Metal *(default)*, OpenGL |

The exporter passes the selection to CMake and compiles only the shader format needed
by that backend. Vulkan builds require the Vulkan development files or SDK to be
available to the compiler. macOS has no Vulkan option because its only driver, MoltenVK,
is missing an extension the renderer needs — see
[Vulkan backend](../building/macos.md#vulkan-backend).

The destination folder receives:

```
destination/
├── MyProject            ← the executable (MyProject.exe on Windows)
├── assets/              ← runtime resources (default)
├── lua/                 ← runtime Lua scripts (default)
├── resources.pak        ← replaces assets/ and lua/ when packing is enabled
├── app_icon.png         ← (Linux, with a project icon set)
└── MyProject.desktop    ← (Linux launcher entry)
```

Keep them together: the executable looks for the loose `assets/` and `lua/` directories, or
`resources.pak`, in its own folder, wherever it is started from. Saves go to the player's
[data folder](../reference/classes/system.md#getuserdatapath), not here.

### Application icon

Set a **project icon** in **Project Settings → Window → Icon** (square PNG, 256×256 or
larger recommended) and desktop exports use it automatically:

- **Windows** — embedded into the executable (Explorer, taskbar, and window icon),
  alongside the version resource built from the [Windows
  settings](project-settings.md#windows).
- **Linux (X11)** — window and taskbar icon at runtime. Executable files on Linux
  cannot carry icons, so the export also ships `app_icon.png` and a ready-made
  `.desktop` launcher entry, whose name, comment and categories come from the [Linux
  settings](project-settings.md#linux); install it with
  `cp MyProject.desktop ~/.local/share/applications/` to get the icon in menus and
  docks — and on **Wayland**, where windows only receive icons through that entry.
- **macOS** — not used: the dock shows the bundle icon of the [macOS
  settings](project-settings.md#macos).

Apple bundles and Android launchers use their own icon settings on the [Platforms
tab](project-settings.md#platforms) instead, because they need asset catalogs and
adaptive layers rather than a single PNG.

!!! note "Requirements"
    Desktop mode needs **CMake** and a C++ compiler installed. The window warns you with
    install instructions when either is missing. Point the window at your installs in
    **Edit → Editor Settings → Desktop** if they are not on `PATH`. On macOS the **Xcode
    generator** is not supported for this mode (it produces an app bundle instead of a
    plain executable); use the default toolchain.

## Web mode

Builds the project with Emscripten and copies `index.html`, `MyProject.js`, `.wasm`,
and `.data` (the packed assets) to the destination. The Web graphic backend is fixed to
**WebGL 2 (OpenGL ES 3)**.

The page can show a [Splash Screen](project-settings.md#splash-screen) during the
download. The export includes `favicon.png` when you choose a [custom favicon](project-settings.md#web)
or enable the splash. With the splash enabled and no custom favicon, the browser tab
uses the Doriax icon.

The page is named `index.html` because hosting platforms such as itch.io open that file by
default, so zip the contents of the folder and upload them without renaming anything.
Export each game to its own folder, since the page replaces an `index.html` that is
already there. Versions up to 0.8.5 named the page `MyProject.html`; exporting to the same
folder again removes that file.

The editor locates the Emscripten SDK automatically from the `EMSDK` environment
variable or `emcmake` on `PATH`. If neither is set, point at your `emsdk` folder once in
**Edit → [Editor Settings](editor-settings.md#web) → Web** — the path is remembered
across projects, and the dialog reports whether the SDK was found. The Export Window
shows the same status and warns before starting a build it cannot run.

On Windows the build runs with Ninja, taken from `PATH` or from the **C++ CMake tools
for Windows** component of Visual Studio. Without either, Emscripten falls back to MinGW's
`mingw32-make` on `PATH`, and the configuration step fails when that is missing too; see
[Building for HTML5](../building/html5.md#1-install-emscripten).

The generated page is customized from the [Web settings](project-settings.md#web): page
title, favicon, an optional custom HTML shell, extra `<head>` markup, canvas resizing,
hiding Emscripten's default UI, and the pixel ratio limit of HiDPI screens. The
**Game Portal** setting builds in the SDK of one web game portal, for the
[`WebPortal`](../reference/classes/webportal.md) class; export once per portal. See
[Monetization → Web portals](../manual/monetization.md#web-portals).

!!! tip "Testing the build"
    Browsers do not load WebAssembly from `file://`. Serve the destination folder with
    any local web server, for example:

    ```bash
    python3 -m http.server --directory /path/to/destination
    ```

See [Building for HTML5](../building/html5.md) for Emscripten installation and advanced
options such as thread support.

## Build progress and cancellation

The export window counts scenes as it loads and saves them. Already open scenes skip
the loading step. During Desktop and Web builds the progress bar follows the compiler's
output. The **Output** panel shows the full log.

Choose **Cancel** to stop the export, including any running compiler processes.
Closing the editor window during export also requests cancellation. Once the export
stops, you can dismiss the progress dialog and close the editor as usual.

Cancellation keeps scene files already saved. If you cancel partway through saving,
the editor rebuilds missing standalone sources in the project. On a large project this
can take a few seconds after the export stops.

## The build cache

Desktop and Web modes keep their generated project and CMake build tree inside your
project under `.doriax/export/desktop` and `.doriax/export/web`. The first export
compiles the whole engine and takes a while; subsequent exports only rebuild what
changed — typically just your scenes and scripts, finishing in seconds.

- Changing the graphics backend, compiler kit, generator, or Emscripten SDK wipes the
  cache's build tree automatically (CMake cannot switch these settings in place).
- The cache is safe to delete at any time; the next export simply starts from scratch.
- Keep `.doriax/` out of version control.

## Export phases

| Phase | Output |
| --- | --- |
| Scene factory generation | Generates a C++ factory function for each scene from its YAML |
| Bundle factory generation | Generates C++ factory functions for each bundle |
| Asset packaging | Copies and organizes resource files, ships FBX models as their glTF conversion, then optionally combines native assets and Lua files into `resources.pak` |
| Startup code generation | Generates `main.cpp` / entry point with scene registration |
| Engine template copy | Copies the runtime engine source and CMake/build files |
| Shader compilation | Translates shaders for the selected graphics backends |
| Configure & build *(Desktop/Web)* | Runs CMake and the compiler on the build cache |
| Collect artifacts *(Desktop/Web)* | Copies the executable or web files to the destination |

If a scene cannot be saved or a file the export needs cannot be copied, the export stops
and the Output panel names it. Folders the editor cannot read are left out instead.

## Generated scene data

Meshes backed by a model file keep their geometry in the exported asset and load it at
runtime. Terrain meshes with a configured heightmap also rebuild their runtime buffers
from `TerrainComponent` settings and the exported heightmap. Other meshes without a
runtime geometry source, including geometry created directly in the editor, embed their
vertex and index buffers in the generated scene or bundle C++ as read-only static data.
The scene factory copies those bytes into the runtime buffers without placing the full
geometry blob on the thread stack.

Generated factories also construct large fixed-capacity components, such as mesh,
tilemap, and 3D physics body data, in temporary heap storage before inserting them into
the ECS. This prevents those payloads from inflating the scene factory's stack frame.

### Scene stacks

`main.cpp` gives every scene two functions and registers them together, as
`SceneManager::registerScene(id, name, load_<file>, add_<file>, {start-active scene ids}, resources_<file>)`,
where `<file>` is the name of the scene's generated source, `scene_<name>_<id>`. The id
keeps two scenes apart even when their names make the same C++ identifier, like `A-B`
and `A B`. Both functions begin the same way: for the scene and every child scene it
involves, a `new Scene()`
registered with `SceneManager::setScenePtr`, the scene factory, then `initScripts` —
skipping any that already exist. `load_<file>()` goes on to call `Engine::setScene` and
`Engine::addSceneLayer` for the start-active scenes and to tear down every scene the new
stack does not involve; `add_<file>()` stops after creating, and
[`SceneManager::addChildScene`](../reference/classes/scenemanager.md#addchildscene-removechildscene)
puts the scenes on screen. A scene is not torn down while a stack that involves it is
running, which is what keeps a stack a script adds from its `init` alive across the load.

### Bundle instances

Each bundle becomes `bundle_<name>.h` and `bundle_<name>.cpp` with two entry points:
`create_bundle_<name>(scene, root)`, the factory `main.cpp` registers with
`BundleManager`, and `build_bundle_<name>(scene, root, members)`, the same factory
appending every entity it creates to `members` — its own entities first, then each
nested bundle's. A scene factory calls `create_bundle_<name>` for an instance nothing
else refers to, and `build_bundle_<name>` when it needs the members: per-instance
overrides, scene entities kept under a member, and component or script references into
the instance are emitted against that vector instead of an entity id, because member ids
are only assigned when the factory runs. Scene entities keep the ids they have in the
editor; bundle members do not.

`<name>` is the path of the bundle with `_` for what C++ doesn't take. A path with accents or
letters of other scripts also gets a hash at the end, so that two of them stay apart.

Large inline meshes still increase the generated source size, executable size, and C++
compile time. Prefer a GLTF or OBJ asset for multi-megabyte geometry that does not need
to be stored directly in the scene.

## Shader compilation

The shader builder translates shader source per graphics API, never per operating system.
Desktop mode compiles only the format its **Graphic Backend** selection needs, Web uses
WebGL 2, and Source Code mode compiles one format per backend you ticked:

| Backend | Shader language | File suffix |
| --- | --- | --- |
| OpenGL | GLSL 4.10 | `glsl410` |
| OpenGL ES 3 | GLSL ES 3.00 (also WebGL 2) | `glsl300es` |
| Direct3D 11 | HLSL 5 | `hlsl5` |
| Metal (macOS) | MSL 2.1 | `msl21macos` |
| Metal (iOS) | MSL 2.1 | `msl21ios` |
| Vulkan | SPIR-V 1.0 | `spirv10` |

Metal is the one backend split by operating system, because the cross-compiler emits
different MSL for macOS and iOS.

On Windows, Direct3D 11 shaders are also compiled to bytecode, so the game does not
compile them each time it starts. Exports made on Linux or macOS keep the HLSL source.

Direct3D 11 has no point size, so it draws each [Points](../reference/classes/points.md)
sprite as a single pixel. For particles on that backend, target an instanced mesh.

### Choosing backends

The runtime loads only the format matching the backend it was compiled with, so pick the
backends by how the exported source will be built:

| Target | Backends to include |
| --- | --- |
| Linux | OpenGL, Vulkan |
| Windows | OpenGL, Direct3D 11, Vulkan |
| macOS | Metal (macOS), OpenGL |
| iOS | Metal (iOS) |
| Android | OpenGL ES 3 |
| Web | OpenGL ES 3 |

This is exactly the mapping the [Platform Presets](#choosing-the-backends) tab applies,
so ticking your target platforms there is the same as reading this table.

Including a backend you never build with only costs export time and file size. Leaving one
out that you do build with makes the game report the shaders as missing at startup, with
the `doriax-editor shaders` command needed to generate them.

If shader compilation fails, the Output panel reports the shader name, stage, backend,
and the compiler error. Fix the shader source and re-export.

Custom shaders, shader files and graphs, are compiled and shipped through this same
pipeline, embedded into the build alongside the built-in ones. See [Custom Shaders — Export and runtime](custom-shaders.md#export-and-runtime).

## Platform toolchains

Source Code exports are built afterwards with the appropriate native toolchain:

| Target platform | Toolchain | Notes |
| --- | --- | --- |
| **Windows** | CMake + MSVC or MinGW | Requires CMake 3.16+, Windows SDK |
| **Linux** | CMake + GCC or Clang | Requires X11 or Wayland dev libraries |
| **macOS** | CMake + Xcode or CLang | Requires Xcode command-line tools |
| **Android** | Gradle + Android NDK | Requires Android Studio or SDK command-line tools |
| **iOS** | Xcode workspace | Requires a Mac with Xcode |
| **HTML5 / Web** | Emscripten | Requires `emcmake cmake` |

Desktop and Web modes run the Linux/Windows/macOS and Emscripten toolchains for you.

## VSync in desktop exports

The project-level **VSync** option is written into exported desktop CMake projects.
With VSync disabled, OpenGL and Direct3D 11 builds use swap interval `0`. Vulkan builds prefer Immediate presentation, use Mailbox
when Immediate is unavailable, and fall back to the always-supported FIFO mode when
required by the driver or surface.

macOS Metal currently has no uncapped application-loop path in Doriax. Metal exports
therefore remain synchronized and emit a CMake warning when project VSync is disabled.
See [Project Workflow — VSync](project-workflow.md#vsync) for the full behavior table.

A minimized Windows, Linux, or macOS build stops drawing but keeps updating 60 times a
second, so scripts, physics, and sounds go on. On macOS this also applies to a window that
is fully covered or on another Space, and App Nap can make a silent game update less
often. Until the window comes back, [`onDraw`](../reference/classes/engine.md#ondraw) is
skipped and gamepads are released and not read.

## Window settings in desktop exports

The project-level **Window** settings (mode, size, resizable, title) are written into
exported desktop CMake projects the same way, and Linux, Windows and macOS builds honor all
of them, except the macOS app built with Xcode, which keeps its own window. Web, Android,
and iOS exports ignore window settings entirely — the game always fills the browser canvas
or the device screen. See
[Project Workflow — Window](project-workflow.md#window) for the full behavior table.

## Exporting from the command line

The Source Code pipeline is available headlessly through the `doriax-editor` CLI, which
is ideal for build servers and CI/CD:

```bash
doriax-editor export --project ./MyGame --out ./build/MyGame --backend "vulkan,opengles"
```

See [Command-Line Tools](command-line.md) for the full `export` and `shaders` reference.

## Build options

See [Build Options](../reference/build-options.md) for a full list of CMake flags and
compile-time defines you can set to control engine features in the export. Source Code
export also writes engine capacity macros (`MAX_SUBMESHES`, `MAX_BONES`, and others)
from the largest values used in your scenes and bundles — see
[Engine capacity macros](../reference/build-options.md#engine-capacity-macros).

## Tips

- Keep export destinations and the `.doriax/` folder out of version control.
- Test exported builds on actual devices — some graphics, input, and memory behaviors
  differ between the editor's desktop preview and the target platform.
- If a shader is reported missing at runtime, re-export (the scene shader list refreshes
  automatically) or add the named shader manually with **Add** in the Shaders section.
