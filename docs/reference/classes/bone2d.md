---
description: Bone2D API reference — a bone of a 2D skeleton, with its length and rest pose.
---

# Bone2D

## Description

`Bone2D` is a bone of a [2D skeleton](../../manual/2d-skeletons.md): an entity with a
[Bone2DComponent](bone2dcomponent.md), parented to another. It points along its local **+X** for
its length, is posed by its rotation like any [Object](object.md) and keeps a rest pose that
skinned polygons and ragdoll joints measure from.

In the editor it is **2D → 2D Bone** in the Structure panel's Add menu, or
**New component → 2D Bone**.

**Inherits:** [Object](object.md)

=== "C++"

    ```cpp
    Bone2D upper(&scene);
    upper.setLength(80.0f);

    Bone2D lower(&scene);
    lower.setLength(70.0f);
    lower.setPosition(80.0f, 0.0f);   // at the end of the upper bone
    upper.addChild(&lower);
    ```

=== "Lua"

    ```lua
    local bone = Bone2D(self.scene, self.forearm)
    bone.length = 70
    local hand = bone:getWorldTip()
    ```

### Properties

| Type | Name | Default | Languages |
| --- | --- | --- | --- |
| float | [length](#length) | `64` | C++ \| Lua |

### Methods

| Type | Name | Languages |
| --- | --- | --- |
| void | [setRest](#setrest) | C++ \| Lua |
| void | [resetToRest](#resettorest) | C++ \| Lua |
| Vector3 | [getRestPosition](#getrestposition-getrestrotation-getrestscale) | C++ \| Lua |
| Quaternion | [getRestRotation](#getrestposition-getrestrotation-getrestscale) | C++ \| Lua |
| Vector3 | [getRestScale](#getrestposition-getrestrotation-getrestscale) | C++ \| Lua |
| Vector3 | [getWorldTip](#getworldtip) | C++ \| Lua |
| [IK2D](ik2d.md) | [getIK2D](#getik2d) | C++ \| Lua |
| void | [removeIK2D](#removeik2d) | C++ \| Lua |
| [Bone2DComponent](bone2dcomponent.md)& | getBone2DComponent | Lua |

## Property details

### length

* *Setter*: void **setLength**(float length)
* *Getter*: float **getLength**() const

How far the bone reaches along its local +X. An [IK2D](ik2d.md) reaches its target with the end
of the bone, and a generated ragdoll part runs along it.

---

## Method details

### setRest

* `void setRest()`
* `void setRest(Vector3 position, Quaternion rotation, Vector3 scale)`

Sets the rest pose, in the parent's frame: the pose the bone has now, or a given one. A bone
without a rest pose takes the one it has when the scene starts running, before any animation
moves it.

---

### resetToRest

* `void resetToRest()`

Puts the bone back in its rest pose.

---

### getRestPosition / getRestRotation / getRestScale

The rest pose, in the parent's frame.

---

### getWorldTip

* `Vector3 getWorldTip() const`

The end of the bone in world space, as of the last update of its transform.

---

### getIK2D

* `IK2D getIK2D()`

Returns the [IK2D](ik2d.md) handle of this bone, the last of its chain. Creates the IK component
if it does not already exist.

=== "C++"

    ```cpp
    IK2D ik = Bone2D(scene, forearm).getIK2D();
    ik.setTarget(fistTarget);
    ```

=== "Lua"

    ```lua
    local ik = Bone2D(self.scene, self.forearm):getIK2D()
    ik.target = self.fistTarget
    ```

---

### removeIK2D

* `void removeIK2D()`

Removes the IK component, giving the chain back to the animation.
