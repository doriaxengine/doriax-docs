---
description: Plugins are project folders with your own Android, iOS, macOS, web or C++ code, and Lua for the editor. Exports build them in, scripts call them with NativePlugin.
---

# Plugins

A plugin is a folder of your project with code the engine has no class for: a store SDK,
Game Center, Steam, the share sheet, a browser API, a file format of your own. Its parts
hold that code for each platform, and an `editor` part can add tools to the editor
itself. Scripts reach every part through one class,
[`NativePlugin`](../reference/classes/nativeplugin.md), by the plugin's name.

The plugin lives in the project, not in the engine. Exports copy it into what they
generate, so no template has to be edited by hand and the plugin keeps working when
Doriax is updated. Copying the folder into another project installs it there.

## A plugin folder

Any folder of the project with a `doriax-plugin.yaml` is a plugin. Each part is a folder
next to it, and each is optional:

```
MyGame/
└── plugins/
    └── Haptics/
        ├── doriax-plugin.yaml  ← its name, and the settings of each part
        ├── android/            ← Java and Kotlin, libraries, manifest entries
        ├── ios/                ← Objective-C and Swift for iOS
        ├── macos/              ← Objective-C and Swift for macOS
        ├── web/                ← JavaScript for web exports
        ├── cpp/                ← C++ for every platform, the editor's Play included
        └── editor/             ← Lua that adds menus and windows to the editor
```

| Part | Language | Built into | Page |
| --- | --- | --- | --- |
| `android` | Java, Kotlin | The Android Studio workspace of Source Code exports | [Android Plugins](plugins-android.md) |
| `ios`, `macos` | Objective-C, Swift | The Xcode workspace of Source Code exports | [iOS and macOS Plugins](plugins-apple.md) |
| `web` | JavaScript | Web exports, and the web builds of Source Code exports | [Web Plugins](plugins-web.md) |
| `cpp` | C++ | Every build: the editor's Play, Desktop, Web and Source Code exports | [C++ Plugins](plugins-cpp.md) |
| `editor` | Lua | The editor, while a project you trust is open | [Editor Extensions](editor-extensions.md) |

The folder can sit anywhere in the project and have any name; `plugins/<Name>` is only a
convention. The part folders and the descriptor never ship as assets or Lua files, and a
C++ script directory never compiles a `cpp` part twice. Anything else in the plugin
folder is ordinary project content, so a plugin can bring a Lua module or a C++ script
that wraps its calls.

## The descriptor

`doriax-plugin.yaml` names the plugin and holds a section for each part that needs
settings. A part is in the plugin when it has its folder or its section.

```yaml
# plugins/Haptics/doriax-plugin.yaml
name: Haptics
android:
  class: com.example.haptics.HapticsPlugin
ios:
  class: HapticsPlugin
  frameworks: [CoreHaptics]
web:
  class: HapticsPlugin
cpp:
  class: HapticsDesktop
  platforms: [windows, linux, macos]
```

`name` is the name scripts call the plugin by: letters, digits and underscores, starting
with a letter, and unique in the project, also ignoring letter case. The keys of each section are on the page of its
part. An export refuses a plugin whose descriptor has a mistake, and says which key.

## Calling a plugin

`NativePlugin.call` takes the plugin's name, a method name and its arguments, and returns
what the method returns. `NativePlugin.has` tells whether this build has the plugin:

=== "C++"

    ```cpp
    #include "NativePlugin.h"

    if (NativePlugin::has("Haptics")) {
        NativePlugin::call("Haptics", "vibrate", 200);
    }
    ```

=== "Lua"

    ```lua
    if NativePlugin.has("Haptics") then
        NativePlugin.call("Haptics", "vibrate", 200)
    end
    ```

Code that calls a plugin compiles and runs everywhere. Where the plugin has no part for
the platform, `has` returns false and `call` returns nil, with one warning in the log per
plugin name.

### Values

Arguments and results are nil, booleans, integers, numbers and strings:

| Lua | C++ ([`PluginValue`](../reference/classes/nativeplugin.md#pluginvalue)) | What a part receives |
| --- | --- | --- |
| `nil` | empty `PluginValue` | `null` or `nil`, and nothing from a method that returns nothing |
| boolean | `bool` | a boolean |
| integer | integer types | an integer of the type the method takes, or a JavaScript number |
| float | `float`, `double` | a floating point number of the type the method takes |
| string | `std::string`, `const char*` | a string, in UTF-8 |

Numbers convert to the types the method declares, so a `200` reaches an `int` or a
`double` parameter alike. Of several methods with the same name, the one whose parameters
fit the values best runs. For anything richer, like a list of products, pass a JSON
string.

A call that fails returns nil and logs why: the plugin has no method with that name taking
those values, or the method failed.

### Events

A plugin reports what happens on its own, or the result of something slow, with an event.
Every part has an `emit` method that takes the event's name and its values, and can be
called from any thread. The game gets the events of every plugin through
`NativePlugin.onEvent`, at the start of the next frame, on the engine thread:

=== "C++"

    ```cpp
    REGISTER_EVENT(NativePlugin::onEvent, onPluginEvent);

    void Game::onPluginEvent(std::string plugin, std::string event, std::vector<PluginValue> values) {
        if (plugin == "Haptics" && event == "vibrated") {
            Log::print("Vibrated for %lld ms", values[0].asInteger());
        }
    }
    ```

=== "Lua"

    ```lua
    RegisterEvent(self, NativePlugin.onEvent, "onPluginEvent")

    function Game:onPluginEvent(plugin, event, values)
        if plugin == "Haptics" and event == "vibrated" then
            Log.print("Vibrated for " .. values[1] .. " ms")
        end
    end
    ```

Events sent while the app starts wait for the first frame, so scripts of the start scene
that subscribe when they start receive them. An event with no subscriber when it is
delivered is dropped. In Lua, a nil among the values leaves a hole in the table.

## One name on every platform

A plugin can answer on each platform with the part made for it, so scripts call the same
name and methods everywhere. In the descriptor above, Android runs the Java class, iOS the
Objective-C or Swift class, web exports the JavaScript class, and the desktops the C++
class.

When a platform has both its own part and the C++ part, its own part answers, and the C++
class isn't created there: one plugin starts once. The C++ part
answers where no other part does; list its platforms with `cpp.platforms` to compile it
only where it is needed.

## Sharing a plugin between projects

A plugin is one folder, so the same plugin serves many projects. Copy the folder into each
one, or keep the plugin in a repository of its own and add it to each project as a Git
submodule, which keeps every project on the version it was tested with.

A symbolic link to a plugin folder kept elsewhere works too: the editor, Play and exports
build its parts from where the link is. Exports don't follow links for other files, though,
so files kept in a linked plugin's folder outside its parts, like a Lua module, can be left
out of them; use a copy or a submodule for a plugin that brings those.

## Turning plugins off

**Project Settings → Plugins** lists the plugins found in the project with their parts.
Untick one to keep its folder but leave it out of every build and of the editor. The list
also shows what is wrong with a plugin whose descriptor has a mistake. It is saved as
`disabledPlugins` in `project.yaml`.

**Project → Reload Plugins**, or **Refresh** and then **OK** in that tab, reads the plugins
again, for the editor parts of plugins added while the project is open. Builds always read
them anew.

## What builds where

| Build | Parts |
| --- | --- |
| The editor's Play | `cpp` (for the platform the editor runs on) and `editor` |
| Desktop export | `cpp` |
| Web export | `cpp` and `web` |
| Source Code export | All of them, each where its platform builds |

A Source Code export puts the `cpp`, `ios` and `macos` parts in `project/plugins`, the web
scripts in `project/plugins/web-plugins.js` and the `android` parts in the Android Studio
workspace. Change plugins in the project and export again: what an export generates is
overwritten.
