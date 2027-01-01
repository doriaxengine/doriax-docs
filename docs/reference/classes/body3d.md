---
description: Body3D API reference — 3D physics body powered by Jolt Physics, shapes, forces, constraints, buoyancy, and contacts.
---

# Body3D

## Description

`Body3D` is the 3D rigid-body handle built on top of the **Jolt Physics** library. Obtain one by calling `object.getBody3D()`. Create one or more shapes, set the body type and material properties, then call `load()` to register with the physics world. The body transform is synchronized with the parent [Object](object.md) each physics step.

**Inherits:** [Collider3D](collider3d.md)

=== "C++"

    ```cpp
    Mesh cube(&scene);
    cube.setTexture("textures/box.png");

    Body3D body = cube.getBody3D();
    body.createBoxShape(1.0f, 1.0f, 1.0f);
    body.setType(BodyType::DYNAMIC);
    body.load();
    ```

=== "Lua"

    ```lua
    local cube = Mesh(scene)
    cube:setTexture("textures/box.png")

    local body = cube:getBody3D()
    body:createBoxShape(1, 1, 1)
    body.type = BodyType.DYNAMIC
    body:load()
    ```

### Properties

| Type | Name | Default | Languages |
| --- | --- | --- | --- |
| [BodyType](#bodytype) | [type](#type) | `STATIC` | C++ \| Lua |
| [Body3DMotionQuality](#body3dmotionquality) | [motionQuality](#motionquality) | `DISCRETE` | C++ \| Lua |
| Vector3 | [position](#position-rotation) | — | C++ \| Lua |
| Quaternion | [rotation](#position-rotation) | — | C++ \| Lua |
| float | [mass](#mass) | — | C++ \| Lua |
| Vector3 | [centerOfMass](#centerofmass) | — | C++ \| Lua |
| float | [gravityFactor](#gravityfactor) | `1.0` | C++ \| Lua |
| float | [buoyancy](#buoyancy) | `0.0` | C++ \| Lua |
| float | [waterDrag](#buoyancy) | `0.5` | C++ \| Lua |
| float | [waterAngularDrag](#buoyancy) | `0.01` | C++ \| Lua |
| float | [friction](#friction-restitution) | `0.2` | C++ \| Lua |
| float | [restitution](#friction-restitution) | `0.0` | C++ \| Lua |
| Vector3 | [linearVelocity](#linearvelocity-angularvelocity) | `(0,0,0)` | C++ \| Lua |
| Vector3 | [angularVelocity](#linearvelocity-angularvelocity) | `(0,0,0)` | C++ \| Lua |
| float | [linearDamping](#lineardamping-angulardamping) | `0.05` | C++ \| Lua |
| float | [angularDamping](#lineardamping-angulardamping) | `0.05` | C++ \| Lua |
| float | [maxLinearVelocity](#maxlinearvelocity-maxangularvelocity) | `500` | C++ \| Lua |
| float | [maxAngularVelocity](#maxlinearvelocity-maxangularvelocity) | `47.124` | C++ \| Lua |
| bool | allowSleeping | `true` | C++ \| Lua |
| bool | [sensor](#sensor) | `false` | C++ \| Lua |
| bool | [collideKinematicVsNonDynamic](#collidekinematicvsnondynamic) | `false` | C++ \| Lua |
| uint16_t | [categoryBitsFilter](#categorybitsfilter-maskbitsfilter) | `1` | C++ \| Lua |
| uint16_t | [maskBitsFilter](#categorybitsfilter-maskbitsfilter) | `0xFFFF` | C++ \| Lua |
| uint32_t | [collisionGroupID](#collisiongroupid) | `0xFFFFFFFF` | C++ \| Lua |

### Methods

| Returns | Name | Languages |
| --- | --- | --- |
| void | [load](#load) | C++ \| Lua |
| int | [createBoxShape](#createboxshape) | C++ \| Lua |
| int | [createSphereShape](#createsphereshape) | C++ \| Lua |
| int | [createCapsuleShape](#createcapsuleshape) | C++ \| Lua |
| int | [createTaperedCapsuleShape](#createtaperedcapsuleshape) | C++ \| Lua |
| int | [createCylinderShape](#createcylindershape) | C++ \| Lua |
| int | [createConvexHullShape](#createconvexhullshape) | C++ \| Lua |
| int | [createMeshShape](#createmeshshape) | C++ \| Lua |
| int | [createHeightFieldShape](#createheightfieldshape) | C++ \| Lua |
| size_t | getNumShapes | C++ \| Lua |
| [Shape3DType](#shape3dtype) | getShapeType | C++ \| Lua |
| void | [setShapeDensity](#setshapedensity) | C++ \| Lua |
| float | [getShapeDensity](#setshapedensity) | C++ \| Lua |
| void | [setShapeBitsPerSample](#setshapebitspersample) | C++ \| Lua |
| unsigned int | [getShapeBitsPerSample](#setshapebitspersample) | C++ \| Lua |
| void | [setShapeBuildQuality](#setshapebuildquality) | C++ \| Lua |
| [Shape3DBuildQuality](#shape3dbuildquality) | [getShapeBuildQuality](#setshapebuildquality) | C++ \| Lua |
| void | [activate](#activate-deactivate) | C++ \| Lua |
| void | [deactivate](#activate-deactivate) | C++ \| Lua |
| bool | canBeKinematicOrDynamic | C++ \| Lua |
| void | [setAllowedDOFsAll](#setalloweddofsall-setalloweddofs2dplane-setalloweddofs) | C++ \| Lua |
| void | [setAllowedDOFs2DPlane](#setalloweddofsall-setalloweddofs2dplane-setalloweddofs) | C++ \| Lua |
| void | [setAllowedDOFs](#setalloweddofsall-setalloweddofs2dplane-setalloweddofs) | C++ \| Lua |
| void | [setMass](#setmass-setoverridemassandinertia) | C++ |
| void | [setOverrideMassAndInertia](#setmass-setoverridemassandinertia) | C++ \| Lua |
| void | [setBitsFilter](#categorybitsfilter-maskbitsfilter) | C++ \| Lua |
| void | [setLinearVelocity](#linearvelocity-angularvelocity) | C++ |
| void | [setLinearVelocityClamped](#setlinearvelocityclamped-setangularvelocityclamped) | C++ \| Lua |
| void | [setAngularVelocity](#linearvelocity-angularvelocity) | C++ |
| void | [setAngularVelocityClamped](#setlinearvelocityclamped-setangularvelocityclamped) | C++ \| Lua |
| Vector3 | [getPointVelocity](#getpointvelocity) | C++ \| Lua |
| Vector3 | getAccumulatedForce | C++ \| Lua |
| Vector3 | getAccumulatedTorque | C++ \| Lua |
| void | [applyForce](#applyforce) | C++ \| Lua |
| void | [applyTorque](#applytorque) | C++ \| Lua |
| void | [applyImpulse](#applyimpulse) | C++ \| Lua |
| void | [applyAngularImpulse](#applyangularimpulse) | C++ \| Lua |
| bool | [applyBuoyancyImpulse](#applybuoyancyimpulse) | C++ \| Lua |
| [SubmergedVolume3D](#submergedvolume3d) | [getSubmergedVolume](#getsubmergedvolume) | C++ \| Lua |
| Vector3 | [getCenterOfMassPosition](#getcenterofmassposition) | C++ \| Lua |
| Object | [getAttachedObject](collider3d.md#getattachedobject) | C++ \| Lua |
| [Body3DComponent](body3dcomponent.md) | `getBody3DComponent` | Lua |

## Enumerations

### BodyType

* **STATIC** — Infinite mass; never moves. Walls, floors, and terrain.
* **KINEMATIC** — Controlled by velocity, not forces. Elevators and moving platforms.
* **DYNAMIC** — Fully simulated by Jolt; reacts to forces and gravity.

---

### Body3DMotionQuality

* **DISCRETE** — Standard collision detection per time step (default). Suitable for most objects.
* **LINEAR_CAST** — Continuous collision detection: sweeps the shape along its path each step. Use for fast-moving objects that may tunnel through thin geometry.

---

### Shape3DType

`BOX`, `SPHERE`, `CAPSULE`, `TAPERED_CAPSULE`, `CYLINDER`, `CONVEX_HULL`, `MESH`, `HEIGHTFIELD`

---

### Shape3DBuildQuality

How a [mesh shape](#createmeshshape) builds its collision tree. See
[setShapeBuildQuality](#setshapebuildquality).

* **FAVOR_RUNTIME_PERFORMANCE** — Builds a better tree that answers collisions and ray casts
  faster (default).
* **FAVOR_BUILD_SPEED** — Builds faster, so the mesh loads sooner, but each query costs more.

## Structures

### SubmergedVolume3D

What [getSubmergedVolume](#getsubmergedvolume) returns.

| Type | Name | Description |
| --- | --- | --- |
| float | `totalVolume` | Volume of the body's shapes, in m³ |
| float | `submergedVolume` | Volume below the surface, in m³ |
| float | `fraction` | `submergedVolume / totalVolume`: `0` out of the fluid, `1` all under |
| Vector3 | `centerOfBuoyancy` | World-space centre of the part under the surface; the centre of mass when nothing is under |

## Property details

### type

* *Setter:* `void setType(BodyType type)`
* *Getter:* `BodyType getType() const`

Simulation mode. See [BodyType](#bodytype). Can be changed at runtime to switch between, e.g., KINEMATIC and DYNAMIC.

---

### motionQuality

* *Setter:* `void setMotionQuality(Body3DMotionQuality motionQuality)`
* *Getter:* `Body3DMotionQuality getMotionQuality() const`

Collision detection mode. See [Body3DMotionQuality](#body3dmotionquality).

---

### mass

* *Setter:* `void setMass(float mass)`
* *Getter:* `float getMass() const`

The body's mass in kilograms. The setter scales the inertia by the same factor, so a body
made heavier also gets harder to spin. Set it after calling [load](#load); see
[setMass](#setmass-setoverridemassandinertia). The getter returns the mass the body has now,
including a change from `setMass` or
[setOverrideMassAndInertia](#setmass-setoverridemassandinertia); for a static body it returns
the mass its shapes would give.

---

### centerOfMass

* *Setter:* `void setCenterOfMass(Vector3 centerOfMass)`
* *Getter:* `Vector3 getCenterOfMass() const`

The point the body turns and balances around, in the entity's space and scaled with it, as the shapes are. Until it is
set it is the one its shapes and their densities give. A low one keeps a tall body standing. A
body already moving keeps its speed, but it is loaded again, so call [setMass](#setmass-setoverridemassandinertia)
after it. A mesh or a height field, always static, keeps its own. In the editor it is **Override Center** in the Body3D component, saved with the scene, and the scene
view shows it as an amber cross.
[getCenterOfMassPosition](#getcenterofmassposition) returns it in world space.

---

### gravityFactor

* *Setter:* `void setGravityFactor(float gravityFactor)`
* *Getter:* `float getGravityFactor() const`

Scales the global gravity for this body. `0` = gravity-free, `2` = double gravity.

Stored on the body component, so it can be set **before** [load](#load) and survives a body
reload. In the editor it is the **Gravity Factor** field of the Body3D component, saved with
the scene and applied in exported projects.

---

### buoyancy

* *Setter:* `void setBuoyancy(float buoyancy)`
* *Getter:* `float getBuoyancy() const`
* *Setter:* `void setWaterDrag(float waterDrag)`
* *Getter:* `float getWaterDrag() const`
* *Setter:* `void setWaterAngularDrag(float waterAngularDrag)`
* *Getter:* `float getWaterAngularDrag() const`

How the body floats in a [Water](water.md). `buoyancy` compares the water's density to the
body's: `1` is neutral, more floats and less sinks. `0` (the default) ignores the water.
`waterDrag` is how much the water slows the body down, and `waterAngularDrag` how much it
slows its rotation.

Every fixed step, a **dynamic** body with a `buoyancy` above `0` whose centre of mass is
inside a water's area is pushed up by the part of its shape below the wave surface there,
and tilted by the wave normal, so it bobs and rolls with the waves. No script or
[applyBuoyancyImpulse](#applybuoyancyimpulse) call is needed. Static and kinematic bodies
are not affected, and waters with their own [buoyancy](water.md#buoyancy-buoyancydepth)
off float nothing.

Like [gravityFactor](#gravityfactor), the values are stored on the body component, so they
can be set before [load](#load). In the editor they are the **Buoyancy** section of the
Body3D component (shown for dynamic bodies). See
[Physics — Buoyancy](../../manual/physics.md#buoyancy).

=== "C++"

    ```cpp
    Body3D body = crate.getBody3D();
    body.createBoxShape(1.0f, 1.0f, 1.0f);
    body.setType(BodyType::DYNAMIC);
    body.setBuoyancy(1.4f);   // floats, about 70% under
    body.load();
    ```

=== "Lua"

    ```lua
    local body = crate:getBody3D()
    body:createBoxShape(1, 1, 1)
    body.type = BodyType.DYNAMIC
    body.buoyancy = 1.4
    body:load()
    ```

---

### friction / restitution

* *Setters:* `void setFriction(float)` / `void setRestitution(float)`
* *Getters:* `float getFriction() const` / `float getRestitution() const`

Surface material properties shared across all shapes on this body. Friction `[0, ∞)` controls sliding resistance; restitution `[0, 1]` controls bounciness.

Like [gravityFactor](#gravityfactor), they are stored on the body component: the **Friction**
and **Restitution** fields of the Body3D component in the editor, saved with the scene.

---

### position / rotation

* *Setters:* `void setPosition(Vector3)` / `void setRotation(Quaternion)`
* *Getters:* `Vector3 getPosition() const` / `Quaternion getRotation() const`

The body's own pose in **world space** as of the last fixed step, read from and written straight to the simulation, and the only way to place a body from `onFixedUpdate`. The entity is drawn [between steps](../../manual/physics.md#smooth-motion-between-steps), so a camera that follows the body reads `getAttachedObject().getWorldPosition()` instead (`body:getAttachedObject():getWorldPosition()` in Lua). Setting either also updates the same part of the entity [Object](object.md) transform so rendering follows and the next step does not undo the move. Both wake the body.

Use these for teleports — respawns, checkpoints, portals. For continuous movement prefer [linearVelocity](#linearvelocity-angularvelocity) or [applyForce](#applyforce), which let the solver resolve collisions instead of pushing bodies through walls.

!!! note "Parented bodies"

    The world pose is converted to the entity's local space using the parent's transform as
    of the last variable-timestep sync. Moving a body's **parent** and teleporting the body
    in the same callback therefore places it relative to the parent's *previous* pose — do
    one or the other per frame. Bodies with no parent, the common case, are exact.

=== "C++"

    ```cpp
    Body3D body = object.getBody3D();

    body.setPosition(Vector3(0, 10, 0));   // respawn
    body.setLinearVelocity(Vector3::ZERO); // stop residual motion
    ```

=== "Lua"

    ```lua
    local body = object:getBody3D()

    body.position = Vector3(0, 10, 0)
    body.linearVelocity = Vector3(0, 0, 0)
    ```

!!! warning "Do not use Object::setPosition from onFixedUpdate"

    Writing an entity's [Object](object.md) transform only reaches the body between fixed
    steps. Inside `onFixedUpdate` the physics system syncs the body from the transform
    *before* stepping and writes the stepped pose back *after*, so a transform written
    there is discarded unless you also call [updateTransform](object.md#updatetransform)
    to refresh the world transform the sync reads. Prefer `Body3D::setPosition` /
    `setRotation`: one call, and it writes the simulation directly.
    `Object::setPosition` is fine from `onUpdate` and outside the update callbacks.

---

### linearVelocity / angularVelocity

* *Setters:* `void setLinearVelocity(Vector3)` / `void setAngularVelocity(Vector3)`
* *Getters:* `Vector3 getLinearVelocity() const` / `Vector3 getAngularVelocity() const`

Current velocity vectors. Linear velocity is in world units/second; angular velocity is in radians/second around each world axis.

---

### linearDamping / angularDamping

* *Setters:* `void setLinearDamping(float)` / `void setAngularDamping(float)`
* *Getters:* `float getLinearDamping() const` / `float getAngularDamping() const`

How fast a dynamic body loses its speed and its rotation by itself, as the air would slow it. Values in `[0, ∞)`, where `0` keeps the speed. A body with a damping of `0.5` loses about 40% of its speed in a second.

Like [gravityFactor](#gravityfactor), they are stored on the body component. In the editor they are in the **Velocity** section of the Body3D component (shown for dynamic bodies).

---

### maxLinearVelocity / maxAngularVelocity

* *Setters:* `void setMaxLinearVelocity(float)` / `void setMaxAngularVelocity(float)`
* *Getters:* `float getMaxLinearVelocity() const` / `float getMaxAngularVelocity() const`

The fastest a body can move, in meters per second, and turn, in radians per second (regardless of `Engine::useDegrees`). A [velocity](#linearvelocity-angularvelocity) set above them, on a dynamic or a kinematic body, is cut at once. A dynamic body that forces make faster, or that was faster when its limit was lowered, slows down to them in the next fixed step. A kinematic body moved by its Transform has no limit.

Raise `maxAngularVelocity` for a body that spins more than 7.5 turns a second, as a fan or a wheel on a hinge. The wheels of a [Vehicle3D](vehicle3d.md) turn on their own and do not need it.

Stored on the body component too, as **Max Linear** and **Max Angular** in the same **Velocity** section, also shown for kinematic bodies.

---

### sensor

* *Setter:* `void setIsSensor(bool sensor)`
* *Getter:* `bool isSensor() const`
* *Lua property:* `body.sensor`

When `true`, the body acts as a trigger volume: overlapping bodies generate contact events but no physical impulse is applied.

The flag is stored on the body component, not only on the live simulation body, so it can be set **before** `load()` and survives a body reload (a shape change, a body type change, or reopening the scene). In the editor it is the **Sensor** checkbox of the Body3D component, saved with the scene and applied in exported projects.

=== "C++"

    ```cpp
    Body3D trigger = checkpoint.getBody3D();
    trigger.createBoxShape(2, 2, 2);
    trigger.setIsSensor(true);   // before load()
    trigger.load();
    ```

=== "Lua"

    ```lua
    local trigger = checkpoint:getBody3D()
    trigger:createBoxShape(2, 2, 2)
    trigger.sensor = true
    trigger:load()
    ```

!!! note "Which bodies a sensor detects"

    A `STATIC` sensor is the cheapest option, but it only detects **awake** dynamic and
    kinematic bodies — the contact is lost as soon as the other body falls asleep. Making
    the sensor dynamic or kinematic (and activating it) also detects sleeping bodies, and
    such a sensor never sleeps on its own. Keep dynamic and kinematic sensors on a
    category/mask that excludes static bodies and other sensors to avoid broad-phase work.

---

### collideKinematicVsNonDynamic

* *Setter:* `void setCollideKinematicVsNonDynamic(bool)`
* *Getter:* `bool isCollideKinematicVsNonDynamic() const`

When `true`, this kinematic body generates collision reports against static and other kinematic bodies (normally skipped for performance).

---

### categoryBitsFilter / maskBitsFilter

* *Setter:* `void setCategoryBitsFilter(uint16_t)`, `void setMaskBitsFilter(uint16_t)`
* *Getter:* `uint16_t getCategoryBitsFilter() const`, `uint16_t getMaskBitsFilter() const`
* `void setBitsFilter(uint16_t category, uint16_t mask)` sets both.

What the body is and what it collides with. Two bodies collide only when each one's category
shares a bit with the other's mask: `(a.category & b.mask) != 0 && (b.category & a.mask) != 0`.
The same test runs against [characters](character3d.md#categorybitsfilter-maskbitsfilter),
ragdolls and soft bodies, and a [ray](ray.md) with category and mask bits uses it too. By
default every body is in category `1` and collides with all of them.

The bits are stored on the [Body3DComponent](body3dcomponent.md), like [sensor](#sensor): they
can be set before `load()`, a rebuilt body keeps them, and they are saved with the scene. In the
editor they are the **Category** and **Mask** rows under **Collision** in the Body3D component.
Set from a physics callback, they take effect at the next fixed step. A change wakes what rests
on or against the body, so a crate on a floor that now leaves it out falls, and a character
standing there finds its ground again and falls from the next fixed step. Bits written straight
to the component apply at the next fixed step, or at `load()`, as when Play starts after an edit.

=== "C++"

    ```cpp
    // a door only the player (category 2) goes through
    door.getBody3D().setMaskBitsFilter(0xFFFF & ~0x0002);
    ```

=== "Lua"

    ```lua
    door:getBody3D().maskBitsFilter = 0xFFFD
    ```

---

### collisionGroupID

Group index for disabling self-collision within a group (e.g. ragdoll bones). Bodies of the same group
pass through each other; the default is no group.

## Method details

### load

* `void load()`

Registers the body and all its shapes with the Jolt physics world, at the entity's transform, so its pose can be read and set right away. Must be called after defining shapes. Call it again when shapes change at runtime: the new body goes on with the velocity, the collision group and the sleeping setting of the old one, and while a mesh or a height map still loads the old shapes stay. To stop the body too, set its [velocities](#linearvelocity-angularvelocity) to zero.

The body also follows the scale of the entity. A `DYNAMIC` body whose shapes have no volume, such as one scaled to zero, leaves the physics until they have one, and then starts from rest, in the same collision group and with the same sleeping setting. A very small scale, such as `0.001`, keeps it moving.

---

### createBoxShape

* `int createBoxShape(float width, float height, float depth)`
* `int createBoxShape(Vector3 position, Quaternion rotation, float width, float height, float depth)` *(with local offset)*

Creates a solid box collider. Returns the shape index. The offset overload positions the shape relative to the entity origin.

---

### createSphereShape

* `int createSphereShape(float radius)`
* `int createSphereShape(Vector3 position, Quaternion rotation, float radius)` *(with local offset)*

Creates a sphere collider. Spheres are the cheapest shape to simulate.

---

### createCapsuleShape

* `int createCapsuleShape(float halfHeight, float radius)`
* `int createCapsuleShape(Vector3 position, Quaternion rotation, float halfHeight, float radius)`

Creates a vertical capsule (hemisphere-capped cylinder). Standard character controller shape.

=== "C++"

    ```cpp
    Body3D body = player.getBody3D();
    body.createCapsuleShape(0.9f, 0.3f);   // 1.8 m tall, 0.3 m radius
    body.setType(BodyType::DYNAMIC);
    body.setAllowedDOFs2DPlane();           // keep it on the XY plane
    body.load();
    ```

=== "Lua"

    ```lua
    local body = player:getBody3D()
    body:createCapsuleShape(0.9, 0.3)
    body.type = BodyType.DYNAMIC
    body:setAllowedDOFs2DPlane()
    body:load()
    ```

---

### createTaperedCapsuleShape

* `int createTaperedCapsuleShape(float halfHeight, float topRadius, float bottomRadius)`
* `int createTaperedCapsuleShape(Vector3 position, Quaternion rotation, float halfHeight, float topRadius, float bottomRadius)`

Capsule with different radii at each end. Useful for cones, bullets, and stylised characters.

---

### createCylinderShape

* `int createCylinderShape(float halfHeight, float radius)`
* `int createCylinderShape(Vector3 position, Quaternion rotation, float halfHeight, float radius)`

Upright cylinder collider. Less stable than capsules on uneven ground; prefer capsules for characters.

---

### createConvexHullShape

* `int createConvexHullShape()`
* `int createConvexHullShape(std::vector<Vector3> vertices)`
* `int createConvexHullShape(Vector3 position, Quaternion rotation, std::vector<Vector3> vertices)`

Creates a convex hull from the mesh vertices (no-argument form) or from explicit vertices. Must be convex; Jolt computes the hull automatically.

An exported game holds up to [`MAX_SHAPE_VERTICES_3D`](../build-options.md#engine-capacity-macros) explicit vertices, 64 by default. Of a longer list it keeps the ones farthest out.

---

### createMeshShape

* `int createMeshShape()`
* `int createMeshShape(std::vector<Vector3> vertices, std::vector<uint16_t> indices)`
* `int createMeshShape(Vector3 position, Quaternion rotation, std::vector<Vector3> vertices, std::vector<uint16_t> indices)`

Creates a static triangle-mesh collider. **Mesh shapes can only be STATIC.** Use convex hull for dynamic objects.
For a large mesh, [setShapeBuildQuality](#setshapebuildquality) trades query speed for a
faster build.

The lists can be of any size, with up to 65,536 vertices for the indices to reach. An index past the last vertex is an error, and the body is not created.

---

### createHeightFieldShape

* `int createHeightFieldShape()`
* `int createHeightFieldShape(unsigned int samplesSize)`

Creates a height-field collider sized to the terrain mesh in the entity. Used with the [Terrain](terrain.md) class. `samplesSize` controls the resolution grid.
[setShapeBitsPerSample](#setshapebitspersample) sets how precisely each height is stored.

---

### activate / deactivate

* `void activate()` — Wakes the body if it is sleeping.
* `void deactivate()` — Forces the body to sleep immediately.

---

### setAllowedDOFsAll / setAllowedDOFs2DPlane / setAllowedDOFs

Constrain which degrees of freedom the body can move in.

* **setAllowedDOFsAll** — All 6 DOF (default).
* **setAllowedDOFs2DPlane** — Restricts to translation on X/Y and rotation on Z, for side-view games.
* **setAllowedDOFs(translationX, translationY, translationZ, rotationX, rotationY, rotationZ)** — Fine-grained control per axis.

Locking all three rotation axes is the usual way to keep a character upright; drive its
facing with [rotation](#position-rotation) instead of letting the solver spin it.

Like [gravityFactor](#gravityfactor), the mask is stored on the body component, so it
survives a body reload and is saved with the scene and applied in exported projects. Leaving
every axis locked is invalid in Jolt — use a static body to freeze one completely.

---

### setMass / setOverrideMassAndInertia

* `void setMass(float mass)` — Sets the mass in kilograms and scales the inertia by the
  same factor, so the body keeps how its mass is spread: twice as heavy also takes twice the
  torque to spin. The mass must be above `0`, and the body must be loaded and not static,
  with at least one translation axis free.
* `void setOverrideMassAndInertia(Vector3 solidBoxSize, float solidBoxDensity)` — Computes mass and inertia for a solid box of the given size and density (kg/m³), then applies those values.

`setMass` changes only the live body: a body reload computes the mass from the shapes
again. To keep a mass, set it through the [shape density](#setshapedensity) or the
solid-box override.

The solid-box override is stored on the body component, so it can be set **before**
[load](#load) and survives a body reload; on a loaded dynamic body it takes effect at once.
In the editor it is **Override Mass** on the Body3D component, with **Solid Box Size** and
**Solid Box Density** (1000 kg/m³ by default, about the density of water), saved with the
scene and applied in exported projects.

---

### setShapeDensity

* `void setShapeDensity(float density)` *(first shape)*
* `void setShapeDensity(size_t index, float density)` *(specific shape)*

Sets the density (kg/m³) used to compute mass. Call after adding shapes and before [load](#load), or call [load](#load) again after runtime changes.

---

### setShapeBitsPerSample

* `void setShapeBitsPerSample(size_t index, unsigned int bitsPerSample)`
* `unsigned int getShapeBitsPerSample(size_t index) const`

How many bits a [height-field shape](#createheightfieldshape) stores for each height, from
`1` to `16` (default `8`). The heights are kept in blocks of samples, and the bits divide
each block's own height range, so 8 bits already give small steps on gentle ground. More
bits make collision follow steep terrain closer and take more memory. The shape is rebuilt on
the next update. In the editor it is **Bits Per Sample** on a heightfield shape.

---

### setShapeBuildQuality

* `void setShapeBuildQuality(size_t index, Shape3DBuildQuality buildQuality)`
* `Shape3DBuildQuality getShapeBuildQuality(size_t index) const`

How a [mesh shape](#createmeshshape) builds its collision tree: see
[Shape3DBuildQuality](#shape3dbuildquality). The default favors runtime performance, which
suits level geometry built once. `FAVOR_BUILD_SPEED` makes a large mesh load sooner, for
example on the web, at a cost on every collision and ray cast against it. The shape is
rebuilt on the next update. In the editor it is **Build Quality** on a mesh shape.

=== "C++"

    ```cpp
    Body3D body = house.getBody3D();
    int shape = body.createMeshShape();
    body.setShapeBuildQuality(shape, Shape3DBuildQuality::FAVOR_BUILD_SPEED);
    body.load();
    ```

=== "Lua"

    ```lua
    local body = house:getBody3D()
    local shape = body:createMeshShape()
    body:setShapeBuildQuality(shape, Shape3DBuildQuality.FAVOR_BUILD_SPEED)
    body:load()
    ```

---

### setLinearVelocityClamped / setAngularVelocityClamped

Velocity setters that clamp the new value to the body's [speed limits](#maxlinearvelocity-maxangularvelocity), as [linearVelocity and angularVelocity](#linearvelocity-angularvelocity) do, but without waking a body that sleeps.

---

### getPointVelocity

* `Vector3 getPointVelocity(Vector3 point) const`

Returns the velocity of a world-space point on the body, including the contribution of angular velocity. Use for precise impact and dragging calculations.

---

### applyForce

* `void applyForce(const Vector3& force)`
* `void applyForce(const Vector3& force, const Vector3& point)`

Applies a force in Newtons each simulation step. The single-argument overload applies force at the center of mass (no torque). The two-argument overload applies force at a world-space point, potentially generating torque.

---

### applyTorque

* `void applyTorque(const Vector3& torque)`

Applies a torque (Nm) to rotate the body. The vector direction defines the rotation axis (right-hand rule).

---

### applyImpulse

* `void applyImpulse(const Vector3& impulse)`
* `void applyImpulse(const Vector3& impulse, const Vector3& point)`

Instantaneous velocity change. Prefer impulses over forces for one-shot events (jumps, explosions, hits).

---

### applyAngularImpulse

* `void applyAngularImpulse(const Vector3& angularImpulse)`

Instantaneous angular velocity change. Useful for spinning objects on impact.

---

### applyBuoyancyImpulse

* `bool applyBuoyancyImpulse(Vector3 surfacePosition, Vector3 surfaceNormal, float buoyancy, float linearDrag, float angularDrag, Vector3 fluidVelocity, Vector3 gravity, float deltaTime)`

Simulates buoyancy for a body partially submerged in a fluid. Returns `true` if the body intersects the water plane. Only a dynamic body is pushed, and a sleeping one wakes up. Call once per physics step with the water plane data. A body in a [Water](water.md) gets this every fixed step from its [buoyancy](#buoyancy) settings, so call it yourself only for fluids that are not a Water component.

---

### getSubmergedVolume

* `SubmergedVolume3D getSubmergedVolume(const Vector3& surfacePosition, const Vector3& surfaceNormal) const`

How much of the body lies below a fluid surface, given as a plane through `surfacePosition`
whose `surfaceNormal` points up, out of the fluid. Returns a
[SubmergedVolume3D](#submergedvolume3d) with the volumes, the submerged `fraction` and the
centre of buoyancy. It only reads the body, so it applies no force: use it for gameplay, such
as a splash when `fraction` first rises above `0`, or a sinking state once it nears `1`. It
works for any body type, but not for a body with a mesh or height-field shape, which has no
volume: that call logs an error and returns zeros.

For a [Water](water.md), take the surface from
[Water.getHeight and getNormal](water.md#getheight-getnormal) at the body's
[centre of mass](#getcenterofmassposition), the point the built-in [buoyancy](#buoyancy) uses.

=== "C++"

    ```cpp
    Vector3 center = body.getCenterOfMassPosition();
    Vector3 surface(center.x, sea.getHeight(center.x, center.z), center.z);
    SubmergedVolume3D under = body.getSubmergedVolume(surface, sea.getNormal(center.x, center.z));
    if (under.fraction > 0.0f && !wasInWater){
        // splash
    }
    wasInWater = under.fraction > 0.0f;
    ```

=== "Lua"

    ```lua
    local center = body:getCenterOfMassPosition()
    local surface = Vector3(center.x, sea:getHeight(center.x, center.z), center.z)
    local under = body:getSubmergedVolume(surface, sea:getNormal(center.x, center.z))
    if under.fraction > 0 and not self.wasInWater then
        -- splash
    end
    self.wasInWater = under.fraction > 0
    ```

---

### getCenterOfMassPosition

* `Vector3 getCenterOfMassPosition()`

Returns the world-space position of the center of mass, which may differ from the entity origin if shapes are offset.
