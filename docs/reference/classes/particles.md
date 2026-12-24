---
description: Particles API reference (C++ and Lua).
---

# Particles

**Inherits:** [Action](action.md)  
**C++ type:** `Particles`

## Description

A particle emitter driven by the [Action](action.md) system. It targets points or instanced meshes. Simulation runs on the CPU by default. Emitters can request [GPU processing](#gpuenabled) for point motion or mesh draw lists.

The emitter has two layers of per-particle customisation:

* **Initializers** — applied once at birth to set the particle's starting value.
* **Modifiers** — applied over the particle's lifetime to interpolate a value from one state to another, with optional easing.

### Constructors

Available in C++ and Lua:

* `Particles(Scene* scene)` — creates a new entity.
* `Particles(Scene* scene, Entity entity)` — wraps an existing entity without taking ownership.

In Lua, use `Particles(scene, entity)` to access an existing action. The entity must
already have the components required by this type; wrapping does not add them.
See [EntityHandle ownership](entityhandle.md#ownership-and-lifetime).

### Properties

| Type | Name | Default | Langs |
| --- | --- | --- | --- |
| unsigned int | [maxParticles](#maxparticles) | `100` | C++ \| Lua |
| int | [rate](#rate) | `5` | C++ \| Lua |
| int | [maxPerUpdate](#maxperupdate) | `100` | C++ \| Lua |
| bool | [emitter](#emitter) | `false` | C++ \| Lua |
| bool | [loop](#loop) | `true` | C++ \| Lua |
| bool | [gpuEnabled](#gpuenabled) | `false` | C++ \| Lua |
| int | [gpuMinParticles](#gpuminparticles) | `-1` | C++ \| Lua |
| bool | [gpuActive](#gpuactive) | `false` | C++ \| Lua |
| bool | [localSpace](#localspace) | `false` | C++ \| Lua |
| [ParticleEmitterShape](#particleemittershape) | [emitterShape](#emittershape) | `Box` | C++ \| Lua |

### Methods

| Type | Name | Langs |
| --- | --- | --- |
| void | [reset](#reset) | C++ \| Lua |
| void | [setLifeInitializer](#setlifeinitializer) | C++ \| Lua |
| void | [setPositionInitializer](#setpositioninitializer) | C++ \| Lua |
| void | [setSpherePositionInitializer](#setspherepositioninitializer) | C++ \| Lua |
| void | [setHemispherePositionInitializer](#sethemispherepositioninitializer) | C++ \| Lua |
| void | [setCirclePositionInitializer](#setcirclepositioninitializer) | C++ \| Lua |
| void | [setConePositionInitializer](#setconepositioninitializer) | C++ \| Lua |
| void | [setPositionModifier](#setpositionmodifier) | C++ \| Lua |
| void | [addBurst](#addburst-setbursts-clearbursts) | C++ \| Lua |
| void | [setBursts](#addburst-setbursts-clearbursts) | C++ \| Lua |
| void | [clearBursts](#addburst-setbursts-clearbursts) | C++ \| Lua |
| void | [setVelocityInitializer](#setvelocityinitializer) | C++ \| Lua |
| void | [setVelocityModifier](#setvelocitymodifier) | C++ \| Lua |
| void | [setAccelerationInitializer](#setaccelerationinitializer) | C++ \| Lua |
| void | [setAccelerationModifier](#setaccelerationmodifier) | C++ \| Lua |
| void | [setColorInitializer](#setcolorinitializer) | C++ \| Lua |
| void | [setColorModifier](#setcolormodifier) | C++ \| Lua |
| void | [addColorGradientStop](#addcolorgradientstop-setcolorgradient-clearcolorgradient-setcolorgradientusesrgb) | C++ \| Lua |
| void | [setColorGradient](#addcolorgradientstop-setcolorgradient-clearcolorgradient-setcolorgradientusesrgb) | C++ \| Lua |
| void | [clearColorGradient](#addcolorgradientstop-setcolorgradient-clearcolorgradient-setcolorgradientusesrgb) | C++ \| Lua |
| void | [setColorGradientUseSRGB](#addcolorgradientstop-setcolorgradient-clearcolorgradient-setcolorgradientusesrgb) | C++ \| Lua |
| void | [setAlphaInitializer](#setalphainitializer) | C++ \| Lua |
| void | [setAlphaModifier](#setalphamodifier) | C++ \| Lua |
| void | [setSizeInitializer](#setsizeinitializer) | C++ \| Lua |
| void | [setSizeModifier](#setsizemodifier) | C++ \| Lua |
| void | [setSpriteIntializer](#setspriteinitializer) | C++ \| Lua |
| void | [setSpriteModifier](#setspritemodifier) | C++ \| Lua |
| void | [setRotationInitializer](#setrotationinitializer) | C++ \| Lua |
| void | [setRotationModifier](#setrotationmodifier) | C++ \| Lua |
| void | [setScaleInitializer](#setscaleinitializer) | C++ \| Lua |
| void | [setScaleModifier](#setscalemodifier) | C++ \| Lua |
| [ParticlesComponent](particlescomponent.md) | `getParticlesComponent` | Lua |

## Enumerations

### ParticleEmitterShape

The volume from which new particles are spawned.

* **Box** — Particles spawn within a box region defined by [setPositionInitializer](#setpositioninitializer).
* **Sphere** — Particles spawn within a sphere. Configure with [setSpherePositionInitializer](#setspherepositioninitializer).
* **Hemisphere** — Particles spawn within the upper hemisphere. Configure with [setHemispherePositionInitializer](#sethemispherepositioninitializer).
* **Circle** — Particles spawn on a flat circle. Configure with [setCirclePositionInitializer](#setcirclepositioninitializer).
* **Cone** — Particles spawn inside a cone pointing upward. Configure with [setConePositionInitializer](#setconepositioninitializer).

---

## Property details

### maxParticles

* *Setter*: void **setMaxParticles**(unsigned int maxParticles)
* *Getter*: unsigned int **getMaxParticles**() const

The maximum number of particles alive at any time. Increase this for denser effects; be mindful of GPU/CPU budget.

---

### rate

* *Setter*: void **setRate**(int rate)
* *Getter*: int **getRate**() const

Number of new particles spawned per second while the emitter is active.

---

### maxPerUpdate

* *Setter*: void **setMaxPerUpdate**(int maxPerUpdate)
* *Getter*: int **getMaxPerUpdate**() const

Caps the number of new particles spawned in a single update tick. Prevents a very long delta time (e.g. after a frame spike) from spawning hundreds of particles in one frame.

---

### emitter

* *Setter*: void **setEmitter**(bool emitter)
* *Getter*: bool **isEmitter**() const

When `true`, the particle system actively spawns new particles at the configured [rate](#rate). `start()` turns it on. Set to `false` to stop new emissions while allowing existing particles to finish their lifetime.

---

### loop

* *Setter*: void **setLoop**(bool loop)
* *Getter*: bool **isLoop**() const

When `true`, emission never ends and the [bursts](#addburst-setbursts-clearbursts) repeat. When `false`, it ends once [maxParticles](#maxparticles) are alive or, with a [rate](#rate) of `0`, after the last burst; the action stops when the last particle dies.

---

### localSpace

* *Setter*: void **setLocalSpace**(bool localSpace)
* *Getter*: bool **isLocalSpace**() const

When `true`, particle positions are in local object space — they move with the emitter entity. When `false` (default), positions are in world space — particles continue along their trajectories even after the emitter moves.

---

### gpuEnabled

* *Setter*: void **setGPUEnabled**(bool enabled)
* *Getter*: bool **isGPUEnabled**() const

Request GPU processing for [Points](points.md) or an instanced mesh in world or
local space. Set this option when creating the action in each session.
The engine selects the path using [gpuMinParticles](#gpuminparticles).
The getter reports the request. Check [gpuActive](#gpuactive) after rendering
to see which path the engine used.

```cpp
Points sparks(&scene);
Particles emitter(&scene);
emitter.setTarget(&sparks);
emitter.setGPUEnabled(true);
emitter.setGPUMinParticles(0); // Request compute even for this small emitter.
emitter.setVelocityInitializer(Vector3(-2, 4, 0), Vector3(2, 8, 0));
emitter.setAccelerationInitializer(Vector3(0, -8, 0));
emitter.setLifeInitializer(1.0f);
emitter.setSizeModifier(0.0f, 1.0f, 0.08f, 0.01f);
emitter.setColorModifier(0.0f, 1.0f, Vector3(1, 0.9f, 0.4f), Vector3(1, 0.2f, 0));
emitter.start();
```

In Lua, set `emitter.gpuEnabled = true` and `emitter.gpuMinParticles = 0` for this example.

The example uses world space by default. Sparks already in flight keep their
trajectories as the emitter or its parent moves. Set [localSpace](#localspace)
to `true` before starting if you want the sparks to follow the emitter.

**Point particles**

The CPU schedules emission, samples initializers, tracks age and recycles slots.
It evaluates easing functions, including custom callbacks, and sends the last
valid interpolation weights to the GPU. The GPU evaluates constant-acceleration
motion, interpolates colour, alpha, size and rotation, selects a sprite
frame and writes the draw buffer in one pass. For [scalar point rotations](#setrotationmodifier),
the GPU interpolates the angles directly. For nearly opposite quaternion
endpoints, the CPU supplies the roll angle.
A colour gradient of up to 64 stops takes precedence over the colour modifier.
Alpha, size, rotation and sprite frames work with either colour source.

The CPU keeps the starting values for each trajectory. Leave GPU motion off
if gameplay reads or edits individual particle positions, velocities, colours
or sizes every frame.

Opaque and transparent points both support GPU motion. By default,
`Points.autoTransparency` marks points as transparent when a texture
contains translucent pixels. For soft sprites such as smoke, the GPU sorts
visible points back to front when the main camera enables both
[transparentSort](camera.md#transparentsort) and [depthTest](camera.md#depthtest).
Otherwise, points keep their submission order. All cameras share this order.

Point emitters use the CPU for active position, velocity or acceleration
modifiers, gradients with more than 64 stops or sprite sequences longer
than 1,000,000 entries. For points created at runtime, include
`pointparticles`, `pointparticles:Sort` and the matching `points` variants
in **Export → Shaders**.

**Mesh particles**

The CPU simulates motion, applies modifiers and uploads a 96-byte transform
and material record per instance. Extra cameras draw that full batch directly.

For an opaque, single-submesh emitter in a distance-sorted view, the GPU can
build the main camera and shadow draw lists. The CPU supplies a 20-byte
bounding sphere and scale per instance. The GPU tests the frustum and cull
distance, selects a detail level and writes the instance counts for
[indirect draws](../../manual/compute-shaders.md#indirect-drawing).
Instances within a level have no guaranteed order.

Each view reserves space for the entire batch at each available detail
level. For example, 10,000 particles with four levels and three shadow
cascades reserve 160,000 records. If this exceeds the 128 MiB budget, the
shader is unavailable or the draw requires ordered blending, the CPU
selects the visible instances and uploads a 4-byte index per selected
instance per view. The GPU then copies those records into draw order.

This second path fits **1,398,101 records** across the main camera and
shadow views. Count a particle once for each of these views that draws it.
The full batch takes no space in this buffer.

| Views drawing every particle | Maximum visible particles per emitter |
| --- | ---: |
| Main camera only | 1,000,000 (pool limit) |
| Main camera and one shadow view | 699,050 |
| Main camera and two shadow views | 466,033 |
| Main camera and three shadow views | 349,525 |

If the total exceeds the budget, the CPU fills the draw lists for that
frame. GPU processing resumes when the lists fit again. Buffer allocation
or dispatch failures keep the emitter on the CPU until it restarts.

For mesh emitters created at runtime, include `meshparticles`, `meshparticles:Cull` and the matching
instanced graphics variants in **Export → Shaders**.

**Limits for both targets**

Pools above 1,000,000 particles use the CPU. The CPU also handles processing
while a compute shader loads or when compute is unavailable.

---

### gpuMinParticles

* *Setter*: void **setGPUMinParticles**(int count)
* *Getter*: int **getGPUMinParticles**() const

When [gpuEnabled](#gpuenabled) is true, the default value of `-1` enables
automatic selection. The engine checks the visible count in the last render
list. A new burst can therefore spend its first frame on the CPU. Reserving
a large pool alone does not activate compute.

| Target | Start compute at | Return to CPU below |
| --- | ---: | ---: |
| Transparent points | 4,096 | 3,072 |
| Opaque points on Vulkan | 10,000 | 7,500 |
| Opaque points on other backends | 4,096 | 3,072 |
| Mesh instances | 10,000 | 7,500 |

Separate start and stop counts prevent repeated switching as particles
expire and respawn. These defaults are heuristics based on OpenGL and
Vulkan measurements on Intel integrated graphics. Profile your scene
on the target device.

Set a positive value to use the same minimum count in both directions.
Set `0` to skip the count check. Other [eligibility limits](#gpuenabled)
still apply. In Lua, assign `emitter.gpuMinParticles` directly.

---

### gpuActive

* *Getter*: bool **isGPUActive**() const

Read-only in Lua as `emitter.gpuActive`. Returns `true` when this emitter
uses point vertices or mesh instances produced by a successful compute dispatch. It stays
`false` until the first successful draw with visible particles, including
while the shader is loading. It returns to `false` on reset or CPU fallback.

---

### emitterShape

* *Setter*: void **setPositionInitializerShape**([ParticleEmitterShape](#particleemittershape) shape)
* *Getter*: [ParticleEmitterShape](#particleemittershape) **getPositionInitializerShape**() const

The spawn volume for new particles. See [ParticleEmitterShape](#particleemittershape).

---

## Method details

### reset

* void **reset**()

Immediately destroys all live particles and resets the emitter to its initial state.

---

### setLifeInitializer

* void **setLifeInitializer**(float life)
* void **setLifeInitializer**(float minLife, float maxLife)

Set how long (in seconds) each particle lives. The two-argument form randomises lifetime between `minLife` and `maxLife`.

---

### setPositionInitializer

* void **setPositionInitializer**(Vector3 position)
* void **setPositionInitializer**(Vector3 minPosition, Vector3 maxPosition)

Sets the spawn position (or random range) relative to the emitter. For Box shape, `minPosition` and `maxPosition` define the box corners.

=== "C++"
    ```cpp
    Particles fire(&scene);
    fire.setLifeInitializer(1.5f, 2.5f);
    fire.setPositionInitializer(Vector3(-0.5f, 0, -0.5f), Vector3(0.5f, 0, 0.5f));
    fire.setVelocityInitializer(Vector3(-0.2f, 1.0f, -0.2f), Vector3(0.2f, 2.0f, 0.2f));
    fire.start();
    ```

=== "Lua"
    ```lua
    local fire = Particles(scene)
    fire:setLifeInitializer(1.5, 2.5)
    fire:setPositionInitializer(Vector3(-0.5, 0, -0.5), Vector3(0.5, 0, 0.5))
    fire:setVelocityInitializer(Vector3(-0.2, 1.0, -0.2), Vector3(0.2, 2.0, 0.2))
    fire:start()
    ```

---

### setSpherePositionInitializer

* void **setSpherePositionInitializer**(float radius)
* void **setSpherePositionInitializer**(float radius, float innerRadius)

Spawns particles within a sphere of the given radius. `innerRadius` creates a hollow sphere (donut shape) — particles only spawn in the shell between `innerRadius` and `radius`.

---

### setHemispherePositionInitializer

* void **setHemispherePositionInitializer**(float radius)
* void **setHemispherePositionInitializer**(float radius, float innerRadius)

Spawns particles within the upper hemisphere (Y ≥ 0). Useful for upward explosions or fountain effects.

---

### setCirclePositionInitializer

* void **setCirclePositionInitializer**(float radius)
* void **setCirclePositionInitializer**(float radius, float innerRadius)

Spawns particles on a flat circle in the XZ plane. `innerRadius` creates a ring.

---

### setConePositionInitializer

* void **setConePositionInitializer**(float angle, float height)

Spawns particles inside a cone. `angle` is the half-angle of the cone in degrees, and `height` is its vertical extent.

---

### setPositionModifier

* void **setPositionModifier**(float fromTime, float toTime, Vector3 fromPosition, Vector3 toPosition)
* void **setPositionModifier**(float fromTime, float toTime, Vector3 fromPosition, Vector3 toPosition, EaseType functionType)

Moves the particle from one position to the other between `fromTime` and `toTime`, in **seconds** of its life, in place of its velocity. The other modifiers take their times the same way: before `fromTime` the particle keeps its value, and after `toTime` it keeps the last one. An optional [EaseType](timedaction.md#easetype) controls interpolation.

---

### addBurst / setBursts / clearBursts

* void **addBurst**(float time, int count)
* void **addBurst**(float time, int minCount, int maxCount)
* void **setBursts**(std::vector&lt;ParticleBurst&gt; bursts)
* void **clearBursts**()

Bursts spawn a fixed number of particles at a specific time (in seconds) during the emitter's cycle, on top of the [rate](#rate). For a single explosion set the rate to `0`.

=== "C++"
    ```cpp
    Particles explosion(&scene);
    explosion.setRate(0);
    explosion.addBurst(0.0f, 50, 80);  // spawn 50–80 particles at t=0
    explosion.setLoop(false);
    explosion.start();
    ```

=== "Lua"
    ```lua
    local explosion = Particles(scene)
    explosion.rate = 0
    explosion:addBurst(0.0, 50, 80)
    explosion.loop = false
    explosion:start()
    ```

---

### setVelocityInitializer

* void **setVelocityInitializer**(Vector3 velocity)
* void **setVelocityInitializer**(Vector3 minVelocity, Vector3 maxVelocity)

Sets the initial velocity (units per second) at birth. The range form picks a random velocity for each particle between `minVelocity` and `maxVelocity`.

---

### setVelocityModifier

* void **setVelocityModifier**(float fromTime, float toTime, Vector3 fromVelocity, Vector3 toVelocity)
* void **setVelocityModifier**(float fromTime, float toTime, Vector3 fromVelocity, Vector3 toVelocity, EaseType functionType)

Interpolates the particle's velocity between two times of its life, in seconds.

---

### setAccelerationInitializer

* void **setAccelerationInitializer**(Vector3 acceleration)
* void **setAccelerationInitializer**(Vector3 minAcceleration, Vector3 maxAcceleration)

Sets a constant per-particle acceleration (like gravity) applied from birth. Use `Vector3(0, -9.81f, 0)` to simulate gravity.

---

### setAccelerationModifier

* void **setAccelerationModifier**(float fromTime, float toTime, Vector3 fromAcceleration, Vector3 toAcceleration)
* void **setAccelerationModifier**(float fromTime, float toTime, Vector3 fromAcceleration, Vector3 toAcceleration, EaseType functionType)

Interpolates the particle's acceleration between two times of its life, in seconds.

---

### setColorInitializer

* void **setColorInitializer**(Vector3 color)
* void **setColorInitializer**(Vector3 minColor, Vector3 maxColor)

Sets the particle's initial linear-space RGB colour. The range form randomises colour per particle.

---

### setColorModifier

* void **setColorModifier**(float fromTime, float toTime, Vector3 fromColor, Vector3 toColor)
* void **setColorModifier**(float fromTime, float toTime, Vector3 fromColor, Vector3 toColor, EaseType functionType)

Interpolates the colour between two times of the particle's life, in seconds.

---

### addColorGradientStop / setColorGradient / clearColorGradient / setColorGradientUseSRGB

* void **addColorGradientStop**(float time, Vector3 color)
* void **setColorGradient**(std::vector&lt;ParticleColorGradientStop&gt; stops)
* void **clearColorGradient**()
* void **setColorGradientUseSRGB**(bool useSRGB)

Defines a multi-stop colour gradient applied over the particle's lifetime instead of a simple two-point modifier. `addColorGradientStop()` adds one stop at `time` (0–1). `setColorGradientUseSRGB()` enables perceptually-linear interpolation through sRGB colour space.

=== "C++"
    ```cpp
    fire.addColorGradientStop(0.0f, Vector3(1.0f, 0.6f, 0.0f));  // orange
    fire.addColorGradientStop(0.5f, Vector3(1.0f, 0.1f, 0.0f));  // red
    fire.addColorGradientStop(1.0f, Vector3(0.2f, 0.2f, 0.2f));  // smoke grey
    ```

=== "Lua"
    ```lua
    fire:addColorGradientStop(0.0, Vector3(1.0, 0.6, 0.0))
    fire:addColorGradientStop(0.5, Vector3(1.0, 0.1, 0.0))
    fire:addColorGradientStop(1.0, Vector3(0.2, 0.2, 0.2))
    ```

---

### setAlphaInitializer

* void **setAlphaInitializer**(float alpha)
* void **setAlphaInitializer**(float minAlpha, float maxAlpha)

Sets the initial opacity for each particle. `1.0` = fully opaque, `0.0` = invisible.

---

### setAlphaModifier

* void **setAlphaModifier**(float fromTime, float toTime, float fromAlpha, float toAlpha)
* void **setAlphaModifier**(float fromTime, float toTime, float fromAlpha, float toAlpha, EaseType functionType)

Interpolates the opacity between two times of the particle's life, in seconds. To fade out a particle that lives 2 seconds, use `fromTime=0, toTime=2, fromAlpha=1, toAlpha=0`.

---

### setSizeInitializer

* void **setSizeInitializer**(float size)
* void **setSizeInitializer**(float minSize, float maxSize)

Sets the initial uniform size of each particle in world units. The graphics driver limits how many pixels a point can have on the screen, often 255 or 2048 but sometimes less, so large point particles stop growing near the camera.

---

### setSizeModifier

* void **setSizeModifier**(float fromTime, float toTime, float fromSize, float toSize)
* void **setSizeModifier**(float fromTime, float toTime, float fromSize, float toSize, EaseType functionType)

Interpolates the size between two times of the particle's life, in seconds.

---

### setSpriteInitializer

* void **setSpriteIntializer**(std::vector&lt;int&gt; frames)
* void **setSpriteIntializer**(int minFrame, int maxFrame)

Sets which sprite atlas frame each particle shows at birth. The vector form provides an explicit list to pick from randomly; the two-integer form picks a random frame in the range.

For point particles, define the atlas rectangles with [Points](points.md) before starting the emitter. For meshes, see [Sprite](sprite.md) frame definitions.

---

### setSpriteModifier

* void **setSpriteModifier**(float fromTime, float toTime, std::vector&lt;int&gt; frames)
* void **setSpriteModifier**(float fromTime, float toTime, std::vector&lt;int&gt; frames, EaseType functionType)

Plays `frames` in order between `fromTime` and `toTime` in seconds. With linear
easing, each entry gets an equal share of the interval. Repeat an index to hold
a frame longer. An empty sequence or an invalid frame index uses the full texture.
After the interval, the last sampled frame stays visible.

---

### setRotationInitializer

* void **setRotationInitializer**(Quaternion rotation)
* void **setRotationInitializer**(float rotation)
* void **setRotationInitializer**(Quaternion minRotation, Quaternion maxRotation)
* void **setRotationInitializer**(float minRotation, float maxRotation)

Sets the initial rotation of each particle. The scalar overload takes an angle (degrees or radians per `Engine::useDegrees`) around the Z axis for 2D-style billboard rotation.

---

### setRotationModifier

* void **setRotationModifier**(float fromTime, float toTime, float fromRotation, float toRotation)
* void **setRotationModifier**(float fromTime, float toTime, Quaternion fromRotation, Quaternion toRotation)
* void **setRotationModifier**(float fromTime, float toTime, float fromRotation, float toRotation, EaseType functionType)

Interpolates between the two rotations from `fromTime` to `toTime` in seconds.

For [Points](points.md), pass two numbers to preserve the direction and number
of turns. With degrees enabled and the default `shortestPath = false`, the
following example spins each point twice in one second.

```cpp
emitter.setRotationModifier(0.0f, 1.0f, 0.0f, 720.0f);
```

Use a negative end angle to spin from zero in the opposite direction. In radian
mode, one turn is 2π. Easing changes how quickly the angle advances.

Quaternion endpoints, instanced meshes and modifiers with `shortestPath`
enabled use quaternion interpolation. Points take the roll of the result.
Quaternion endpoints alone cannot specify a full turn or a turn count.
For older scenes that only store quaternions, set the numeric angles again
to specify the intended spin.

---

### setScaleInitializer

* void **setScaleInitializer**(float scale)
* void **setScaleInitializer**(Vector3 scale)
* void **setScaleInitializer**(float minScale, float maxScale)
* void **setScaleInitializer**(Vector3 minScale, Vector3 maxScale)

Sets the initial scale at birth. Use the `Vector3` overload for non-uniform scale.

---

### setScaleModifier

* void **setScaleModifier**(float fromTime, float toTime, float fromScale, float toScale)
* void **setScaleModifier**(float fromTime, float toTime, Vector3 fromScale, Vector3 toScale)
* void **setScaleModifier**(float fromTime, float toTime, Vector3 fromScale, Vector3 toScale, EaseType functionType)

Interpolates the particle's scale between two times of its life, in seconds. Useful for particles that shrink as they die.
