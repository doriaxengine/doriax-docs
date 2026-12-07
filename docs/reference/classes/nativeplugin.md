---
description: NativePlugin API reference (C++ and Lua) — call the plugins of a project on Android, iOS, macOS, the web and in C++, receive their events, and write C++ plugin classes.
---

# NativePlugin

**C++ type:** `NativePlugin` (static) · **Header:** `NativePlugin.h`

## Description

Calls the [plugins](../../manual/plugins.md) of the project, and receives the events they
send. A plugin is a folder of the project with code for each platform: an Android Java or
Kotlin class, an iOS or macOS Objective-C or Swift class, a JavaScript class for the web,
or a C++ class built everywhere. Scripts reach any of them here by plugin and method name.

The class exists on every platform. Where a plugin has no part for the platform,
[`has`](#has) returns false and [`call`](#call) returns nil. In the editor's Play, the C++
parts of plugins answer.

Calls run the plugin method on the engine thread and return its result. Events arrive at
the start of a frame.

=== "C++"

    ```cpp
    REGISTER_EVENT(NativePlugin::onEvent, onPluginEvent);

    if (NativePlugin::has("Vibration")) {
        NativePlugin::call("Vibration", "vibrate", 200);
    }

    void Game::onPluginEvent(std::string plugin, std::string event, std::vector<PluginValue> values) {
        if (plugin == "Vibration" && event == "vibrated") rumbles++;
    }
    ```

=== "Lua"

    ```lua
    RegisterEvent(self, NativePlugin.onEvent, "onPluginEvent")

    if NativePlugin.has("Vibration") then
        NativePlugin.call("Vibration", "vibrate", 200)
    end

    function Game:onPluginEvent(plugin, event, values)
        if plugin == "Vibration" and event == "vibrated" then
            self.rumbles = self.rumbles + 1
        end
    end
    ```

### Methods

| Type | Name | Langs |
| --- | --- | --- |
| static std::vector&lt;std::string&gt; | [getPlugins](#getplugins) | C++ \| Lua |
| static bool | [has](#has) | C++ \| Lua |
| static [PluginValue](#pluginvalue) | [call](#call) | C++ \| Lua |
| static [PluginValue](#pluginvalue) | [callArgs](#call) | C++ |
| static void | [addPlugin](#addplugin-removeplugin) | C++ |
| static bool | [removePlugin](#addplugin-removeplugin) | C++ |
| static void | [clearPlugins](#addplugin-removeplugin) | C++ |
| static [Plugin](#plugin)* | [getPlugin](#getplugin) | C++ |
| static void | [reset](#reset-pauseplugins-resumeplugins) | C++ |
| static void | [pausePlugins](#reset-pauseplugins-resumeplugins) | C++ |
| static void | [resumePlugins](#reset-pauseplugins-resumeplugins) | C++ |

### Callback events

| Callback | Name | Languages |
| --- | --- | --- |
| void(std::string, std::string, std::vector&lt;PluginValue&gt;) | [onEvent](#events) | C++ \| Lua |

## Method details

### getPlugins

* static std::vector&lt;std::string&gt; **getPlugins**()

The names of the plugins in this build that have a class for this platform, sorted. Empty
where there are none. In Lua it is a table of strings.

---

### has

* static bool **has**(const std::string& plugin)

Whether the build has a plugin with this name. Check it before calling a plugin from code
that also runs on other platforms.

---

### call

* static [PluginValue](#pluginvalue) **call**(const std::string& plugin, const std::string& method, Args&&... args)
* static [PluginValue](#pluginvalue) **callArgs**(const std::string& plugin, const std::string& method, const std::vector&lt;PluginValue&gt;& args)

Runs a method of the plugin and returns its result. The arguments are booleans, integers,
numbers, strings and nil; `callArgs` takes them as a list built at runtime. Numbers convert
to the parameter types of the method, and of several methods with the same name, the one
that matches the values best runs. See [Values](../../manual/plugins.md#values).

When the platform has its own part of the plugin and the plugin also has a C++ part, the
platform's part answers.

The result is nil when the method returns nothing, and also when the call fails: the
plugin is missing, it has no such method for those arguments, or the method threw. A
missing plugin logs one warning per name, and the other failures are logged by the
platform.

In Lua, the result is the plain value, and passing a table or another object is an error.

Call it from the engine thread, where scripts run.

---

### addPlugin / removePlugin {#addplugin-removeplugin}

* static void **addPlugin**(const std::string& name, std::unique_ptr&lt;[Plugin](#plugin)&gt; plugin)
* static bool **removePlugin**(const std::string& name)
* static void **clearPlugins**()

Add and remove C++ plugins. `addPlugin` replaces a C++ plugin of the same name, sets the
plugin's name and calls its `onCreate()`; `removePlugin` calls `onDestroy()` before the
object goes. The generated code of a build adds the classes of the project's
[C++ plugins](../../manual/plugins-cpp.md) this way, and the engine clears them when it
shuts down.

---

### getPlugin

* static [Plugin](#plugin)* **getPlugin**(const std::string& name)

The C++ plugin of that name, for C++ code to cast to its class and call directly. Null
when there is none, also for a plugin that answers from a platform part.

---

### reset / pausePlugins / resumePlugins {#reset-pauseplugins-resumeplugins}

* static void **reset**()
* static void **pausePlugins**()
* static void **resumePlugins**()

What the engine calls, and the editor's Play: `reset` removes the C++ plugins and drops the
events not yet delivered, when the app shuts down or Play stops; `pausePlugins` and
`resumePlugins` call `onPause()` and `onResume()` of the plugins when the app pauses and
resumes. A game doesn't need them.

## Events

`onEvent` is a static `FunctionSubscribe` member; subscribe with `REGISTER_EVENT` in C++
or `RegisterEvent` in Lua (see [Events](../../manual/events.md#service-events)). C++
handlers take the parameters by value, exactly as listed.

| Event | Parameters | When |
| --- | --- | --- |
| `onEvent` | `std::string plugin, std::string event, std::vector<PluginValue> values` | A plugin called `emit(event, values...)`. Every plugin's events arrive here, so check the names |

In Lua, `values` is a table: `values[1]` is the first value. A nil value leaves a hole in
it, so plugins that send several values should not send nil between them.

## Plugin

**C++ type:** `doriax::Plugin` · **Header:** `NativePlugin.h`

Base of a [C++ plugin](../../manual/plugins-cpp.md). A subclass adds the methods
`NativePlugin.call` reaches with `addMethod`, usually in its constructor, and sends events
with `emit`.

| Type | Name |
| --- | --- |
| void | **addMethod**(const std::string& method, Ret (T::\*function)(Args...)) |
| void | **addMethod**(const std::string& method, Ret (T::\*function)(Args...) const) |
| void | **addMethod**(const std::string& method, F function) |
| void | **emit**(const std::string& event, Values&&... values) |
| const std::string& | **getName**() const |
| virtual void | **onCreate**() |
| virtual void | **onDestroy**() |
| virtual void | **onPause**() |
| virtual void | **onResume**() |
| bool | **call**(const std::string& method, const std::vector&lt;PluginValue&gt;& args, PluginValue& result) |

`addMethod` and `emit` are protected. A method takes `bool`, integer types, `float`,
`double`, `std::string` (by value or `const` reference) and `PluginValue`, or a single
`const std::vector<PluginValue>&` that takes any number of values, and returns `void`, one
of those types or `const char*`. Methods added under one name are overloads. `emit` can
run on any thread. `call` runs a method as `NativePlugin` does, and returns false when no
method of that name takes the values.

## PluginValue

**C++ type:** `PluginValue` · **Header:** `NativePlugin.h`

One value going to or coming from a plugin: nothing, a boolean, an integer, a number or a
string. It builds from those C++ types, so they can be passed to `call` directly. Lua has
no such type: values are plain Lua values there.

| Type | Name |
| --- | --- |
| [PluginValueType](#pluginvaluetype) | **getType**() const |
| bool | **isNil**() const |
| bool | **asBool**(bool defaultValue = false) const |
| long long | **asInteger**(long long defaultValue = 0) const |
| double | **asNumber**(double defaultValue = 0) const |
| std::string | **asString**(const std::string& defaultValue = "") const |

The `as` methods return the default when the value has another type. Integers and numbers
convert to each other: `asInteger()` of `2.9` is `2`.

```cpp
PluginValue level = NativePlugin::call("Battery", "getLevel");
if (!level.isNil()) Log::print("Battery at %lld%%", level.asInteger());
```

## Enumerations

### PluginValueType

C++ only.

* **NIL** — No value.
* **BOOLEAN** — A `bool`.
* **INTEGER** — A whole number, kept as `long long`.
* **NUMBER** — A `double`.
* **STRING** — A `std::string`, in UTF-8.
