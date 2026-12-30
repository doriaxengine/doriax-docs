---
description: Run Doriax exports, shader generation, IDE file generation, and scene benchmarks from the command line.
---

# Command-Line Tools

The `doriax-editor` executable doubles as a **command-line tool**. `export`, `shaders` and
`ide` are headless: they run and exit without opening a window, which is what build
servers and CI want. `benchmark` opens a window, times a scene, prints JSON, and exits.
`debug` opens no window of the editor, only the one of the scene it runs.

```bash
doriax-editor export    --project <path> --out <dir> [options]
doriax-editor shaders   --out <dir> --shader <spec> [options]
doriax-editor shaders   --out <dir> --compute <file.comp> [options]
doriax-editor ide       --project <path> [--trust]
doriax-editor benchmark --project <path> [--scene <scene>] [options]
doriax-editor debug     --project <path> [--trust]
doriax-editor --project <path>
```

Running `doriax-editor` with **no arguments** launches the normal graphical editor on the
last project. `--project <path>` (or `-p`) opens it on that project instead, a folder or
its `project.yaml`; the **Doriax Editor** debug configuration of
[IDE Integration](ide-integration.md#debugging-c-scripts) starts the editor this way.
`--help`, `-h` or `help` print the top-level usage. Anything else is reported as an
unrecognized argument and exits with code `2`, so a mistyped subcommand fails instead of
opening a window.

!!! note "Windows: two executables"
    Windows builds ship both. `doriax-editor.exe` is a GUI application — it re-attaches
    to the parent console so subcommand output still appears in your terminal, but `cmd`
    and PowerShell do not wait for a GUI application, so the prompt returns before the
    command finishes and its exit code never reaches you. `doriax-editor-cmd.exe` is the
    same program linked as a console application: use it for scripting and CI. Both
    accept the same subcommands, and both open the editor when given no arguments.

On Linux and macOS there is a single binary. `export`, `shaders` and `ide` run before the
window backend starts, so they work on headless machines. `benchmark` still opens a window.

!!! note "macOS: the binary is inside the app bundle"
    The editor ships as `Doriax.app`, so the command-line entry point is
    `Doriax.app/Contents/MacOS/Doriax`:

    ```bash
    /Applications/Doriax.app/Contents/MacOS/Doriax export \
      --project ./MyGame --out ./build/MyGame
    ```

    Alias it or add that directory to your `PATH` if you use it often. The
    [loose-binary zip](../getting-started/installation.md#download-a-prebuilt-editor) has
    no bundle, so there the entry point is just `./doriax-editor`.

## `export` — build a project to a target

Serializes scenes, generates the C++ glue and bundle factories, compiles shaders, copies
assets (FBX models as their glTF conversion) and the engine runtime, and writes a
self-contained, buildable project directory — the same output as the
[Export Window](export.md), but scriptable.

```bash
doriax-editor export --project ./MyGame --out ./build/MyGame --backend vulkan
```

### Options

| Option | Description |
| --- | --- |
| `-p`, `--project <path>` | **Required.** Project directory or a `project.yaml` file. |
| `-o`, `--out <path>` | **Required** (unless `--list-scenes`). Destination directory. Must be empty. |
| `--assets <path>` | Asset directory, in the project folder. Defaults to the project's asset directory. |
| `--lua <path>` | Lua directory, in the project folder. Defaults to the project's Lua directory. |
| `--start-scene <id\|name>` | Override the start scene by numeric ID, scene name, or file stem. |
| `--backend <list>` | Graphic backend(s) to compile shaders for. Repeatable, or a list (see below). Defaults to **all** supported backends. |
| `--shader <spec>` | Shader(s) to compile, replacing what the scenes report and the project's shader additions and exclusions. Repeatable (see [Shader specs](#shader-specs)). If omitted, shaders discovered while regenerating scenes are exported, with the project's additions and exclusions applied. |
| `--trust` | Run the editor parts of the project's plugins, as for a project trusted on this computer; see [Plugins in an export](#plugins-in-an-export). |
| `--list-scenes` | Print the project's scenes (`id`, `name`, `path`) and exit. |
| `-h`, `--help` | Show usage for this subcommand. |

Asset references are stored relative to the directories configured in the project.
`--assets` and `--lua` can point at other folders of the project, such as an asset set made
for one platform, when those hold the files at the paths the project references: a file
missing there is missing from the game. A folder outside the project folder, a hidden one,
one a link leads out of, or a name with `..` in it, stops the export with code `2`, as a project keeps its files
inside its folder. Script properties are read from the `--lua` folder too, and Lua scripts
there can `require` the Lua parts of the project's plugins, as in the editor. FBX models and
sprite sheets have rules of their own there, see [Export — FBX models](export.md#fbx-models)
and [Export — Sprite sheets](export.md#sprite-sheets). The files plugins import belong to the
project's assets directory, so an export from another one leaves them out, and says so.

### Plugins in an export

The [editor parts](../manual/editor-extensions.md) of the project's plugins run in an
export from the command line as they do in the editor, without its windows: the export
waits for their C++ to build, they import the files of their
[asset types](../manual/editor-extensions.md#asset-types) that need it, after their
`beforeExport` functions, which can write files for it or stop it, and the export leaves out
the files they [keep out of exports](../manual/editor-extensions.md#leaving-files-out-of-exports). A plugin whose editor
part did not start, as with an error in its `main.lua` or C++ that did not build, stops the
export with code `1`, as its imports and checks would be missing. Once the export ends they
get a `sceneSaved` for each scene it saved, `afterExport` when it worked, and then
`projectClosed`. Menus, windows and gizmos do nothing there, and `Editor.isHeadless()` is
`true`.

Before `projectClosed`, the export waits for the programs plugins start with `Editor.run`
from these events, and for the ones those programs' functions start, such as an upload in
`afterExport`. The output names each program it waits for. Programs started while the
plugins loaded are stopped at the end, as when the editor closes a project. A program that
runs until the project closes, such as a server to try a web export, keeps the export
waiting: start it only when `Editor.isHeadless()` is `false`. Ctrl+C stops the wait and
those programs, and the command ends with code `130`.

They run when the project is trusted on this computer, as the editor asks before running
them, or with `--trust`, as on a build server that checks out the project. Otherwise the
export says which plugins it left out, and their imports and checks don't happen: it ships
what the editor imported last on this computer, if anything, even for files changed since,
and the files those plugins keep out of exports ship too.
The editor parts of your [plugin library](../manual/plugins.md#the-plugin-library) always run,
so on your computer they can change what the export makes; a build server has only the
project's.

### Project settings the command line uses

The export reads `project.yaml`, so the [Project Settings](project-settings.md) that
shape the output apply here exactly as they do in the editor — with one deliberate
exception that a flag owns instead:

| Project setting | In a CLI export |
| --- | --- |
| Application name, identifier, version, build | Applied |
| Per-platform settings (Web, Linux, Windows, macOS, iOS, Android) | Applied — the generated Xcode and Android Studio workspaces are configured from them |
| Window settings, VSync, canvas | Applied |
| 2D and 3D Physics | Applied — a disabled backend is left out of the CMake, Xcode and Android Studio builds |
| Assets and Lua directories | Applied unless `--assets` / `--lua` override them |
| Start scene | Applied unless `--start-scene` overrides it |
| **Native Resource Pack**, **Compress Images** and **Image Quality** | Applied. There is no command-line override |
| **Shader additions and exclusions** | Applied unless `--shader` lists the shaders, which are then compiled exactly as given |
| **Graphic backends saved by the Export Window** | **Ignored.** `--backend` decides, and defaults to every supported backend |

Ignoring the backends keeps a scripted build reproducible from its command line: a CI job
compiles for what its flags say, not what someone last ticked in the Export Window. Pass
the same backends you selected there when you want the two to match.

When Native Resource Pack is enabled, the source output contains
`project/assets/resources.pak` in place of loose asset and Lua contents; see
[Native resource pack](export.md#native-resource-pack) before using it in an automated
Android export.

### Shader variants from scenes

By default, export loads and saves the project's scenes, merging newly discovered
[shader variants](../manual/shader-variants.md#where-the-set-comes-from) with their
stored lists. The command line can derive variants for supported 2D and UI scenes
without drawing them. It cannot observe objects created during Play.

If export warns about a scene, open it in the editor, let it finish drawing and save
it. Use Play to capture variants created by scripts. If you supply `--shader`, repeat
it for **every** variant you need. The supplied list replaces automatic selection.

### List a project's scenes

Useful for discovering a start-scene ID before exporting:

```bash
doriax-editor export --project ./MyGame --list-scenes
# 1   MainMenu   scenes/main_menu.scene
# 2   Level01    scenes/level_01.scene
```

## `benchmark` — measure scene FPS

Opens the editor, loads a project, and times the **scene camera** with VSync forced off
and no frame cap, whether or not its window has focus.
Unlike [`export`](#export-build-a-project-to-a-target) and [`shaders`](#shaders-generate-shader-files-standalone),
this is **not headless**: it needs a window and a GPU, waits until meshes, foliage,
detail levels, and shaders have finished loading (90 seconds, then it measures anyway), warms up, then
records FPS and draw counters. The JSON result is printed to stdout; `--out` writes the
same text to a file. The process then exits.

Use it to compare scene settings — mesh LOD, depth prepass, foliage shadows — on the
same machine without clicking through Play.

```bash
doriax-editor benchmark --project ./MyGame --scene Level01 --out ./bench.json
```

On Windows call `doriax-editor-cmd` so the shell waits for the exit code. On macOS the
entry point is `Doriax.app/Contents/MacOS/Doriax`, same as the other subcommands.

### Options

| Option | Description |
| --- | --- |
| `-p`, `--project <path>` | **Required.** Project directory or a `project.yaml` file. |
| `-s`, `--scene <scene>` | Scene name, scene file name, or path. Defaults to the project's start scene. |
| `--frames <n>` | Measured frames after warmup. Default `180`. |
| `--warmup <n>` | Warmup frames after resources finish loading. Default `90`. |
| `--mesh-lod <on\|off>` | Override the scene's [mesh LOD](../manual/rendering-pipeline.md#mesh-detail-lod) setting for this run. |
| `--depth-prepass <on\|off>` | Override the scene's [depth prepass](../manual/rendering-pipeline.md#depth-prepass) setting for this run. |
| `--name <label>` | Label written into the JSON `name` field. Defaults to the scene name. |
| `--out <path>` | Write the JSON to this file as well as stdout. |
| `-h`, `--help` | Show usage for this subcommand. |

The capture uses the scene's game camera, hides the editor grid, origin, gizmos, and
selection outline, and does not enter play mode — scripts that start in `onStart` are
not run. The viewport is the scene view inside the editor's default window; the JSON
reports its size.

### Result JSON

```json
{
  "name": "Level01",
  "scene": "Level01",
  "meshLod": true,
  "depthPrepass": false,
  "viewport": [1280, 720],
  "frames": 180,
  "warmupFrames": 90,
  "elapsedSeconds": 3.12,
  "wallFps": 57.69,
  "avgFps": 58.20,
  "minFps": 54.10,
  "maxFps": 60.00,
  "avgMs": 17.33,
  "avgDrawCalls": 142.0,
  "avgInstances": 8100.0,
  "avgTriangles": 1850000.0
}
```

`wallFps` is measured frames divided by wall time; `avgFps` averages
`Engine::getFramerate()` per frame. Draw, instance, and triangle averages come from
[`Engine::getFrameStats()`](../reference/classes/engine.md#framestats).

## `play` — play a scene in another editor

Opens a second editor on a project that another editor may already have open, and
plays a scene at once. It is what **Scene → Run in Another Instance** starts, to test
[multiplayer](../manual/multiplayer.md#testing) on one machine.

```bash
doriax-editor play --project ./MyGame --scene Level01
```

| Option | Description |
| --- | --- |
| `-p`, `--project <path>` | **Required.** Project directory or a `project.yaml` file. |
| `-s`, `--scene <scene>` | Scene name, scene file name, or path. Defaults to the project's start scene. |

The instance does not lock the project, keeps the workspace file as it is and leaves the
MCP and External Debugger ports to the first editor. It closes when its Play stops. Edit
and save in the first editor only.

## `debug` — debug from an IDE

Serves the [Debug Adapter Protocol](ide-integration.md#debugging-scripts-from-an-ide) on
the standard input and output, for an IDE that starts it as its debug adapter. It loads the
project and its plugins first, then a launch builds the project and runs a scene as
**Debug** does, with no editor window. A project that does not load ends it before the
IDE's first request, with the reason on the error output.

```bash
doriax-editor debug --project ./MyGame --trust
```

| Option | Description |
| --- | --- |
| `-p`, `--project <path>` | **Required.** Project directory or a `project.yaml` file. |
| `--trust` | Runs the editor parts of the project's plugins, as for a project trusted on this computer, so their [`beforePlay`](../manual/editor-extensions.md#before-play) builds run. |

The launch's `scene` argument picks the scene, by its name or its path in the project with
`/`. Without it, the scene selected in the project's workspace runs, which the editor keeps
in `.doriax/user/workspace.yaml`, or else the first scene of `project.yaml`. `noDebug` is
refused, as a scene runs only with the debugger here. Messages go to the error output, and
from the IDE's launch on, to its debug console too. On Windows, give the IDE
`doriax-editor-cmd.exe`. While the editor has the project open, use its own adapter
instead: both would build into the same folder.

## `shaders` — generate shader files standalone

Compile one or more built-in shader variants with `--shader` or one standalone
[compute shader](../manual/compute-shaders.md) with `--compute`. Choose one of
these options per invocation. Relative paths resolve from the working directory.

```bash
doriax-editor shaders --out ./shaders --shader mesh:Uv1,Nor --backend opengles
doriax-editor shaders --out ./shaders --shader froxel --shader froxel:Tmp \
  --shader volmesh:Ult,Vc4,Fog --shader volwater:Fog --backend opengl
doriax-editor shaders --out ./shaders --compute scale.comp --backend opengl
doriax-editor shaders --out ./shaders --compute gradient.comp --backend opengl --format json
```

For the [2D](../manual/compute-shaders.md#write-a-2d-storage-image) and
[3D](../manual/compute-shaders.md#write-a-3d-storage-image) examples, inspect
`stages[0].storageImages` in the JSON output. Each entry gives the GLSL
`name`, `type` (`image2D` or `image3D`), `format` and `writeonly` flag. Bind
by name in C++ since the numeric `binding` can vary by backend.

Binary compute shaders with a 3D image use `.sdat` v6. Programs with only
2D storage images still use v5, and those without storage images use v4.

### Options

| Option | Description |
| --- | --- |
| `-o`, `--out <path>` | **Required.** Destination directory for the generated shader files. |
| `--format <format>` | Output format: `binary` (default, also `sdat`), `header`, or `json`. |
| `--backend <list>` | Graphic backend(s) to compile for. Repeatable or a list. Defaults to **all** supported backends. |
| `--shader <spec>` | Built-in shader variant to generate. Repeat for multiple [shader specs](#shader-specs). |
| `--compute <file.comp>` | Compile one GLSL compute program. Use `binary` for the runtime or `json` to inspect the generated shader and bindings. The `header` format is unavailable for compute. |
| `-h`, `--help` | Show usage for this subcommand. |

## `ide` — write the IDE files

Writes what the editor writes when it saves a project: `CMakeLists.txt`,
`CMakeUserPresets.json`, `.vscode`, `.luarc.json`, `.clangd` and the engine API in
`.doriax`. The source of each scene is written again from its file, so a scene that changed
outside the editor, as after a `git pull`, is built as it is now. It also converts the
[FBX models](../manual/3d-graphics.md#fbx-models) that are new or changed and compiles the shaders
the scenes use, which the project built by the preset only reads. A fresh clone is then ready
for an IDE or for the `doriax` preset, without opening the editor. See
[IDE Integration](ide-integration.md).

The editor parts of [plugins](../manual/editor-extensions.md) run too, when the project is
trusted on this computer or with `--trust`. Their
[`beforePlay`](../manual/editor-extensions.md#before-play) runs as when the start scene plays,
and the command waits for the programs it starts, so the
[scripts plugins make](../manual/editor-extensions.md#script-types) from other languages are
built first. Then the files of their [asset types](../manual/editor-extensions.md#importing)
are imported, as for an export. A build that stops Play, a script with no Lua or C++ after
it, or an import that fails ends the command with an error, once the files above are written.

The shaders of meshes held in the scene file, UI, particles, lines and the sky come from
the scene itself. Those of models, terrains and foliage are only known once the editor
draws them, so they come from what each scene stored when the editor last saved it. A
scene changed outside the editor can need others: the project names them when it starts,
and saving the scene in the editor adds them.

```bash
doriax-editor ide --project ./MyGame
cmake --preset doriax -S ./MyGame
cmake --build ./MyGame/.doriax/externalbuild
```

## Graph commands

| Command | Does |
| --- | --- |
| `doriax-editor shader-nodes` | Prints every [shader graph](shader-graphs.md) node type as JSON |
| `doriax-editor logic-nodes` | Prints every [logic graph](logic-graphs.md) node type as JSON; `--check` compiles a graph around each one instead and prints the ones that fail, as C++ with `--cpp`, and `--dump <dir>` keeps the scripts |
| `doriax-editor logic <file.logic>` | Prints the script of a logic graph; `--out <file>` writes it to a file, and `--language cpp` writes the C++ class with its header |

## Graphic backends

A shader is compiled for a **graphics API**, not for an operating system — a Windows build
needs GLSL, HLSL, or SPIR-V depending only on how it was configured. Both subcommands
accept these backend names (case-insensitive):

| Value | Alias | Shader format |
| --- | --- | --- |
| `opengl` | `glcore` | `glsl410` |
| `opengles` | `gles3` | `glsl300es` |
| `d3d11` | | `hlsl5` |
| `metal-macos` | `metal` | `msl21macos` |
| `metal-ios` | | `msl21ios` |
| `vulkan` | | `spirv10` |
| `all` | | selects every supported backend |

One file is written per shader and backend, named `<shader>_<format>`. At startup the
runtime loads the format matching the backend it was built with, so an export must include
every backend the final binary may use — see
[Choosing backends](export.md#choosing-backends).

Pass `--backend` multiple times, or give a single list separated by `,`, `+`, `|`, or
`;`:

```bash
doriax-editor export -p ./MyGame -o ./build --backend vulkan --backend opengl
doriax-editor export -p ./MyGame -o ./build --backend "vulkan,opengl,opengles"
```

## Shader specs

A `--shader` value is a **shader type** with optional **properties**, separated by a
colon, and, for `export`, an optional **custom shader** after `@`:

```
<type>[:<properties>][@<custom shader>]
```

- **Type** accepts the following names regardless of case.

    - Geometry and UI include `points` (or `point`), `pointparticles`, `skinning`, `clusterlights`, `hiz`, `meshocclusion`, `meshparticles`, `lines` (or `line`), `mesh`, `sky` (or `skybox`), `depth`, `gbuffer` and `ui`.
    - Water uses `water`, `underwater` and `waterwake`.
    - Volumetric fog uses `froxel`, `volmesh` and `volwater`.
    - Other rendering passes include `gtao`, `gtaoblur`, `gtaoblurcompute`, `ssr`, `ssrblur`, `ssrblurcompute`, `composite`, `shadow2d`, `blit`, `postprocess` (or `post`), `probefilter`, `bloomdown`, `bloomdowncompute`, `bloomup` and `tonemap`. The older names `ssao` and `ssaoblur` still work for `gtao` and `gtaoblur`.

- **Properties** are either:
    - a comma-separated list of property names, e.g. `mesh:Uv1,Nor`, or
    - a numeric bitmask, e.g. `mesh:0x3` or `mesh:12`.

Property names come from the engine's shader system for that shader type; an unknown
property or type is reported as an error. Omit the properties to generate the base
variant of a type (e.g. `--shader depth`).

A [shader file](../manual/shader-files.md#export) or graph of the project follows `@`, by
its project-relative path: `mesh:Uv1,Nor@shaders/wind.glsl`,
`depth:Uv1@shaders/dissolve.glsl`, `postprocess@shaders/grade.shader`. It needs the
project's files, so the `shaders` command, which loads no project, builds built-in shaders
only.

```bash
# Base mesh shader plus a UV+normal variant, for WebGL 2 and Direct3D 11
doriax-editor shaders --out ./shaders \
  --shader mesh \
  --shader mesh:Uv1,Nor \
  --backend opengles --backend d3d11
```

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success. |
| `1` | Runtime failure (project failed to load, export/shader build error). The error is printed to `stderr`. |
| `2` | Invalid or unrecognized arguments, or an `--assets` or `--lua` folder the project can't have. The error is printed to `stderr`, and for wrong arguments the usage to `stdout`. |

## Use in CI/CD

Because the commands are headless and return meaningful exit codes, they drop straight
into a pipeline. On Windows runners call `doriax-editor-cmd`: the default PowerShell
shell does not wait for the GUI binary, so the step can pass even when the export
failed. Example GitHub Actions step:

```yaml
- name: Export game (Vulkan + WebGL 2)
  run: |
    doriax-editor export \
      --project ./MyGame \
      --out ./build/MyGame \
      --backend "vulkan,opengles"
```

The exported directory still needs its native toolchain to produce final binaries — see
[Platform toolchains](export.md#platform-toolchains) and
[Building from Source](../building/overview.md).

A clean checkout has no FBX conversions yet; the export makes them. It fails when a
committed scene was saved with an older version of an FBX it uses — see
[Export Window — FBX models](export.md#fbx-models).

## See also

- [Export Window](export.md) — the graphical equivalent and full export pipeline.
- [Rendering Pipeline](../manual/rendering-pipeline.md#performance-guidelines) — mesh LOD, instance culling, and the depth prepass.
- [Build Options](../reference/build-options.md) — CMake flags for the generated project.
