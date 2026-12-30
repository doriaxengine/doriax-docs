---
description: Overview of the Doriax editor — panels, workflows, play mode, and navigation.
---

# Editor Overview

The Doriax editor is the primary authoring environment for your projects. It brings
together scene editing, resource management, scripting, animation, play mode, and
export tooling in one unified window so you can build, test, and ship games without
leaving the editor.

![The editor in its default layout: Structure and Resources on the left, the scene in the middle, Properties on the right, Output and Animation below](../assets/screenshots/editor-overview.png)

## Editor layout

The editor window is divided into a set of resizable panels:

| Panel | Purpose |
| --- | --- |
| **Menu bar** | File, project, scene, and play-mode controls |
| **Scene view** | Main viewport for 2D, 3D, and UI scene editing with gizmos |
| **Structure panel** | Hierarchical tree of scenes and entities |
| **Properties window** | Component list and property fields for the selected entity |
| **Resources Browser** | Project asset manager: import, preview, and organize files |
| **Animation Timeline** | Keyframe editor for object animation, sprite frames, and bones |
| **Code Editor** | Integrated Lua and C++ editor with API completion and an event menu |
| **AI Chat** | The built-in AI assistant, docked as a tab beside Properties. Its keys are in [Editor Settings → AI](editor-settings.md#ai), and outside agents reach its tools through the [MCP server](mcp-server.md) |
| **Output panel** | Build logs, play-mode diagnostics, and export messages, persisted to [`editor.log`](../about/faq.md#where-can-i-find-the-editor-crash-log) for crash reports |
| **Footer** | The [Git branch](version-control.md#git-in-the-editor) and Play / Pause / Stop on the left; FPS, frame time, draw calls, and triangles on the right |

## Menu bar

| Menu | Contents |
| --- | --- |
| **File** | New Project, Open Project (**Ctrl+O**), Recent Projects, Save (**Ctrl+S**), Save All (**Ctrl+Shift+S**), Save Project As, Export Project, Exit |
| **Edit** | [Search](#search) (**Ctrl+K**), Undo, Redo, Duplicate, Delete, and [Editor Settings](editor-settings.md) |
| **View** | Show or hide each panel, Detachable Windows, Reset Layout |
| **Project** | [Project Settings](project-settings.md), Manage Scenes, Bundles, Reload Plugins, Empty Project Trash |
| **Scene** | New Scene (3D / 2D / UI), Run, [Debug](code-editor.md#debugging-scripts), Pause, Resume, Stop, [Detach Camera](scene-view.md#detached-camera), [Full Screen](scene-view.md#full-screen), Remove Scene from Project |
| **Plugins** | What the [editor extensions](../manual/editor-extensions.md) of the project add. Shown while one has an item or a window in it |
| **Help** | Documentation (**F1**), Keyboard Shortcuts, Report an Issue, About Doriax |

![The View menu toggles each panel](../assets/screenshots/menu-view.png)

**Save** writes the one thing you were last working on — the focused script or graph, or
the selected scene. **Save All** writes every changed scene and script *and* `project.yaml`.
On a project that has never been saved, both ask where the project should live.

**Empty Project Trash** permanently deletes the project's trashed files and asks for
confirmation first. **Remove Scene from Project** drops a scene from the project, after
offering to save it if it has unsaved changes.

## Search

Press **Ctrl+K** or choose **Edit → Search** to open the search window.
Start typing, then choose a filter to narrow the results. For example, search for
`LightComponent` and select **Components** to find the entities that use it, or
select **Engine** to find its definition in the SDK.

| Filter | What you can find |
| --- | --- |
| **Files** | Project files by name or relative path |
| **Scenes** | Project scenes, including closed scenes |
| **Entities** and **Components** | Entities in open scenes and the components attached to them |
| **Text** | Matching lines in project files, including unsaved edits in the [Code Editor](code-editor.md) |
| **Engine** | File paths and matching lines in the engine SDK, excluding `libs` and `workspaces` |
| **Commands** | Enabled menu commands by name or shortcut, including those added by plugins |

Use **↑** and **↓** to select a match while you keep typing. Press **Enter** or
double-click to open the selection or run a command. A text match opens at the
matching line. An entity or component match selects the entity in its scene.

To locate a file without opening it, click the result once and choose **Show in
Resources**. Models, audio files, and fonts go straight to their folder. For a
file-only search inside the browser, use [Search in Resources](resources.md#search-in-resources).

Text search skips files on disk larger than 4 MiB and returns up to 500 matching
lines from the project and another 500 from the SDK. Use a longer query to narrow
the matches.

## Main workflows

| Task | Where it happens |
| --- | --- |
| Create and configure scenes | Project Workflow, Structure panel, scene save dialog |
| Place and transform entities | Scene view gizmos |
| Edit component data | Properties window |
| Import and preview assets | Resources Browser |
| Share PBR materials across meshes | Create `.material` files (Properties → Resources drag), link from Scene view |
| Pack separate images into a sprite sheet | Sprite Sheet window |
| Slice sprite sheets and tilesets | Sprite Slicer, Tileset Slicer |
| Paint tiles into tilemaps | Tilemap Editor |
| Sculpt, paint and populate terrain | Terrain Editor |
| Write Lua or C++ scripts | Code Editor and script creation dialog |
| Animate objects and characters | Animation Timeline |
| Test gameplay | Play / Pause / Stop controls |
| Prepare builds | Export Window |

## Scene types

The editor supports three scene workflows:

| Type | Purpose |
| --- | --- |
| **3D scene** | Games with perspective cameras, 3D models, PBR materials, sky/IBL, and lighting |
| **2D scene** | Top-down or side-scrolling games with sprites and tilemaps |
| **UI scene** | Menus, HUDs, overlays, and screen-space controls using the UI system |

All three types share the same ECS foundation, camera, and scripting system. A project
can load multiple scene types simultaneously — for example, a 3D gameplay scene with a
UI scene overlay.

## Play mode

![A 2D game running in play mode; the footer shows Playing](../assets/screenshots/editor-play-mode.png)

Press **Play** to run the game inside the editor. The editor takes a snapshot of the
current scene state before entering play mode and restores it when you stop, so runtime
mutations do not permanently corrupt your authored data. Entities the game creates while
playing are listed in the Structure panel, read-only, until **Stop** destroys them (see
[Structure panel — While playing](structure.md#while-playing)).

Use play mode for quick iteration. For platform-specific validation (mobile input,
web memory limits, native graphics), test with a proper exported build. The footer
shows FPS, frame time, draw calls, and triangles while the viewport is drawing; the
[`benchmark`](command-line.md#benchmark-measure-scene-fps) command records the same
counters with VSync forced off.

## Undo and redo

All edits made in the scene view, Properties window, and hierarchy are recorded in the
command history. Use **Ctrl+Z** / **Ctrl+Y** to step back and forward through changes.
Undo is available across transforms, component edits, hierarchy reparenting, resource
assignments, and cascade deletes (a parent and its children restore together).

## Keyboard shortcuts

**Help → Keyboard Shortcuts** lists common shortcuts inside the editor. On macOS, menu
shortcuts use **Command** instead of Ctrl.

| Shortcut | Action |
| --- | --- |
| **Ctrl+K** | Open [Search](#search) |
| **Ctrl+F** | [Search project files](resources.md#search-in-resources) when Resources has focus |
| **Ctrl+O** | Open project |
| **Ctrl+S** | Save the current scene or script |
| **Ctrl+Shift+S** | Save all scenes, scripts, and the project |
| **Ctrl+Z** | Undo |
| **Ctrl+Shift+Z** / **Ctrl+Y** | Redo |
| **Ctrl+D** | Duplicate selection |
| **Delete** | Delete selection |
| **F2** | Rename selection |
| **F5** | Run current scene, or resume a paused one |
| **F6** | Pause |
| **F7** | Stop |
| **Ctrl+F5** | Debug current scene: run it in a window of its own, with the [debugger](code-editor.md#debugging-scripts). F5, F6 and F7 then continue, pause and stop it |
| **F9** | Toggle a breakpoint on the line of the cursor (Code Editor, Lua and C++) |
| **F10** / **F11** / **Shift+F11** | Step Over / Step Into / Step Out, while a script is stopped at a breakpoint |
| **F8** | Detach or re-attach the camera while running ([Detached camera](scene-view.md#detached-camera)) |
| **F11** | Show the running scene over the whole editor window, or go back ([Full screen](scene-view.md#full-screen)) |
| **Q** | 2D gizmo (2D scenes) |
| **W** / **E** / **R** | Move / Rotate / Scale gizmo |
| **T** | Toggle local / global transforms |
| **F** / **Home** | Frame selection / all objects (3D) |
| **1** / **3** / **7** / **9** | Front / right / top / bottom view, with Ctrl for the opposite side (3D). See [Navigation](scene-view.md#navigation) |
| **Ctrl+Shift+click** | [Precise selection](scene-view.md#precise-selection) (3D) |
| **F1** | Open the documentation |

Duplicate and Delete follow the selection: with a tile selected they act on the tile,
otherwise on the selected entities. Delete also removes the selected instances of an
[Instanced Mesh](properties.md#instanced-mesh) or a child scene reference. F2 jumps to the name field in the
[Properties window](properties.md#selecting-an-entity) for the selected entity, or for the
scene when nothing is selected. In the [Resources window](resources.md#context-menu), F2
renames the selected file and Ctrl+D duplicates the selected files. They are ignored while
typing in a text field, so a shortcut never steals a keystroke from an input.

The scene view's own keys, such as W, F and 1, also wait while a dialog or a menu is open, or
while Resources, the Code Editor, a graph, a sprite sheet or the AI Chat has the focus.

While a running scene has the keyboard, only the run keys (**F5** to **F8**, **F11**)
stay with the editor. Every other key goes to the scene alone, so a game can use F1,
Ctrl+S, Alt or Ctrl+Tab itself. On macOS the application menu keeps its own keys, such as
**Command+Q**, **Command+H** and **Command+,**.

## Detailed pages

- [Project Workflow](project-workflow.md)
- [Project Settings](project-settings.md)
- [Version Control](version-control.md)
- [Editor Settings](editor-settings.md)
- [Structure Panel](structure.md)
- [Scene View](scene-view.md)
- [Properties & Components](properties.md)
- [Resources Browser](resources.md)
- [Sprite Sheets](sprite-sheets.md)
- [Sprite Slicer](sprite-slicer.md)
- [Tileset Slicer](tileset-slicer.md)
- [Tilemap Editor](tilemap-editor.md)
- [Terrain Editor](terrain-editor.md)
- [Animation Timeline](animation.md)
- [Code Editor](code-editor.md)
- [Export Window](export.md)
- [Command-Line Tools](command-line.md)
- [MCP Server](mcp-server.md)
