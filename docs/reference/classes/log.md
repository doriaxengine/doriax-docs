---
description: Log API reference — console output and log levels (C++ and Lua).
---

# Log

## Description

`Log` provides static methods for writing messages to the platform console or log sink. Output goes to the editor's Output panel during play mode, and to `stdout`/`logcat`/Xcode console on each platform. All methods accept `printf`-style format strings.

In the Output panel, lines written while the project plays carry the Play icon, apart from the editor's own. The level follows it, as in `[Warning]`, and `Log::print` lines have none. Copied text, [`editor.log`](../../about/faq.md#where-can-i-find-the-editor-crash-log) and the AI tools read `[Project]` in place of the icon.

The panel's filter hides each level, and the **Editor** and **Project** boxes hide everything from one side. **Clear on Play**, in the panel's right-click menu, empties it each time Play starts.

In Lua, the global `print()` function is also available as an alias for `Log.print`.

=== "C++"

    ```cpp
    #include "Doriax.h"
    using namespace doriax;

    Log::print("Player health: %d", health);
    Log::warn("Physics body not loaded yet!");
    ```

=== "Lua"

    ```lua
    Log.print("Player health: " .. health)
    Log.warn("Physics body not loaded yet!")
    -- or use the Lua global:
    print("Hello from script")
    ```

### Methods

| Returns | Name | Languages |
| --- | --- | --- |
| static void | [print](#print) | C++ \| Lua |
| static void | [verbose](#verbose) | C++ \| Lua |
| static void | [debug](#debug) | C++ \| Lua |
| static void | [warn](#warn) | C++ \| Lua |
| static void | [error](#error) | C++ \| Lua |

## Log levels

The engine filters messages based on the build configuration (defined in `System.h`):

| Macro | Level | Description |
| --- | --- | --- |
| `D_LOG_VERBOSE` | 1 | Detailed trace information; typically disabled in release builds. |
| `D_LOG_DEBUG` | 2 | Debug-level messages useful during development. |
| `D_LOG_WARN` | 3 | Non-fatal warnings that may indicate incorrect usage. |
| `D_LOG_ERROR` | 4 | Errors that require attention; may terminate the operation. |

## Method details

### print

* `static void print(const char* text, ...)`

Writes a plain message to the log with no severity prefix. Use for general informational output and debugging.

=== "C++"

    ```cpp
    Log::print("Score: %d  Time: %.2f", score, elapsed);
    ```

=== "Lua"

    ```lua
    Log.print("Score: " .. score .. "  Time: " .. string.format("%.2f", elapsed))
    -- or:
    print("Score:", score)
    ```

---

### verbose

* `static void verbose(const char* text, ...)`

Logs a `VERBOSE`-level message. Typically compiled out in release; use for high-frequency trace output such as per-frame diagnostics.

=== "C++"

    ```cpp
    Log::verbose("Frame %d: entity count = %zu", frame, scene.getEntityList().size());
    ```

=== "Lua"

    ```lua
    Log.verbose("Frame " .. frame .. ": entity count = " .. count)
    ```

---

### debug

* `static void debug(const char* text, ...)`

Logs a `DEBUG`-level message. Only debug builds have them: the released editor and release exports print nothing. Use [print](#print) to see a message in Play.

=== "C++"

    ```cpp
    Log::debug("Enemy spawned at (%.1f, %.1f)", x, y);
    ```

=== "Lua"

    ```lua
    Log.debug("Enemy spawned at " .. x .. ", " .. y)
    ```

---

### warn

* `static void warn(const char* text, ...)`

Logs a `WARN`-level message. Use for recoverable issues: missing optional resources, fallback paths taken, or unexpected but non-fatal conditions.

=== "C++"

    ```cpp
    if (!body.isEnabled()) {
        Log::warn("Trying to apply force to a disabled body (entity %u)", entity);
    }
    ```

=== "Lua"

    ```lua
    if not body.enabled then
        Log.warn("Trying to apply force to a disabled body")
    end
    ```

---

### error

* `static void error(const char* text, ...)`

Logs an `ERROR`-level message. Use for critical failures that prevent correct execution.

=== "C++"

    ```cpp
    if (!mesh.load()) {
        Log::error("Failed to load mesh for entity %u", entity);
    }
    ```

=== "Lua"

    ```lua
    if not mesh:load() then
        Log.error("Failed to load mesh")
    end
    ```
