---
description: Heightmap terrain in Doriax — LOD clipmap rendering, PBR detail layers, foliage scattering, sculpting and painting in the editor, and the runtime Terrain API.
---

# Terrain

Doriax renders large outdoor landscapes with a heightmap-based `Terrain` object. The
terrain is a continuous-LOD quadtree, so the polygon count on screen stays roughly
constant regardless of terrain size, with detail concentrated near the camera.

![A cove terrain with grass, soil and rock layers, foliage, and the sea](../assets/screenshots/editor-cove.png)

## Terrain anatomy

| Input | Purpose |
| --- | --- |
| **Heightmap** | Grayscale or red channel values that set the grid elevation from 0 to `maxHeight` |
| **Base texture** | The ground texture tiled across the whole terrain |
| **Blend maps** | Three RGB masks in classic mode or one weight map in index mode |
| **Detail layers** | Up to nine classic layers or a library of 64 indexed materials |
| **Material map** | In index mode, each RGB texel selects up to three materials for a tile |
| **Foliage layers** | Meshes scattered over the surface from painted density maps |

The heightmap and the blend maps are stretched once over the whole terrain, so they are
sampled with clamp-to-edge wrapping: the outer row and column of texels define the border
of the terrain instead of blending with the opposite edge. Only the base and detail
textures tile.

## Heightmap precision

For smooth slopes, export a **16-bit PNG** from the original elevation data.
Doriax reads the grayscale value or the red channel of an RGB or RGBA image at
full precision. You can use the same file as a colour texture elsewhere.

An 8-bit heightmap has 256 possible elevations. With `maxHeight` set to 255 metres,
adjacent values are one metre apart. A 16-bit heightmap reduces that interval to
about 4 millimetres. Saving an 8-bit image as 16-bit cannot recover missing detail.

If slopes look like stair steps, check the source image's bit depth. Setting
**Levels** to 1 disables subdivision and can hide the steps by drawing a coarser
mesh. [LOD tuning](#lod-tuning) controls how densely the mesh samples the heightmap.

## Detail layers

In classic mode (the default), detail layers are numbered from 1 and grouped in threes: layers 1–3 are weighted by the
RGB channels of the first blend map, 4–6 by the second, 7–9 by the third. Whatever weight
the layers leave unclaimed goes to the base texture, so an unpainted terrain shows the
base alone.

Every map of every layer is uploaded as a slice of one texture array, so all detail maps
share a single sampler no matter how many layers and maps it uses. Sources are converted
to RGBA and resized to a common size, capped at 2048 px — keep source maps at 1024 or
below on a heavily layered terrain, or the array grows quickly.

Three things shape how the layers meet on screen:

- **Height blending.** A classic color layer's alpha is read as *layer height*, not opacity.
  Where two layers overlap, the taller one takes the contact zone — gravel settles between
  cobbles instead of cross-fading into them. Fully opaque textures have no height and blend
  on their blend-map weight alone. The base texture has no height map and counts as full
  height, so a low layer painted at less than full strength gives way to it. Lower **Base
  Blend Height** to about the height of the layers, such as 0.5 for maps around mid-gray,
  and they hold their ground.
- **Triplanar projection on slopes.** A flat top-down projection stretches over a cliff, so
  as the surface turns vertical the layers fade into side projections taken along X and Z.
- **Distance tile break.** Past a few tiles of distance a second, coarser tiling rate fades
  in and mixes with the first, breaking up the repeating pattern of tiled ground.

Terrain maps are tiled many times and seen at low angles, so a map left at the default
**Linear** filter is sampled as **Linear Mipmap Anisotropic**: mipmaps stop the grain of
distant ground, and anisotropic sampling keeps it from blurring. This covers the layers,
which share the filter of the first layer's color texture, and the maps of the terrain's
own material. The sample count is the project's
[Anisotropic Filtering](../editor/project-settings.md#canvas) setting; pick another mipmap
filter or **Nearest** on a texture to opt out.

## Material index mode

Use **Index mode** when different parts of the landscape need different sets of
materials. A beach and a mountain can draw from the same 64 entries while each tile
uses up to three. Classic mode remains useful when more than three layers overlap
in one area. Existing scenes start in classic mode.

- Each texel in the **material map** defines one tile. Its RGB bytes are zero-based
  material IDs from 0 to 63. Save the IDs losslessly, for example as an 8-bit PNG.
- **Blend map 0** becomes the weight map. Its RGB values control the corresponding
  slots in the tile. Black shows the base. The other two blend maps are ignored.
- For example, IDs `(0, 12, 35)` with weights `(128, 64, 0)` show about half
  material 0, a quarter material 12 and a quarter base before height blending.
  The editor labels those materials 1, 13 and 36.
- Both maps cover the full terrain. Rectangular grids work. Use at least one weight
  texel per tile on each axis. A 128 × 64 material map with a 512 × 256 weight map
  gives each tile a 4 × 4 patch of weights. The shader blends neighboring tiles
  after looking up their IDs, so IDs themselves never interpolate.

Indexed colors are decoded from sRGB and tinted even with PBR off. Their alpha
doesn't affect blending. Enable PBR and assign a height map for height blending.

**Memory and performance.** Each material adds a color slice, plus a slice for a
normal map and one for packed surface maps when present. At 1024 × 1024, each
RGBA8 slice takes 4 MiB before mipmaps. A 64-color library therefore takes
256 MiB at that size. Material factors add 4 KiB per terrain. Index mode
draws with its own shader variant, so terrains in classic mode don't pay for
it. Each fragment blends the slots of four neighboring tiles and reads a
material they share only once. The cost rises where neighboring tiles use
different IDs, because more slices are read. Keep the same IDs across a region,
use smaller source textures and profile on the target device.

See [painting indexed materials](../editor/terrain-editor.md#painting-indexed-materials)
and the [C++ and Lua API](../reference/classes/terrain.md#setmaterialindexmode-ismaterialindexmode).

## PBR layers

A layer starts as a **color layer**: it blends its texture over the base and leaves every
other surface property to the terrain material. Turning on **PBR** gives that layer its
own surface instead.

![Terrain layers marked PBR in the Terrain Editor](../assets/screenshots/terrain-texture-paint.png)

| Map | Read from | Without it |
| --- | --- | --- |
| **Color** | RGB, decoded from sRGB and multiplied by the layer tint | White |
| **Normal** | Tangent-space RGB, projected with the layer | The terrain's own surface |
| **Roughness** | Green, or the only channel of a grayscale map | The roughness factor alone |
| **Metallic** | Blue, same fallback | The metallic factor alone |
| **Occlusion** | Red | Unoccluded |
| **Height** | Any channel; only biases blending, never geometry | The layer blends flat |

Each map has a factor beside it, so a layer can be authored with factors alone and no
maps at all. A packed ORM texture works by assigning the same file to Occlusion,
Roughness and Metallic; separate grayscale files work just as well.

Every layer, PBR or not, also has a **UV scale and offset** that multiplies the shared
detail tiling, so one layer can tile finer than its neighbours.

!!! note "Color layers are left exactly as they were"
    A terrain with only plain color layers and default tiling renders through the same
    shader it always did — no added cost. The wider path switches on as soon as one layer
    turns on PBR or takes a custom tiling, or the base a blend height below 1. In a mixed
    terrain, color layers keep blending their texture raw (and their alpha as height)
    rather than being re-interpreted, so adding a PBR layer never changes how the existing
    ones look.

Painted layers are written to the G-buffer as well, so screen-space reflections see the
same normal, roughness, metallic and occlusion the lit surface shades with.

## Shader files

A mesh [shader file](shader-files.md) in the terrain's **Material** changes how the terrain
is drawn. `getSurface` runs after the painted layers and starts from what they give, so it can
add to them, like snow on the flat ground above a height:

```glsl
#pragma shader mesh
#pragma stage fragment

void getSurface(FragmentContext context, inout Surface surface){
    float snow = smoothstep(80.0, 120.0, context.worldPosition.y) * smoothstep(0.6, 0.8, context.normal.y);
    surface.baseColor = mix(surface.baseColor, vec3(0.9), snow);
    surface.roughness = mix(surface.roughness, 0.8, snow);
}
```

The grid stores no UVs, so `uv1` and `uv2` stay 0: map textures by `worldPosition`. A
`getVertexOffset` moves only what is drawn; collisions, height queries and foliage keep the
heightmap. The scene's default mesh shader leaves terrains out.

## Foliage

A terrain can carry foliage layers: a mesh, a painted density map, and the rules for
scattering it. Instances are not stored in the scene — they are resolved from the density
map at runtime, in fixed cells batched into per-chunk instanced entities around the
camera, and re-resolved when the camera moves. Each layer filters by ground slope and
height, jitters scale and yaw, can lean instances along the surface normal, and has its
own draw distance, with instances scaling in over the last quarter of it instead of
popping. A **min draw distance** skips the instances nearer than it, so a copy of a layer
with a simpler mesh can take over where the detailed one ends. **Cast shadows** (default on) puts those instances into the shadow cascades;
turn it off on grass-scale scatter so the foliage still draws in the colour pass but
skips the extra shadow geometry. **Wind sway** bends the instances toward the scene
[wind](rendering-pipeline.md#wind), the tips by that much in 10 m/s, the base still.
**Shader** gives the instances a mesh [shader file](shader-files.md) of their own, for
grass that parts round a character or is lit from above; the layer passes its wind sway to
the file's `windSway` and `windSwayHeight` parameters. The values of the file's other
parameters, except textures, are below the rows of the layer, so two layers can share a file
with different colors. The offsets of a layer's own shader are not clamped. **Detail bias**
scales how far the instances keep the detail of their mesh, when the scene has [detail
levels](rendering-pipeline.md#mesh-detail-lod) on.

**Collision radius** makes the instances solid, for tree trunks and boulders. Each one gets
a capsule of that radius, from its foot up to **Collision height**, or a sphere at the foot
when the height is 0. Both are in the size of the model, so the random scale of the instance
applies. Leave grass at 0, the default, and give a far copy of a layer no radius either:
the solid instances belong to the [collision of the terrain](#terrain-collision) and do not
depend on the draw distances. The physics steps and the rays look only at the capsules near
them, so they stay fast with many, but the terrain makes them all when it loads, at every
Play too. A release build on a Core i7-12700T took about half a second and 150 MB for a
million. The Terrain Editor shows how many a layer can have.

A ray or a contact names the terrain, not the trunk. Give the point it touched to
[`findFoliage`](../reference/classes/terrain.md#findfoliage), which tells the layer, a number
of the instance that is the same in every run, and where it stands. It goes by the distance, so
the ground right beside a trunk, up to `0.05`, gives the trunk too:

=== "Lua"

    ```lua
    local hit = ray:intersects(scene, RayFilter.BODY_3D)
    if hit.hit and hit.body == terrain.entity then
        local tree = terrain:findFoliage(hit.point)
        if tree.layer >= 0 then -- a trunk, or the ground touching it
            shake(tree.index, tree.position)
        end
    end
    ```

=== "C++"

    ```cpp
    RayReturn hit = ray.intersects(&scene, RayFilter::BODY_3D);
    if (hit && hit.body == terrain.getEntity()) {
        FoliageInstance tree = terrain.findFoliage(hit.point);
        if (tree.layer >= 0) { // a trunk, or the ground touching it
            shake(tree.index, tree.position);
        }
    }
    ```

Foliage entities belong to the engine, not to the authored scene: they are not listed in
the editor's Structure panel and clicking one selects its terrain.

For props that need to be real entities — scripts, animation, a collision shape of their
own, or just a hand-placed look — use the Terrain Editor's object placement brush instead,
which parents ordinary models or bundles to the terrain.

## Editing terrain in the editor

Select an entity with a Terrain component and click **Open Terrain Editor** in the
Properties window. The window paints every map the terrain uses:

| Section | Tools |
| --- | --- |
| **Sculpt** | Raise, Lower, Smooth, Flatten, Sharpen, Noise, Terrace, Stamp, Erode, Ramp |
| **Texture Paint** | Paint the base or any detail layer into the blend maps, optionally masked by slope and height |
| **Foliage** | Add layers and paint their density maps |
| **Objects** | Scatter models or bundles as children of the terrain, instanced or as individual entities |

Brushes have configurable size, strength, shape (circle/square), falloff, and an optional
grayscale mask. See [Terrain Editor](../editor/terrain-editor.md) for the full window
reference.

## Creating terrain in code

=== "Lua"

    ```lua
    terrain = Terrain(scene)
    terrain:setHeightMap("terrain/heightmap.png")
    terrain:setTexture("terrain/grass_base.png")

    -- Layers 0-2 are weighted by the RGB channels of blend map 0
    terrain:setBlendMap("terrain/blendmap.png")
    terrain:setTextureLayer(0, "terrain/rock.png")
    terrain:setTextureLayer(1, "terrain/grass_detail.png")
    terrain:setTextureLayer(2, "terrain/path.png")

    -- Layers 3-5 need a second blend map
    terrain:setBlendMapIndex(1, "terrain/blendmap1.png")
    terrain:setTextureLayer(3, "terrain/snow.png")

    -- A layer with its own PBR surface
    local mud = TerrainSurfaceLayer()
    mud.pbr = true
    mud.colorTexture = Texture("terrain/mud_color.png")
    mud.normalTexture = Texture("terrain/mud_normal.png")
    mud.roughnessFactor = 0.3
    mud.uvScale = Vector2(2, 2)
    terrain:setSurfaceLayer(4, mud)

    -- Dimensions and LOD are properties in Lua
    terrain.size = 2000          -- world units per side
    terrain.maxHeight = 80       -- world height of a white heightmap pixel
    terrain.resolution = 32      -- grid segments per LOD node (multiple of 4)
    ```

=== "C++"

    ```cpp
    Terrain terrain(&scene);
    terrain.setHeightMap("terrain/heightmap.png");
    terrain.setTexture("terrain/grass_base.png");

    // Layers 0-2 are weighted by the RGB channels of blend map 0
    terrain.setBlendMap("terrain/blendmap.png");
    terrain.setTextureLayer(0, "terrain/rock.png");
    terrain.setTextureLayer(1, "terrain/grass_detail.png");
    terrain.setTextureLayer(2, "terrain/path.png");

    // Layers 3-5 need a second blend map
    terrain.setBlendMap(1, "terrain/blendmap1.png");
    terrain.setTextureLayer(3, "terrain/snow.png");

    // A layer with its own PBR surface
    TerrainSurfaceLayer mud;
    mud.pbr = true;
    mud.colorTexture = Texture("terrain/mud_color.png");
    mud.normalTexture = Texture("terrain/mud_normal.png");
    mud.roughnessFactor = 0.3f;
    mud.uvScale = Vector2(2, 2);
    terrain.setSurfaceLayer(4, mud);

    terrain.setSize(2000.0f);
    terrain.setMaxHeight(80.0f);
    terrain.setResolution(32);
    ```

`Terrain` derives from `Mesh`, so material, shadow, and texture APIs from
[`Mesh`](../reference/classes/mesh.md) apply as well — `setTexture` sets the base ground
texture through the material.

`setTextureLayer` sets only a layer's color, so it still does what it always did and
leaves the rest of a PBR layer's surface alone. `setTextureDetailRed` / `Green` / `Blue`
are layers 0, 1 and 2 under the names they had when a terrain had a single blend map.
`setLayerFromMaterial` fills a layer from a [Material](../reference/classes/material.md)
in one call. Foliage layers have no runtime setters — they are authored in the editor and
read back from the component. `setFoliageDistanceScale` scales the draw distances of all of
them at once, for a quality setting.

[`getHeight(x, z)`](../reference/classes/terrain.md#getheight-getnormal) and `getNormal(x, z)`
tell where the ground is and which way it slopes, to place things on it from a script.

## LOD tuning

The terrain is a quadtree: `rootGridSize` × `rootGridSize` root nodes cover the whole
terrain, and each node subdivides into four until `levels` is reached. Every node is
drawn with the same grid of `resolution` × `resolution` segments, so a deeper node covers
less ground with the same number of triangles — that is where the added detail comes
from.

| Property | Controls |
| --- | --- |
| `resolution` | Grid segments per side of every node — higher = denser geometry everywhere |
| `rootGridSize` | Root nodes per side of the terrain — the coarsest node is `size / rootGridSize` |
| `levels` | Quadtree depth — each level halves the node size, so the leaf node is `size / (rootGridSize × 2^(levels-1))` |
| `textureBaseTiles` | How many times the base texture repeats across the terrain |
| `textureDetailTiles` | Repeat count for the detail textures |
| `baseBlendHeight` | What the base counts as where layers [blend by height](#detail-layers), from 0 to 1 (the default) |

Start with the defaults; raise `levels` when the ground near the camera looks too coarse,
and `resolution` when it still does at the highest level. Both are paid for in nodes and
triangles: the quadtree materializes `rootGridSize² × (4^levels - 1) / 3` nodes, so
`levels` grows the node count exponentially and the engine refuses to build a terrain
past its node budget of two million nodes (it logs an error asking for a lower
**Levels** or **Root Grid Size**). `rootGridSize` also goes no higher than 4. Properties
keeps **Root Grid Size** between 1 and 4 and **Levels** between 1 and 9, which always
fit.

!!! note "Resolution is rounded to a multiple of 4"
    Nodes stitch to their coarser neighbours by morphing only their odd vertices, and the
    internal half-resolution grid (`resolution / 2`) has to keep the same parity. The
    engine rounds `resolution` to the nearest multiple of 4 (minimum 4), writes the
    rounded value back to the component, and logs a warning. Set it in steps of 4 — the
    editor's **Resolution** field already drags that way — or the value you typed will
    not be the value you get.

### LOD ranges

With **Auto Ranges** enabled, the first transition distance is the larger of
two leaf node widths and 64 grid segments. Each successive distance doubles.
The outermost range extends at least to the camera's far clip.

For a terrain of size 4096 with **Root Grid Size** 2 and **Levels** 6, each leaf
covers 64 world units. At **Resolution** 32, the first transition ends at 128
units. At **Resolution** 4, it ends at 1024 units. Keeping the finer patches
visible farther away reduces changes in the silhouette, at the cost of drawing
more patches. Increase **Resolution** if a peak still looks too coarse up close.

During the last 20% of each transition range, interior vertices blend vertically
toward the next coarser mesh. Extra vertices on patch borders converge on shared
corners of the coarser grid to keep the edges joined. At **Levels** 1 the root
grid stays fixed. Disable **Auto Ranges** to set the distances yourself.

## Terrain collision

For physics, add a `Body3D` with a **height field shape** to the terrain entity — see
[Physics](physics.md). Keep the visual resolution and collision resolution consistent so
objects rest on the visible surface.

**Samples Size** sets how many heights the collision takes across the terrain, and
**Bits Per Sample** how precisely it stores each one (8 by default, up to 16). Each block of
samples keeps its own height range, so 8 bits are fine on gentle ground; raise the bits for
steep or detailed terrain, at some memory cost.

[Foliage layers](#foliage) with a **Collision radius** are part of this same body, so
characters, rays, soft bodies and other bodies meet a trunk as they meet the ground, near
the camera or not, and a hit reports the terrain. The instances are placed when the body
loads. A script that changes a layer or the height map calls
[`load()`](../reference/classes/body3d.md#load) on the body to place them again.

## See also

- [Terrain Editor](../editor/terrain-editor.md) — sculpting, painting, foliage and object placement
- [Terrain](../reference/classes/terrain.md) — full API reference
- [3D Graphics](3d-graphics.md) — lighting, materials, sky, and fog
- [Physics](physics.md) — height field collision
