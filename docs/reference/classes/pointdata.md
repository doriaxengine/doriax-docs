---
description: PointData API reference (C++ and Lua).
---

# PointData

`PointData` API exposed to Lua and C++ gameplay code.

## Properties

| Name | Languages |
| --- | --- |
| `position` | C++ \| Lua |
| `color` | C++ \| Lua |
| `size` | C++ \| Lua |
| `rotation` | C++ \| Lua |
| `textureRect` | C++ \| Lua |
| `visible` | C++ \| Lua |

`rotation` is in radians, also when [Engine::useDegrees](engine.md#usedegrees) is on, and a positive one turns the point clockwise on the screen. [addPoint](points.md#addpoint) and [updatePoint](points.md#updatepoint) take an angle in the unit of `useDegrees`.
