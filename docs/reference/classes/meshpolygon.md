---
description: MeshPolygon API reference (C++ and Lua).
---

# MeshPolygon

**Inherits:** [Mesh](mesh.md)  
**C++ type:** `MeshPolygon`

`MeshPolygon` API exposed to Lua and C++ gameplay code.

## Properties

!!! note "`width` and `height` are derived"
    They come from the vertex list, so neither language has a setter. `addVertex` marks the polygon dirty and `MeshSystem` recomputes them on the next update, so they lag a frame behind the vertices.

| Name | Languages |
| --- | --- |
| `width` | C++ \| Lua (read-only) |
| `height` | C++ \| Lua (read-only) |
| `flipY` | C++ \| Lua |

## Methods

| Name | Languages |
| --- | --- |
| `addVertex` | C++ \| Lua |
| `bindSkin2D` | C++ \| Lua |
| `removeSkin2D` | C++ \| Lua |
| `getMeshPolygonComponent` ([MeshPolygonComponent](meshpolygoncomponent.md)) | Lua |

A new `MeshPolygon` clamps its image to the edge, as a sprite does: its texture spans it once,
and repeat would bleed the opposite edge into the border. `createPolygon()` builds it now, with
its bone weights when it has a skin.

`bindSkin2D(Entity skeleton)` adds a [Skin2DComponent](skin2dcomponent.md) when there is none
and binds the polygon to the [2D bones](bone2d.md) under `skeleton`, each point weighed by the
bones near it in their rest pose, as **Bind Bones** does. `removeSkin2D()` removes it and the
polygon takes its own shape again.

=== "C++"

    ```cpp
    MeshPolygon arm(scene, armEntity);
    arm.bindSkin2D(skeleton);
    ```

=== "Lua"

    ```lua
    local arm = MeshPolygon(self.scene, self.armEntity)
    arm:bindSkin2D(self.skeleton)
    ```
