---
description: Action API reference (C++ and Lua).
---

# Action

**Inherits:** [EntityHandle](entityhandle.md)  
**C++ type:** `Action`

## Description

Base class for all time-driven actions in Doriax. Actions are managed by [ActionSystem](actionsystem.md), which advances them each frame. You typically do not instantiate `Action` directly; instead you use concrete subclasses:

* [TimedAction](timedaction.md) — a single tween with start/end values and duration
* [Animation](animation.md) — a sequenced timeline of `ActionFrame` entries
* [Particles](particles.md) — a particle emitter driven by the action clock

An action operates on a *target* object. When started, the action applies its effect to the target each frame until it completes, is paused, or is stopped.

### Properties

| Type | Name | Default | Langs |
| --- | --- | --- | --- |
| float | [speed](#speed) | `1.0` | C++ \| Lua |
| float | [weight](#weight) | `1.0` | C++ \| Lua |
| float | [startOffset](#startoffset-randomstart) | `0.0` | C++ \| Lua |
| bool | [randomStart](#startoffset-randomstart) | `false` | C++ \| Lua |
| bool | [ownedTarget](#ownedtarget) | `false` | C++ \| Lua |

### Methods

| Type | Name | Langs |
| --- | --- | --- |
| void | [start](#start-pause-stop) | C++ \| Lua |
| void | [pause](#start-pause-stop) | C++ \| Lua |
| void | [stop](#start-pause-stop) | C++ \| Lua |
| void | [restart](#restart) | C++ \| Lua |
| void | [setTarget](#settarget) | C++ \| Lua |
| Entity | [getTarget](#settarget) | C++ |
| bool | [isRunning](#isrunning-ispaused-isstopped) | C++ \| Lua |
| bool | [isPaused](#isrunning-ispaused-isstopped) | C++ \| Lua |
| bool | [isStopped](#isrunning-ispaused-isstopped) | C++ \| Lua |
| float | [getTimeCount](#gettimecount) | C++ \| Lua |

## Property details

### speed

* *Setter*: void **setSpeed**(float speed)
* *Getter*: float **getSpeed**() const

Playback speed multiplier. `1.0` is normal speed, `2.0` plays twice as fast, `0.5` in slow motion. Negative values take the action back to its start, where it stays; a looping one doesn't go round.

---

### weight

* *Setter*: void **setWeight**(float weight)
* *Getter*: float **getWeight**() const

Blend weight (`0.0`–`1.0`) for this action's contribution when several actions drive the same target. When multiple skeletal clips animate the same bone, `ActionSystem` combines their sampled poses as a weight-normalized average rather than letting the last one win, which is what makes crossfades smooth.

You rarely set this by hand. For [Animation](animation.md) clips it is driven automatically by [fadeIn](animation.md#fadein-fadeout) / [fadeOut](animation.md#fadein-fadeout) and by [Model::playAnimation()](model.md#playanimation-stopanimations); the manual control is [Animation::blendWeight](animation.md#blendweight) on the clip. Set it directly only for advanced layering of individual actions.

---

### startOffset / randomStart

* *Setter*: void **setStartOffset**(float startOffset)
* *Getter*: float **getStartOffset**() const
* *Setter*: void **setRandomStart**(bool randomStart)
* *Getter*: bool **isRandomStart**() const

Where the action starts, in seconds: `startOffset` starts it that far in, and
`randomStart` at a random time of its duration instead, so copies of the same animation
do not move in sync. Both apply when the action starts from stopped, not when it resumes
from a pause, also for an action that an [Animation](animation.md) plays. The editor
preview always starts at the beginning.

---

### ownedTarget

* *Setter*: void **setOwnedTarget**(bool ownedTarget)
* *Getter*: bool **getOwnedTarget**() const

When `true`, the action takes ownership of its target entity — the target is automatically destroyed when the action is destroyed. Useful for fire-and-forget effects where both the action and the visual entity should be cleaned up together.

---

## Method details

### start / pause / stop

* void **start**()
* void **pause**()
* void **stop**()

Control playback:

* `start()` — begins or resumes the action. If the action was stopped, it restarts from the beginning.
* `pause()` — freezes time at the current position; `start()` resumes from here.
* `stop()` — halts and resets the time counter to zero.

The calls take effect on the next update. `start()` does nothing to a running action, so
`stop()` followed by `start()` in the same frame leaves it running where it was; use
[restart](#restart) to play it again from the beginning.

=== "C++"
    ```cpp
    AlphaAction fadeOut(&scene);
    fadeOut.setTarget(&mySprite);
    fadeOut.setAction(1.0f, 0.0f, 1.0f);
    fadeOut.start();
    ```

=== "Lua"
    ```lua
    local fadeOut = AlphaAction(scene)
    fadeOut:setTarget(mySprite)
    fadeOut:setAction(1.0, 0.0, 1.0)
    fadeOut:start()
    ```

---

### restart

* void **restart**()

Plays the action again from the beginning: a running or paused action is stopped and
started again in the same update (its `onStop` and `onStart` events both fire), and a
stopped one just starts.

---

### setTarget

* void **setTarget**(Object* target)
* void **setTarget**(Entity target)
* Entity **getTarget**() const

Assigns the [Object](object.md) or entity that this action modifies. Most actions require a target to be set before `start()` is called.

---

### isRunning / isPaused / isStopped

* bool **isRunning**() const
* bool **isPaused**() const
* bool **isStopped**() const

Query the current playback state. An action is *running* if it has been started and has not yet completed, been paused, or been stopped.

---

### getTimeCount

* float **getTimeCount**() const

Returns the action's internal time counter in seconds, from `0` at the start to the action's total duration at completion.
