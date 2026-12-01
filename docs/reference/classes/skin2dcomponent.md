---
description: Skin2DComponent and Skin2DBone API reference (C++ and Lua).
---

# Skin2DComponent

Bends a [MeshPolygon](meshpolygon.md) with [2D bones](bone2d.md): each point of the polygon
follows the bones by a weight, moved by how far each bone is from its rest pose. In the editor
it is **2D Skin** in **New component**. See
[2D Skeletons](../../manual/2d-skeletons.md#skinned-polygons). In Lua, get it with
`polygon:getSkin2DComponent()`.

## Properties

| Name | Default | Languages |
| --- | --- | --- |
| `skeleton` | `NULL_ENTITY` | C++ \| Lua |
| `bones` | `{}` | C++ \| Lua |
| `needUpdateSkin` | `true` | C++ \| Lua |

`skeleton` is the entity the bones are under; keep the polygon outside the bones. It can also
be the top bone of a chain, whose own turn then bends the polygon too, measured from the entity
above it. Set `needUpdateSkin` after changing `skeleton` or `bones`, so the polygon is bound
again. [MeshPolygon::bindSkin2D](meshpolygon.md#methods) does both.

`MeshSystem::generateSkin2DBones(scene, entity, skeleton)` returns the bones with the weights
**Bind Bones** gives, by how near each bone is to each point in the rest pose, and
`MeshSystem::generatePolygonGrid(width, height, columns, rows)` the points of **Make Grid**.

## Skin2DBone

| Name | Default | Description |
| --- | --- | --- |
| `bone` | `""` | Name of the bone, under the skeleton entity |
| `weights` | `{}` | How much the bone moves each point of the polygon, in the order of its points |

A point is moved by its four strongest bones, their weights made to add up to one; a point no
bone weighs stays in place. A skin uses its first 95 bones.
