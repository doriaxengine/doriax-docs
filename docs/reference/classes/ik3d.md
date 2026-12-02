---
description: IK3D API reference — inverse kinematics of 3D bone chains, reach and look at.
---

# IK3D

## Description

`IK3D` is the handle of an [IK3DComponent](ik3dcomponent.md) on the entity the bones are
under, a [Model](model.md) most often, or any entity with a hierarchy below it. It holds a list
of chains, each ending at a bone found by name below that entity:

- **Reach** turns the `chainLength` bones above the bone so the bone reaches a target entity:
  a foot on the ground, a hand on a handle. A chain of two is solved exactly and bends toward a
  `pole` entity when it has one, or the way the pose already bends it; other lengths are solved
  by FABRIK. The bone keeps the world rotation it had, or takes the target's with
  `matchRotation`. A target out of reach straightens the chain toward it.
- **Look At** turns the bone so its `axis`, in its own space, points at the target: a head
  following something.

The chains are solved every frame while the scene runs, in their order, after the animation and
[onPostAnimation](actionsystem.md#events) and before ragdolls; a stopped scene keeps the bones'
own pose. See [Inverse kinematics](../../manual/animation.md#inverse-kinematics).
[Object::getIK3D](object.md#getik3d) adds the component.

**Inherits:** [EntityHandle](entityhandle.md)

=== "C++"

    ```cpp
    IK3D ik = Model(scene, kiara).getIK3D();
    ik.addChain("LeftFoot", leftStep);
    ik.addChain("RightFoot", rightStep);
    size_t head = ik.addLookAt("Head", lookTarget);
    ik.setAxis(head, Vector3(1, 0, 0));
    ```

=== "Lua"

    ```lua
    local ik = Model(self.scene, self.kiara):getIK3D()
    ik:addChain("LeftFoot", self.leftStep)
    ik:addChain("RightFoot", self.rightStep)
    local head = ik:addLookAt("Head", self.lookTarget)
    ik:setAxis(head, Vector3(1, 0, 0))
    ```

### Methods

| Type | Name | Languages |
| --- | --- | --- |
| size_t | [addChain](#addchain) | C++ \| Lua |
| size_t | [addLookAt](#addlookat) | C++ \| Lua |
| void | removeChain | C++ \| Lua |
| size_t | getNumChains | C++ \| Lua |
| int | [findChain](#findchain) | C++ \| Lua |
| void / std::string | setBone / getBone | C++ \| Lua |
| void / [IK3DType](ik3dcomponent.md#ik3dtype) | setType / getType | C++ \| Lua |
| void / Entity | setTarget / getTarget | C++ \| Lua |
| void / Entity | setPole / getPole | C++ \| Lua |
| void / unsigned int | setChainLength / getChainLength | C++ \| Lua |
| void / float | setWeight / getWeight | C++ \| Lua |
| void / bool | setMatchRotation / isMatchRotation | C++ \| Lua |
| void / [Vector3](vector3.md) | setAxis / getAxis | C++ \| Lua |
| void / unsigned int | setIterations / getIterations | C++ \| Lua |
| [IK3DComponent](ik3dcomponent.md)& | getIK3DComponent | Lua |

The setters and getters take the chain's index first, as `setWeight(chain, weight)`; an index
out of range logs an error and throws. Each field is described in
[IK3DComponent](ik3dcomponent.md#ik3dchain).

## Method details

### addChain

* `size_t addChain(const std::string& bone, Entity target)`
* `size_t addChain(const std::string& bone, Entity target, unsigned int chainLength)`

Adds a **Reach** chain ending at the bone of that name and returns its index. `chainLength`,
`2` by default, is the number of bones turned above it.

---

### addLookAt

* `size_t addLookAt(const std::string& bone, Entity target)`

Adds a **Look At** chain on the bone of that name and returns its index. Its axis is
`(0, 0, 1)` until [setAxis](#methods) gives the way the bone faces in its own space.

---

### findChain

* `int findChain(const std::string& bone) const`

Returns the index of the first chain on the bone of that name, or `-1`.
