---
description: IK2DComponent API reference (C++ and Lua).
---

# IK2DComponent

The data of an [IK2D](ik2d.md). In the editor it is **2D IK** in **New component**, added to the
last bone of the chain.

## Properties

| Name | Default | Languages |
| --- | --- | --- |
| `target` | `NULL_ENTITY` | C++ \| Lua |
| `chainLength` | `2` | C++ \| Lua |
| `flip` | `false` | C++ \| Lua |
| `weight` | `1` | C++ \| Lua |
| `iterations` | `10` | C++ \| Lua |

All of them are read every frame. At runtime it also keeps `poses`, each chain bone's rotation
under the IK and the one it solved, to start every frame from the first.
