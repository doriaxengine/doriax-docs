---
description: Tilemap API reference (C++ and Lua).
---

# Tilemap

**Inherits:** [Mesh](mesh.md)  
**C++ type:** `Tilemap`

## Description

Renders a 2D tile grid as batched geometry. `Tilemap` works with two concepts:

* **Rect** — a named sub-region of a texture atlas (the source rectangle of a tile graphic).
* **Tile** — an instance placed in the world, referencing a `Rect` and specifying its position and size.

This two-level design lets you define each atlas frame once and place it any number of times with no additional GPU cost. All tiles sharing the same texture atlas are batched together, and larger maps are additionally split into spatial chunks that are [frustum-culled](../../manual/rendering-pipeline.md#high-level-render-flow) individually, so tiles outside the camera view are never submitted.

A single tilemap can render at most **16 383** tiles — the index buffer is 16-bit and each tile is a four-vertex quad. Tiles beyond that limit are dropped with an error in the log; split larger worlds across several tilemaps or scenes.

### Properties

| Type | Name | Default | Langs |
| --- | --- | --- | --- |
| float | [textureScaleFactor](#texturescalefactor) | `0.0` | C++ \| Lua |
| unsigned int | [reserveTiles](#reservetiles) | `10` | C++ \| Lua |

### Methods

| Type | Name | Langs |
| --- | --- | --- |
| bool | [createTilemap](#createtilemap) | C++ |
| int | [findRectByString](#findrectbystring-findtilebystring) | C++ \| Lua |
| int | [findTileByString](#findrectbystring-findtilebystring) | C++ \| Lua |
| void | [addRect](#addrect) | C++ \| Lua |
| void | [removeRect](#removerect) | C++ \| Lua |
| void | [clearRects](#clearrects) | C++ \| Lua |
| [TileRectData](tilerectdata.md) | [getRect](#getrect) | C++ \| Lua |
| void | [setRectAnimation](#setrectanimation) | C++ \| Lua |
| void | [removeRectAnimation](#removerectanimation) | C++ \| Lua |
| void | [addTile](#addtile) | C++ \| Lua |
| void | [removeTile](#removetile) | C++ \| Lua |
| void | [clearTiles](#cleartiles) | C++ \| Lua |
| [TileData](tiledata.md) | [getTile](#gettile) | C++ \| Lua |
| void | [setTileFlip](#settileflip) | C++ \| Lua |
| unsigned int | [getWidth](#getwidth-getheight) | C++ \| Lua |
| unsigned int | [getHeight](#getwidth-getheight) | C++ \| Lua |
| void | [clearAll](#clearall) | C++ \| Lua |
| [TilemapComponent](tilemapcomponent.md) | `getTilemapComponent` | Lua |

## Property details

### textureScaleFactor

* *Setter*: void **setTextureScaleFactor**(float textureScaleFactor)
* *Getter*: float **getTextureScaleFactor**() const

Insets each tile's UV rectangle by this many texels on every side, `0.0` by default. A small value such as `0.5` keeps bilinear filtering from bleeding neighbouring tiles of the atlas into the edges of a tile. It is only exact while the texture keeps its size: the `RESIZE` [texture strategy](engine.md#texturestrategy_1) blurs the bleed further into the tiles.

---

### reserveTiles

* *Setter*: void **setReserveTiles**(unsigned int reserveTiles)
* *Getter*: unsigned int **getReserveTiles**() const

Pre-allocates GPU buffer space for this many tiles. If you know the maximum tile count
in advance, set this before the tilemap is first built to avoid mid-game reallocations.
Changing it later rebuilds the tilemap.

---

## Method details

### createTilemap

* bool **createTilemap**()

Explicitly builds or rebuilds the tilemap's geometry and GPU buffers. Configure the
texture, rects, and tiles first, then call this method if C++ code needs the geometry
immediately. It is **not bound to Lua**; the mesh system builds and rebuilds tilemaps
automatically during rendering. Adding, removing, or clearing rects and tiles, flipping a tile,
animating a rect, and setting `textureScaleFactor` or `reserveTiles` mark the tilemap to be
rebuilt on the next frame. A texture of another size also rebuilds it, because rects can be
in pixels.

=== "C++"
    ```cpp
    Tilemap map(&scene);
    map.setTexture("tiles.png");
    map.addRect("grass", 0, 0, 32, 32);
    map.addTile("grass", Vector2(64, 64), 32, 32);
    map.createTilemap();
    ```

=== "Lua"
    ```lua
    local map = Tilemap(scene)
    map:setTexture("tiles.png")
    map:addRect("grass", 0, 0, 32, 32)
    map:addTile("grass", Vector2(64, 64), 32, 32)
    ```

---

### findRectByString / findTileByString

* int **findRectByString**(const std::string& name)
* int **findTileByString**(const std::string& name)

Look up the integer ID of a rect or tile by name. Returns `-1` if not found.

---

### addRect

Several overloads are available:

* void **addRect**(int id, const std::string& name, const std::string& texture, [TextureFilter](texture.md#texturefilter) texFilter, [Rect](rect.md) rect)
* void **addRect**(int id, const std::string& name, const std::string& texture, [Rect](rect.md) rect)
* void **addRect**(int id, const std::string& name, [Rect](rect.md) rect)
* void **addRect**(const std::string& name, float x, float y, float width, float height)
* void **addRect**(float x, float y, float width, float height)
* void **addRect**([Rect](rect.md) rect)

Defines a named atlas frame. The `texture` path specifies which file to sample from; when omitted, the rect uses the texture set with [setTexture](mesh.md#settexture), or the first one added with a path. A tilemap created from code draws nothing until it has a texture. `rect` is the region (x, y, width, height) within the atlas, in pixels or as fractions from 0 to 1.

Each texture takes one submesh, and an exported project holds at least 4 per mesh, see [`MAX_SUBMESHES`](../build-options.md#engine-capacity-macros).

The `id` parameter is an explicit integer key; use the simpler overloads when you don't need manual IDs.

=== "C++"
    ```cpp
    map.addRect(0, "water",  "tiles.png", Rect(0,  0,  32, 32));
    map.addRect(1, "ground", "tiles.png", Rect(32, 0,  32, 32));
    map.addRect(2, "wall",   "tiles.png", Rect(64, 0,  32, 32));
    ```

=== "Lua"
    ```lua
    map:addRect(0, "water",  "tiles.png", Rect(0,  0,  32, 32))
    map:addRect(1, "ground", "tiles.png", Rect(32, 0,  32, 32))
    map:addRect(2, "wall",   "tiles.png", Rect(64, 0,  32, 32))
    ```

---

### removeRect

* void **removeRect**(int id)
* void **removeRect**(const std::string& name)

Removes an atlas-frame definition. Tiles that used the removed rect stop drawing. Rects with
higher IDs move down by one, and the tiles and animations that used them follow, so they keep
their image. The rect's animation goes with it, and so do the frames that showed it.

---

### clearRects

* void **clearRects**()

Removes all rect definitions and their animations. Tiles keep their rect IDs, so they stop
drawing until rects with those IDs are added again.

---

### getRect

* [TileRectData](tilerectdata.md)& **getRect**(int id)
* [TileRectData](tilerectdata.md)& **getRect**(const std::string& name)

Returns a reference to the [TileRectData](tilerectdata.md) struct for the given rect. Editing
the struct in place does not rebuild the tilemap. To change a frame at runtime, call
[addRect](#addrect) again with the same ID.

---

### setRectAnimation

* void **setRectAnimation**(int rectId, const std::vector<int>& frames, const std::vector<int>& framesTime)
* void **setRectAnimation**(int rectId, int startFrame, int endFrame, int interval)

Animates a rect: every tile that uses it shows the rects in `frames`, one after the other, in
a loop. Times are in milliseconds, and `framesTime` repeats when it is shorter than `frames`.
The second form shows the rects from `startFrame` to `endFrame`, each for `interval`.

The frames must be rects of the same texture as the animated one; a frame of another texture
logs a warning and shows the rect itself. All tiles of a rect change together, with the clock
that moves water and wind, so there is nothing to start or stop.

Each frame change rebuilds the tilemap, so in a map of many thousands of tiles, put the
animated ones in a tilemap of their own.

An exported project holds at least 64 frames per tilemap, see
[`MAX_TILEMAP_FRAMES`](../build-options.md#engine-capacity-macros).

=== "C++"
    ```cpp
    // rects 8 to 11 are the water frames
    map.setRectAnimation(8, 8, 11, 150);

    // a torch that holds its first frame longer
    map.setRectAnimation(20, {20, 21, 22}, {400, 100, 100});
    ```

=== "Lua"
    ```lua
    -- rects 8 to 11 are the water frames
    map:setRectAnimation(8, 8, 11, 150)

    -- a torch that holds its first frame longer
    map:setRectAnimation(20, {20, 21, 22}, {400, 100, 100})
    ```

---

### removeRectAnimation

* void **removeRectAnimation**(int rectId)

Removes the animation of a rect, whose tiles show the rect itself again.

---

### addTile

Several overloads are available:

* void **addTile**(int id, const std::string& name, int rectId, Vector2 position, float width, float height)
* void **addTile**(const std::string& name, int rectId, Vector2 position, float width, float height)
* void **addTile**(int rectId, Vector2 position, float width, float height)
* void **addTile**(const std::string& name, const std::string& rectString, Vector2 position, float width, float height)
* void **addTile**(const std::string& rectString, Vector2 position, float width, float height)

Places a tile in the tilemap's local space. `rectId` (or `rectString`) identifies which atlas frame to use; `position` is the tile's corner with the lowest X and Y, and negative coordinates are clamped to 0; `width` and `height` are the tile's display dimensions.

Y points up under an orthographic camera and down under a [UI camera](camera.md#cameratype), so the first row of tiles is at the bottom with one and at the top with the other.

=== "C++"
    ```cpp
    // Build a simple 3x3 ground patch
    for (int x = 0; x < 3; x++) {
        for (int y = 0; y < 3; y++) {
            map.addTile("ground", Vector2(x * 32.0f, y * 32.0f), 32.0f, 32.0f);
        }
    }
    ```

=== "Lua"
    ```lua
    for x = 0, 2 do
        for y = 0, 2 do
            map:addTile("ground", Vector2(x * 32, y * 32), 32, 32)
        end
    end
    ```

---

### removeTile

* void **removeTile**(int id)
* void **removeTile**(const std::string& name)

Removes a specific tile instance.

---

### clearTiles

* void **clearTiles**()

Removes all tile instances. The rect definitions are preserved.

---

### getTile

* [TileData](tiledata.md)& **getTile**(int id)
* [TileData](tiledata.md)& **getTile**(const std::string& name)

Returns a reference to the [TileData](tiledata.md) struct for the given tile. Editing the
struct in place does not rebuild the tilemap. To move, resize, or remap a tile at runtime,
call [addTile](#addtile) again with the same ID, which also removes its flips.

---

### setTileFlip

* void **setTileFlip**(int id, bool flipH, bool flipV, bool flipD)

Mirrors the image of a tile horizontally, vertically, and diagonally. The diagonal flip swaps
rows and columns and comes first, as in Tiled, so the three flags of a Tiled map can be passed
as they are. Together they also turn the tile:

| Turn | flipH | flipV | flipD |
| --- | --- | --- | --- |
| 90° clockwise | `true` | `false` | `true` |
| 180° | `true` | `true` | `false` |
| 270° clockwise | `false` | `true` | `true` |

The tile keeps its width and height, so swap them yourself for a turned tile that isn't square.

=== "C++"
    ```cpp
    // the flags are in the top bits of a Tiled tile ID
    map.addTile(id, "", rectId, Vector2(x, y), 32, 32);
    map.setTileFlip(id, gid & 0x80000000, gid & 0x40000000, gid & 0x20000000);
    ```

=== "Lua"
    ```lua
    -- the flags are in the top bits of a Tiled tile ID
    map:addTile(id, "", rectId, Vector2(x, y), 32, 32)
    map:setTileFlip(id, gid & 0x80000000 ~= 0, gid & 0x40000000 ~= 0, gid & 0x20000000 ~= 0)
    ```

---

### getWidth / getHeight

* unsigned int **getWidth**()
* unsigned int **getHeight**()

Returns the overall pixel dimensions of the tilemap bounding box (the extent covered by all placed tiles).

---

### clearAll

* void **clearAll**()

Removes all tiles and all rect definitions in one call.
