---
description: Ragdoll3DComponent and Ragdoll3DPart API reference (C++ and Lua).
---

# Ragdoll3DComponent

The data a [Ragdoll3D](ragdoll3d.md) is built from. In the editor it is **3D Ragdoll** in
**New component**. In Lua, get it with `ragdoll:getRagdoll3DComponent()`.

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
| `angularDamping` | `0.05` | C++ \| Lua |
| `gravityFactor` | `1` | C++ \| Lua |
| `motorFrequency` | `20` | C++ \| Lua |
| `motorDamping` | `1` | C++ \| Lua |
| `motorMaxTorque` | `0` | C++ \| Lua |
| `influence` | `1` | C++ \| Lua |
| `categoryBits` | `1` | C++ \| Lua |
| `maskBits` | `0xFFFF` | C++ \| Lua |
| `needReloadRagdoll` | `true` | C++ \| Lua |
| `needUpdateMode` | `false` | C++ \| Lua |

`influence` is read every frame. The others are used when the ragdoll is built: set
`needReloadRagdoll`, or call [Ragdoll3D::load](ragdoll3d.md#load), after changing them. To
switch `mode`, or a part's `kinematic`, on a built ragdoll without a rebuild, set
`needUpdateMode`, or use [Ragdoll3D](ragdoll3d.md#mode), which does it at once.

## Ragdoll3DPart

One body of the ragdoll, on a bone, joined to the part of the nearest parent bone that has one.
Parts with none above them are joined to the largest of them, which has no joint: the pelvis or
the torso of a character.

| Name | Default | Description |
| --- | --- | --- |
| `bone` | `""` | Name of the bone |
| `shape` | `CAPSULE` | `CAPSULE`, `BOX` or `SPHERE` |
| `position` | `(0,0,0)` | Center of the shape in the bone's frame, in the model's units |
| `rotation` | identity | Turn of the shape in the bone's frame; a capsule lies along `Y` |
| `radius` | `0.05` | Capsule and sphere radius |
| `halfHeight` | `0.1` | Half the length of the capsule's middle |
| `size` | `(0.1,0.1,0.1)` | Box size |
| `twistAxis` | `(0,1,0)` | The joint's twist axis, in the bone's frame |
| `planeAxis` | `(1,0,0)` | Orients the swing cone, made perpendicular to the twist axis |
| `normalHalfConeAngle` | `45` | Swing half angle, one axis of the cone, in degrees |
| `planeHalfConeAngle` | `45` | Swing half angle, the other axis of the cone, in degrees |
| `twistMinAngle` | `-45` | Twist limits, in degrees |
| `twistMaxAngle` | `45` | |
| `kinematic` | `false` | Follows the animation in every mode |

The swing limits make an elliptic cone, as those of a [swing twist Joint3D](joint3d.md); equal
values make a round one. Sizes are in the model entity's units and scale with it. The joint
sits at the bone's origin, and its limits count from the model's rest pose, the one it shows
without animation. The angles are always in degrees, also when
[Engine::useDegrees](engine.md#usedegrees) is off.
