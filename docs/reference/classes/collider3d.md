---
description: Collider3D API reference — a Body3D, a Character3D or a ragdoll part, the two sides of the 3D contact events.
---

# Collider3D

## Description

`Collider3D` is what an entity is in the 3D physics world: a [Body3D](body3d.md), a
[Character3D](character3d.md), or the bone of a [ragdoll](ragdoll3d.md) part. It is the base
class of the first two, and the type of the two sides of the 3D contact events and of
`shouldCollide3D`, so one handler serves bodies, characters and ragdolls: ask the side what it
is, then use its own handle.

An entity with both a Body3D and a Character3D counts as its body. The character's inner body
is reported to nobody, so a side always matches the component that touched.

In Lua the sides arrive as the Body3D or the Character3D itself, with all of its own
properties and methods, and `isCharacter3D()` tells them apart. A ragdoll part arrives as a
`Collider3D`, and `isRagdoll3D()` tells it apart.

**Inherits:** [EntityHandle](entityhandle.md)

=== "C++"

    ```cpp
    void Spring::onContactAdded(Collider3D colliderA, Collider3D colliderB, Contact3D contact){
        if (colliderA.getEntity() != entity && colliderB.getEntity() != entity) return;
        Collider3D other = (colliderA.getEntity() == entity) ? colliderB : colliderA;
        if (other.isCharacter3D()){
            other.getCharacter3D().jump(8.0f);
        }else if (other.isBody3D()){
            launched.push_back(other.getEntity()); // bodies can't change during the step
        }
    }

    void Spring::onFixedUpdate(){
        for (Entity body : launched){
            Body3D(getScene(), body).setLinearVelocity(Vector3(0, 8, 0));
        }
        launched.clear();
    }
    ```

=== "Lua"

    ```lua
    function Spring:onContactAdded(colliderA, colliderB, contact)
        if colliderA.entity ~= self.entity and colliderB.entity ~= self.entity then return end
        local other = colliderA.entity == self.entity and colliderB or colliderA
        if other:isCharacter3D() then
            other:jump(8)
        elseif other:isBody3D() then
            table.insert(self.launched, other) -- bodies can't change during the step
        end
    end

    function Spring:onFixedUpdate()
        for _, body in ipairs(self.launched) do
            body.linearVelocity = Vector3(0, 8, 0)
        end
        self.launched = {}
    end
    ```

### Properties

| Type | Name | Languages |
| --- | --- | --- |
| Vector3 | [position](#position) | C++ \| Lua |
| Vector3 | [linearVelocity](#linearvelocity) | C++ \| Lua |

### Methods

| Returns | Name | Languages |
| --- | --- | --- |
| bool | [isBody3D](#isbody3d-ischaracter3d) | C++ \| Lua |
| bool | [isCharacter3D](#isbody3d-ischaracter3d) | C++ \| Lua |
| bool | [isRagdoll3D](#isragdoll3d-getragdoll3d) | C++ \| Lua |
| [Body3D](body3d.md) | [getBody3D](#getbody3d-getcharacter3d) | C++ \| Lua |
| [Character3D](character3d.md) | [getCharacter3D](#getbody3d-getcharacter3d) | C++ \| Lua |
| [Ragdoll3D](ragdoll3d.md) | [getRagdoll3D](#isragdoll3d-getragdoll3d) | C++ \| Lua |
| [Object](object.md) | [getAttachedObject](#getattachedobject) | C++ \| Lua |

## Contact events

| Event | Signature |
| --- | --- |
| `onContactAdded3D` / `onContactPersisted3D` | `void(Collider3D, Collider3D, Contact3D)` |
| `onContactRemoved3D` | `void(Collider3D, Collider3D, unsigned long, unsigned long)` |
| `shouldCollide3D` | `bool(Collider3D, Collider3D, Vector3, CollideShapeResult3D)` |

What a character walks into, such as the floor, a wall or a crate, reaches these events
from its own movement, with or without an inner body. `shouldCollide3D` decides that too: return
`false` and the character walks through. In those contacts the character is the first side,
the normal points from it to the body, and there is a single contact point. Changing the
friction, restitution or sensor setting of such a contact has no effect.

Sensors find a character through its
[inner body](character3d.md#contacts-and-the-inner-body), so they see it only with Inner Body
on. Two characters block each other without a contact event. `onBodyActivated3D` and
`onBodyDeactivated3D` keep their [Body3D](body3d.md) and skip characters.

In `onContactRemoved3D` Jolt holds both bodies, so use the sides there only to know which
entities parted. Reading a side's position or velocity trips a Jolt assertion in debug builds.
See [What a 3D callback may do](../../manual/physics.md#what-a-3d-callback-may-do).

## Property details

### position

* `Vector3 getPosition()`

Where the body or the character is in the world as of the last fixed step, as its own `position`
reads it, or the ragdoll part's body. The entity is drawn
[between steps](../../manual/physics.md#smooth-motion-between-steps), so a camera that follows it
reads `getAttachedObject().getWorldPosition()` instead
(`collider:getAttachedObject():getWorldPosition()` in Lua). It is read-only here: move it
through [getBody3D](#getbody3d-getcharacter3d) or [getCharacter3D](#getbody3d-getcharacter3d).

---

### linearVelocity

* `Vector3 getLinearVelocity()`

How fast the body or the character moves, in meters per second, as its own `linearVelocity`
reads it. It is read-only here.

## Method details

### isBody3D / isCharacter3D

* `bool isBody3D()`
* `bool isCharacter3D()`

Which one the entity is. An entity with both components is a body, so at most one of them is
`true`; both are `false` for an entity with neither.

---

### getBody3D / getCharacter3D

* `Body3D getBody3D()`
* `Character3D getCharacter3D()`

The handle of the same entity as a body or as a character. Unlike
[Object](object.md#getbody3d), neither adds a component, so check
[isBody3D or isCharacter3D](#isbody3d-ischaracter3d) first: the methods of a handle whose
component is missing fail.

---

### isRagdoll3D / getRagdoll3D

* `bool isRagdoll3D()`
* `Ragdoll3D getRagdoll3D()`

A ragdoll part is reported on the entity of its bone. `isRagdoll3D()` is true for a bone whose
model has a ragdoll, and `getRagdoll3D()` returns that ragdoll, the handle of the model entity.
The bone itself is this side's entity, for [Ragdoll3D::applyImpulse](ragdoll3d.md#applyimpulse)
and the part getters.

---

### getAttachedObject

* `Object getAttachedObject()`

Returns the [Object](object.md) that owns the body or the character.
