---
description: Character2DComponent API reference (C++ and Lua).
---

# Character2DComponent

The data a [Character2D](character2d.md) moves with. In the editor it is **2D Character** in
**New component**. In Lua, get it with `character:getCharacter2DComponent()`.

## Properties

| Name | Default | Languages |
| --- | --- | --- |
| `height` | `64` | C++ \| Lua |
| `radius` | `16` | C++ \| Lua |
| `maxSlopeAngle` | `45` | C++ \| Lua |
| `stepDown` | `16` | C++ \| Lua |
| `gravityFactor` | `1` | C++ \| Lua |
| `airControl` | `1` | C++ \| Lua |
| `kinematic` | `false` | C++ \| Lua |
| `categoryBits` | `1` | C++ \| Lua |
| `maskBits` | `0xFFFF` | C++ \| Lua |
| `moveVelocity` | `(0,0)` | C++ \| Lua |
| `loaded` | `false` | C++ \| Lua |
| `groundState` | `IN_AIR` | C++ \| Lua *(read-only)* |

`height` and `radius` size the capsule in points, caps included. It stands on the entity origin
and is scaled with the entity, which needs a uniform positive scale. A height under twice the
radius makes it a circle. `stepDown` is in points and not scaled.

`categoryBits` and `maskBits` are what it is and what it collides with, see
[categoryBitsFilter / maskBitsFilter](character2d.md#categorybitsfilter-maskbitsfilter).

Every value is read at every fixed step, so writing a field needs no reload. Writing `height` or
`radius` here skips the fit test of [Character2D::setShape](character2d.md#setshape). Set
`loaded` to `false` to start the character again from its Transform at the next step, as
[Character2D::load](character2d.md#load) does at once.

`maxSlopeAngle` is always in degrees here, also when
[Engine::useDegrees](engine.md#usedegrees) is off. The [Character2D](character2d.md) property
takes the engine's angle unit.
