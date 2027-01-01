---
description: Body3DComponent API reference (C++ and Lua).
---

# Body3DComponent

The data a [Body3D](body3d.md) is built from. In Lua, get it with `body:getBody3DComponent()`.

## Properties

!!! note "Writing a component field"
    Some fields take effect only once the matching `needUpdate…` flag is set too. See
    [Writing components directly](../../manual/entity-component-system.md#writing-components-directly).

| Name | Languages |
| --- | --- |
| `numShapes` | C++ \| Lua (read-only) |
| `overrideMassProperties` | C++ \| Lua |
| `overrideCenterOfMass` | C++ \| Lua |
| `centerOfMass` | C++ \| Lua |
| `solidBoxSize` | C++ \| Lua |
| `solidBoxDensity` | C++ \| Lua |
| `type` | C++ \| Lua |
| `motionQuality` | C++ \| Lua |
| `gravityFactor` | C++ \| Lua |
| `friction` | C++ \| Lua |
| `restitution` | C++ \| Lua |
| `linearDamping` | C++ \| Lua |
| `angularDamping` | C++ \| Lua |
| `maxLinearVelocity` | C++ \| Lua |
| `maxAngularVelocity` | C++ \| Lua |
| `buoyancy` | C++ \| Lua |
| `waterDrag` | C++ \| Lua |
| `waterAngularDrag` | C++ \| Lua |
| `allowedDOFs` | C++ \| Lua |
| `sensor` | C++ \| Lua |
| `categoryBits` | C++ \| Lua |
| `maskBits` | C++ \| Lua |
| `needReloadBody` | C++ \| Lua |
| `needUpdateShapes` | C++ \| Lua |

Set `needReloadBody` to rebuild the body from these fields. To change shapes, or a live body without a rebuild, use the [Body3D](body3d.md) methods. `allowedDOFs` is a bit mask: X, Y, Z translation, then X, Y, Z rotation. `categoryBits` and `maskBits` (`1` and `0xFFFF`) are what the body is and what it collides with, see [categoryBitsFilter / maskBitsFilter](body3d.md#categorybitsfilter-maskbitsfilter); a change takes effect at the next fixed step, with no rebuild.
