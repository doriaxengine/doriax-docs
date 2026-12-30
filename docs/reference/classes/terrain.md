---
description: Terrain API reference (C++ and Lua).
---

# Terrain

**Inherits:** [Mesh](mesh.md)  
**C++ type:** `Terrain`

## Description

Generates and renders a heightmap-based terrain mesh using a chunked LOD (Level of Detail) approach. Higher greyscale or red channel values produce higher elevations. In classic mode up to three blend maps control how up to nine detail layers are mixed over the base texture, three layers per blend map. [Material index mode](../../manual/terrain.md#material-index-mode) supports up to 64 materials, with three per tile. A layer blends its colour alone, or carries its own PBR surface — see [TerrainSurfaceLayer](#terrainsurfacelayer).

The terrain geometry is a CDLOD quadtree: `rootGridSize` × `rootGridSize` root nodes cover the terrain and each node subdivides into four until `levels` is reached. Every node is drawn with the same `resolution` × `resolution` grid and morphs into its coarser neighbour, which keeps the polycount roughly constant regardless of terrain size.

### Properties

| Type | Name | Default | Langs |
| --- | --- | --- | --- |
| float | [size](#size) | `200.0` | C++ \| Lua |
| float | [maxHeight](#maxheight) | `5.0` | C++ \| Lua |
| int | [resolution](#resolution) | `32` | C++ \| Lua |
| int | [textureBaseTiles](#texturebasetiles-texturedetailtiles) | `1` | C++ \| Lua |
| int | [textureDetailTiles](#texturebasetiles-texturedetailtiles) | `20` | C++ \| Lua |
| float | [baseBlendHeight](#baseblendheight) | `1.0` | C++ \| Lua |
| int | [rootGridSize](#rootgridsize) | `2` | C++ \| Lua |
| int | [levels](#levels) | `6` | C++ \| Lua |
| float | [foliageDistanceScale](#foliagedistancescale) | `1.0` | C++ \| Lua |

### Methods

| Type | Name | Langs |
| --- | --- | --- |
| bool | [createTerrain](#createterrain) | C++ |
| void | [setHeightMap](#setheightmap) | C++ \| Lua |
| void | [setBlendMap](#setblendmap) | C++ \| Lua |
| void | [setMaterialIndexMode](#setmaterialindexmode-ismaterialindexmode) | C++ \| Lua |
| bool | [isMaterialIndexMode](#setmaterialindexmode-ismaterialindexmode) | C++ \| Lua |
| void | [setMaterialMap](#setmaterialmap) | C++ \| Lua |
| unsigned int | [getNumMaterials](#getnummaterials) | C++ \| Lua |
| void | [setTextureLayer](#settexturelayer) | C++ \| Lua |
| void | [setSurfaceLayer](#setsurfacelayer-getsurfacelayer) | C++ \| Lua |
| TerrainSurfaceLayer | [getSurfaceLayer](#setsurfacelayer-getsurfacelayer) | C++ \| Lua |
| void | [setLayerFromMaterial](#setlayerfrommaterial) | C++ \| Lua |
| void | [removeSurfaceLayer](#removesurfacelayer) | C++ \| Lua |
| unsigned int | [getNumLayers](#getnumlayers) | C++ \| Lua |
| void | [setTextureDetailRed](#settexturedetailred-settexturedetailgreen-settexturedetailblue) | C++ \| Lua |
| void | [setTextureDetailGreen](#settexturedetailred-settexturedetailgreen-settexturedetailblue) | C++ \| Lua |
| void | [setTextureDetailBlue](#settexturedetailred-settexturedetailgreen-settexturedetailblue) | C++ \| Lua |
| float | [getHeight](#getheight-getnormal) | C++ \| Lua |
| Vector3 | [getNormal](#getheight-getnormal) | C++ \| Lua |
| FoliageInstance | [findFoliage](#findfoliage) | C++ \| Lua |
| [TerrainComponent](terraincomponent.md) | `getTerrainComponent` | Lua |

## Property details

### size

* *Setter*: void **setSize**(float size)
* *Getter*: float **getSize**() const

World-space width and depth of the terrain in units. The terrain is always square.

---

### maxHeight

* *Setter*: void **setMaxHeight**(float maxHeight)
* *Getter*: float **getMaxHeight**() const

The elevation in world units at the maximum heightmap value (255 for 8-bit or 65,535 for 16-bit).

---

### resolution

* *Setter*: void **setResolution**(int resolution)
* *Getter*: int **getResolution**() const

Number of grid segments per side of a single LOD node (not the heightmap size). Every node in the quadtree is drawn with this grid, so raising it densifies the geometry everywhere.

Rounded to the nearest multiple of 4 (minimum 4): nodes stitch to coarser neighbours by morphing only their odd vertices, and the internal half-resolution grid (`resolution / 2`) must keep the same parity. A value that is not a multiple of 4 is rewritten on the component and logs a warning, so read the property back if the exact value matters.

---

### textureBaseTiles / textureDetailTiles

* *Setter/Getter*: **setTextureBaseTiles** / **getTextureBaseTiles**, **setTextureDetailTiles** / **getTextureDetailTiles**

How many times the base and detail textures tile across the full terrain. Higher values produce smaller, more repetitive texture patterns; lower values stretch the texture.

---

### baseBlendHeight

* *Setter*: void **setBaseBlendHeight**(float baseBlendHeight)
* *Getter*: float **getBaseBlendHeight**() const

What the base texture counts as where the layers [blend by height](../../manual/terrain.md#detail-layers), from 0 to 1. At 1 a layer whose height map is lower gives way to the base where it is painted at less than full strength; lower the base to about the height of the layers for them to hold their ground.

---

### rootGridSize

* *Setter*: void **setRootGridSize**(int rootGridSize)
* *Getter*: int **getRootGridSize**() const

The number of root quadtree nodes per side of the terrain. The coarsest node covers `size / rootGridSize` world units, so larger values start the quadtree with smaller nodes. At most 4, and capped by the terrain node budget together with `levels`: a larger value leaves the terrain unbuilt and logs an error.

---

### levels

* *Setter*: void **setLevels**(int levels)
* *Getter*: int **getLevels**() const

Depth of the LOD quadtree. Each level halves the node size, so the leaf node covers `size / (rootGridSize * 2^(levels-1))` world units — more levels means finer geometry near the camera, not a longer view distance.

The quadtree materializes `rootGridSize^2 * (4^levels - 1) / 3` nodes, so the node count grows exponentially with `levels`; past the engine's budget of two million nodes, or above 20 levels, the terrain refuses to build and logs an error.

With [automatic ranges](../../manual/terrain.md#lod-ranges), the first transition distance is the leaf node width multiplied by `max(2, 64 / resolution)`. Each level doubles that distance. The last range reaches at least the camera's far clip. At `levels = 1` the root grid stays fixed.

---

### foliageDistanceScale

* *Setter*: void **setFoliageDistanceScale**(float scale)
* *Getter*: float **getFoliageDistanceScale**() const

Multiplies the draw distance and min distance of every foliage layer, for a quality setting: `0.5` draws foliage half as far, `1` as authored. Negative values clamp to `0`, which hides the foliage. It applies on the next frame, is not saved with the scene, and the editor's foliage preview ignores it.

---

## Method details

### createTerrain

* bool **createTerrain**()

Explicitly builds the terrain geometry and GPU buffers after its source properties have
been configured. This method is **C++ only** and is normally optional because the mesh
system builds and rebuilds terrain automatically.

=== "C++"
    ```cpp
    Terrain ground(&scene);
    ground.setHeightMap("terrain/heightmap.png");
    ground.setBlendMap("terrain/blendmap.png");
    ground.setTexture("terrain/grass.png");
    ground.setTextureLayer(0, "terrain/rock.png");
    ground.setTextureLayer(1, "terrain/sand.png");
    ground.setTextureLayer(2, "terrain/snow.png");
    ground.setSize(1000.0f);
    ground.setMaxHeight(80.0f);
    ground.createTerrain();
    ```

=== "Lua"
    ```lua
    local ground = Terrain(scene)
    ground:setHeightMap("terrain/heightmap.png")
    ground:setBlendMap("terrain/blendmap.png")
    ground:setTexture("terrain/grass.png")
    ground:setTextureLayer(0, "terrain/rock.png")
    ground:setTextureLayer(1, "terrain/sand.png")
    ground:setTextureLayer(2, "terrain/snow.png")
    ground.size = 1000
    ground.maxHeight = 80
    ```

---

### setHeightMap

* void **setHeightMap**(const std::string& path)
* void **setHeightMap**(Framebuffer* framebuffer)

Sets the terrain heightmap. For PNG files, Doriax maps the greyscale value or the red channel of RGB and RGBA images linearly from 0 to `maxHeight`. It preserves [16-bit precision](../../manual/terrain.md#heightmap-precision) and also accepts 8-bit files. The image is stretched once over the terrain and sampled clamp-to-edge, so its outer texels define the terrain border.

Each quadtree node keeps the min/max height of the heightmap texels under its footprint, and that range is the node's bounding box for frustum culling. A framebuffer heightmap has no CPU-side pixels, so its nodes get a flat (zero-height) box and CPU-side height queries such as terrain picking read as flat — the displacement still renders, but do not rely on culling or picking accuracy for procedurally generated heightmaps.

---

### setBlendMap

* void **setBlendMap**(const std::string& path)
* void **setBlendMap**(Framebuffer* framebuffer)
* void **setBlendMap**(unsigned int index, const std::string& path) — Lua: **setBlendMapIndex**

Sets a blend map. In index mode only map 0 is used, as slot weights. In classic mode each blend map weights three detail layers through its RGB channels: blend map 0 weights layers 0–2, blend map 1 layers 3–5, and blend map 2 layers 6–8. The one-argument form is blend map 0. Whatever weight the layers leave unclaimed goes to the base texture, so areas with no blend-map colour show the base alone.

Alpha is not a fourth weight — saved maps are opaque, which would read as full strength. Indexes at or above three are rejected with an error.

---

### setMaterialIndexMode, isMaterialIndexMode

* void **setMaterialIndexMode**(bool enabled)
* bool **isMaterialIndexMode**() const

Enables or queries [material index mode](../../manual/terrain.md#material-index-mode).
The default is `false`. Enable it before assigning indices above 8. The runtime
setter changes the mode and leaves map creation to the caller.

### setMaterialMap

* void **setMaterialMap**(const std::string& path)

Assigns the RGB material IDs for each tile. Use `setBlendMap` for the weights.
For example, a red ID byte of 12 selects the rock below wherever the red weight
is positive.

=== "C++"
    ```cpp
    ground.setMaterialIndexMode(true);
    ground.setTextureLayer(12, "terrain/rock.png");
    ground.setMaterialMap("terrain/ids.png");
    ground.setBlendMap("terrain/weights.png");
    ```

=== "Lua"
    ```lua
    ground:setMaterialIndexMode(true)
    ground:setTextureLayer(12, "terrain/rock.png")
    ground:setMaterialMap("terrain/ids.png")
    ground:setBlendMap("terrain/weights.png")
    ```

### getNumMaterials

* unsigned int **getNumMaterials**() const

Returns the size of the same library as `getNumLayers()`, including empty entries.
Assigning index 12 to an empty terrain creates 13 entries.

---

### setTextureLayer

* void **setTextureLayer**(unsigned int index, const std::string& path)

Sets the **colour** of one detail layer, 0 to 8 in classic mode or 0 to 63 in index mode — a layer that carries a PBR surface keeps its other maps and factors. The vector of layers grows as needed, so assigning layer 4 also creates the empty layers below it; an unassigned layer renders as white.

Every map of every layer is uploaded as one slice of a single texture array, so the detail maps share one sampler. Sources are converted to RGBA and resized to a common size, capped at 2048 px. The sampler filters and wrap modes come from the first assigned layer colour. A `LINEAR` minification filter, the default, is read as `LINEAR_MIPMAP_ANISOTROPIC`: tiled maps alias at distance without mipmaps and blur at low angles with them alone. The maps of the terrain's own material, which repeat by the base tiling, are sampled the same way, while the material keeps the filter it was given.

On a classic colour layer the texture's **alpha is read as layer height**, not opacity: where two layers overlap, the taller one takes the contact zone. Opaque textures have no height and blend on their blend-map weight alone. A PBR layer takes its height from its height map instead, leaving its colour alpha unused. Layers are also projected triplanarly as the surface turns vertical, and mixed with a coarser tiling rate at a distance to break up repetition.

=== "C++"
    ```cpp
    ground.setBlendMap("terrain/blendmap.png");
    ground.setTextureLayer(0, "terrain/rock.png");
    ground.setTextureLayer(1, "terrain/sand.png");
    ground.setTextureLayer(2, "terrain/snow.png");
    ```

=== "Lua"
    ```lua
    ground:setBlendMap("terrain/blendmap.png")
    ground:setTextureLayer(0, "terrain/rock.png")
    ground:setTextureLayer(1, "terrain/sand.png")
    ground:setTextureLayer(2, "terrain/snow.png")
    ```

---

### setSurfaceLayer / getSurfaceLayer

* void **setSurfaceLayer**(unsigned int index, const TerrainSurfaceLayer& layer)
* TerrainSurfaceLayer **getSurfaceLayer**(unsigned int index) const

Replaces or reads one whole layer, maps and factors together. `getSurfaceLayer` returns a **copy**, so editing it changes nothing until it is passed back to `setSurfaceLayer` — read, change, write.

=== "C++"
    ```cpp
    TerrainSurfaceLayer rock;
    rock.pbr = true;
    rock.colorTexture = Texture("terrain/rock_color.png");
    rock.normalTexture = Texture("terrain/rock_normal.png");
    rock.roughnessTexture = Texture("terrain/rock_orm.png");
    rock.metallicTexture = Texture("terrain/rock_orm.png");
    rock.roughnessFactor = 0.9f;
    ground.setSurfaceLayer(0, rock);
    ```

=== "Lua"
    ```lua
    local rock = TerrainSurfaceLayer()
    rock.pbr = true
    rock.colorTexture = Texture("terrain/rock_color.png")
    rock.normalTexture = Texture("terrain/rock_normal.png")
    rock.roughnessFactor = 0.9
    ground:setSurfaceLayer(0, rock)

    -- Read, change, write back
    local layer = ground:getSurfaceLayer(0)
    layer.uvScale = Vector2(2, 2)
    ground:setSurfaceLayer(0, layer)
    ```

---

### setLayerFromMaterial

* void **setLayerFromMaterial**(unsigned int index, const Material& material)

Fills a layer from a [Material](material.md) and turns on its PBR surface: base colour and factor, normal, metallic/roughness (assigned to both the roughness and metallic slots), occlusion, and the roughness and metallic factors.

Emission, alpha mode and secondary UV sets have no meaning on a terrain layer and are dropped. The layer keeps the UV scale and offset it already had, since a material carries no tiling of its own.

---

### removeSurfaceLayer

* void **removeSurfaceLayer**(unsigned int index)

In index mode only the last entry can be removed because IDs are absolute. In classic mode, blend map channels are positional, so every later layer moves down one channel — onto the paint the removed layer left behind. Only removing the last layer is lossless, which is all the Terrain Editor offers.

---

### getNumLayers

* unsigned int **getNumLayers**() const

How many layers the terrain currently holds, painted or empty.

---

### getHeight / getNormal

* float **getHeight**(float x, float z) const
* Vector3 **getNormal**(float x, float z) const

The world height and the unit normal of the ground over the world point `(x, z)`, for a
terrain moved, scaled or turned around Y, not tilted. It is the full detail surface, read
from the height map without any physics body, so it costs little and works from the `init()`
of a script on. A move of the terrain, or of what it is inside of, counts at once:

=== "C++"

    ```cpp
    // a tree inside no other object, so its position is of the world
    Vector3 pos = tree.getPosition();
    pos.y = terrain.getHeight(pos.x, pos.z);
    tree.setPosition(pos);
    ```

=== "Lua"

    ```lua
    -- a tree inside no other object, so its position is of the world
    local pos = tree.position
    pos.y = terrain:getHeight(pos.x, pos.z)
    tree.position = pos
    ```

The position of an object inside another one is of that parent. Ask with the world position,
and bring the answer back to the parent:

=== "C++"

    ```cpp
    Vector3 pos = tree.getWorldPosition();
    pos.y = terrain.getHeight(pos.x, pos.z);
    tree.setPosition(parent.getModelMatrix().inverse() * pos);
    ```

=== "Lua"

    ```lua
    local pos = tree:getWorldPosition()
    pos.y = terrain:getHeight(pos.x, pos.z)
    tree.position = parent.modelMatrix:inverse() * pos
    ```

Past the border of the terrain the values of the border go on. A height map drawn by a
framebuffer is not read, so the ground counts as flat. The first call reads the height map if
the scene has not drawn the terrain yet, and waits for it.

---

### findFoliage

* FoliageInstance **findFoliage**(const Vector3& worldPoint) const
* FoliageInstance **findFoliage**(const Vector3& worldPoint, float reach, int layer) const

The instance of the [foliage](../../manual/terrain.md#foliage) nearest to a world point. The first
form looks at the solid layers within `0.05`, for the point a ray, a contact or a character
touched. The second looks at one layer within `reach`, measured to the foot of an instance when
the layer is not solid, such as the flower beside the player. Only the distance counts: a point of
the ground that close to a trunk gives the trunk, and where two trunks cross, either can come.

| Field of FoliageInstance | Type | Meaning |
| --- | --- | --- |
| `layer` | `int` | Index of the layer from `0`, or `-1` when there is no instance that near |
| `index` | `uint64_t` | Number of the instance in its layer. It is the same in every run while the layer and the ground stay as they are, so a save can keep it |
| `position` | `Vector3` | The foot of the instance |
| `rotation` | `Quaternion` | Its rotation |
| `scale` | `Vector3` | Its scale |

All of them are in world space. It looks only at the foliage around the point, so with a short
reach it is cheap to call for each contact. In a contact event the point comes from the contact, on
the side of the terrain, which can be either of the two:

=== "C++"

    ```cpp
    void Player::onContactAdded3D(Collider3D a, Collider3D b, Contact3D contact) {
        const Entity ground = terrain->getEntity();
        Vector3 point = contact.getBaseOffset();
        if (a.getEntity() == ground) point += contact.getRelativeContactPointsOnA(0);
        else if (b.getEntity() == ground) point += contact.getRelativeContactPointsOnB(0);
        else return;
        FoliageInstance tree = terrain->findFoliage(point);
    }
    ```

=== "Lua"

    ```lua
    function Player:onContactAdded3D(a, b, contact)
        local ground = self.terrain.entity
        local point = contact:getBaseOffset()
        if a.entity == ground then point = point + contact:getRelativeContactPointsOnA(0)
        elseif b.entity == ground then point = point + contact:getRelativeContactPointsOnB(0)
        else return end
        local tree = self.terrain:findFoliage(point)
    end
    ```

---

## TerrainSurfaceLayer

One painted surface. The maps are separate inputs so an existing material can fill them without repacking images; the renderer packs them into slices of the terrain's texture array.

| Type | Name | Default | Meaning |
| --- | --- | --- | --- |
| bool | pbr | `false` | Off blends only the colour and leaves the rest to the terrain material |
| [Texture](texture.md) | colorTexture | empty | Surface colour. sRGB-decoded and tinted for PBR and indexed materials. Used raw on classic colour layers |
| [Texture](texture.md) | normalTexture | empty | Tangent-space normal map, projected with the layer |
| [Texture](texture.md) | roughnessTexture | empty | Read from green, or the only channel of a grayscale map |
| [Texture](texture.md) | metallicTexture | empty | Read from blue, same fallback |
| [Texture](texture.md) | occlusionTexture | empty | Read from red; white is unoccluded |
| [Texture](texture.md) | heightTexture | empty | Biases blending toward this layer where it is taller; never moves geometry |
| Vector4 | colorFactor | `(1,1,1,1)` | Linear tint multiplied with `colorTexture`. PBR and indexed layers |
| float | normalStrength | `1.0` | How far the normal map tilts the surface |
| float | roughnessFactor | `1.0` | Multiplies `roughnessTexture` |
| float | metallicFactor | `0.0` | Multiplies `metallicTexture` |
| float | occlusionStrength | `1.0` | How far `occlusionTexture` darkens ambient light |
| Vector2 | uvScale | `(1,1)` | Multiplies the shared detail tiling, for this layer alone |
| Vector2 | uvOffset | `(0,0)` | Shifts this layer inside its tile |

All fields are readable and writable from both C++ and Lua, and Lua can construct one with `TerrainSurfaceLayer()`.

`uvScale` and `uvOffset` apply whether or not `pbr` is on. Every other field beyond `colorTexture` needs `pbr`.

---

### setTextureDetailRed / setTextureDetailGreen / setTextureDetailBlue

* void **setTextureDetailRed**(const std::string& path)
* void **setTextureDetailGreen**(const std::string& path)
* void **setTextureDetailBlue**(const std::string& path)

Layers 0, 1 and 2 under the names they had when a terrain had a single blend map. Equivalent to `setTextureLayer(0/1/2, path)`, so they set only the layer colour.
