---
description: Object API reference — transform, hierarchy, visibility, billboards, and physics bodies.
---

# Object

## Description

`Object` is the base class for all scene objects. It wraps an ECS entity and exposes the transform (position, rotation, scale), parent–child hierarchy, visibility, billboard orientation, and shortcuts to the physics body attachments.

**Inherits:** [EntityHandle](entityhandle.md)

=== "C++"

    ```cpp
    #include "Doriax.h"
    using namespace doriax;

    Sprite sprite(&scene);
    sprite.setPosition(100.0f, 200.0f, 0.0f);
    sprite.setVisible(true);
    ```

=== "Lua"

    ```lua
    local sprite = Sprite(scene)
    sprite.position = Vector3(100, 200, 0)
    sprite.visible = true
    ```

### Properties

| Type | Name | Default | Languages |
| --- | --- | --- | --- |
| Vector3 | [position](#position) | `(0,0,0)` | C++ \| Lua |
| Quaternion | [rotation](#rotation) | identity | C++ \| Lua |
| Vector3 | [scale](#scale) | `(1,1,1)` | C++ \| Lua |
| bool | [visible](#visible) | `true` | C++ \| Lua |
| bool | [visibleInHierarchy](#visibleinhierarchy) | `true` | C++ \| Lua (read-only) |
| uint32_t | [layers](#layers) | `0` | C++ \| Lua |
| uint32_t | [layersInHierarchy](#layers) | `1` | C++ \| Lua (read-only) |
| bool | [billboard](#billboard) | `false` | C++ \| Lua |
| bool | [fakeBillboard](#fakebillboard) | `false` | C++ \| Lua |
| bool | [cylindricalBillboard](#cylindricalbillboard) | `false` | C++ \| Lua |
| Quaternion | [billboardRotation](#billboardrotation) | identity | C++ \| Lua |
| Matrix4 | [localMatrix](#localmatrix) | identity | C++ \| Lua |
| Matrix4 | [modelMatrix](#modelmatrix) | — | C++ \| Lua (read-only) |
| Matrix4 | [normalMatrix](#normalmatrix) | — | C++ \| Lua (read-only) |

### Methods

| Returns | Name | Languages |
| --- | --- | --- |
| void | [addChild](#addchild) | C++ \| Lua |
| void | [removeChild](#removechild) | C++ \| Lua |
| void | [removeParent](#removeparent) | C++ \| Lua |
| void | [moveToTop](#movetotop-moveup-movedown-movetobottom) | C++ \| Lua |
| void | [moveUp](#movetotop-moveup-movedown-movetobottom) | C++ \| Lua |
| void | [moveDown](#movetotop-moveup-movedown-movetobottom) | C++ \| Lua |
| void | [moveToBottom](#movetotop-moveup-movedown-movetobottom) | C++ \| Lua |
| void | [setPosition](#setposition) | C++ \| Lua |
| Vector3 | [getPosition](#setposition) | C++ |
| Vector3 | [getWorldPosition](#getworldposition) | C++ \| Lua |
| void | [setRotation](#setrotation) | C++ \| Lua |
| Quaternion | [getRotation](#setrotation) | C++ |
| Quaternion | [getWorldRotation](#setrotation) | C++ \| Lua |
| void | [setScale](#setscale) | C++ \| Lua |
| Vector3 | [getScale](#setscale) | C++ |
| Vector3 | [getWorldScale](#setscale) | C++ \| Lua |
| void | [setVisible](#setvisible) | C++ |
| bool | [isVisible](#setvisible) | C++ |
| bool | [isVisibleInHierarchy](#visibleinhierarchy) | C++ |
| void | [setLayers](#layers) | C++ |
| uint32_t | [getLayers](#layers) | C++ |
| uint32_t | [getLayersInHierarchy](#layers) | C++ |
| void | [setBillboard](#setbillboard) | C++ \| Lua |
| bool | [isBillboard](#billboard) | C++ |
| void | [setFakeBillboard](#fakebillboard) | C++ |
| bool | [isFakeBillboard](#fakebillboard) | C++ |
| void | [setCylindricalBillboard](#cylindricalbillboard) | C++ |
| bool | [isCylindricalBillboard](#cylindricalbillboard) | C++ |
| void | [setBillboardRotation](#billboardrotation) | C++ \| Lua |
| Quaternion | [getBillboardRotation](#billboardrotation) | C++ |
| void | [setLocalMatrix](#localmatrix) | C++ |
| Matrix4 | [getLocalMatrix](#localmatrix) | C++ |
| Matrix4 | [getModelMatrix](#modelmatrix) | C++ |
| Matrix4 | [getNormalMatrix](#normalmatrix) | C++ |
| void | [updateTransform](#updatetransform) | C++ \| Lua |
| [IK3D](ik3d.md) | [getIK3D](#getik3d) | C++ \| Lua |
| void | [removeIK3D](#removeik3d) | C++ \| Lua |
| [Body2D](body2d.md) | [getBody2D](#getbody2d) | C++ \| Lua |
| void | [removeBody2D](#removebody2d) | C++ \| Lua |
| [Ragdoll2D](ragdoll2d.md) | [getRagdoll2D](#getragdoll2d) | C++ \| Lua |
| void | [removeRagdoll2D](#removeragdoll2d) | C++ \| Lua |
| [Character2D](character2d.md) | [getCharacter2D](#getcharacter2d) | C++ \| Lua |
| void | [removeCharacter2D](#removecharacter2d) | C++ \| Lua |
| [Body3D](body3d.md) | [getBody3D](#getbody3d) | C++ \| Lua |
| void | [removeBody3D](#removebody3d) | C++ \| Lua |
| [Character3D](character3d.md) | [getCharacter3D](#getcharacter3d) | C++ \| Lua |
| void | [removeCharacter3D](#removecharacter3d) | C++ \| Lua |
| [SoftBody3D](softbody3d.md) | [getSoftBody3D](#getsoftbody3d) | C++ \| Lua |
| void | [removeSoftBody3D](#removesoftbody3d) | C++ \| Lua |
| [Ragdoll3D](ragdoll3d.md) | [getRagdoll3D](#getragdoll3d) | C++ \| Lua |
| void | [removeRagdoll3D](#removeragdoll3d) | C++ \| Lua |
| [Vehicle3D](vehicle3d.md) | [getVehicle3D](#getvehicle3d) | C++ \| Lua |
| void | [removeVehicle3D](#removevehicle3d) | C++ \| Lua |
| [Ray](ray.md) | [getRay](#getray) | C++ \| Lua |
| [Transform](transform.md) | `getTransform` | Lua |

## Property details

### position

* *Setter:* `void setPosition(Vector3 position)`
* *Setter:* `void setPosition(float x, float y, float z)`
* *Setter:* `void setPosition(float x, float y)` *(2D shorthand, z = 0)*
* *Getter:* `Vector3 getPosition() const`

Local position relative to the parent object (or world origin if no parent). Changing position does not automatically update children — that is handled by the scene's transform system each frame.

On an entity with a physics body this is not the way to move it from `onFixedUpdate` — see [Body2D](body2d.md#position-angle) / [Body3D](body3d.md#position-rotation) `position`.

!!! note "Returns a copy"
    `obj.position.y = 2` changes only the copy, not the object; assign the whole value
    back. The same goes for `rotation` and `scale` — see
    [Changing one component of a property](../../manual/math-and-utilities.md#changing-one-component-of-a-property).

=== "C++"

    ```cpp
    obj.setPosition(100.0f, 0.0f, -50.0f);
    Vector3 pos = obj.getPosition();
    ```

=== "Lua"

    ```lua
    obj.position = Vector3(100, 0, -50)
    local pos = obj.position   -- a copy
    pos.y = 10
    obj.position = pos         -- assigning it back moves the object
    ```

---

### rotation

* *Setter:* `void setRotation(Quaternion rotation)`
* *Setter:* `void setRotation(float xAngle, float yAngle, float zAngle)` *(Euler angles in degrees when `Engine::useDegrees` is true)*
* *Getter:* `Quaternion getRotation() const`

Local rotation relative to the parent. The Euler overload uses the same default as
`Quaternion(x, y, z)` — **ZYX** order (see [Quaternion](quaternion.md#fromeuler)).

=== "C++"

    ```cpp
    obj.setRotation(0.0f, 45.0f, 0.0f);  // 45° around Y (ZYX order)
    ```

=== "Lua"

    ```lua
    obj.rotation = Quaternion(0, 45, 0)
    ```

---

### scale

* *Setter:* `void setScale(Vector3 scale)`
* *Setter:* `void setScale(float factor)` *(uniform scale)*
* *Getter:* `Vector3 getScale() const`

Local scale relative to the parent.

---

### visible

* *Setter:* `void setVisible(bool visible)`
* *Getter:* `bool isVisible() const`

Hides or shows the object. Its children are hidden with it but keep their own flag, so showing the object again shows only the children that are visible themselves. `setVisibleOnly` is gone for the same reason: `setVisible` no longer touches the children's flags, so call it instead.

Scenes saved by earlier editors, where showing a parent made all its children visible, are converted when opened: the children of a hidden entity are made visible, so showing it brings them back as before.

---

### visibleInHierarchy

* *Getter:* `bool isVisibleInHierarchy() const`

`true` when the object and all of its ancestors are visible. The render system refreshes it on each update, so right after a `setVisible` call it still holds the previous value.

---

### layers

* *Setter:* `void setLayers(uint32_t layers)`
* *Getter:* `uint32_t getLayers() const`
* *layersInHierarchy Getter:* `uint32_t getLayersInHierarchy() const`

The render layers of the object, one bit each, bit 0 being layer 1. A [Camera](camera.md#cullmask) draws the object when its `cullMask` shares a layer with it, so a render-to-texture camera can show only some objects, such as the icons of a minimap.

`0`, the default, follows the parent, and an object with no parent is on layer 1, which every camera draws by default. So setting the layers of a [Model](model.md) or of a group moves its parts and children with it, including the ones added later, while a child with layers of its own keeps them and passes them on. `layersInHierarchy` is the result, the layers the object is drawn on: like [visibleInHierarchy](#visibleinhierarchy), the render system refreshes it on each update.

Layers only choose what each camera draws; see [Render layers](../../manual/rendering-pipeline.md#render-layers) for shadows, reflections, probes and UI input.

=== "C++"

    ```cpp
    playerIcon.setLayers(1 << 1); // layer 2 only
    ```

=== "Lua"

    ```lua
    playerIcon.layers = 1 << 1 -- layer 2 only
    ```

---

### billboard

* *Setter:* `void setBillboard(bool billboard)`
* *Getter:* `bool isBillboard() const`

When `true`, the object's orientation is overridden each frame so it always faces the active camera. Position and scale are unaffected. Its shadow faces the light unless [Mesh.shadowsBillboard](mesh.md#shadowsbillboard) is off.

---

### fakeBillboard

* *Setter:* `void setFakeBillboard(bool fakeBillboard)`
* *Getter:* `bool isFakeBillboard() const`

Fake billboard rotates the object to face the camera while keeping the local `position` offset in world space. Unlike a true billboard, the object moves as its parent moves but stays facing the camera.

---

### cylindricalBillboard

* *Setter:* `void setCylindricalBillboard(bool cylindricalBillboard)`
* *Getter:* `bool isCylindricalBillboard() const`

Constrains billboard rotation to the Y axis only (vertical axis). The object faces the camera horizontally but does not tilt up or down.

---

### billboardRotation

* *Setter:* `void setBillboardRotation(Quaternion rotation)`
* *Setter:* `void setBillboardRotation(float xAngle, float yAngle, float zAngle)`
* *Getter:* `Quaternion getBillboardRotation() const`

An additional rotation applied on top of the billboard face-camera rotation. Use to offset or spin billboard sprites.

---

### localMatrix

* *Setter:* `void setLocalMatrix(Matrix4 localMatrix)`
* *Getter:* `Matrix4 getLocalMatrix() const`

Provides direct access to the local-space transform matrix. Setting this overrides position/rotation/scale decomposed values. Useful for loading pre-computed transforms from GLTF animations or procedural geometry.

---

### modelMatrix

* *Getter:* `Matrix4 getModelMatrix() const`

Read-only world-space transform matrix, computed from the full parent chain. Updated by the transform system every frame.

---

### normalMatrix

* *Getter:* `Matrix4 getNormalMatrix() const`

Inverse transpose of the model matrix. Used in shaders to correctly transform surface normals when non-uniform scale is applied.

## Method details

### addChild

* `void addChild(Object* child)`
* `void addChild(Entity child)`

Attaches `child` to this object's transform hierarchy. The child's `position`, `rotation`, and `scale` become relative to this object.

An object cannot become a child of itself or of one of its own descendants, since the hierarchy would loop. Such a call logs an error and leaves the hierarchy as it was.

=== "C++"

    ```cpp
    Sprite parent(&scene);
    Sprite child(&scene);
    parent.addChild(&child);
    ```

=== "Lua"

    ```lua
    local parent = Sprite(scene)
    local child  = Sprite(scene)
    parent:addChild(child)
    ```

---

### removeChild

* `void removeChild(Object* child)`
* `void removeChild(Entity child)`

Detaches `child` from this hierarchy. The child's world transform is preserved by converting it back to world-space values.

---

### removeParent

* `void removeParent()`

Detaches this object from its parent and re-parents it to the scene root. The world transform is preserved.

---

### moveToTop / moveUp / moveDown / moveToBottom

Control the draw/update order of this object among its siblings.

* **moveToTop** — Drawn last (on top of siblings).
* **moveUp** — Moves one position toward the top.
* **moveDown** — Moves one position toward the bottom.
* **moveToBottom** — Drawn first (behind siblings).

=== "C++"

    ```cpp
    sprite.moveToTop();
    ```

=== "Lua"

    ```lua
    sprite:moveToTop()
    ```

---

### setPosition

* `void setPosition(Vector3 position)`
* `void setPosition(float x, float y, float z)`
* `void setPosition(float x, float y)`

Sets local position. See [position](#position) property.

An object with a **kinematic** body is carried there by it, with a velocity. To put both there at
once, use `setPosition` of the body instead. See [Moving a body](../../manual/physics.md#moving-a-body).

---

### getWorldPosition

* `Vector3 getWorldPosition() const`

Returns the position of this object in world space, taking the full parent chain into account.

---

### setRotation

* `void setRotation(Quaternion rotation)`
* `void setRotation(float xAngle, float yAngle, float zAngle)`

Sets local rotation. See [rotation](#rotation) property.

---

### getWorldRotation

* `Quaternion getWorldRotation() const`

Returns the combined world-space rotation after applying all parent rotations.

---

### setScale

* `void setScale(Vector3 scale)`
* `void setScale(float factor)`

Sets local scale. The single-float overload applies uniform scale on all axes.

---

### getWorldScale

* `Vector3 getWorldScale() const`

Returns the effective world-space scale, multiplied through the parent chain.

---

### setVisible

* `void setVisible(bool visible)`
* `bool isVisible() const`

Shows or hides this object. Descendants are hidden with it but keep their own `visible` flag.

---

### setBillboard

* `void setBillboard(bool billboard, bool fake, bool cylindrical)`
* `void setBillboard(bool billboard)`

Enables billboard mode. The three-argument overload allows setting `fake` and `cylindrical` flags in a single call. See [billboard](#billboard), [fakeBillboard](#fakebillboard), and [cylindricalBillboard](#cylindricalbillboard).

---

### updateTransform

* `void updateTransform()`

Forces an immediate recalculation of the world transform. The engine handles this automatically each frame; call only when you need an up-to-date transform outside the normal update order. Writing a transform from `onFixedUpdate` is one such case: the physics step reads the world transform, which is otherwise only refreshed once per frame.

---

### getIK3D

* `IK3D getIK3D()`

Returns the [IK3D](ik3d.md) handle for this object, the chains of the bones under it, a model
most often. Creates the IK component if it does not already exist.

---

### removeIK3D

* `void removeIK3D()`

Removes the IK component; the bones get the pose under it back next frame.

---

### getBody2D

* `Body2D getBody2D()`

Returns the [Body2D](body2d.md) physics handle for this object. Creates the body component if it does not already exist.

=== "C++"

    ```cpp
    Body2D body = sprite.getBody2D();
    body.createBoxShape(64.0f, 64.0f);
    body.setType(BodyType::DYNAMIC);
    body.load();
    ```

=== "Lua"

    ```lua
    local body = sprite:getBody2D()
    body:createBoxShape(64, 64)
    body.type = BodyType.DYNAMIC
    body:load()
    ```

---

### removeBody2D

* `void removeBody2D()`

Destroys the 2D physics body attached to this object.

---

### getRagdoll2D

* `Ragdoll2D getRagdoll2D()`

Returns the [Ragdoll2D](ragdoll2d.md) handle for this object, the entity its
[2D bones](bone2d.md) are under. Creates the ragdoll component if it does not already exist;
its parts come from [generateParts](ragdoll2d.md#generateparts).

=== "C++"

    ```cpp
    Ragdoll2D ragdoll = fighter.getRagdoll2D();
    ragdoll.generateParts();
    ragdoll.setMode(Ragdoll2DMode::KINEMATIC);
    ```

=== "Lua"

    ```lua
    local ragdoll = fighter:getRagdoll2D()
    ragdoll:generateParts()
    ragdoll.mode = Ragdoll2DMode.KINEMATIC
    ```

---

### removeRagdoll2D

* `void removeRagdoll2D()`

Destroys the 2D ragdoll attached to this object, and its bodies.

---

### getBody3D

* `Body3D getBody3D()`

Returns the [Body3D](body3d.md) physics handle for this object. Creates the body component if it does not already exist.

---

### removeBody3D

* `void removeBody3D()`

Destroys the 3D physics body attached to this object.

---

### getCharacter2D

* `Character2D getCharacter2D()`

Returns the [Character2D](character2d.md) handle for this object. Creates the character component if it does not already exist. An object with a [Body2D](body2d.md) cannot have one.

---

### removeCharacter2D

* `void removeCharacter2D()`

Removes the 2D character from this object.

---

### getCharacter3D

* `Character3D getCharacter3D()`

Returns the [Character3D](character3d.md) handle for this object. Creates the character component if it does not already exist.

---

### removeCharacter3D

* `void removeCharacter3D()`

Destroys the 3D character attached to this object.

---

### getSoftBody3D

* `SoftBody3D getSoftBody3D()`

Returns the [SoftBody3D](softbody3d.md) handle for this object, which makes its mesh soft.
Creates the soft body component if it does not already exist.

---

### removeSoftBody3D

* `void removeSoftBody3D()`

Destroys the 3D soft body attached to this object and gives its mesh the rest shape back.

---

### getRagdoll3D

* `Ragdoll3D getRagdoll3D()`

Returns the [Ragdoll3D](ragdoll3d.md) handle for this object, a model. Creates the ragdoll
component if it does not already exist; its parts come from
[generateParts](ragdoll3d.md#generateparts).

---

### removeRagdoll3D

* `void removeRagdoll3D()`

Destroys the 3D ragdoll attached to this object.

---

### getVehicle3D

* `Vehicle3D getVehicle3D()`

Returns the [Vehicle3D](vehicle3d.md) handle for this object. Creates the vehicle component if it does not already exist, with no axles: add them with [findWheels](vehicle3d.md#findwheels) or [addAxle](vehicle3d.md#axles).

---

### removeVehicle3D

* `void removeVehicle3D()`

Removes the 3D vehicle of this object. Its body stays.

---

### getRay

* `Ray getRay(Vector3 direction)`

Constructs a [Ray](ray.md) originating from this object's world position in the given world-space direction. Useful for raycasting from an object's location.

=== "C++"

    ```cpp
    Ray ray = obj.getRay(Vector3(0, -1, 0));  // ray pointing down
    ```

=== "Lua"

    ```lua
    local ray = obj:getRay(Vector3(0, -1, 0))
    ```
