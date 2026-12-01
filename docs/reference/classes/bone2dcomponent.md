---
description: Bone2DComponent API reference (C++ and Lua).
---

# Bone2DComponent

The data of a [Bone2D](bone2d.md). In the editor it is **2D Bone** in **New component**. In
Lua, get it with `bone:getBone2DComponent()`.

## Properties

| Name | Default | Languages |
| --- | --- | --- |
| `length` | `64` | C++ \| Lua |
| `restPosition` | `(0,0,0)` | C++ \| Lua |
| `restRotation` | identity | C++ \| Lua |
| `restScale` | `(1,1,1)` | C++ \| Lua |
| `hasRest` | `false` | C++ \| Lua |

`restPosition`, `restRotation` and `restScale` are the rest pose, in the parent's frame. While
`hasRest` is false the bone takes the pose it has when the scene starts running as rest, before
any animation moves it, and sets it. A stopped scene in the editor never sets it, but
**Bind Bones** does for the bones it binds.
