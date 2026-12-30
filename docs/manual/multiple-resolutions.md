---
description: How Doriax handles window sizes, aspect ratios, canvas scaling, and fixed render resolution with upscaling.
---

# Multiple Resolutions

Games run on an enormous range of displays: phones in portrait and landscape, laptops,
4K monitors, ultrawide screens, and resizable desktop windows. Doriax separates the
size your game is *designed* for from the size it is *displayed* at, so one project can
look correct everywhere. This page covers the three concepts involved and how to
combine them:

- **Canvas size and scaling mode** — the logical coordinate space your game is designed
  in, and how it maps onto the real window (project-wide, set on `Engine`).
- **View rect** — the region of the window the game actually occupies after scaling
  (computed automatically; may include letterbox bars).
- **Fixed resolution** — an optional per-scene setting that renders the game at a fixed
  internal resolution and upscales the result to the window, independent of the
  display's real pixel count.

## Canvas size

The **canvas** is the logical coordinate space of your game — the size you design
against. Positions of 2D objects, UI elements, and input coordinates are all expressed
in canvas units, not physical pixels. Pick a canvas size that matches your target
design (for example 1280×720) and the engine maps it to whatever window or screen the
game runs on:

=== "Lua"

    ```lua
    Engine.setCanvasSize(1280, 720)
    Engine.scalingMode = Scaling.LETTERBOX   -- scalingMode is a property in Lua
    ```

=== "C++"

    ```cpp
    Engine::setCanvasSize(1280, 720);
    Engine::setScalingMode(Scaling::LETTERBOX);
    ```

In editor projects, the canvas size and scaling mode are set in **Project Settings**
and applied automatically to exported builds. Both can also change while the game runs:
UI and auto-resized cameras follow the new canvas right away.

The canvas is independent of the OS window itself: the initial window size, state
(windowed, maximized, or fullscreen), resizability, and title of a desktop build are
separate project settings. See
[Project Workflow — Window](../editor/project-workflow.md#window).

## Scaling modes

The scaling mode decides what happens when the window's aspect ratio does not match
the canvas:

| Scaling mode | Behavior |
| --- | --- |
| `FITWIDTH` | Keeps the canvas width fixed; the height floats to match the window's aspect ratio. More or less of the world is visible vertically. |
| `FITHEIGHT` | Keeps the canvas height fixed; the width floats. |
| `EXPAND` | Shows the whole canvas and fills the window: `FITWIDTH` in a window narrower than the canvas, `FITHEIGHT` in a wider one. The side that floats only grows. |
| `LETTERBOX` | Preserves the full canvas and its aspect ratio; empty bands fill the leftover space. |
| `CROP` | Preserves the aspect ratio and fills the window completely; the canvas overflows and its edges are cropped. |
| `STRETCH` | Stretches the canvas to the window size. No bars and no cropping, but the image distorts when aspect ratios differ. |
| `NATIVE` | The canvas equals the physical output size. Coordinates are real pixels. |

Choosing between them is a design decision:

- `FITWIDTH` / `FITHEIGHT` suit games that can safely reveal more of the world on one
  axis (many 2D side-scrollers fix the height and let the width breathe, and vice
  versa).
- `EXPAND` suits a game that runs on phones and tablets alike: nothing designed inside
  the canvas is ever cut, and there are no bars. Make the background larger than the
  canvas on every side, and anchor the UI to the edges.
- `LETTERBOX` guarantees every player sees exactly the same framing — good for puzzle
  boards and fixed compositions. The bands take the scene background color.
- `CROP` guarantees full-screen coverage — keep important gameplay elements away from
  the edges.
- `STRETCH` is rarely what you want unless aspect ratios are guaranteed to match.
- `NATIVE` fits tools and UI-heavy applications more than games.

The result of canvas + scaling is the **view rect**: the on-screen rectangle where the
game is drawn. Input events are converted from window coordinates back into canvas
coordinates through the same mapping, so your gameplay code never needs to know the
real window size. UI elements additionally use
[anchors](user-interface.md#anchors-and-layout) to adapt their layout inside the
canvas.

!!! tip
    You can react to canvas changes (window resize, device rotation) with the
    `Engine::onViewChanged` event (`Engine.onCanvasChanged` in Lua), for example to
    reposition elements that are not anchor-driven.

## Fixed resolution

Canvas scaling controls *coordinates*, but the scene is still rasterized at the real
window resolution — a 4K monitor renders roughly eight times more pixels than a 720p
one. The **fixed resolution** setting decouples the *render* resolution from the
display: the scene's main camera renders into an internal buffer of an exact size you
choose (say 320×180 or 640×360), and that image is then upscaled to fill the view
rect. The player's desktop resolution never changes.

Two situations call for it:

- **Pixel-art and retro games** — render at a small authentic resolution and upscale
  with nearest-neighbor filtering for crisp, chunky pixels, no matter the display.
- **Performance** — fragment-shader cost scales with pixel count. Rendering at a lower
  internal resolution and upscaling is one of the most effective ways to speed up a
  GPU-bound game, especially on mobile and integrated graphics.

Fixed resolution is a **scene setting**. In the editor it lives in the scene's
Properties panel (select nothing so the scene itself is shown), under **Fixed
Resolution**:

| Setting | Default | Description |
| --- | --- | --- |
| Enabled | off | Renders the main camera at the fixed size and upscales to the view rect. |
| Scale | 0 | A share of the view to render, in place of the size in pixels. See [A share of the view](#a-share-of-the-view). |
| Width / Height | 640 × 360 | The internal render resolution in pixels, while **Scale** is 0. |
| Filter | Nearest | How the image is sampled during the upscale: **Nearest** keeps hard pixel edges (pixel-art look), **Linear** interpolates smoothly. |
| Integer Scale | off | Upscales by whole multiples only, with bars in the background color. See [Integer scale](#integer-scale). |
| Smooth Scroll | off | A 2D main camera draws on whole pixels while the upscale keeps it moving below a pixel. See [Smooth scroll](#smooth-scroll). |

The same settings are available from code:

=== "Lua"

    ```lua
    scene.fixedResolutionEnabled = true
    scene:setFixedResolutionSize(320, 180)
    scene.fixedResolutionFilter = TextureFilter.NEAREST
    scene.fixedResolutionIntegerScale = true
    ```

=== "C++"

    ```cpp
    scene.setFixedResolutionEnabled(true);
    scene.setFixedResolutionSize(320, 180);
    scene.setFixedResolutionFilter(TextureFilter::NEAREST);
    scene.setFixedResolutionIntegerScale(true);
    ```

### How it interacts with canvas scaling

Fixed resolution layers *under* the canvas system rather than replacing it. The canvas
and scaling mode keep deciding the view rect, framing, letterbox bars, and input
mapping exactly as before; the fixed resolution only changes how many pixels the scene
is rasterized with before being stretched into that view rect. In practice:

- Keep the **canvas aspect ratio equal to the fixed resolution aspect ratio** (for
  example canvas 1280×720 with fixed resolution 320×180 — both 16:9). Mismatched
  ratios produce non-square pixels, since the image is stretched to the view rect.
- Letterbox bars still come from the scaling mode and still use the scene background
  color.
- Object positions, physics, and input are unaffected — they operate in canvas
  coordinates regardless of the render resolution.

### Rules and behavior

- **Main scene only.** The setting takes effect on the scene shown with
  `Engine::setScene`. Scenes added as layers (`Engine::addSceneLayer`) always render at
  native resolution, even if their own setting is enabled.
- **Crisp UI over a low-res game.** Because layers stay native, the standard recipe for
  a pixel-art game with sharp text is: enable fixed resolution on the game scene and
  put the HUD/menus in a separate UI scene added as a layer on top.
- **Editor preview.** In the editor, the scene viewport stays at native resolution
  while editing (so gizmos and selection remain precise) and switches to the fixed
  resolution when you press **Play**.
- **Screen-space effects follow the fixed resolution.** GTAO and SSR run at the
  internal resolution, so they get the same pixelated look — and the same performance
  savings — as the rest of the scene.
- The image is rendered once per frame into the internal buffer and upscaled in a
  single fullscreen pass; the overhead is negligible next to the savings of shading
  fewer pixels.

### A share of the view

A size in pixels is the same on every screen. For performance, a share of the view fits
better: a **Scale** of 0.75 renders three quarters of the width and of the height, a little
over half of the pixels, on a phone and on a 4K monitor. Set the **Filter** to Linear with
it, as Nearest draws pixels of different sizes. [Integer Scale](#integer-scale) is for a size
in pixels and does nothing here.

The engine does not change the scale by itself. A frame can also be late because of a script or
the physics, and fewer pixels would not help it. A game that is slow at drawing on weak devices
can lower the scale from a script. Start it from a **Scale** of 1 in the scene, with fixed
resolution on:

=== "Lua"

    ```lua
    function Quality:init()
        self.time, self.frames = 0, 0
        RegisterEngineEvent(self, "onUpdate")
    end

    function Quality:onUpdate()
        self.time = self.time + Engine.deltatime
        self.frames = self.frames + 1
        if self.time < 2 then return end

        if self.frames / self.time < 50 and self.scene.fixedResolutionScale > 0.5 then
            self.scene.fixedResolutionScale = math.max(self.scene.fixedResolutionScale - 0.1, 0.5)
        end
        self.time, self.frames = 0, 0
    end
    ```

=== "C++"

    ```cpp
    // in the class: float time = 0; int frames = 0;
    void Quality::onUpdate() {
        time += Engine::getDeltatime();
        frames++;
        if (time < 2) return;

        Scene* scene = getScene();
        if (frames / time < 50 && scene->getFixedResolutionScale() > 0.5f) {
            scene->setFixedResolutionScale(std::max(scene->getFixedResolutionScale() - 0.1f, 0.5f));
        }
        time = frames = 0;
    }
    ```

### Changing resolution at runtime

Scale, width, height, and filter can be changed at any time — the internal buffer is resized
on the next frame with no interruption. The scale is all that a resolution option in a
settings menu needs.

Toggling `fixedResolutionEnabled` at runtime also works, but is heavier than a size
change: the engine rebuilds render pipelines for the scene's objects, which can cause
a brief hitch. Prefer leaving it enabled, with a scale of 1 for the full resolution.

### Integer scale

With a nearest upscale, a 320×180 image on a 1366×768 window gets art pixels four and
five screen pixels wide, and the difference shows as a ripple whenever the camera
scrolls. **Integer Scale** only upscales by whole numbers, and the
[scaling mode](#scaling-modes) keeps deciding what happens to the rest of the window:

| Scaling mode | Scale | Rendered size | On screen |
| --- | --- | --- | --- |
| `LETTERBOX`, `STRETCH`, `NATIVE` | The largest that fits both sides | Width × Height | Centered, bars in the background color |
| `FITWIDTH` | The largest whose width fits | Width × as many whole rows as fit the window | The height is filled, short of less than one scaled pixel; bars left and right |
| `FITHEIGHT` | The largest whose height fits | As many whole columns as fit the window × Height | The width is filled, short of less than one scaled pixel; bars above and below |
| `EXPAND` | The largest that fits both sides | As many whole columns and rows as fit the window | The window is filled, short of less than one scaled pixel on each side |
| `CROP` | The smallest that covers the window | Width × Height | No bars; the edges are cropped evenly |

A 320×180 game in a 1440×900 window shows at 4× as 1280×720 with `LETTERBOX`; with
`FITWIDTH` it renders 320×225 and shows at 1280×900, 45 more rows of the scene; with
`FITHEIGHT` it renders 288×180 at 5× and fills the window; with `EXPAND` it renders
360×225 at 4× and fills it too; with `CROP` it shows at 5× with 80 pixels cut from each
side. In the fit modes and `EXPAND` the rendered size follows the window, so it is no
longer exactly the one typed in. With `EXPAND` the canvas can then grow on both sides, so a
pixel of the art keeps its size in it: a 1280×720 canvas becomes 1440×900 in that window.

The view rect becomes that image, so input and the scenes layered on top stay aligned
with it, and a canvas that follows the window follows the image instead, keeping pixels
square. With the other modes, keep the canvas at the fixed resolution's aspect ratio. A
window too small for one whole multiple keeps the regular fit (`CROP` stays at 1× and
crops instead), and so does a main camera that renders to a texture.

### Smooth scroll

A camera [snapped to pixels](#pixel-snapping) at 320×180 shown at 6× moves in steps of
six screen pixels, which shows when it follows a player smoothly. With **Smooth Scroll**
the main camera renders snapped, with one more pixel on each side, and the upscale
shifts the image back by what the snapping took away, in whole screen pixels. The art
keeps its grid while the view moves as smoothly as the screen allows. It needs a 2D
(orthographic or UI) main camera, and snaps that camera even when its **View** snap is
off. Post-process passes run on the larger image before the shift, so an effect fixed to
the screen, such as scanlines, moves with it by up to half a pixel.

!!! tip "Pixel-art checklist"
    - Fixed resolution at your sprite-native size (e.g. 320×180) with **Nearest**
      filter and **Integer Scale**.
    - Canvas size an integer multiple of it with the same aspect ratio (e.g.
      1280×720).
    - `LETTERBOX` scaling so the framing is identical on every display.
    - **View** and **Transforms** in the camera's **Pixel Snap** group, see
      [Pixel snapping](#pixel-snapping), and **Smooth Scroll** if the camera follows
      the player smoothly.
    - HUD and text in a separate UI scene layered on top for full-resolution
      crispness — or inside the fixed-resolution scene if you want the UI pixelated
      too.

## Pixel snapping

Pixel art looks right when every art pixel lands on a whole pixel of the image. Objects
move by fractions, though: a character walking 30 pixels per second moves half a pixel a
frame at 60 fps. The result is texels that crawl, objects that wobble a pixel against
each other, and seams between tiles. A camera can draw on whole pixels of its target
while every position keeps its fraction, so movement, physics and scripts stay exact. The
camera's **Pixel Snap** group in the Properties panel has three switches:

| Pixel Snap | What it rounds | What it fixes |
| --- | --- | --- |
| **View** (`snapToPixel`) | The camera's view | The world scrolls in whole pixels, so its texels never crawl. |
| **Transforms** (`snapTransformsToPixel`) | Each entity's position, on a grid fixed in the world | Objects stop wobbling against each other and the background. A child keeps a whole number of pixels from its parent, and a centered sprite of odd size stays sharp. |
| **Vertices** (`snapVerticesToPixel`) | Every vertex, in the vertex shader | Seams between tiles, and soft edges on rotated or scaled sprites. Objects moving together can still end up a pixel apart. |

The pixel is the one of what the camera draws into: the fixed-resolution buffer when it
is on, the view otherwise, or the camera's own texture when it renders to one. View and
Transforms work with 2D (orthographic and UI) cameras. Vertices works with any camera: on
a perspective one it gives the wobbly look of early 3D consoles, with the small cracks
where mesh edges meet that came with it.

For pixel art, turn on **View** and **Transforms**, and add **Vertices** for tiles or
sprites that sit on fractions of a pixel. The instances of an instanced mesh and the
particles of an emitter move with their entity, so only Vertices reaches them one by
one. The editor's own view of a scene is not snapped; Play and a camera's preview show
the camera's settings.

=== "Lua"

    ```lua
    camera.snapToPixel = true
    camera.snapTransformsToPixel = true
    ```

=== "C++"

    ```cpp
    camera.setSnapToPixel(true);
    camera.setSnapTransformsToPixel(true);
    ```

## Common setups

| Goal | Canvas + scaling | Fixed resolution |
| --- | --- | --- |
| Standard 2D/3D game, sharp at any size | Design-size canvas, `FITWIDTH`/`LETTERBOX` | Off |
| Phones, tablets and desktop without bars or cuts | Design-size canvas, `EXPAND` | Off |
| Pixel-art / retro | Canvas multiple of the art size, `LETTERBOX` | On, art-native size, Nearest, Integer Scale, with [pixel snapping](#pixel-snapping) |
| GPU-bound game on weak hardware | Design-size canvas, any mode | On, reduced size (e.g. 70% of 1080p), Linear |
| Identical framing on all devices | `LETTERBOX` | Optional |
| Tools / UI applications | `NATIVE` | Off |

## Next steps

- [User Interface](user-interface.md) — anchors and layout inside the canvas.
- [2D Graphics](2d-graphics.md) — cameras and coordinates for 2D scenes.
- [Rendering Pipeline](rendering-pipeline.md) — render-to-texture and screen-space
  effects.
- [Scene reference](../reference/classes/scene.md) — the full fixed-resolution API.
- [Engine reference](../reference/classes/engine.md) — canvas size, scaling mode, and
  events.
