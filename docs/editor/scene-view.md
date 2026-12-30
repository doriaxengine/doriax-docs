---
description: Viewport navigation, gizmos, cameras, and scene editing tools in the Doriax editor.
---

# Scene View

The **Scene view** is the main canvas for authoring scenes. It renders the current
scene using editor cameras and overlays gizmos, selection highlights, and tool guides
on top. You place, rotate, scale, and test entities here, and you see the result of
component changes made in the Properties window immediately.

![The Scene view with its toolbar and the transform gizmo on a selected entity](../assets/screenshots/scene-view.png)

## Navigation

In 3D scenes:

| Action | Input |
| --- | --- |
| **Orbit** | Middle-button drag |
| **Pan** | Shift + middle-button drag, or a drag with the hand tool |
| **Zoom** | Mouse wheel, or Ctrl + middle-button drag |
| **Look around** | Right-button drag. While you hold it, **W** **A** **S** **D** move the camera, **E** and **Q** raise and lower it, Shift moves faster, and the wheel changes the speed |
| **Focus on selection** | **F** key |
| **Frame the whole scene** | **Home** key |
| **Preset views** | **1** front, **3** right, **7** top and **9** bottom, with Ctrl (Command on macOS) for the opposite side, on the numpad or above the letters. Or click an arrow of the axis gizmo in the top right corner |

On a trackpad or a mouse without a middle button, use Alt + left button in its place, also
with Shift or Ctrl. Start the drag away from the gizmo, where Alt duplicates the selection.

To keep the preset views to the numpad alone, turn off **Emulate Numpad** in the
[Editor Settings](editor-settings.md#general).

2D and UI scenes have no orbit. Drag with the middle button, Alt + left button, Space +
left button or the hand tool to pan, and use the mouse wheel to zoom at the cursor.

## Gizmo tools

Select a gizmo mode from the toolbar or with the keyboard:

| Gizmo | Key | Purpose |
| --- | --- | --- |
| **Translate** | W | Move selected entities along axes or planes |
| **Rotate** | E | Rotate selected 3D entities |
| **Scale** | R | Resize entities uniformly or per axis |
| **Object2D** | Q, in 2D scenes | Manipulate 2D objects in canvas space (position and size) and [UI anchors](#ui-scene-editing) |

Press **T** to switch between world and local space. Hold **Alt** when you start to drag
the gizmo to duplicate the selection and move the copy. Hold **Ctrl** while rotating to
turn **Snap rotation** off for that drag, or on when it is off.

## Viewport settings

Open the **gear** button on the scene view toolbar to toggle display and snap options
for the current scene. They are saved per user in `.doriax/user/workspace.yaml`, not in
the scene file. They are grouped into **Overlays**, **Rendering**, **Grid & snapping**,
and **Editor camera** sections.

![The viewport settings of a 3D scene](../assets/screenshots/scene-view-settings.png)

| Setting | Applies to | Purpose |
| --- | --- | --- |
| **Show all joints** / **Show all bones** / **Show all bodies** | All scene types | Draw every physics joint, skeleton bone, or collision shape, not only the selected entity's. Unavailable while playing |
| **Hide camera view** | All scene types | Hide camera icons and frustums |
| **Show full camera frustum** | All scene types | Draw camera frustums out to their far clip plane, not just a short preview |
| **Hide light icons** | 3D | Hide light icons |
| **Hide sound icons** | All scene types | Hide sound source icons |
| **Hide container guides** | 2D / UI | Hide the outlines of UI containers |
| **Show origin axis** | 2D / UI | Draw the axes through the scene origin |
| **Hide selection outline** | All scene types | Hide the outline drawn around selected entities |
| **Disable face culling** | 3D | Draw back faces in the editor view. Unavailable while playing |
| **Disable fog** | All scene types | Draw the editor view without the scene's Fog. Unavailable while playing |
| **Disable underwater** | 3D | Draw the editor view as if the camera were never inside a [Water](properties.md#water-component), so the underwater fade does not cover it when the camera dips below the surface. Unavailable while playing |
| **Show grid** | All scene types | Draw the editor grid overlay |
| **Grid spacing** | All scene types | Interval used by the grid and by **Snap to grid**. In 2D and UI scenes it is shown while the grid is on |
| **Snap to grid** | All scene types | Snap transforms to the configured grid spacing |
| **Snap tile** | 2D / UI | Snap Tilemap tiles to their own width and height so they pack edge-to-edge |
| **Snap rotation** / **Rotation step** | All scene types | Snap rotations to the configured step (degrees) |
| **Editor camera FOV** | 3D | Vertical field of view of the editor camera, from 10 to 120 degrees. Higher values widen the view and strengthen the perspective |
| **Editor camera near** / **Editor camera far** | 3D | Clip planes of the editor camera |

**Snap tile** takes priority over **Snap to grid** while you move or resize an
individual tile inside a Tilemap. Turn it on when laying out floors, walls, or other
tiled content that should sit flush without relying on the global grid.

## Selection

Click an entity in the viewport to select it; the Properties window updates
immediately. Hold **Shift** and click to add more entities to the selection.

Drag from an empty spot to draw a selection box. It replaces the selection with the
entities that fit entirely inside it.

Clicks and the selection box skip hidden entities, those with **Visible** off on them or on
a parent, icons hidden in the [viewport settings](#viewport-settings), disabled occluders, and
entities with [**Selectable**](structure.md#selectable) off. Select them in the
[Structure panel](structure.md).

With the camera inside an object, such as a room, a click picks what the room holds. A click
on one of its walls picks the room, not what is behind the wall.

Selection respects the [Structure panel](structure.md#tree-marks-and-collapse) expand
state: if the hit entity is under a **collapsed** parent, the editor selects that
ancestor instead of the child. The selection box does the same. Expand the parent in
Structure when you need to pick a specific child mesh or node (common with multi-node and
animated models).

For fine-grained selection in dense scenes, use the **Structure panel** — clicking a
row there selects the entity without needing to click through overlapping objects.

Once an [Instanced Mesh](properties.md#instanced-mesh) entity is selected, a click on one of
its instances selects that instance.

### Precise selection

A click picks a mesh by its bounding box, so a click inside an arch picks the arch. In a 3D
scene, hold **Ctrl+Shift** and click to pick by the shape of the mesh instead: the click goes
through the arch to what is behind it. To always click this way, turn on **Precise Selection**
in the [Editor Settings](editor-settings.md#general).

A precise click on an Instanced Mesh selects the instance at once. With the setting on, hold
**Shift** and click to add more instances, of one mesh or of several, and press **Delete** to
remove them all. The gizmo moves one instance at a time.

Meshes with a skeleton or morph targets are still picked by their box.

Entities the game creates while playing can only be picked in the viewport while the
camera is [detached](#detached-camera); otherwise select them in the
[Structure panel](structure.md#while-playing).

## Drag and drop from the Resources Browser

Files dragged from the [Resources Browser](resources.md) can be dropped directly into
the viewport. An image, material or font shows a live preview while you hover, and the change
is only committed (undoably) when you release the mouse:

### Creating entities

| File | Scene type | Result |
| --- | --- | --- |
| Model (GLTF/GLB/OBJ/FBX) | 3D | Creates a Model entity at the drop position, named after the file |
| Image | 2D, on empty space | Creates a **Sprite** entity at the drop point, sized to the image |
| Several images | 2D | Opens **Create Sprite from Images**, which packs them into a [sprite sheet](sprite-sheets.md#creating-a-sprite-from-images) and creates a **Sprite** with a frame for each |
| Sprite sheet (`.sheet`) | 2D, on empty space | Creates a **Sprite** entity with every frame of the sheet |
| Image | UI, on empty space | Creates an **Image** widget at the drop point, sized to the image |

While dragging an image over empty space, a half-transparent ghost of the texture
follows the cursor so you can place it precisely before dropping.

### Modifying the entity under the cursor

Dropping a file *onto* an existing entity assigns it instead of creating something new.
The hovered entity previews the change live; moving away before releasing restores the
original value:

| File | Target entity | Result |
| --- | --- | --- |
| Image | Mesh-based entity (sprite, mesh, model) | Sets the base color texture of the material |
| Image | UI widget | Sets the widget texture |
| Material (`.material`) | Mesh-based entity | Links all submeshes to the material file (live preview while hovering) |
| Font (TTF/OTF) | Text entity | Sets the text font |

This makes texturing a scene fast: drop a texture onto each model to assign it, or
drop a saved material onto several meshes to keep them consistent.

Sprites, tilemaps and UI images clamp their texture at the edges (`CLAMP_TO_EDGE`), from a
drop as from any other way of setting it. With repeat, linear filtering would pull the
opposite edge into a thin line along the border. To tile the image instead, set the wrap
back to repeat in the [Texture Settings](properties.md#editing-component-fields) popup.

### Shared materials across meshes

When you drop the same `.material` file onto different mesh entities, each submesh
**links** to that file. Editing the material in Properties (while linked) or saving the
`.material` file on disk updates every linked mesh.

To create a new shared material from an existing look:

1. Tune the material on one mesh in Properties.
2. Drag its **material preview** into the Resources Browser to create `Material.material`.
3. Drag that file onto other meshes in the Scene view.

Use the unlink control in Properties when a mesh needs a one-off variation copied from a
shared file.

!!! note "Bundles and scenes drop on the Structure panel"
    `.bundle` and `.scene` files are instanced by dropping them on the
    [Structure panel](structure.md), not the viewport — the tree controls where the
    instance is parented. See [Bundles](bundles.md).

## Viewport camera vs game camera

The **editor camera** is only for authoring navigation. The **game camera** is a
`Camera` entity you place in your scene; it defines what the player sees at runtime.
Always verify gameplay framing with the game camera preview before testing: select the
camera and click **View** on the **Preview** row of its CameraComponent. The toolbar
shows the camera's name while you look through it; click **Exit** (or the **×** beside
the name) to return to the editor camera. While the game runs, the viewport shows the
game camera; [detach the camera](#detached-camera) to look around with the editor camera.

![Looking through the scene's main camera](../assets/screenshots/editor-camera-preview.png)

## 2D and tilemap editing

![A 2D level with the player sprite selected](../assets/screenshots/editor-2d-sprite.png)

In a 2D scene the editor uses orthographic projection and a canvas overlay. Sprites,
tilemaps, UI widgets, and polygons should be positioned in a consistent logical
coordinate system so that canvas scaling stays predictable across different screen sizes.

To paint tilemap cells in the scene view, open the [Tilemap Editor](tilemap-editor.md).
While its paint mode is on, clicks paint instead of selecting, the right mouse button
erases, and E and R pick the Eraser and Rectangle Fill tools instead of the Rotate and
Scale gizmos.

![A tilemap selected, with its tile rects in the Properties window](../assets/screenshots/editor-2d-tilemap.png)

### Placing and grouping tiles

Drag a tile rect from the **Tile Rects** list in the Properties window onto the viewport
to place it. With
**Snap tile** enabled in the viewport settings:

- Dropped tiles snap to multiples of their own size in the tilemap's local space.
- Dragging or resizing a selected tile with the Object2D gizmo snaps the same way, so
  neighboring tiles line up edge-to-edge.

Use **Snap to grid** instead when tiles should align to the scene grid rather than to
each other. See also [Tileset Slicer](tileset-slicer.md).

### 2D lights and occluders

2D lights show a **bulb icon** in the viewport — click the icon to select the light and
drag it to move it. While selected, the light's range is drawn as a circle.

Selecting an entity with an **Occluder2D component** shows its outline. For polygon
occluders, each point gets a small handle:

- **Click a handle** to select that point (it also highlights in the Properties point
  list), then **drag the move cross** to reposition it. The drag is a single undo step
  and respects snap-to-grid.
- **Click the occluder body** to go back to entity-level selection, or click another
  handle to switch points.

Standalone occluder entities (no sprite) are selected by clicking anywhere inside the
polygon's bounds, while the occluder is enabled. See
[2D Graphics — 2D shadows](../manual/2d-graphics.md#2d-shadows).

### 2D physics shapes

Selecting an entity with a **2D Physics Body** draws its shapes. Polygon and Chain shapes
get a handle at each vertex, and they work like occluder points: click a handle to select
the vertex, then drag the move cross to move it. The drag is a single undo step and
respects snap-to-grid. Click elsewhere on the entity to go back to entity selection.

On a tilemap, a vertex handle takes the click before the tile under it. Shapes with the
**Entity Tilemap** source have no handles, because their boxes come from the tiles. See
[Tileset Slicer](tileset-slicer.md#adding-collision).

The **Box** and **Centered Box** buttons under a polygon's **Reset shape** size the box
to the entity's sprite, UI layout, or tilemap.

## 3D scene editing

3D scenes use perspective projection and full 3D gizmos. Switch between the editor
camera and the game camera preview to check framing. Use the **F** key to center the
view on a selected entity.

## Editing movement paths (TranslateTracks)

Selecting a **TranslateTracks** entity draws its movement path in the viewport: a
polyline through the keyframe positions with a handle at each point, shown in the
space the values play back in (the action target's parent space). The path renders
on top of scene geometry, so waypoints lying on floors or inside meshes stay visible.

- **Click a handle** to select that point — it highlights and the translate gizmo
  (move cross in 2D scenes) jumps to it.
- **Drag the gizmo** to move the point. The drag is a single undo step, respects
  snap-to-grid, and updates the track's `values` list live in the Properties window.
- **Click empty space** or another entity to return to normal selection.

Keyframe *times* and per-segment easing are edited in the **Properties** window; see
[Keyframe tracks](../manual/animation.md#keyframe-tracks-timeline-authored).

## UI scene editing

UI scenes display the canvas in screen-space overlay mode. When the selected element uses
anchors, the Object2D gizmo shows four small arrows at its anchor points, next to the
resize handles.

- Drag an arrow to move that anchor. The element stays where it is and its offsets
  change to keep it there.
- Hold **Shift** while dragging to move the element's corner along with the anchor, which
  resizes the element.
- When all four anchors meet at one point, drag the middle of that point to move them
  together.
- Anchors snap to the edges and center of the parent, and to the edges and center of the
  element, where its offsets become zero. Hold **Ctrl** to drag without snapping.
- Dragging an anchor sets **Preset** to **None**.

Moving an element that uses a preset keeps the preset and changes its **Position Offset**.
Resizing it leaves the placement to the preset, so a centered element grows around its
center.

**Fit to Rect**, next to **Preset** in the UI Layout section of the Properties panel, moves
the anchors to the element's edges and sets the offsets and the **Position Offset** to zero
without moving the element. The element then stretches with its parent.

![A UI scene with a button selected and its anchor gizmo shown](../assets/screenshots/editor-ui.png)

## Physics visualization

When a `Body2D` or `Body3D` is attached, the editor draws the collision shape outline
in the viewport. This lets you verify that the physics shape matches the visual mesh
without running the game. Shapes are drawn for the selected entity; turn on
**Show all bodies** in the [viewport settings](#viewport-settings) to draw every body.

![A static platform's Body3D box shape drawn around its blocks](../assets/screenshots/editor-physics.png)

## Play mode in the viewport

Press **Play** to run the scene inside the viewport. The open scenes with changes are saved
first, if they have a file. All input and logic operate normally. While the viewport has
focus the game gets every key except the run keys **F5** to **F8** and **F11**, so a pause
menu bound to **Escape** works and no editor shortcut fires (see
[Keyboard shortcuts](index.md#keyboard-shortcuts)). When you press **Stop**, the scene is
restored to the pre-play snapshot. Entities spawned by scripts during play are removed even
if they never appeared in the Structure panel. Pending sprite frame selections from play are
cleared so they cannot overwrite the restored texture rectangles after Stop.

Play has undo steps of its own. While the scene runs, **Undo** takes back only what you
changed since Play, and **Stop** drops those steps with the changes: **Undo** then goes on
from the last change before Play. An entity you made while playing stays, so delete it if you
do not want it.

Use play mode for fast local iteration; export to a real build for platform-specific
testing.

A game that [captures the mouse](../manual/input.md#cursor-visibility-locking-and-positioning)
keeps the hidden cursor inside the viewport, so a click can't reach another panel, and
mouse-look keeps turning past the edge. If the viewport or the editor window loses focus,
for example with Alt-Tab, the cursor is released; click the viewport to capture it again.
That click doesn't reach the game, and mouse-look resumes without a jump.

Play mode follows **Project → Project Settings → VSync**. With VSync disabled, the
editor render loop is uncapped while a scene is running; after you stop, frames follow
**Editor Settings → Editor VSync** instead. See [Project Workflow — VSync](project-workflow.md#vsync)
and [Editor VSync](project-workflow.md#editor-vsync).

The editor footer on the right shows FPS, frame time, draw calls, and triangles for the
last drawn frame — the same counters `Engine::getFrameStats()` returns. For a scripted
capture with VSync forced off, use
[`doriax-editor benchmark`](command-line.md#benchmark-measure-scene-fps).

### Touch simulation

The **phone** button after the play controls makes Play behave like a touch device.
[`System::isTouchDevice()`](../reference/classes/system.md#istouchdevice) returns `true`,
and the left mouse button acts as one finger: pressing starts a touch, dragging moves it,
and releasing ends it. Releasing outside the view, or stopping or pausing Play, cancels it,
so nothing is clicked. As on a phone, the game gets touch events instead of mouse events,
so there is no hover, right click, or scroll. The keyboard still works. The setting is
saved per user in `.doriax/user/workspace.yaml` and can only be changed while nothing is
playing.

### Aspect ratio

The **display** button after the phone button sets the proportion of the play view, to
check the game on other screens without resizing the editor. Pick a landscape or
portrait preset, or set the **Custom** fields to any width and height: drag them, or
click to type. A screen's size in pixels, such as 1920 and 1080, works as well as
a ratio; only the proportion counts. While the scene plays, the viewport shrinks to the
largest area of that proportion that fits the panel, and the game gets that area as its
window. The panel's own color fills the rest, so black bars that the game draws itself,
as with a letterbox [scaling mode](../manual/multiple-resolutions.md#scaling-modes), are not
mistaken for the editor's. The cursor of a
[captured](../manual/input.md#cursor-visibility-locking-and-positioning) game stays
inside it too.

The button shows the ratio in use, and **Free** goes back to filling the panel. The
ratio also applies in [full screen](#full-screen) and while you
[look through a camera](#viewport-camera-vs-game-camera); the editing view always fills the
panel. It can be changed while the scene plays, which the game sees as a window resize.
The setting is saved per user in `.doriax/user/workspace.yaml`.

### Detached camera

The **camera** button next to **Stop** (or **F8**, or **Scene → Detach Camera**) switches
a running or paused scene from the game camera to the editor camera. The game keeps
running: scripts, physics, and audio still use the game camera, and `Scene::getCamera()`
still returns it.

While detached:

- The editor overlays come back, including the game camera's frustum and the icons of
  lights, cameras, and sounds the game creates.
- You can navigate, frame entities with **F**, and select them by clicking or with a
  selection box, including entities the game created.
- Gizmos stay hidden, so entities can't be moved from the viewport.
- The game gets no mouse or keyboard input, and a captured or hidden cursor is released.

Press **F8** again to return to the game camera. **Stop** always returns to the editor
view. While the scene is paused on the game camera, the viewport ignores the mouse;
detach to look around.

### Full screen

The **maximize** button next to the **camera** button (or **F11**, or
**Scene → Full Screen**) shows a running or paused scene over the whole editor window,
covering the menu bar and every panel. The game gets the bigger canvas, as if you had
enlarged the viewport. It fills the editor window, not the monitor, so maximize the
editor first for the biggest view.

**Escape** still goes to the game, so press **F11** again to leave; a hint at the top
reminds you for a few seconds. With the mouse, move the pointer to the top edge, or past
it into the window's title bar: a small bar comes down with **Pause** (or **Resume**),
**Stop** and **Exit full screen**, and hides again when the pointer moves away. The bar
stays out of the way while the game has the cursor
[captured](../manual/input.md#cursor-visibility-locking-and-positioning), so use the keys
there. **Stop** also leaves full screen.
