---
description: Ragdoll3D API reference — bodies on the bones of a skinned model, joined by swing twist joints, on Jolt Physics' ragdolls.
---

# Ragdoll3D

## Description

`Ragdoll3D` puts a rigid body on the main bones of a skinned model, each joined to the body of
its parent bone by a swing twist joint, so the character can fall limp, be pushed and hold a
pose against hits. It is built on **Jolt Physics' ragdolls**.

The ragdoll is a [Ragdoll3DComponent](ragdoll3dcomponent.md) on the model entity, added with
**Add 3D Ragdoll** in the model's right-click menu in the Structure panel or with
**New component → 3D Ragdoll**. On a skinned model it comes with its parts already fitted;
**Generate Parts** in the Properties window, or [generateParts](#generateparts), fits them
again: a capsule around the vertices each bone moves the most, as Unreal's Physics Asset tools
do. Bones smaller than the minimum size, such as
fingers and toes, join the part of their parent bone. Each part can be adjusted afterwards: its
bone, shape, size and joint limits.

The ragdoll has three modes:

| Mode | The bodies | The bones |
| --- | --- | --- |
| `KINEMATIC` | follow the animation, pushing what they meet | animated |
| `DYNAMIC` | fall limp | follow the bodies |
| `POWERED` | fall, while their joints turn to the animated pose | follow the bodies |

A character that dies usually runs `KINEMATIC`, so its parts are hit boxes that rays and contacts
find, and switches to `DYNAMIC` when it falls; the bodies keep the speed the animation gave them.
The bones are written after the animation and the [IK](ik3d.md), so a clip can keep playing
underneath: it becomes the pose a `POWERED` ragdoll drives to. Each frame they get that pose
back before the animation, so a bone no clip keys keeps the one it was given, not the fallen one;
a switch to `KINEMATIC`, of the ragdoll or of one part, keeps the fallen pose. [influence](#influence) blends the physics pose
over the animated one.

Get the handle with `Ragdoll3D(scene, entity)`, or with
[getRagdoll3D](object.md#getragdoll3d) of an [Object](object.md).

**Inherits:** [EntityHandle](entityhandle.md)

=== "C++"

    ```cpp
    Ragdoll3D ragdoll(scene, entity);

    // shot in the head: falls with the push of the hit
    ragdoll.setMode(Ragdoll3DMode::DYNAMIC);
    ragdoll.applyImpulse(head, direction * 30.0f);
    ```

=== "Lua"

    ```lua
    local ragdoll = Ragdoll3D(self.scene, self.entity)

    ragdoll.mode = Ragdoll3DMode.DYNAMIC
    ragdoll:applyImpulse(head, direction * 30)
    ```

### Properties

| Type | Name | Default | Languages |
| --- | --- | --- | --- |
| [Ragdoll3DMode](#ragdoll3dmode) | [mode](#mode) | `DYNAMIC` | C++ \| Lua |
| float | [influence](#influence) | `1` | C++ \| Lua |
| float | [mass](#mass) | `70` | C++ \| Lua |
| float | friction | `0.5` | C++ \| Lua |
| float | restitution | `0` | C++ \| Lua |
| float | gravityFactor | `1` | C++ \| Lua |
| uint16_t | [categoryBitsFilter](#categorybitsfilter-maskbitsfilter) | `1` | C++ \| Lua |
| uint16_t | [maskBitsFilter](#categorybitsfilter-maskbitsfilter) | `0xFFFF` | C++ \| Lua |
| float | [motorFrequency](#motorfrequency-motordamping-motormaxtorque) | `20` | C++ \| Lua |
| float | [motorDamping](#motorfrequency-motordamping-motormaxtorque) | `1` | C++ \| Lua |
| float | [motorMaxTorque](#motorfrequency-motordamping-motormaxtorque) | `0` | C++ \| Lua |

### Methods

| Returns | Name | Languages |
| --- | --- | --- |
| void | [generateParts](#generateparts) | C++ \| Lua |
| size_t | getNumParts | C++ \| Lua |
| Entity | [getPartBone](#getpartbone) | C++ \| Lua |
| bool | [isPartKinematic](#ispartkinematic-setpartkinematic) | C++ \| Lua |
| void | [setPartKinematic](#ispartkinematic-setpartkinematic) | C++ \| Lua |
| void | [applyImpulse](#applyimpulse) | C++ \| Lua |
| void | [setBitsFilter](#categorybitsfilter-maskbitsfilter) | C++ \| Lua |
| void | setLinearVelocity | C++ \| Lua |
| Vector3 | [getLinearVelocity](#getposition-getlinearvelocity) | C++ \| Lua |
| Vector3 | [getPosition](#getposition-getlinearvelocity) | C++ \| Lua |
| Vector3 | [getRootPosition](#getrootposition) | C++ \| Lua |
| bool | isActive | C++ \| Lua |
| void | activate | C++ \| Lua |
| void | [load](#load) | C++ \| Lua |
| JPH::Ragdoll* | getJoltRagdoll | C++ |
| [Ragdoll3DComponent](ragdoll3dcomponent.md) | getRagdoll3DComponent | Lua |

## Enumerations

### Ragdoll3DMode

* **KINEMATIC** — The bodies move to the bones each step, like kinematic bodies.
* **DYNAMIC** — The bodies fall and tumble; the bones follow them.
* **POWERED** — Like `DYNAMIC`, with each joint's motor turning it to the animated pose.

### Ragdoll3DShape

* **CAPSULE**, **BOX**, **SPHERE** — The shape of a part.

## Property details

### mode

* *Setter:* `void setMode(Ragdoll3DMode)`
* *Getter:* `Ragdoll3DMode getMode() const`

Switches the bodies between kinematic and dynamic without rebuilding the ragdoll, so a running
character keeps its speed as it falls. Set from a physics callback, the switch waits for the
step to end.

Switching back to `KINEMATIC` moves the bodies to the bones. The bones keep the pose the
ragdoll left until an animation moves them, so play a clip, such as getting up, to bring the
character back.

---

### influence

How much of the physics pose the bones show in `DYNAMIC` and `POWERED`, from `0` (the
animation) to `1` (the bodies). Ramping it blends between the two, like Unreal's physics blend
weight and the influence of Godot's physical bone simulator.

---

### mass

The mass of the whole ragdoll in kg, shared by the parts by their volume. It starts at a person's
weight whatever the size of the model. Changing it rebuilds the ragdoll.

---

### categoryBitsFilter / maskBitsFilter

* `void setBitsFilter(uint16_t category, uint16_t mask)`

Collision filtering bitmasks, as those of a [Body3D](body3d.md#categorybitsfilter-maskbitsfilter):
a collision occurs only when `(a.category & b.mask) != 0` on both sides, and a ray cast takes
the same bits, which tells hit boxes from the world. They are kept by the component, so a rebuild does not lose them.
In the editor they are the **Category** and **Mask** rows under **Collision**. Give the ragdoll of a
[character](character3d.md#categorybitsfilter-maskbitsfilter) the character's bits, or
teammates that pass through each other still bump into its parts.

---

### motorFrequency / motorDamping / motorMaxTorque

The motors of a `POWERED` ragdoll. `motorFrequency` (Hz) sets how quickly a joint turns to the
animated pose: each joint pulls only on its own two parts, while it carries all the parts below
it, so a ragdoll holds a pose against gravity from about `20`, and lower values make it looser.
`motorDamping` is `1` for no overshoot. `motorMaxTorque` (N·m) caps the strength of each joint,
`0` for no limit. Changes apply at once.

## Method details

### generateParts

* `void generateParts()`
* `void generateParts(float minBoneSize)`

Replaces the parts with capsules fitted to the model's skin. Each vertex belongs to the bone that
moves it the most; a bone whose own vertices span less than `minBoneSize` (meters, `0.15` by
default) joins its parent, and the vertices of each remaining bone get a capsule along their
longest spread. The joint turns about the line from the bone to its capsule, with swing and twist
limits of 45 degrees. The limits are measured from the model's rest pose, the one it shows
without animation: tune them per part for knees and elbows.

---

### getPartBone

* `Entity getPartBone(size_t part)`

The bone entity of a part, found by the part's bone name.

---

### isPartKinematic / setPartKinematic

* `bool isPartKinematic(Entity bone)`
* `void setPartKinematic(Entity bone, bool kinematic)`

A kinematic part follows the animation in every mode. With the pelvis kinematic, a `POWERED` or
`DYNAMIC` ragdoll stays up and only its limbs react to hits, as with Unreal's simulation of the
bodies below a bone or Godot's partial simulation.

---

### applyImpulse

* `void applyImpulse(const Vector3& impulse)`
* `void applyImpulse(Entity bone, const Vector3& impulse)`
* `void applyImpulse(Entity bone, const Vector3& impulse, const Vector3& point)`

With only an impulse, the whole ragdoll takes it, shared by its parts by mass. With a bone, that
part takes it, at its center of mass or at a world `point`, such as where a ray hit. After a
mode switch inside a physics callback, the push waits for the switch at the end of the step.

---

### getPosition / getLinearVelocity

* `Vector3 getPosition(Entity bone)`
* `Vector3 getLinearVelocity(Entity bone)`

The body of a part, where its bone is, as of the last fixed step. The bone is drawn
[between steps](../../manual/physics.md#smooth-motion-between-steps), so a camera that follows a part
reads `Object(scene, bone).getWorldPosition()` instead (`Object(self.scene, bone):getWorldPosition()`
in Lua).

---

### getRootPosition

* `Vector3 getRootPosition()`

The body of the first part, the pelvis of a character, as of the last fixed step: where to stand
it up after a fall. A camera that follows the ragdoll reads the world position of that part's
bone instead, which is drawn [between steps](../../manual/physics.md#smooth-motion-between-steps).

---

### load

* `void load()`

Builds the ragdoll again from its parts, on the bones' current pose. The physics system builds
it on its own once the model's bones exist, and again when the parts, the mass or the entity's
scale change.

It also puts the ragdoll somewhere, in every mode. Parts that follow the animation are carried
to a model that jumped and throw what they touch. After `load` they are there at once, without a
speed:

=== "C++"

    ```cpp
    model.setPosition(spawnPoint);
    ragdoll.load();
    ```

=== "Lua"

    ```lua
    model.position = spawnPoint
    ragdoll:load()
    ```

## Contacts

A part's contacts reach `onContactAdded3D` and the other 3D contact events as a
[Collider3D](collider3d.md) on its bone, for which `isRagdoll3D()` is true; `getRagdoll3D()`
gives the ragdoll. Ray casts return the bone entity. A [Character3D](character3d.md) on the
model, or on an entity above it, walks through its own parts, and its inner body lets them fall.

## See also

- [Physics — 3D ragdolls](../../manual/physics.md#3d-ragdolls)
- [Ragdoll3DComponent](ragdoll3dcomponent.md)
- [SoftBody3D](softbody3d.md)
