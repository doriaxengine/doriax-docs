---
description: NativePlugin API reference (C++ and Lua) — call the Android plugins of a project and receive their events.
---

# NativePlugin

**C++ type:** `NativePlugin` (static) · **Header:** `NativePlugin.h`

## Description

Calls the platform plugins built into an export, and receives the events they send. A
plugin is a folder of the project with Android code, described in
[Android Plugins](../../manual/android-plugins.md): its Java class exposes methods with
`@PluginMethod`, and scripts reach them here by plugin and method name.

The class exists on every platform. Only Android exports have plugins: elsewhere, and in
the editor's Play, [`has`](#has) returns false and [`call`](#call) returns nil.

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

### Callback events

| Callback | Name | Languages |
| --- | --- | --- |
| void(std::string, std::string, std::vector&lt;PluginValue&gt;) | [onEvent](#events) | C++ \| Lua |

## Method details

### getPlugins

* static std::vector&lt;std::string&gt; **getPlugins**()

The names of the plugins in this build that have a class, sorted. Empty where there are
none. In Lua it is a table of strings.

---

### has

* static bool **has**(const std::string& plugin)

Whether the build has a plugin with this name. Check it before calling a plugin from code
that also runs on other platforms.

---

### call

* static [PluginValue](#pluginvalue) **call**(const std::string& plugin, const std::string& method, Args&&... args)
* static [PluginValue](#pluginvalue) **callArgs**(const std::string& plugin, const std::string& method, const std::vector&lt;PluginValue&gt;& args)

Runs a `@PluginMethod` method of the plugin and returns its result. The arguments are
booleans, integers, numbers, strings and nil; `callArgs` takes them as a list built at
runtime. Numbers convert to the parameter types of the Java method, and of several methods
with the same name, the one that matches the values best runs. See
[the value table](../../manual/android-plugins.md#values).

The result is nil when the method returns nothing, and also when the call fails: the
plugin is missing, it has no such method for those arguments, or the method threw. A
missing plugin logs one warning per name, and the other failures are logged by the
platform.

In Lua, the result is the plain value, and passing a table or another object is an error.

Call it from the engine thread, where scripts run.

## Events

`onEvent` is a static `FunctionSubscribe` member; subscribe with `REGISTER_EVENT` in C++
or `RegisterEvent` in Lua (see [Events](../../manual/events.md#service-events)). C++
handlers take the parameters by value, exactly as listed.

| Event | Parameters | When |
| --- | --- | --- |
| `onEvent` | `std::string plugin, std::string event, std::vector<PluginValue> values` | A plugin called `emit(event, values...)`. Every plugin's events arrive here, so check the names |

In Lua, `values` is a table: `values[1]` is the first value. A nil value leaves a hole in
it, so plugins that send several values should not send nil between them.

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
