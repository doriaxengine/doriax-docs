---
description: Keyboard, mouse, touch, gamepad, modifier input, and UI event handling in Doriax.
---

# Input

Doriax exposes all input through the static `Input` class. It covers keyboard, mouse,
touch, gamepad, and modifier state for desktop, mobile, and web targets. All polling APIs
are safe to call from any script or system update.

For what the player can do from more than one device, such as jumping with a key or a
gamepad button, give it a name with its inputs: see [Input actions](#input-actions).

## Key and button constants

Key and button constants are based on GLFW key codes. The naming differs by language:

| Language | How to access | Example |
| --- | --- | --- |
| **C++** | `D_KEY_*` / `D_MOUSE_BUTTON_*` / `D_MODIFIER_*` preprocessor macros | `D_KEY_SPACE` |
| **Lua** | Static properties on the `Input` class (drop the `D_` prefix) | `Input.KEY_SPACE` |

There is no global `D_KEY_SPACE` in Lua — always use `Input.KEY_SPACE`. The same applies
to mouse buttons (`Input.MOUSE_BUTTON_LEFT`) and modifiers (`Input.MODIFIER_SHIFT`).

## Keyboard

`Input.isKeyPressed(key)` returns `true` while the key is **currently held down**. It is
a polling call: read it every frame inside `onUpdate`. There is no separate
"down/released this frame" polling method — for one-shot press and release *edges*,
subscribe to the [`Engine.onKeyDown` / `Engine.onKeyUp`](../reference/classes/engine.md)
events instead.

=== "Lua"

    ```lua
    if Input.isKeyPressed(Input.KEY_SPACE) then
        player:jump()
    end

    if Input.isKeyPressed(Input.KEY_A) then
        player:moveLeft()
    end
    ```

=== "C++"

    ```cpp
    if (Input::isKeyPressed(D_KEY_SPACE)) {
        player.jump();
    }

    if (Input::isKeyPressed(D_KEY_A)) {
        player.moveLeft();
    }
    ```

### Common key constants

| C++ macro | Lua property | Key |
| --- | --- | --- |
| `D_KEY_A` … `D_KEY_Z` | `Input.KEY_A` … `Input.KEY_Z` | Letter keys |
| `D_KEY_0` … `D_KEY_9` | `Input.KEY_0` … `Input.KEY_9` | Number row |
| `D_KEY_KP_0` … `D_KEY_KP_9` | `Input.KEY_KP_0` … `Input.KEY_KP_9` | Numpad |
| `D_KEY_LEFT`, `D_KEY_RIGHT`, `D_KEY_UP`, `D_KEY_DOWN` | `Input.KEY_LEFT`, … | Arrow keys |
| `D_KEY_SPACE` | `Input.KEY_SPACE` | Spacebar |
| `D_KEY_ENTER`, `D_KEY_ESCAPE`, `D_KEY_BACKSPACE`, `D_KEY_TAB` | `Input.KEY_ENTER`, … | Editing keys |
| `D_KEY_F1` … `D_KEY_F12` | `Input.KEY_F1` … `Input.KEY_F12` | Function keys |
| `D_KEY_LEFT_SHIFT`, `D_KEY_LEFT_CONTROL`, `D_KEY_LEFT_ALT` | `Input.KEY_LEFT_SHIFT`, … | Modifier keys |

See [Input](../reference/classes/input.md) for the full constant list.

On Android, the Back button and the back gesture arrive as `D_KEY_ESCAPE`, so a game that
pauses or closes a menu on Escape does the same on Back. Back never closes the game by
itself. To close it from the main menu, call [`System::quit()`](../reference/classes/system.md#quit)
when Escape is pressed there.

The arrows and the center button of an Android TV remote arrive as the arrow keys and
`D_KEY_ENTER`, so they move between the buttons of a menu and press them. A remote has no
pointer, so [focus a button](user-interface.md#keyboard-and-gamepad-navigation) when a menu
opens.

## Mouse

Like the keyboard, `Input.isMousePressed(button)` returns `true` while the button is
held down. For click and release edges use the
[`Engine.onMouseDown` / `Engine.onMouseUp`](../reference/classes/engine.md) events.

=== "Lua"

    ```lua
    if Input.isMousePressed(Input.MOUSE_BUTTON_LEFT) then
        local pos = Input.getMousePosition()
        shoot(pos.x, pos.y)
    end
    ```

=== "C++"

    ```cpp
    if (Input::isMousePressed(D_MOUSE_BUTTON_LEFT)) {
        Vector2 pos = Input::getMousePosition();
        shoot(pos.x, pos.y);
    }
    ```

### Mouse methods

| Method | Purpose |
| --- | --- |
| `isMousePressed(button)` | Button is currently held down |
| `isMouseEntered()` | Cursor is inside the canvas |
| `getMousePosition()` | Current cursor position in canvas coordinates |
| `getMouseScroll()` | Accumulated scroll wheel delta `(x, y)` since last frame |

### Cursor visibility, locking, and positioning

Use `Input` to read the current mouse state. Use `Engine` to control how the OS cursor behaves:

| API | Purpose |
| --- | --- |
| `Engine.mouseMode` / `Engine::setMouseMode(MouseMode)` | Set how the cursor behaves: `NORMAL`, `HIDDEN`, `CAPTURED`, or `CONFINED` |
| `Engine.setMousePosition(x, y)` / `Engine::setMousePosition(x, y)` | Set the mouse position in canvas coordinates |

A single mouse mode covers both cursor visibility and movement. `HIDDEN` only hides the cursor — it still moves freely. For first-person cameras or free-look controls use `CAPTURED`, which hides and locks the pointer so movement keeps generating input without letting it escape the window. `CONFINED` keeps a visible cursor trapped inside the window without switching to relative motion.

=== "Lua"

    ```lua
    function PlayerLook:init()
        Engine.mouseMode = MouseMode.CAPTURED
        RegisterEngineEvent(self, "onMouseMove")
    end

    function PlayerLook:onMouseMove(x, y, mods)
        local pos = Input.getMousePosition()
        -- Compare pos with the previous frame, or use the event values directly.
    end
    ```

=== "C++"

    ```cpp
    class PlayerLook : public doriax::ScriptBase {
    public:
        PlayerLook(doriax::Scene* scene, doriax::Entity entity)
            : ScriptBase(scene, entity) {
            Engine::setMouseMode(MouseMode::CAPTURED);
            REGISTER_ENGINE_EVENT(onMouseMove);
        }

        ~PlayerLook() {
            UNREGISTER_ENGINE_EVENT(onMouseMove);
        }

        void onMouseMove(float x, float y, int mods) {
            Vector2 pos = Input::getMousePosition();
            // Compare pos with the previous frame, or use x/y directly.
        }
    };
    ```

To place the cursor manually, pass logical canvas coordinates:

=== "Lua"

    ```lua
    Engine.setMousePosition(Engine.canvasWidth * 0.5, Engine.canvasHeight * 0.5)
    ```

=== "C++"

    ```cpp
    Engine::setMousePosition(
        Engine::getCanvasWidth() * 0.5f,
        Engine::getCanvasHeight() * 0.5f
    );
    ```

Desktop builds also move the OS cursor. On platforms that do not expose cursor warping, the engine updates its internal input position and the next real mouse event may replace it.

### Mouse button constants

| C++ macro | Lua property | Button |
| --- | --- | --- |
| `D_MOUSE_BUTTON_LEFT` | `Input.MOUSE_BUTTON_LEFT` | Primary / left button |
| `D_MOUSE_BUTTON_RIGHT` | `Input.MOUSE_BUTTON_RIGHT` | Secondary / right button |
| `D_MOUSE_BUTTON_MIDDLE` | `Input.MOUSE_BUTTON_MIDDLE` | Middle button / scroll wheel click |

## Touch

Touch input is the primary interaction model on mobile and web. Use the touch APIs for
multi-touch aware code; configure mouse/touch mirroring in Engine settings if you want
single-touch to also fire mouse events.

=== "Lua"

    ```lua
    for _, touch in ipairs(Input.getTouches()) do
        handleTouch(touch.position.x, touch.position.y)
    end
    ```

=== "C++"

    ```cpp
    for (const Touch& touch : Input::getTouches()) {
        handleTouch(touch.position.x, touch.position.y);
    }
    ```

### Touch methods

| Method | Purpose |
| --- | --- |
| `isTouch()` | True while at least one touch point is active |
| `numTouches()` | Number of active touch points |
| `getTouches()` | All active touch points, each with its `pointer` and `position` |
| `getTouchPosition(pointer)` | Position of the touch point with that `pointer`, or `(-1, -1)` if it is not active |

`pointer` identifies a finger while it stays on the screen, and it is the value the touch
events receive. It is not a position in the list: some devices use large numbers.

### On-screen controls

[`System::isTouchDevice()`](../reference/classes/system.md#istouchdevice) tells whether the
game runs on a phone or tablet, so it can show its own buttons from the start. Switch them
on after a touch and off after a key press too, so a phone with a keyboard or a touch-screen
laptop gets the right controls. Ignore Escape for this, because Android's Back button sends
it. To try them in the editor, turn on
[touch simulation](../editor/scene-view.md#touch-simulation) before pressing **Play**.

Each finger holds its own UI [Button](../reference/classes/button.md), so a movement button
stays pressed while other fingers tap the rest. Read `pressed` each frame, or use `onPress`
and `onRelease`:

=== "C++"

    ```cpp
    bool braking = brakeButton->getComponent<ButtonComponent>().pressed;
    ```

=== "Lua"

    ```lua
    local braking = brakeButton:getButtonComponent().pressed
    ```

A press belongs to the button it started on. For a pad where a finger slides from one
direction to the other without lifting, use images and read the active touch points:

=== "C++"

    ```cpp
    // true while any finger is on the image
    bool isTouched(Image* button) {
        Vector3 pos = button->getWorldPosition();
        Vector3 scale = button->getWorldScale();
        for (const Touch& touch : Input::getTouches()) {
            if (touch.position.x >= pos.x && touch.position.x <= pos.x + button->getWidth() * scale.x &&
                touch.position.y >= pos.y && touch.position.y <= pos.y + button->getHeight() * scale.y) {
                return true;
            }
        }
        return false;
    }
    ```

=== "Lua"

    ```lua
    -- true while any finger is on the image
    local function isTouched(button)
        local pos, scale = button:getWorldPosition(), button:getWorldScale()
        for _, touch in ipairs(Input.getTouches()) do
            local x, y = touch.position.x - pos.x, touch.position.y - pos.y
            if x >= 0 and x <= button.width * scale.x and y >= 0 and y <= button.height * scale.y then
                return true
            end
        end
        return false
    end
    ```

## Gamepad

Gamepad (controller) input is available on desktop (Windows, Linux, macOS), mobile
(Android, iOS), and web. Buttons and axes follow the standard Xbox-style layout, so a
single code path works across controllers and platforms.

Each connected controller has a numeric **id**. Poll a specific controller by id, or
subscribe to the [`Engine.onGamepad*`](../reference/classes/engine.md#callback-events)
events for connect/disconnect and button/axis edges.

=== "Lua"

    ```lua
    -- Poll the first controller (id 0)
    if Input.isGamepadConnected(0) then
        if Input.isGamepadButtonPressed(0, Input.GAMEPAD_BUTTON_A) then
            player:jump()
        end

        local moveX = Input.getGamepadAxis(0, Input.GAMEPAD_AXIS_LEFT_X)
        local moveY = Input.getGamepadAxis(0, Input.GAMEPAD_AXIS_LEFT_Y)
        player:move(moveX, moveY)
    end
    ```

=== "C++"

    ```cpp
    if (Input::isGamepadConnected(0)) {
        if (Input::isGamepadButtonPressed(0, D_GAMEPAD_BUTTON_A)) {
            player.jump();
        }

        float moveX = Input::getGamepadAxis(0, D_GAMEPAD_AXIS_LEFT_X);
        float moveY = Input::getGamepadAxis(0, D_GAMEPAD_AXIS_LEFT_Y);
        player.move(moveX, moveY);
    }
    ```

### Enumerating connected controllers

Gamepad ids are **sparse** — after a controller disconnects, the remaining ids can have
gaps (for example ids `0` and `2` with `1` missing). `numGamepads()` is a *count*, not
the highest id, so never loop `for i = 0, numGamepads() - 1` and treat `i` as an id.
Instead map a dense index to a real id with `getGamepadId(index)`:

=== "Lua"

    ```lua
    for i = 0, Input.numGamepads() - 1 do
        local id = Input.getGamepadId(i)
        if Input.isGamepadButtonPressed(id, Input.GAMEPAD_BUTTON_START) then
            pauseGame()
        end
    end
    ```

=== "C++"

    ```cpp
    for (size_t i = 0; i < Input::numGamepads(); i++) {
        int id = Input::getGamepadId(i);
        if (Input::isGamepadButtonPressed(id, D_GAMEPAD_BUTTON_START)) {
            pauseGame();
        }
    }
    ```

### Events

For one-shot press/release and connect/disconnect notifications, subscribe to the engine
events instead of polling:

=== "Lua"

    ```lua
    function Controller:init()
        RegisterEngineEvent(self, "onGamepadConnect")
        RegisterEngineEvent(self, "onGamepadButtonDown")
    end

    function Controller:onGamepadConnect(gamepad)
        print("Controller connected: " .. Input.getGamepadName(gamepad))
    end

    function Controller:onGamepadButtonDown(gamepad, button)
        if button == Input.GAMEPAD_BUTTON_A then
            player:jump()
        end
    end
    ```

=== "C++"

    ```cpp
    class Controller : public doriax::ScriptBase {
    public:
        Controller(doriax::Scene* scene, doriax::Entity entity)
            : ScriptBase(scene, entity) {
            REGISTER_ENGINE_EVENT(onGamepadConnect);
            REGISTER_ENGINE_EVENT(onGamepadButtonDown);
        }

        ~Controller() {
            UNREGISTER_ENGINE_EVENT(onGamepadConnect);
            UNREGISTER_ENGINE_EVENT(onGamepadButtonDown);
        }

        void onGamepadConnect(int gamepad) { /* ... */ }

        void onGamepadButtonDown(int gamepad, int button) {
            if (button == D_GAMEPAD_BUTTON_A) player.jump();
        }
    };
    ```

The full event list is `onGamepadConnect`, `onGamepadDisconnect`, `onGamepadButtonDown`,
`onGamepadButtonUp`, and `onGamepadAxisMove` — see
[Engine](../reference/classes/engine.md#callback-events).

### Gamepad methods

| Method | Purpose |
| --- | --- |
| `isGamepadConnected(id)` | True while a controller with this id is connected |
| `getGamepadName(id)` | Human-readable controller name |
| `isGamepadButtonPressed(id, button)` | Button is currently held down |
| `getGamepadAxis(id, axis)` | Current axis value, `-1.0`…`1.0` |
| `numGamepads()` | Number of connected controllers |
| `getGamepadId(index)` | Real id of the `index`-th connected controller (`-1` if out of range) |

### Gamepad button constants

Buttons use the standard Xbox layout. In Lua, replace the `D_GAMEPAD_BUTTON_` prefix with
`Input.GAMEPAD_BUTTON_`. PlayStation-style aliases map to the same values.

| C++ constant | Value | Xbox | PlayStation alias |
| --- | --- | --- | --- |
| `D_GAMEPAD_BUTTON_A` | 0 | A | `D_GAMEPAD_BUTTON_CROSS` |
| `D_GAMEPAD_BUTTON_B` | 1 | B | `D_GAMEPAD_BUTTON_CIRCLE` |
| `D_GAMEPAD_BUTTON_X` | 2 | X | `D_GAMEPAD_BUTTON_SQUARE` |
| `D_GAMEPAD_BUTTON_Y` | 3 | Y | `D_GAMEPAD_BUTTON_TRIANGLE` |
| `D_GAMEPAD_BUTTON_LEFT_BUMPER` | 4 | LB | L1 |
| `D_GAMEPAD_BUTTON_RIGHT_BUMPER` | 5 | RB | R1 |
| `D_GAMEPAD_BUTTON_BACK` | 6 | View / Back | Share |
| `D_GAMEPAD_BUTTON_START` | 7 | Menu / Start | Options |
| `D_GAMEPAD_BUTTON_GUIDE` | 8 | Guide | PS |
| `D_GAMEPAD_BUTTON_LEFT_THUMB` | 9 | Left stick click | L3 |
| `D_GAMEPAD_BUTTON_RIGHT_THUMB` | 10 | Right stick click | R3 |
| `D_GAMEPAD_BUTTON_DPAD_UP` | 11 | D-pad up | |
| `D_GAMEPAD_BUTTON_DPAD_RIGHT` | 12 | D-pad right | |
| `D_GAMEPAD_BUTTON_DPAD_DOWN` | 13 | D-pad down | |
| `D_GAMEPAD_BUTTON_DPAD_LEFT` | 14 | D-pad left | |

### Gamepad axis constants

Axis values range from `-1.0` to `1.0`. In Lua, replace `D_GAMEPAD_AXIS_` with
`Input.GAMEPAD_AXIS_`.

| C++ constant | Value | Range |
| --- | --- | --- |
| `D_GAMEPAD_AXIS_LEFT_X` | 0 | Left stick, `-1` left … `+1` right |
| `D_GAMEPAD_AXIS_LEFT_Y` | 1 | Left stick, `-1` up … `+1` down |
| `D_GAMEPAD_AXIS_RIGHT_X` | 2 | Right stick, `-1` left … `+1` right |
| `D_GAMEPAD_AXIS_RIGHT_Y` | 3 | Right stick, `-1` up … `+1` down |
| `D_GAMEPAD_AXIS_LEFT_TRIGGER` | 4 | Left trigger, `-1` released … `+1` pressed |
| `D_GAMEPAD_AXIS_RIGHT_TRIGGER` | 5 | Right trigger, `-1` released … `+1` pressed |

!!! note "Stick and trigger conventions"
    The Y axes are **down-positive** (up is `-1`), matching screen coordinates.
    **Triggers rest at `-1`** and reach `+1` when fully pressed — a released trigger reads
    `-1`, not `0`, and this holds from the moment a controller connects. Apply a small dead
    zone to the sticks (for example, ignore values under `0.15`) to avoid drift from analog
    noise.

## Input actions

An **input action** is a name, such as `Jump`, with the inputs that give it a value. Scripts
and [logic graphs](../editor/logic-graphs.md) ask for the name, not for each device. The
actions of a project are set in [Project Settings → Input](../editor/project-settings.md#input).
With these two, a player moves and jumps with the keyboard or with any gamepad:

| Action | Inputs |
| --- | --- |
| `Jump` | `KEY_SPACE`, `GAMEPAD_BUTTON_A` |
| `MoveX` | `KEY_A` (opposite), `KEY_D`, `GAMEPAD_AXIS_LEFT_X` |

=== "Lua"

    ```lua
    function Player:init()
        RegisterEngineEvent(self, "onUpdate")
        RegisterEngineEvent(self, "onActionDown")
    end

    function Player:onActionDown(action)
        if action == "Jump" then
            self:jump()
        end
    end

    function Player:onUpdate()
        self:walk(Input.getActionValue("MoveX") * Engine.deltatime)
    end
    ```

=== "C++"

    ```cpp
    class Player : public doriax::ScriptBase {
    public:
        Player(doriax::Scene* scene, doriax::Entity entity)
            : ScriptBase(scene, entity) {
            REGISTER_ENGINE_EVENT(onUpdate);
            REGISTER_ENGINE_EVENT(onActionDown);
        }

        void onActionDown(std::string action) {
            if (action == "Jump") jump();
        }

        void onUpdate() {
            walk(Input::getActionValue("MoveX") * Engine::getDeltatime());
        }
    };
    ```

The value of an action is the sum of its inputs, kept between `-1` and `1`. A key or a button
gives `1`, a stick `-1` to `1`, and a trigger `0` to `1`. An **opposite** input counts the
other way, so `MoveX` is `-1` with A held, `1` with D and `0` with both. Sticks and triggers
have a dead zone of `0.2`, and the value starts from `0` after it.

An action is pressed while its value is over `0.5`, and one that a stick holds is let go at
`0.4`. The opposite way never presses it: read the value of an action that goes both ways.

Every gamepad gives the actions, and the one that gives the most counts. When each player has
a gamepad, use the [gamepad functions](#gamepad-methods), which take its id.

### Action methods

| Method | Purpose |
| --- | --- |
| `isActionPressed(action)` | Action is currently pressed |
| `getActionValue(action)` | Current value, `-1.0`…`1.0` |
| `setActionValue(action, value)` | Adds a value from a script, until it is set again |
| `setActionBindings(action, inputs)` | Gives an action other inputs, or adds one |
| `getActionBindings(action)` | The inputs of an action, as a list |
| `getActions()` | The names of the actions |

`Engine.onActionDown` and `Engine.onActionUp` tell when one is pressed and released. What
changes while they run is told after every handler has heard them, by the next frame. What
changes while [`pauseGameEvents`](../reference/classes/engine.md#pausegameevents) holds the
events is told when they come back.

### Buttons on the screen

A script presses an action from a UI [Button](../reference/classes/button.md) with
`setActionValue`, and `0` lets it go:

=== "Lua"

    ```lua
    function JumpButton:onPress()
        Input.setActionValue("Jump", 1)
    end

    function JumpButton:onRelease()
        Input.setActionValue("Jump", 0)
    end
    ```

=== "C++"

    ```cpp
    void JumpButton::onPress() {
        Input::setActionValue("Jump", 1.0f);
    }

    void JumpButton::onRelease() {
        Input::setActionValue("Jump", 0.0f);
    }
    ```

### Letting the player choose

In code, an input is the name of its constant without the `D_`, and a `-` in front makes it
the opposite one: `{"-KEY_A", "KEY_D"}`. `getKeyName`, `getMouseButtonName`,
`getGamepadButtonName` and `getGamepadAxisName` give the name for what an event receives:

=== "Lua"

    ```lua
    function KeyMenu:onKeyDown(key, isRepeat, mods)
        Input.setActionBindings("Jump", {Input.getKeyName(key), "GAMEPAD_BUTTON_A"})
        UserSettings.setStringForKey("jumpKey", Input.getKeyName(key))
    end
    ```

=== "C++"

    ```cpp
    void KeyMenu::onKeyDown(int key, bool repeat, int mods) {
        Input::setActionBindings("Jump", {Input::getKeyName(key), "GAMEPAD_BUTTON_A"});
        UserSettings::setStringForKey("jumpKey", Input::getKeyName(key).c_str());
    }
    ```

The key just chosen is still down, and counts from its next press. The project's own inputs
come back when it starts again, so a script reads the
[saved](../reference/classes/usersettings.md) key and sets it then.

## Modifiers

Modifier key state is available for keyboard shortcuts:

`getModifiers()` returns a bitmask, so test individual modifiers with bitwise AND.

=== "Lua"

    ```lua
    local mods = Input.getModifiers()
    if (mods & Input.MODIFIER_CONTROL) ~= 0 then
        -- Ctrl is held
    end
    ```

=== "C++"

    ```cpp
    int mods = Input::getModifiers();
    if (mods & D_MODIFIER_CONTROL) {
        // Ctrl is held
    }
    ```

Modifier constants (C++ `D_MODIFIER_*` / Lua `Input.MODIFIER_*`): `SHIFT`, `CONTROL`,
`ALT`, `SUPER`, `CAPS_LOCK`, and `NUM_LOCK`.

## Mouse and touch mirroring

Configure the engine to mirror mouse events as touch events or vice versa. The flags are
`callMouseInTouchEvent` (fire mouse callbacks from touch input) and
`callTouchInMouseEvent` (fire touch callbacks from mouse input):

=== "Lua"

    ```lua
    Engine.callMouseInTouchEvent = true   -- touch input also fires mouse callbacks
    Engine.callTouchInMouseEvent = true   -- mouse input also fires touch callbacks
    ```

=== "C++"

    ```cpp
    Engine::setCallMouseInTouchEvent(true);   // touch input also fires mouse callbacks
    Engine::setCallTouchInMouseEvent(true);   // mouse input also fires touch callbacks
    ```

This simplifies cross-platform code — write one input path that works for both desktop
and mobile.

## UI input

UI widgets consume pointer and touch events automatically. Once a script focuses a button,
the UI also takes the arrow keys, Tab, Enter, Space, the d-pad, the left stick, and the gamepad
A button, so menus work with a keyboard or a controller. See
[Keyboard and gamepad navigation](user-interface.md#keyboard-and-gamepad-navigation).

The events a UI widget uses don't reach the gameplay input handlers (so the player doesn't
shoot when tapping a button), because `ignoreEventsHandledByUI` is on by default. They don't
reach the [input actions](#input-actions) either. Turn it off to let both see them too:

=== "Lua"

    ```lua
    Engine.ignoreEventsHandledByUI = false
    ```

=== "C++"

    ```cpp
    Engine::setIgnoreEventsHandledByUI(false);
    ```

## Virtual keyboard (mobile)

On Android, on iOS and in the browser of a phone or a tablet, open the system virtual keyboard
for text input:

=== "Lua"

    ```lua
    System.showVirtualKeyboard("")   -- the text argument is required in Lua
    System.hideVirtualKeyboard()
    ```

=== "C++"

    ```cpp
    System::instance().showVirtualKeyboard();   // text argument defaults to L""
    System::instance().hideVirtualKeyboard();
    ```

A tap on a [TextEdit](../reference/classes/textedit.md) opens the keyboard. It closes when
the typing ends: on a tap elsewhere, on Escape, or when a script moves the focus to a button.
On Android, Back closes the keyboard first, and pressing it again leaves the field.

A browser opens the keyboard only in answer to a press. On the web, call `showVirtualKeyboard`
from a press or click event, not from `init` or a timer.

While text is being typed on Android, the keys that type go to the text, and a TV remote's
center button works as Enter there. The other keys still reach the game, like the arrows, Back,
and the gamepad buttons. Once the keyboard is hidden with `hideVirtualKeyboard`, all of them do.

## Cross-platform advice

- Always provide both keyboard/mouse and touch code paths. With
  [input actions](#input-actions), the scripts that move the player ask for one name.
- Use the named key constants (`Input.KEY_*` in Lua, `D_KEY_*` in C++) instead of raw
  numbers so the code stays readable.
- Avoid relying on platform-specific keys (e.g. Windows key, macOS Command) for core
  gameplay mechanics.
- Test canvas/input coordinate scaling together — a touch at screen position (x, y)
  maps to logical canvas coordinates depending on the active scaling mode.

## See also

- [Input](../reference/classes/input.md) — full API reference with all constants
- [System](../reference/classes/system.md) — virtual keyboard and platform utilities
- [User Interface](user-interface.md) — UI event handling
