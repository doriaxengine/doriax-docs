---
description: Building sprites and frame animations in Doriax from separate images, which the editor packs into a sprite sheet.
---

# Sprite Sheets

A **sprite sheet** (`.sheet`) is a list of separate images that the editor packs into one
texture. A sprite takes its frames from it, one frame for each image, so art that comes as
one file per frame needs no packing tool and no slicing. An image of a UI scene shows one of
them, so the icons of a game can share one texture too.

Use the [Sprite Slicer](sprite-slicer.md) instead when the art already is one image with the
frames on a grid.

Sprites that use the same sheet share one texture, so they also share a draw call when they
are drawn one after another (see [Sprite batching](../manual/rendering-pipeline.md#sprite-batching)).
Packing the sprites of a level into one sheet is worth it for that alone.

## Creating a sprite from images

Select the images of the frames in the [Resources Browser](resources.md) and drag them onto
a 2D scene. **Create Sprite from Images** shows the frames playing at the
chosen interval, each placed as the sprite will place it, and asks for:

| Field | Meaning |
| --- | --- |
| **File** | Where the `.sheet` file is saved, inside the assets directory. It starts as what the image names share: `walk_01.png`, `walk_02.png` give `walk.sheet` |
| **Create** | Adds a [Sprite Animation](animation.md#sprite-animation) under the sprite with every frame, set to play when the scene starts |
| **Interval** | How long each frame shows, in milliseconds or in frames per second |
| **Loop** | Whether the animation repeats |

**Create** is available once the file name is free.

**Create** saves the sheet, packs it, and adds a sprite at the drop point with all the
frames, showing the first. Frames are ordered by name, with `walk_2` before `walk_10`.

Other ways to the same result:

- Right-click selected images or folders in the Resources Browser and choose **Create
  Sprite Sheet**, or **New → Sprite Sheet** for an empty one.
- Drag a `.sheet` file onto empty space of a 2D scene: it becomes a sprite with every frame.
  In a UI scene it becomes an image that shows the first one.
- Drag a `.sheet` file onto a sprite, or onto its texture in Properties, or pick it with the
  texture's folder button, then add frames with **Add from Sheet**.

## The Sprite Sheet window

Double-click a `.sheet` file to edit it. It opens as a tab beside the scenes, with the
packing settings and the images on the left and the packed texture on the right, with an
outline around each frame.

| Action | How |
| --- | --- |
| Add images | **Add Images**, or drag images from the Resources Browser onto the list |
| Add a folder | Drag a folder onto the list. Every image directly in it is a frame, in file name order, and images added to the folder later join the sheet. Its subfolders are not included. The frames of a folder are listed under it |
| Rename a frame | Edit its name. Names are unique in a sheet; a frame starts with its file name, without the extension. Of two images with one name, as the same file name in two folders, only the first listed is packed, and the other shows a warning: rename it |
| Reorder | The arrows of an entry. The order is the order sprites get the frames in |
| Remove | The trash button. The image file stays in the project |

Every change is saved to the file and packed at once. Undo and redo work while the window,
or the Resources Browser, has the focus.

The packed texture has the controls of the image viewer: the toolbar and the mouse wheel
zoom, a drag moves the view, and a double click fits it again. The toolbar also shows the
size of the texture, the number of frames and how much of the texture they use. Pointing at
a frame shows its name, image and size and marks its row in the list; pointing at a row
marks its frame.

PNG, JPG, WebP, BMP, TGA, GIF and PSD images can be packed; SVG and HDR images cannot.

### Packing settings

| Setting | Default | Meaning |
| --- | --- | --- |
| **Max Size** | 2048 | Largest width and height of the packed texture, a power of two. Images that do not fit are an error in the Output window: raise it, or split the sheet |
| **Padding** | 2 | Empty pixels between frames, so one frame never shows at the edge of another |
| **Extrude** | 1 | Border pixels of each frame repeated outwards. It keeps a frame that is opaque to its edge, such as a tile, from fading at the edge under linear filtering |
| **Trim** | on | Leaves the transparent border of each image out of the texture. The frame keeps the size of its image: the sprite draws only the part that is left, in the same place |
| **Same Frame Size** | on | Every frame takes the size of the largest image, so frames of different sizes are drawn at their own size instead of stretched to the sprite |
| **Anchor** | Bottom Center | Where a smaller image is placed in the frame with **Same Frame Size** |
| **Power of Two** | off | Rounds the texture width and height up to powers of two. No backend needs it, but it is always on when the project's [Texture Strategy](project-settings.md#canvas) is Resize, which would otherwise scale the texture and blur its frames |
| **Export Images** | on | Ships the listed images with an [export](export.md#sprite-sheets), next to the packed texture |

A texture filter with mipmaps blends pixels from further away as the sprite gets smaller on
screen: raise **Padding** for a sprite that uses one.

## Frames in a sprite

A sprite whose texture is a sheet shows **Add from Sheet** in the **Sprite Frames** section
of the [Properties window](properties.md), in place of **Slicer Tool**. It lists the frames
of the sheet the sprite does not have yet. A sprite with no frame takes the first one it is
given, and its size.

The frames of such a sprite belong to the sheet. Their **Name**, **Rect** and **Region**
are read-only, and follow the sheet by name:

- Packing again, after an image, a setting or the list changed, moves the frames in the
  texture. Sprites in open scenes update at once, others when their scene is opened or
  exported. A scene saved afterwards has the new rects in its file.
- A frame keeps its place in the sprite's list, so the Sprite Animations that use it by
  index keep showing the same pictures.
- Frames added to the sheet are not added to its sprites: use **Add from Sheet**.
- Renaming a frame in the sheet renames it in the sprites of every scene and bundle, and so
  does renaming its image in the Resources Browser.
- A frame the sheet no longer has, by image or by name, is marked **(not in the sheet)**
  and keeps the rect it had, which shows another picture once the sheet is packed again.
  Remove it from the sprite, or put the image back. An export stops with an error that
  names the scene, the sprite and the frame.

Removing a frame from a sprite also removes it from the Sprite Animations that target the
sprite, and keeps their other frames pointing at the same pictures. A sprite that was showing
the removed frame shows its first frame instead.

**Create Animations** adds one Sprite Animation for each group of frames that are named alike:
`idle_01`, `idle_02`, `walk_01`, `walk_02`, `walk_03` give an `idle` and a `walk` animation.
From a script, `startAnimation("walk", 100, true)` plays the frames with `walk` in their
name without any animation entity.

## Frames in a UI image

An [Image](../reference/classes/image.md), or any widget with an image such as a panel or a
button, whose texture is a sheet shows two more rows in the
[Properties window](properties.md):

| Row | Meaning |
| --- | --- |
| **Frame** | The frame of the sheet the image shows, or **Whole Texture**. The nine-patch margins and the fill count inside the frame, and a trimmed frame keeps the size and the place of its picture |
| **All Frames** | Keeps every frame of the sheet in the image, for a [Sprite Animation](animation.md#sprite-animation) of the image, or a script that changes the one shown by name with [setFrame](../reference/classes/image.md#setframe). Off by default, and always on while a Sprite Animation has the image as its target |

=== "Lua"

    ```lua
    medal:setFrame("gold")
    ```

=== "C++"

    ```cpp
    medal.setFrame("gold");
    ```

**Create Animations** adds a Sprite Animation under the image for each group of frames named alike,
as it does [for a sprite](#frames-in-a-sprite), and turns **All Frames** on.

As in a sprite, the frame follows the sheet by name: it moves with the frame when the sheet
is packed again, and is renamed with it. With **All Frames** the image also gets the frames
added to the sheet later, after the ones it has: a frame that leaves the sheet keeps its place, so
the animations of the image go on counting right, and one that reaches it holds the frame before.
A frame the sheet no longer has is marked **(not in the sheet)** and stops an export with an error.

A button also has **Frame Hovered**, **Frame Pressed** and **Frame Disabled** in its Button
component, each with the frames of its sheet: the frame it shows in that state, or **Frame of the
Image**. A state with a texture of its own, as **Texture Hovered**, picks its frame from that sheet,
and shows all of a texture that is no sheet.
In a script, [setFrameHovered](../reference/classes/button.md#stateframes) and the others pick one
of the frames that **All Frames** keeps, which are those of the image's sheet, or one made with
[addFrame](../reference/classes/image.md#addframe): never one of the sheet of the state.

An image whose texture is not a sheet has the **Texture Rect** row instead: the part of the
texture to show, as X, Y, width and height in pixels, or in shares of the texture from 0 to 1. A
button has one for each state too, **Rect Hovered**, **Rect Pressed** and **Rect Disabled**,
where all zero is the one of the image.

## Icons in a text

Drop a sheet on the **Icons** row of a [rich text](../manual/rich-text.md#icons-and-images), and
`[img=name]` shows any of its images by name. The text always has every image of the sheet: new
ones appear when it is packed again, and renaming a frame also renames it in the tags of open
scenes and bundles.

## Where the packed texture is

The packed texture is not a file of the project. The editor keeps it in
`.doriax/imported/`, beside a table of its frames, and packs it again when the sheet, one of
its images, or the contents of one of its folders changes. **Reimport** in the context menu
of a `.sheet` file packs it on demand. Renaming, moving or deleting a sheet takes its packed
texture along. Commit the `.sheet` file and the images: the editor packs every sheet when
the project opens, and again before Play, Debug and export.

A texture names the packed image by the path of the sheet plus `.png`:
`characters/hero.sheet` is the texture `characters/hero.sheet.png`. An export puts the image
at that path, so the same path works in a script:

=== "Lua"

    ```lua
    hero = Sprite(scene)
    hero:setTexture("characters/hero.sheet.png")
    ```

=== "C++"

    ```cpp
    Sprite hero(&scene);
    hero.setTexture("characters/hero.sheet.png");
    ```

A sprite created this way has no frames: the frame table is not exported. Frames come with
sprites made in the editor, in a scene or in a [bundle](bundles.md) a script instances.

A build of the project run from its folder, as [Debug](code-editor.md#debugging-scripts)
and IDEs do, reads the packed textures from `.doriax/imported/` too. The editor makes them,
so after a fresh clone open the project in the editor once before building it outside.

## From agents

`write_sprite_sheet` creates or changes a sheet from image and folder paths and returns its
frames and the texture path; `add_sprite_sheet_frames` gives a sprite the sheet's texture and
frames, or a UI image the sheet's texture and the first of the frames asked for, with
**All Frames** on for more than one, as a `sprite_animation` under the image does. With
`button_state` it gives a state of a button its frame. The same texture path in the `iconTexture`
property of a TextComponent gives a rich text its icons. See [MCP Server](mcp-server.md).

## See also

- [Sprite Slicer](sprite-slicer.md)
- [Animation Timeline — Sprite animation](animation.md#sprite-animation)
- [2D Graphics](../manual/2d-graphics.md)
- [Sprite](../reference/classes/sprite.md)
- [Image](../reference/classes/image.md)
