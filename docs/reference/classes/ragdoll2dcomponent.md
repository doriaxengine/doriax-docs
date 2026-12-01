---
description: Ragdoll2DComponent and Ragdoll2DPart API reference (C++ and Lua).
---

# Ragdoll2DComponent

The data a [Ragdoll2D](ragdoll2d.md) is built from. In the editor it is **2D Ragdoll** in
**New component**. In Lua, get it with `ragdoll:getRagdoll2DComponent()`.

## Properties

!!! note "Writing a component field"
    Some fields take effect only once the matching `needUpdate…` flag is set too. See
    [Writing components directly](../../manual/entity-component-system.md#writing-components-directly).

| Name | Default | Languages |
| --- | --- | --- |
| `parts` | `{}` | C++ \| Lua |
| `mode` | `DYNAMIC` | C++ \| Lua |
| `mass` | `70` | C++ \| Lua |
| `friction` | `0.5` | C++ \| Lua |
| `restitution` | `0` | C++ \| Lua |
| `linearDamping` | `0.05` | C++ \| Lua |
| `angularDamping` | `0.5` | C++ \| Lua |
| `gravityScale` | `1` | C++ \| Lua |
| `motorFrequency` | `8` | C++ \| Lua |
| `motorDamping` | `1` | C++ \| Lua |
| `jointFriction` | `0` | C++ \| Lua |
| `categoryBits` | `1` | C++ \| Lua |
| `maskBits` | `0xFFFF` | C++ \| Lua |
| `needReloadRagdoll` | `true` | C++ \| Lua |
| `needUpdateMode` | `false` | C++ \| Lua |

The parts, mass, material, damping and filter bits are used when the ragdoll is built: set
`needReloadRagdoll`, or call [Ragdoll2D::load](ragdoll2d.md#load), after changing them. To
apply `mode`, a part's `kinematic` or the joint settings on a built ragdoll without a rebuild,
set `needUpdateMode`, or use [Ragdoll2D](ragdoll2d.md#mode), which does it.

## Ragdoll2DPart

One body of the ragdoll, on a bone, joined to the part of the nearest bone above it that has
one. The part of the topmost bone has no joint.

| Name | Default | Description |
| --- | --- | --- |
| `bone` | `""` | Name of the bone, under the ragdoll's entity |
| `shape` | `CAPSULE` | `CAPSULE`, `BOX` or `CIRCLE` |
| `position` | `(0,0)` | Center of the shape in the bone's frame, in points |
| `rotation` | `0` | Turn of the shape in the bone's frame, in degrees; a capsule lies along `X` |
| `radius` | `8` | Capsule and circle radius |
| `halfLength` | `24` | Half the length of the capsule's middle |
| `size` | `(48,16)` | Box size |
| `lowerAngle` | `-45` | Joint limits at the bone's origin, in degrees from the rest pose |
| `upperAngle` | `45` | |
| `kinematic` | `false` | Follows the animation in every mode |
