---
description: Ragdoll2D API reference — Box2D bodies on the bones of a 2D skeleton, joined by revolute joints.
---

# Ragdoll2D

## Description

`Ragdoll2D` puts a Box2D body on the [2D bones](bone2d.md) under an entity, each joined to the
part of the nearest bone above it by a revolute joint with limits, so a character can fall
limp, be pushed and hold a pose against hits. See
[2D Skeletons](../../manual/2d-skeletons.md#2d-ragdolls).

The ragdoll is a [Ragdoll2DComponent](ragdoll2dcomponent.md) on the entity the bones are under,
added with **New component → 2D Ragdoll**. It comes with a capsule along every named bone;
**Generate Parts**, or [generateParts](#generateparts), fits them again.

| Mode | The bodies | The bones |
| --- | --- | --- |
| `KINEMATIC` | follow the animation, pushing what they meet | animated |
| `DYNAMIC` | fall limp | follow the bodies |
| `POWERED` | fall, while their joints spring to the animated pose | follow the bodies |

The bones are written after the animation and the [IK](ik2d.md), so a clip can keep playing
underneath: it is the pose a `POWERED` ragdoll springs to.

**Inherits:** [EntityHandle](entityhandle.md)

=== "C++"

    ```cpp
    Ragdoll2D ragdoll(scene, entity);

    // knocked out: falls with the push of the hit
    ragdoll.setMode(Ragdoll2DMode::DYNAMIC);
    ragdoll.applyImpulse(head, direction * 2.0f);
    ```

=== "Lua"

    ```lua
    local ragdoll = Ragdoll2D(self.scene, self.entity)

    ragdoll.mode = Ragdoll2DMode.DYNAMIC
    ragdoll:applyImpulse(head, direction * 2)
    ```

### Properties

| Type | Name | Default | Languages |
| --- | --- | --- | --- |
| [Ragdoll2DMode](#ragdoll2dmode) | [mode](#mode) | `DYNAMIC` | C++ \| Lua |
| float | [mass](#mass) | `1` | C++ \| Lua |
| float | friction | `0.5` | C++ \| Lua |
| float | restitution | `0` | C++ \| Lua |
| float | gravityScale | `1` | C++ \| Lua |
| uint16_t | [categoryBitsFilter](#categorybitsfilter-maskbitsfilter) | `1` | C++ \| Lua |
| uint16_t | [maskBitsFilter](#categorybitsfilter-maskbitsfilter) | `0xFFFF` | C++ \| Lua |
| float | [motorFrequency](#motorfrequency-motordamping-jointfriction) | `8` | C++ \| Lua |
| float | [motorDamping](#motorfrequency-motordamping-jointfriction) | `1` | C++ \| Lua |
| float | [jointFriction](#motorfrequency-motordamping-jointfriction) | `0` | C++ \| Lua |

### Methods

| Type | Name | Languages |
| --- | --- | --- |
| void | [load](#load) | C++ \| Lua |
| void | [generateParts](#generateparts) | C++ \| Lua |
| size_t | getNumParts | C++ \| Lua |
| Entity | getPartBone | C++ \| Lua |
| bool | [isPartKinematic](#ispartkinematic-setpartkinematic) | C++ \| Lua |
| void | [setPartKinematic](#ispartkinematic-setpartkinematic) | C++ \| Lua |
| void | [applyImpulse](#applyimpulse) | C++ \| Lua |
| void | [setLinearVelocity](#setlinearvelocity-getlinearvelocity) | C++ \| Lua |
| Vector2 | [getLinearVelocity](#setlinearvelocity-getlinearvelocity) | C++ \| Lua |
| Vector2 | [getPosition](#getposition-getrootposition) | C++ \| Lua |
| Vector2 | [getRootPosition](#getposition-getrootposition) | C++ \| Lua |
| void | setBitsFilter | C++ \| Lua |
| [Ragdoll2DComponent](ragdoll2dcomponent.md)& | getRagdoll2DComponent | Lua |

## Enumerations

### Ragdoll2DMode

`KINEMATIC`, `DYNAMIC`, `POWERED`, as in the table above.

### Ragdoll2DShape

`CAPSULE`, `BOX`, `CIRCLE`: the shape of a [part](ragdoll2dcomponent.md#ragdoll2dpart).

## Property details

### mode

* *Setter*: void **setMode**([Ragdoll2DMode](#ragdoll2dmode) mode)
* *Getter*: [Ragdoll2DMode](#ragdoll2dmode) **getMode**() const

Switched without a rebuild, before the frame's animation when set in a script's update, else at
the next physics step. Bodies let go by a switch from
`KINEMATIC` keep the speed the animation gave them. A switch to `POWERED`, also from
`DYNAMIC` after a fall, springs the joints to the last pose the animation gave, as does a change
of the motor settings.

---

### mass

In kg, shared by the parts by their area. The default suits a character of about 128 points among
[bodies](body2d.md) of the default density, where a box of 64 by 64 points weighs 1 kg too. A change
rebuilds the ragdoll. The setters of `friction`, `restitution` and the filter bits change it without
a rebuild, so a falling ragdoll keeps its speed. Set inside `preSolve2D` or `shouldCollide2D`, which
run mid-step, they rebuild it at the next physics step, and so does a change in the editor.

---

### categoryBitsFilter / maskBitsFilter

What the parts are and what they collide with, as the bits of a
[Body2D](body2d.md#setbitsfilter) shape. In the editor they are the **Category** and **Mask**
rows under **Collision**. The parts of one ragdoll never collide with each other. They raise
no contact or sensor events, but a 2D ray cast with the 2D body filter hits them and returns
the bone of the part.

---

### motorFrequency / motorDamping / jointFriction

`motorFrequency`, in hertz, and `motorDamping` set how the joints of a `POWERED` ragdoll spring
to the animated pose: a higher frequency follows it closer. `jointFriction` is the torque, in
N m, the joints resist turning with in every simulated mode.

---

## Method details

### load

* `void load()`

Builds the bodies now instead of at the next physics step. Parts changed on a built ragdoll,
in the editor or from code with `needReloadRagdoll`, build it again with the old bodies
destroyed.

It also puts the ragdoll somewhere, in every mode. Parts that follow the animation are carried to
a skeleton that jumped and throw what they touch. After `setPosition` on its object and `load`
they are there at once, without a speed.

---

### generateParts

* `void generateParts()`
* `void generateParts(float minBoneSize)`

Replaces the parts with a capsule along every named bone under the entity. Bones shorter than
`minBoneSize`, in points, get none and hang from the part above.

---

### isPartKinematic / setPartKinematic

* `bool isPartKinematic(Entity bone) const`
* `void setPartKinematic(Entity bone, bool kinematic)`

A kinematic part follows the animation in every mode, as a pelvis that keeps a hit character up.
Under a part that falls it holds where the animation puts it, the bodies above it taken at their
animated pose, so a hand on a ledge stays and the body hangs from it. Switched while the ragdoll
falls, it holds where it is until the animation moves it. However fast it moves, the other parts
stay on their joints: one left behind is put back on its joint after the step.

---

### applyImpulse

* `void applyImpulse(const Vector2& impulse)`
* `void applyImpulse(Entity bone, const Vector2& impulse)`
* `void applyImpulse(Entity bone, const Vector2& impulse, const Vector2& point)`

With only an impulse, the parts share it by their mass, so the ragdoll moves as one. With a
bone, that part takes it, at its center of mass or at a world `point`. A push given in
`KINEMATIC` mode waits for a mode that simulates, so it can be given together with the switch;
the latest 64 are kept.

---

### setLinearVelocity / getLinearVelocity

* `void setLinearVelocity(const Vector2& linearVelocity)`
* `Vector2 getLinearVelocity(Entity bone) const`

In points per second, like positions: of every part, or read from the part on a bone. Like
`gravityScale`, it cannot be set from a physics callback while the world steps, which logs an
error.

---

### getPosition / getRootPosition

* `Vector2 getPosition(Entity bone) const`
* `Vector2 getRootPosition() const`

Where the part on a bone is, or the first part of the ragdoll, the pelvis of a character. The
entity of the ragdoll does not move with its bodies.
