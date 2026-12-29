---
description: SoftBody3D API reference — cloth, flags and squishy bodies on Jolt Physics' soft bodies, simulated from the entity's own mesh.
---

# SoftBody3D

## Description

`SoftBody3D` makes the entity's own mesh soft: each vertex becomes a particle that gravity
pulls and that collides with the bodies around it, and the edges between them keep their
length. A plane hangs like a curtain or a flag, a sphere with [pressure](#pressure) bounces like
a ball, and the mesh of a skinned model swings around its skin, like a cape. It is built on
**Jolt Physics' soft bodies**.

The soft body is a [SoftBody3DComponent](softbody3dcomponent.md) on the entity that has the
mesh, added with **Add 3D Soft Body** in the entity's right-click menu in the Structure panel or
with **New component → 3D Soft Body**. **Create entity → Physics → Cloth 3D** makes a 2 m sheet
hanging from one edge. The mesh needs enough vertices to bend: a **Plane** is a single quad
unless it has **Segments**.

Vertices that seams and submeshes split are welded by position, so the soft body has fewer
vertices than the mesh, and the [pinned vertices](#pins) are counted on those. The entity's
transform stays where it is: the soft body writes the simulated vertices, normals and tangents
into the mesh every frame, drawn smoothly between physics steps.

Get the handle with `SoftBody3D(scene, entity)`, or with
[getSoftBody3D](object.md#getsoftbody3d) of an [Object](object.md), which also adds the
component to an entity that has none.

**Inherits:** [EntityHandle](entityhandle.md)

=== "C++"

    ```cpp
    SoftBody3D cloth(scene, entity);

    // the gust pushes the whole cloth
    cloth.applyImpulse(Vector3(0.0f, 0.0f, -2.0f));
    ```

=== "Lua"

    ```lua
    local cloth = SoftBody3D(self.scene, self.entity)

    cloth:applyImpulse(Vector3(0, 0, -2))
    ```

### Properties

| Type | Name | Default | Languages |
| --- | --- | --- | --- |
| float | [mass](#mass) | `1` | C++ \| Lua |
| float | [stiffness](#stiffness-bendstiffness) | `1` | C++ \| Lua |
| float | [bendStiffness](#stiffness-bendstiffness) | `0` | C++ \| Lua |
| float | [pressure](#pressure) | `0` | C++ \| Lua |
| float | [damping](#damping-friction-restitution) | `0.1` | C++ \| Lua |
| float | [friction](#damping-friction-restitution) | `0.5` | C++ \| Lua |
| float | [restitution](#damping-friction-restitution) | `0` | C++ \| Lua |
| float | gravityFactor | `1` | C++ \| Lua |
| float | [windFactor](#windfactor-windvelocity-windturbulence) | `0` | C++ \| Lua |
| Vector3 | [windVelocity](#windfactor-windvelocity-windturbulence) | `(0, 0, 0)` | C++ \| Lua |
| float | [windTurbulence](#windfactor-windvelocity-windturbulence) | `0.5` | C++ \| Lua |
| float | [vertexRadius](#vertexradius) | `0.01` | C++ \| Lua |
| unsigned int | [iterations](#iterations) | `5` | C++ \| Lua |
| bool | [tethers](#tethers) | `true` | C++ \| Lua |
| float | [maxDistance](#maxdistance-backstopdistance) | `0` | C++ \| Lua |
| float | [backstopDistance](#maxdistance-backstopdistance) | `0` | C++ \| Lua |
| uint16_t | [categoryBitsFilter](#categorybitsfilter-maskbitsfilter) | `1` | C++ \| Lua |
| uint16_t | [maskBitsFilter](#categorybitsfilter-maskbitsfilter) | `0xFFFF` | C++ \| Lua |

### Methods

| Returns | Name | Languages |
| --- | --- | --- |
| size_t | [getNumVertices](#vertices) | C++ \| Lua |
| Vector3 | [getVertexPosition](#vertices) | C++ \| Lua |
| Vector3 | [getVertexVelocity](#vertices) | C++ \| Lua |
| bool | [isVertexPinned](#pins) | C++ \| Lua |
| void | [setVertexPinned](#pins) | C++ \| Lua |
| void | [applyImpulse](#applyimpulse) | C++ \| Lua |
| void | [setBitsFilter](#categorybitsfilter-maskbitsfilter) | C++ \| Lua |
| bool | isActive | C++ \| Lua |
| void | activate | C++ \| Lua |
| void | [load](#load) | C++ \| Lua |
| JPH::BodyID | getJoltBodyID | C++ |
| [SoftBody3DComponent](softbody3dcomponent.md) | getSoftBody3DComponent | Lua |

## Property details

### mass

The mass of the soft body in kg, shared equally by the vertices that are not pinned. It weighs
on what the soft body lies on and pushes. How much the soft body stretches does not depend on
it, but a body many times heavier [falls through](../../manual/physics.md#3d-soft-bodies).

---

### stiffness / bendStiffness

`stiffness` is how well the edges keep their length, from `0` to `1`. At `1` they keep it, as
cloth does; lower values let them stretch like rubber. `0` leaves no edges at all, so the
vertices fall apart. The same value holds whatever the mass or the number of vertices, the way
Godot's Jolt soft bodies read their linear stiffness.

`bendStiffness` is how much the surface resists folding, from `0` (folds freely, like thin cloth)
to `1`. A ball or another closed shape with [pressure](#pressure) stays smoother with some
bending, about `0.5`.

Both are read when the soft body is built: changing them rebuilds it.

---

### pressure

Pushes a closed mesh outwards, like the air in a ball or a cushion. Without it a closed mesh is
an empty bag that folds up as soon as it moves; loading one logs a warning, unless it has
[bending](#stiffness-bendstiffness) or follows [pins](#pins) or a skin. It is Jolt's pressure
(`n · R · T`), so a bigger or heavier shape needs more: about `100` keeps a 1 kg ball of radius
1 round, and `100 · mass · radius²` keeps any ball as round. Much more inflates it beyond its
size. A mesh that is not closed, such as a plane, ignores it. Changes apply at once.

In the editor, adding the soft body to a closed mesh that is not skinned sets this pressure for
its size and mass, with `bendStiffness` `0.5` and `10` [iterations](#iterations).

---

### damping / friction / restitution

`damping` slows every vertex down, which settles a swinging cloth sooner. `friction` and
`restitution` are those of the contacts with other bodies. All three apply at once, as do
`gravityFactor` and `vertexRadius`.

---

### windFactor / windVelocity / windTurbulence

* *Setters*: void **setWindFactor**(float windFactor), void **setWindVelocity**(const Vector3& windVelocity), void **setWindTurbulence**(float windTurbulence)
* *Getters*: float **getWindFactor**() const, Vector3 **getWindVelocity**() const, float **getWindTurbulence**() const

`windFactor` is how much of the scene wind the soft body feels, and `0` is none. That wind is the
[scene shader parameter](scene.md#shader-parameters) `Wind.velocity`, in meters per second, with
the gusts that [sway the plants](../../manual/rendering-pipeline.md#wind). `windVelocity` is a wind
of its own, in meters per second and world axes, added to the scene's. `windTurbulence` is the
strength of the eddies in both, which make cloth flutter; `0` is a steady flow. The three apply at
once. See [Cloth in the wind](../../manual/physics.md#cloth-in-the-wind).

With either wind set, the air also slows a soft body that moves through it. A soft body in the
wind does not fall asleep.

---

### categoryBitsFilter / maskBitsFilter

* `void setBitsFilter(uint16_t category, uint16_t mask)`

Collision filtering bitmasks, as those of a [Body3D](body3d.md#categorybitsfilter-maskbitsfilter):
a collision occurs only when `(a.category & b.mask) != 0` on both sides, and a ray cast takes
the same bits. They are kept by the component, so a rebuild does not lose them. In the editor
they are the **Category** and **Mask** rows under **Collision**.

---

### vertexRadius

How far the vertices stay from what they touch, in world units. A little keeps a cloth from
showing through the body it lies on, since only the vertices collide, not the faces between
them.

---

### iterations

How many solver passes the soft body gets each physics step. More keeps it stiffer and more
stable under load, and costs more. A ball with [pressure](#pressure) stays smoother and closer
to its size with `10`. Changing it rebuilds the soft body.

---

### tethers

Keeps each vertex within its rest distance of the nearest pinned vertex, measured along the
surface. Like Unity's tethers or Chaos' long range attachments, this stops a hanging cloth from
stretching under its own weight. It only matters with pinned vertices.

---

### maxDistance / backstopDistance

How far a vertex can move from where its pins or its skin put it. `maxDistance` limits the
distance (`0` is no limit); `backstopDistance` (`0` is off) keeps a vertex from going more than
that distance behind the skinned surface, so a cape does not sink into the back of the
character. On a mesh that is not skinned they measure from the rest shape carried by the entity.
These are the Max Distance and Backstop of Unity's cloth and Unreal's clothing, set for the
whole mesh. With the solver's edges pulling on them too, vertices can end up to about twice
`maxDistance` from the skin.

## Pins

A pinned vertex is not simulated: it follows the entity, or the skin on a skinned mesh, and the
cloth hangs from it. The pinned vertices are the `pinnedVertices` of the
[SoftBody3DComponent](softbody3dcomponent.md), the indices of the welded vertices. A skinned
mesh with no pins and no `maxDistance` falls off its skin, and loading it logs a warning;
`backstopDistance` alone does not hold it.

In the editor, **Paint Pins** in the soft body's Properties shows every vertex in the scene view
and pins the ones the brush passes over; hold Shift to unpin them. The brush skips the vertices
facing away from the camera unless **Backfaces** is on. A stroke is one step of undo.

* `bool isVertexPinned(size_t vertex)`
* `void setVertexPinned(size_t vertex, bool pinned)`

Pinning from a script rebuilds the soft body at the next step, in its rest shape.

## Method details

### Vertices

* `size_t getNumVertices()`
* `Vector3 getVertexPosition(size_t vertex)`
* `Vector3 getVertexVelocity(size_t vertex)`

The welded vertices, the ones pins count. Positions are in world space, after the last physics
step; before the first one they are where the mesh draws them.

---

### applyImpulse

* `void applyImpulse(const Vector3& impulse)`
* `void applyImpulse(size_t vertex, const Vector3& impulse)`

With only an impulse, it is shared by all the vertices that are not pinned, as a push on the
whole soft body. With a vertex, that vertex takes it all. Both wake the soft body.

---

### load

* `void load()`

Builds the soft body again from the mesh and the component, in its rest shape. The physics
system calls it on its own when the component, the mesh or the entity's scale changes.

## Notes

- Soft bodies collide with bodies and ragdolls, but not with each other, and they send no
  contact events. A [Character3D](character3d.md) walks through them while its inner body
  pushes them aside, except the cloth on its own model.
- The ragdoll of the model a cloth is on pushes that cloth without being pushed back, as cloth
  colliders work in Unity and Unreal.
- A scale change rebuilds the soft body, and a zero scale waits for one that is not; moving or
  rotating the entity carries its pins, or, without pins, moves the whole soft body.
- In the editor, the soft body only runs while playing. Stopping gives the mesh its rest shape
  back.

## See also

- [Physics — 3D soft bodies](../../manual/physics.md#3d-soft-bodies)
- [SoftBody3DComponent](softbody3dcomponent.md)
- [Ragdoll3D](ragdoll3d.md)
