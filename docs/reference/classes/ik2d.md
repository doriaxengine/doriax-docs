---
description: IK2D API reference — inverse kinematics of a chain of 2D bones.
---

# IK2D

## Description

`IK2D` is the handle of an [IK2DComponent](ik2dcomponent.md): on the **last** bone of a chain of
[2D bones](bone2d.md), it turns that bone and its parents so its end reaches a target entity.
See [2D Skeletons](../../manual/2d-skeletons.md#inverse-kinematics).

It is solved every frame while the scene runs, after the animation; a stopped scene keeps the
bones' own pose. A chain of two bones is
solved exactly; other lengths by cyclic coordinate descent. A target out of reach straightens
the chain towards it. [Bone2D::getIK2D](bone2d.md#getik2d) adds the component to a bone.

**Inherits:** [EntityHandle](entityhandle.md)

=== "C++"

    ```cpp
    IK2D ik(scene, forearm);
    ik.setTarget(fistTarget);
    ik.setWeight(1.0f);
    ```

=== "Lua"

    ```lua
    local ik = IK2D(self.scene, self.forearm)
    ik.target = self.fistTarget
    ik.weight = 1
    ```

### Properties

| Type | Name | Default | Languages |
| --- | --- | --- | --- |
| Entity | target | `NULL_ENTITY` | C++ \| Lua |
| unsigned int | chainLength | `2` | C++ \| Lua |
| bool | flip | `false` | C++ \| Lua |
| float | weight | `1` | C++ \| Lua |
| unsigned int | iterations | `10` | C++ \| Lua |

`chainLength` counts the bones turned, the one with the component included; the chain stops
at the first entity that is not a 2D bone. `flip` bends a chain of two the other way. `weight`
goes from `0`, the pose under the IK, to `1`, the target reached. Each frame starts from that
pose, the animated one, one set in the editor or by a script, so a partial weight does not creep
towards the target and the same target gives the same pose; weight `0` and removing the
component give the pose back. `iterations` is the number of passes over a chain that is not two
bones.

### Methods

| Type | Name | Languages |
| --- | --- | --- |
| [IK2DComponent](ik2dcomponent.md)& | getIK2DComponent | Lua |
