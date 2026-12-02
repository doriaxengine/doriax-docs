---
description: IK3DComponent API reference (C++ and Lua).
---

# IK3DComponent

The data of an [IK3D](ik3d.md). In the editor it is **3D IK** in **New component**, added to
the model, or to any entity the bones are under.

## Properties

| Name | Type | Languages |
| --- | --- | --- |
| `chains` | `std::vector<IK3DChain>` | C++ \| Lua |

Chains are solved in their order, every frame while the scene runs, each from the pose the one
before left.

## IK3DChain

| Name | Default | Languages |
| --- | --- | --- |
| `bone` | `""` | C++ \| Lua |
| `type` | `IK3DType::REACH` | C++ \| Lua |
| `target` | `NULL_ENTITY` | C++ \| Lua |
| `pole` | `NULL_ENTITY` | C++ \| Lua |
| `chainLength` | `2` | C++ \| Lua |
| `weight` | `1` | C++ \| Lua |
| `matchRotation` | `false` | C++ \| Lua |
| `axis` | `(0, 0, 1)` | C++ \| Lua |
| `iterations` | `10` | C++ \| Lua |

`bone` is the name of the bone that reaches or looks, found below the entity with the component;
it is found again when the model reloads or the name changes. `target` is the entity it reaches
or looks at.

`chainLength` (Reach) counts the bones turned above `bone`, never the entity with the component
or anything above it: `2` is a leg or an arm, solved exactly. A chain keeps the bend its pose
has, so a knee bends as the clip bends it, and `pole`, a point in front of a knee or behind an
elbow, turns the chain at its root until the middle joint faces it. A straight chain bends toward
the pole, or without one around the middle bone's X axis, so give a straight limb a pole. Other
lengths take `iterations` passes of FABRIK and no pole.

`matchRotation` (Reach) gives `bone` the target's world rotation; off, it keeps the world
rotation it had, so a foot stays level as the leg bends. `axis` (Look At) is the way `bone`
faces in its own space, which depends on the rig: `(1, 0, 0)` for some, `(0, 0, 1)` for others.

`weight` goes from `0`, the pose under the IK, to `1`, the target reached. Each frame starts from
that pose, so a partial weight does not creep toward the target; weight `0` and removing a chain
give the pose back. A destroyed target or pole is let go of while the scene runs.

## IK3DType

| Value | Description |
| --- | --- |
| `REACH` | Turns the bones above `bone` so it reaches the target |
| `LOOK_AT` | Turns `bone` so its `axis` points at the target |
