---
description: Joint2DComponent API reference (C++ and Lua).
---

# Joint2DComponent

The data a [Joint2D](joint2d.md) is built from. In Lua, get it with `joint:getJoint2DComponent()`.

## Properties

!!! note "Writing a component field"
    Some fields take effect only once the matching `needUpdate…` flag is set too. See
    [Writing components directly](../../manual/entity-component-system.md#writing-components-directly).

| Name | Languages |
| --- | --- |
| `type` | C++ \| Lua |
| `bodyA` | C++ \| Lua |
| `bodyB` | C++ \| Lua |
| `anchorA` | C++ \| Lua |
| `anchorB` | C++ \| Lua |
| `axis` | C++ \| Lua |
| `target` | C++ \| Lua |
| `autoAnchors` | C++ \| Lua |
| `rope` | C++ \| Lua |
| `limitsEnabled` | C++ \| Lua |
| `limitsMin` | C++ \| Lua |
| `limitsMax` | C++ \| Lua |
| `motorEnabled` | C++ \| Lua |
| `motorTargetVelocity` | C++ \| Lua |
| `motorMaxForce` | C++ \| Lua |
| `needUpdateJoint` | C++ \| Lua |
| `needUpdateMotor` | C++ \| Lua |

The [Joint2D](joint2d.md) setters fill these fields and build the joint. A joint set during a physics step is built by the next update. Removing or rebuilding a body takes its joints down until the body is back. Set `needUpdateJoint` to rebuild it from these fields. The `limits…` and `motor…` fields are described in [Joint2D — Limits and motor](joint2d.md#limits-and-motor); after writing them, set `needUpdateMotor` to apply them to the built joint.
