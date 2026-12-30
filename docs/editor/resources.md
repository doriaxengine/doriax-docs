---
description: Importing, searching, previewing, and organizing resources in the Doriax editor.
---

# Resources Browser

The **Resources Browser** is the file manager for your project's assets. It lets you
import new files, preview existing resources, drag assets into scenes, and assign them
to components.

![The Resources Browser showing model thumbnails](../assets/screenshots/resources-browser.png)

## Search in Resources

Click the magnifying glass in the **Resources** toolbar or press **Ctrl+F** while
the panel has focus. The search field opens inside the panel. Type part of a file
name or path to search all project folders, even when you are browsing a subfolder.

Each result shows a thumbnail or file icon, the file name, and its folder. If several
folders contain `player.png`, try `sprites/player.png` to narrow the list.

- Use **↑** and **↓** to select a result while typing. Press **Enter** or double-click
  to open it. Models, audio files, and fonts open their containing folder.
- Click the folder button beside a result to leave the search and select the file
  in its folder.
- Drag a result into a [compatible editor window](#dragging-assets-out-of-the-browser)
  to use it. Dropping it on a folder in the directory tree moves that file and
  closes the search.
- Press **Esc** or click **×** to close the search and return to the folder you
  were browsing.

For file contents, scenes, entities, components, or editor commands, use the
editor's [Search](index.md#search) (**Ctrl+K**).

## Supported resource types

| Type | Extensions | Typical use |
| --- | --- | --- |
| Textures | PNG, JPG, WebP, BMP, TGA, PSD, HDR, SVG | Sprites, UI images, albedo/normal/roughness/metallic maps, skyboxes |
| Models | GLTF, GLB, OBJ, FBX | 3D meshes, skins, node hierarchy, animations, morph targets |
| Materials | `.material` (YAML) | Reusable PBR material definitions shared across meshes |
| Sprite sheets | `.sheet` (YAML) | Separate images packed into one texture for sprites — see [Sprite Sheets](sprite-sheets.md) |
| Audio | OGG, WAV, MP3, FLAC | Sound effects, music, 3D spatial audio |
| Fonts | TTF, OTF, TTC | Text and UI rendering |
| Scenes | YAML scene files | Saved scenes and child scene references |
| Bundles | YAML `.bundle` files | Reusable entity hierarchies — see [Bundles](bundles.md) |
| Shaders | Shader data files | Built, serialized, and loaded shader programs |
| Scripts | LUA, CPP, H | Gameplay logic files |

Scenes and bundles the project does not use are drawn **dimmed**: a `.scene` file that is
not one of the project's scenes, and a `.bundle` no scene instantiates that is not listed
in **Project → Bundles**. Hover one to see why — a dimmed bundle is not built into the
game, so `BundleManager` cannot spawn it. See [Bundles in the build](bundles.md#bundles-in-the-build).

## Previews

The browser includes inline preview renderers. Select a resource to see:

- **Texture preview** — full image with mip-level and channel controls.
- **Model preview** — interactive 3D view with orbit navigation, lighting, and material
  display.
- **Material preview** — shaded sphere with the PBR material applied.
- **Font preview** — sample text at the font's supported sizes.
- **Audio preview** — waveform display and play button.

Use previews to catch missing textures, wrong scale, or broken imports before dropping
assets into a scene.

## Importing assets

Copy files into your project folder or drag them from your OS file manager into the
Resources Browser. The editor scans the asset directories on startup and whenever the
project folder changes.

A dragged-in file never replaces one with the same name: it arrives with a number added,
such as `grass_2.png`. To update an asset in place, overwrite it from the file manager
instead.

An image saved over by a paint program or a script shows its new pixels within about a
second, with no restart: in the scene views, in a running Play session, in its thumbnail
and in an open image viewer. Sprites and UI images keep their width and height, while
tiles, image borders and the sprite frames picked in Play, all given in pixels, are placed
again on the new size; materials follow a new transparency, and terrains take their maps
and layer images again. Skyboxes are the exception: reopen the scene to see them change.

A GLTF, GLB or OBJ file saved over, or a buffer or image that a `.gltf` links, reloads the
models of the open scenes that use it, terrain foliage included, and draws its thumbnail
again. It works as assigning the file again does: an undo step that keeps
[what you arranged](../manual/3d-graphics.md#reloading-a-rearranged-model). While a scene
plays the change waits for Stop, and the next Play starts with it. A file that cannot be
read leaves the model as it was, with an error in the Output panel, and an export stops
until the file is mended.

!!! tip "File naming"
    Use lowercase, hyphen-or-underscore-separated file names without spaces. Consistent
    naming avoids case-sensitivity issues on Linux and Android and makes asset paths
    predictable in scripts.

## FBX models

FBX files are used like any other model: drop one into a scene, pick it for a component,
or load it by its `.fbx` path from a script. The editor converts each one to a binary glTF
the first time it is needed (the browser's preview counts), keeps the conversion in
`.doriax/imported/`, and converts it again when the FBX or one of its textures changes.
Models in open scenes then reload with the new conversion. Warnings, such as a texture
that could not be found, appear in the Output panel.

**Reimport** in the [context menu](#context-menu) converts a file again on demand. See
[3D Graphics — FBX models](../manual/3d-graphics.md#fbx-models) for what is converted and
how textures are found.

## Dragging assets out of the browser

Files dragged from the Resources Browser are accepted by several editor windows:

| Asset type | Drop target | Result |
| --- | --- | --- |
| Model (GLTF/GLB/OBJ/FBX) | Scene view (3D scene) | Creates a Model entity at the drop position |
| Image | Scene view, empty space (2D / UI scene) | Creates a Sprite (2D) or Image widget (UI) sized to the texture |
| Several images | Scene view (2D scene) | Packs them into a [sprite sheet](sprite-sheets.md) and creates a Sprite with a frame for each, animated when asked |
| Sprite sheet (`.sheet`) | Scene view, empty space (2D / UI scene) | Creates a Sprite with every frame of the sheet (2D) or an Image widget with the first one (UI) |
| Sprite sheet (`.sheet`) | A mesh entity, or a texture field in Properties | Assigns the packed texture of the sheet |
| Image or folder | [Sprite Sheet window](sprite-sheets.md#the-sprite-sheet-window) | Adds the images to the open sheet |
| Image | Scene view, onto a mesh or UI entity | Assigns the texture (base color / UI texture) with live preview |
| Material | Scene view, onto a mesh entity | Applies the material to all submeshes with live preview |
| Material (`.material`) | Properties → Material preview | Creates a new `.material` file in the open folder and links the source submesh |
| Font | Scene view, onto a Text entity | Assigns the main font with live preview and preserves its fallback slots |
| Texture / audio / asset | A component field in Properties | Assigns the file to that field |
| `.scene` file | Structure panel, scene root | Adds the scene as a child scene |
| `.bundle` file | Structure panel | Creates a bundle instance (as child of the target entity, or at the root) |

Only files inside the
[assets directory](project-workflow.md#assets-and-lua-directories) can be assigned. One
from elsewhere in the project still previews while you drag, but the drop is refused with
a warning, since its path could not be stored or exported. Material files are project
files and are not affected.

See [Scene View](scene-view.md#drag-and-drop-from-the-resources-browser) for the
viewport behaviors in detail.

## Material files

A **`.material`** file stores a PBR material as YAML: base colour factor, metallic and
roughness factors, alpha mode and cutoff, per-texture UV sets, and texture paths for
albedo, normal, metallic-roughness, occlusion, and emissive slots. Material files live
anywhere under the project and appear in the Resources Browser with a shaded-sphere
thumbnail preview.

### Creating a material file

Drag the **material preview** from the Properties window (Mesh → Submesh → Material row)
into the Resources Browser. Drop it on the folder where you want the file. The editor:

1. Creates `Material.material` (or `Material_1.material`, … if the name already exists).
2. Writes the current PBR settings into that file.
3. **Links** the submesh you dragged from, so future edits to the file propagate back to
   that mesh automatically.

This is the fastest way to turn a tuned material into a reusable project asset.

### Applying and sharing materials

| Action | How |
| --- | --- |
| Apply to a mesh | Drag the `.material` file from the browser onto a mesh in the Scene view, or onto the Material row in Properties |
| Share across many meshes | Link each mesh submesh to the same `.material` file — all linked meshes stay identical |
| Edit once, update all | Change the `.material` file on disk (or via linked Properties fields); the editor reloads linked meshes when the file timestamp changes |
| Stop sharing | Click the **unlink** button next to the material name in Properties |

Linked materials are tracked per submesh. The scene stores the link; the `.material` file
is the single source of truth for colour factors, alpha settings, UV selections, and
texture paths. Linking a submesh of an imported model keeps the link across reloads of
that model — see
[3D Graphics — Editing an imported model's submeshes](../manual/3d-graphics.md#editing-an-imported-models-submeshes).

!!! tip "Organize shared materials"
    Keep reusable `.material` files under something like `assets/materials/` and link
    props, terrain chunks, and instanced meshes to the same file instead of duplicating
    values in every scene.

## Dragging entities in: creating bundles

The Resources Browser is also a drop *target*: drag an entity (or a multi-selection)
from the **Structure panel** into the browser to save it as a `.bundle` file in the
currently open folder. The dragged hierarchy is replaced in the scene by an instance of
the new bundle. Since the file is created wherever you drop it, bundles can be
organized in any directory of the project.

See [Bundles](bundles.md) for the full bundle workflow.

## Context menu

Double-click a file to open it in its editor tool (image viewer, scene, [shader graph](shader-graphs.md), [sprite sheet](sprite-sheets.md), or code editor).
Right-click a file or folder to access:

- **Open (Add)** — `.scene` files only: opens the scene alongside the one already open
  instead of replacing it.
- **Reimport** — `.fbx` files: converts the file to glTF again, even when nothing
  changed (see [FBX models](#fbx-models)). `.sheet` files: packs the sprite sheet again.
- **Create Sprite Sheet** — images and folders: starts a [sprite sheet](sprite-sheets.md)
  of the selected ones, named after what their names share.
- **New** — folders only: creates a folder or file inside the folder (see
  [Creating files and folders](#creating-files-and-folders)).
- **Copy** / **Cut** / **Paste** (`Ctrl+C` / `Ctrl+X` / `Ctrl+V`) — copies or moves the
  selected files. Paste puts the clipboard contents into the right-clicked folder, or
  next to the right-clicked file. Nothing is overwritten: when the name is taken, as when
  pasting into the same folder, the new file gets a number, such as `player_2.lua`.
- **Duplicate** (`Ctrl+D`) — copies the selected files into the same folder with a
  number added to the name, and selects the copies. A copied scene, from Duplicate or
  Paste, gets its own scene ID, so the original and the copy can both be part of the
  project.
- **Delete** — removes the file from the project and clears every reference to it in
  open scenes, their bundles and `.material` files, including C++ and Lua script entries.
  Scenes that are not open keep theirs. Undo restores the file, not the references.
- **Rename** (`F2`) — renames the file on disk and updates every reference to it in scenes,
  bundles and `.material` files, as moving it with **Cut** and **Paste** does. Scenes that
  are not open are updated in their files right away, open ones when you save them. Undo
  brings the old name back everywhere. A rename made during Play reaches the closed scenes
  after Stop, except for bundles, sprite sheets and their images, shader files and logic
  graphs: closed scenes keep their old path, and the Output says so. Undo the rename and
  make it again after Stop. The fonts and images of rich text tags and of the project's
  text styles follow too, with quotes when the new name has a space. `F2` acts on the
  selected file, or on the one under the mouse when nothing is selected.
- **Open in File Manager** — shows the selection in the OS file manager (Explorer,
  Finder, or the Linux default). A folder opens itself; a file opens the folder that
  contains it.

Right-click empty space in the listing for **Import Files**, **Import Folders**,
**New**, **Paste** into the current folder, and **Open in File Manager** for the
current folder.

### Creating files and folders

**New** opens a submenu of the items it can create. Each asks for a name; typing the
extension is optional.

| Item | Creates |
| --- | --- |
| **Folder** | An empty folder |
| **Sprite Sheet** | An empty [sprite sheet](sprite-sheets.md) (`.sheet`), opened in its window |
| **Lua Script** | A `.lua` module that returns an empty table named after the file |
| **Logic Graph** | A [logic graph](logic-graphs.md) (`.logic`), a script made of nodes, with **On Start** and **On Update** |
| **C++ Source** | An empty `.cpp` file |
| **C++ Header** | A `.h` file starting with `#pragma once` |
| **Shader** → a type | A [shader file](../manual/shader-files.md) (`.glsl`) of that type (Mesh, UI, Points, Lines, Sky, Water, Post-process), with an example to start from |
| **Shader Graph** → a type | A [shader graph](shader-graphs.md) (`.shader`) of that type, holding only its output node; **Function** writes a [function](shader-graphs.md#functions) other graphs call |

New files are not attached to any entity; give a shader to a material or component on its
[Shader row](custom-shaders.md#the-shader-row). Load a Lua module from other scripts with
[`require()`](../manual/scripting.md#require-and-module-paths), include a header from
your scripts, or attach a script later with **Add Script** in Properties.

- **Lua Script** and **Logic Graph** are enabled only inside the project's
  [Lua directory](project-workflow.md#assets-and-lua-directories), which `require()` and
  script entries resolve against.
- A **C++ Source** compiles on its own only under one of the
  [script directories](../manual/cpp-build-setup.md#script-directories); elsewhere it
  compiles only as an attached script, and the dialog says so.

Undo moves a new file to `.trash`, and redo brings it back with any edits.

## Sprite and tileset slicing

An image that holds the frames of a sprite, or the tiles of a tileset, is cut by two
slicer tools. Both open from the **Slicer Tool** button of a component in the
[Properties window](properties.md), not from the Resources Browser. Frames that come as
separate images are packed by a [sprite sheet](sprite-sheets.md) instead.

### Sprite Slicer

The **Sprite Slicer** divides a Sprite's texture into named frames on a regular grid,
for sprite animation or individual sprite display.

See [Sprite Slicer](sprite-slicer.md) for the complete workflow.

### Tileset Slicer

The **Tileset Slicer** divides a Tilemap's texture into tile rects on a regular grid.
Each rect has an index and a name; you place tiles by dragging a rect into the viewport,
and scripts refer to rects by index.

See [Tileset Slicer](tileset-slicer.md) for the complete workflow.

## Organization guidelines

- Keep source art, imported assets, and generated data in separate folders.
- Separate audio by category: `sounds/effects/`, `sounds/music/`, etc.
- Prefer GLTF for animated or material-rich 3D assets; OBJ for simple static geometry.
  FBX files work as they come from your content tool, through their glTF conversion.
- Store collision meshes separately from visual meshes.
- Remove unused large assets before exporting mobile or web builds to keep bundle
  sizes small.
- Do not name a top-level file or folder in the assets directory `resources.pak` or
  `resources.pak.tmp`. Those names are reserved for the optional native resource pack.
- On Windows 10 before version 1903, the editor and exports skip files and folders whose
  names use characters outside the system code page, such as Chinese names on a system set
  to a Western language. Later versions handle any name.

## See also

- [Bundles](bundles.md)
- [Sprite Slicer](sprite-slicer.md)
- [Tileset Slicer](tileset-slicer.md)
- [Resources & Assets](../manual/resources-and-assets.md)
- [2D Graphics](../manual/2d-graphics.md)
