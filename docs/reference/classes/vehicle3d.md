---
description: Vehicle3D API reference — wheeled 3D vehicles on Jolt Physics, with suspension, gears, steering, tires that slide and a driver assist.
---

# Vehicle3D

## Description

`Vehicle3D` drives a dynamic [Body3D](body3d.md) on wheels. It is built on **Jolt Physics'
VehicleConstraint**, which finds the ground under each wheel and solves the suspension and the
friction, and adds gears, brakes, steering, tires that lose their grip as they slide and a driver
assist.

The vehicle is a [Vehicle3DComponent](vehicle3dcomponent.md) on the entity of the body, added with
**Add 3D Vehicle** in the entity's right-click menu in the Structure panel, or with
**New component → 3D Vehicle** in the Properties window. Its wheels are entities under it, two to
an axle, or one as on a trike. The front is `+Z` and the left is `+X`. See
[3D vehicles](../../manual/physics.md#3d-vehicles) in the manual.

Get the handle with `Vehicle3D(scene, entity)`, or with [getVehicle3D](object.md#getvehicle3d) of
an [Object](object.md), which also adds the component to an entity that has none. A script sets
[the driver's controls](#throttle-steering-brake-handbrake), and each fixed step moves the body and
places, steers and rolls the wheels.

**Inherits:** [EntityHandle](entityhandle.md)

=== "C++"

    ```cpp
    Vehicle3D vehicle(scene, entity);

    vehicle.setThrottle(1.0f);
    vehicle.setSteering(-0.5f); // to the left
    Log::print("%.0f km/h", vehicle.getSpeed() * 3.6f);
    ```

=== "Lua"

    ```lua
    local vehicle = Vehicle3D(self.scene, self.entity)

    vehicle.throttle = 1
    vehicle.steering = -0.5 -- to the left
    print(vehicle:getSpeed() * 3.6 .. " km/h")
    ```

### Properties

| Type | Name | Default | Languages |
| --- | --- | --- | --- |
| float | [throttle](#throttle-steering-brake-handbrake) | `0` | C++ \| Lua |
| float | [steering](#throttle-steering-brake-handbrake) | `0` | C++ \| Lua |
| float | [brake](#throttle-steering-brake-handbrake) | `0` | C++ \| Lua |
| float | [handbrake](#throttle-steering-brake-handbrake) | `0` | C++ \| Lua |
| float | [topSpeed](#topspeed-acceleration-braking-gears) | `40` | C++ \| Lua |
| float | [acceleration](#topspeed-acceleration-braking-gears) | `6` | C++ \| Lua |
| float | [braking](#topspeed-acceleration-braking-gears) | `10` | C++ \| Lua |
| int | [gears](#topspeed-acceleration-braking-gears) | `5` | C++ \| Lua |
| float | [grip](#grip) | `1.2` | C++ \| Lua |
| float | [steerTime](#steertime) | `0.2` | C++ \| Lua |
| float | [bodyRoll](#bodyroll) | `0.5` | C++ \| Lua |
| float | [assist](#assist) | `1` | C++ \| Lua |

### Methods

| Returns | Name | Languages |
| --- | --- | --- |
| float | [getSpeed](#getspeed-getgear-getrpm) | C++ \| Lua |
| int | [getGear](#getspeed-getgear-getrpm) | C++ \| Lua |
| float | [getRPM](#getspeed-getgear-getrpm) | C++ \| Lua |
| bool | [isOnGround](#wheels) | C++ \| Lua |
| bool | [findWheels](#findwheels) | C++ \| Lua |
| size_t | [addAxle](#axles) | C++ \| Lua |
| void | [removeAxle](#axles) | C++ \| Lua |
| size_t | [getNumAxles](#axles) | C++ \| Lua |
| void | [setSteerAngle](#axles) | C++ \| Lua |
| float | [getSteerAngle](#axles) | C++ \| Lua |
| void | [setDriven](#axles) | C++ \| Lua |
| bool | [isDriven](#axles) | C++ \| Lua |
| void | [setHandbraked](#axles) | C++ \| Lua |
| bool | [isHandbraked](#axles) | C++ \| Lua |
| void | [setAxleGrip](#axles) | C++ \| Lua |
| float | [getAxleGrip](#axles) | C++ \| Lua |
| void | [setWheelSize](#axles) | C++ \| Lua |
| void | [setSuspension](#axles) | C++ \| Lua |
| size_t | [getNumWheels](#wheels) | C++ \| Lua |
| Entity | [getWheelEntity](#wheels) | C++ \| Lua |
| bool | [isWheelOnGround](#wheels) | C++ \| Lua |
| float | [getWheelSlip](#wheels) | C++ \| Lua |
| Entity | [getWheelGroundEntity](#wheels) | C++ \| Lua |
| Vector3 | [getWheelContactPosition](#wheels) | C++ \| Lua |
| Vector3 | [getWheelContactNormal](#wheels) | C++ \| Lua |
| JPH::VehicleConstraint* | getJoltVehicle | C++ |
| [Vehicle3DComponent](vehicle3dcomponent.md) | getVehicle3DComponent | Lua |

## Property details

### throttle / steering / brake / handbrake

* *Setter:* `void setThrottle(float)`, `void setSteering(float)`, `void setBrake(float)`, `void setHandbrake(float)`
* *Getter:* `float getThrottle() const`, `float getSteering() const`, `float getBrake() const`, `float getHandbrake() const`

What the driver does. Each is kept until it is set again.

`throttle` goes from `-1` to `1`. Below `0` it brakes a vehicle that goes forward and reverses a stopped one,
and above `0` it brakes one that goes back. `steering` goes from `-1`, all to the left, to `1`, all to the
right. `brake` and `handbrake` go from `0` to `1`; the handbrake locks the wheels of the axles it
[holds](#axles), and makes the vehicle slide in a turn.

With no throttle the vehicle slows down on its own and, near a stop, stays where it is, on a slope too.

---

### topSpeed / acceleration / braking / gears

* *Setter:* `void setTopSpeed(float)`, `void setAcceleration(float)`, `void setBraking(float)`, `void setGears(int)`
* *Getter:* `float getTopSpeed() const`, `float getAcceleration() const`, `float getBraking() const`, `int getGears() const`

`topSpeed` is in m/s, and `acceleration`, in the first gear, and `braking` in m/s². They hold whatever the mass of
the body, as long as the tires can take them: a vehicle does not brake at more than about
`grip * 9.81`. Each of the `gears` is 1.38 times faster than the one before and pulls that much less; the vehicle
changes them on its own. With one gear it pulls the same up to its top speed.

They can change while it drives, for a boost. Past the top speed, as when the boost ends or
downhill, the vehicle slows down to it.

---

### grip

* *Setter:* `void setGrip(float grip)`
* *Getter:* `float getGrip() const`

The friction of the tires. A tire holds up to this times the weight on it, in all directions together,
and a little less once it slides. The [friction](body3d.md#friction-restitution) of the ground counts up to `0.2`,
the default of a body: with `0.1` the tires hold half as much.

---

### steerTime

* *Setter:* `void setSteerTime(float steerTime)`
* *Getter:* `float getSteerTime() const`

Seconds the wheels take from straight to all the way.

---

### bodyRoll

* *Setter:* `void setBodyRoll(float bodyRoll)`
* *Getter:* `float getBodyRoll() const`

How much the body leans in the turns, when it brakes and when it pulls: `1` as a real vehicle, `0`
not at all. Without the [assist](#assist), a tall or narrow vehicle with a high value tips over.

---

### assist

* *Setter:* `void setAssist(float assist)`
* *Getter:* `float getAssist() const`

How much the vehicle helps its driver, from `0` to `1`. It limits the throttle and the brakes to what
the tires hold, steers less as it goes faster, keeps the back from overtaking the front and
keeps it from tipping over in a turn. The handbrake turns off its hold on the back.

---

## Method details

### getSpeed / getGear / getRPM

* `float getSpeed() const`
* `int getGear() const`
* `float getRPM() const`

The speed along the ground, in m/s, below `0` when it goes back. The gear is `1` or more forward, `0` stopped and `-1` in
reverse. The RPM go from `1000`, idle, to `6000`, and fall at each gear, for the sound of the engine. They are `0` before
the first step and while the vehicle has no body or no wheels.

---

### findWheels

* `bool findWheels()`

Makes the axles from the entities under the vehicle with *wheel*, *tire* or *tyre* in their name: the ones
at the same `Z` share an axle, the front one steers, and the others are driven and held by the handbrake. A
group with the parts of a wheel, as its rim and its tire, is one wheel. The size of the wheels comes
from their meshes, so it is called once the model is loaded. Returns `false`, and changes nothing, when there are none.

---

### Axles

* `size_t addAxle(Entity leftWheel, Entity rightWheel, float wheelRadius, float wheelWidth)`
* `void removeAxle(size_t axle)`
* `size_t getNumAxles() const`
* `void setSteerAngle(size_t axle, float steerAngle)`
* `void setDriven(size_t axle, bool driven)`
* `void setHandbraked(size_t axle, bool handbraked)`
* `void setAxleGrip(size_t axle, float grip)`
* `void setWheelSize(size_t axle, float wheelRadius, float wheelWidth)`
* `void setSuspension(size_t axle, float travel, float frequency, float damping)`

`addAxle` returns the index of the new axle, which neither steers nor pulls. Its wheels are entities under
the vehicle, placed where they rest on flat ground; either can be `NULL_ENTITY`. The wheels of an axle
taken out by `removeAxle`, if still under the vehicle, go back to where they were placed. The angle is
in degrees, and below `0` turns the wheels the other way. The grip of an axle multiplies the
[one of the vehicle](#grip). For the rest see [Vehicle3DAxle](vehicle3dcomponent.md#vehicle3daxle).

=== "C++"

    ```cpp
    Vehicle3D vehicle = car.getVehicle3D();
    size_t front = vehicle.addAxle(frontLeft.getEntity(), frontRight.getEntity(), 0.35f, 0.25f);
    size_t back = vehicle.addAxle(backLeft.getEntity(), backRight.getEntity(), 0.35f, 0.25f);
    vehicle.setSteerAngle(front, 35);
    vehicle.setDriven(back, true);
    vehicle.setHandbraked(back, true);
    ```

=== "Lua"

    ```lua
    local vehicle = car:getVehicle3D()
    local front = vehicle:addAxle(frontLeft.entity, frontRight.entity, 0.35, 0.25)
    local back = vehicle:addAxle(backLeft.entity, backRight.entity, 0.35, 0.25)
    vehicle:setSteerAngle(front, 35)
    vehicle:setDriven(back, true)
    vehicle:setHandbraked(back, true)
    ```

---

### Wheels

* `size_t getNumWheels() const`
* `Entity getWheelEntity(size_t wheel) const`
* `bool isWheelOnGround(size_t wheel) const`
* `float getWheelSlip(size_t wheel) const`
* `Entity getWheelGroundEntity(size_t wheel) const`
* `Vector3 getWheelContactPosition(size_t wheel) const`
* `Vector3 getWheelContactNormal(size_t wheel) const`
* `bool isOnGround() const` — at least one wheel

The wheels from `0`, axle by axle, the left one first, as of the last fixed step. A slip up to `1` is a tire that holds, and past it
the tire slides: from about `1.5` it would screech. The ground is `NULL_ENTITY` for a wheel in the air, and the contact is in world space.
