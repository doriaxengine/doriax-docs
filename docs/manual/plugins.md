---
description: Plugins are folders with your own Android, iOS, macOS, web, C++ or Lua code, and Lua or C++ for the editor, in a project or in this computer's plugin library. Exports build them in, scripts call them with NativePlugin.
---

# Plugins

A plugin is a folder of your project with code the engine has no class for: a store SDK,
Game Center, Steam, the share sheet, a browser API, a file format of your own. Its parts
hold that code for each platform, and an `editor` part can add tools to the editor
itself. Scripts reach the platform parts through one class,
[`NativePlugin`](../reference/classes/nativeplugin.md), by the plugin's name; an `editor`
part runs only in the editor, with [functions of its own](editor-extensions.md).

The plugin lives in the project, not in the engine. Exports copy it into what they
generate, so no template has to be edited by hand and the plugin keeps working when
Doriax is updated. Copying the folder into another project installs it there.

## A plugin folder

Any folder of the project with a `doriax-plugin.yaml` is a plugin. Each part is a folder
next to it, named in lower case as below, and each is optional:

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
        ├── lua/                ← Lua modules scripts require as Haptics.<module>
        └── editor/             ← Lua or C++ that adds menus and windows to the editor
```

| Part | Language | Built into | Page |
| --- | --- | --- | --- |
| `android` | Java, Kotlin | The Android Studio workspace of Source Code exports | [Android Plugins](plugins-android.md) |
| `ios`, `macos` | Objective-C, Swift | The Xcode workspace of Source Code exports | [iOS and macOS Plugins](plugins-apple.md) |
| `web` | JavaScript | Web exports, and the web builds of Source Code exports | [Web Plugins](plugins-web.md) |
| `cpp` | C++ | Every build: the editor's Play, Desktop, Web and Source Code exports | [C++ Plugins](plugins-cpp.md) |
| `lua` | Lua | Every build, as modules of the game's scripts | [Lua modules](#lua-modules) |
| `editor` | Lua or C++ | The editor, while a project you trust is open | [Editor Extensions](editor-extensions.md) |

The folder can sit anywhere in the project and have any name; `plugins/<Name>` is only a
convention. The part folders and the descriptor never ship as assets or Lua files, and a
C++ script directory never compiles a `cpp` part twice. Anything else in the plugin
folder is ordinary project content, like a C++ script that wraps its calls; Lua modules
belong in the `lua` part, which works from the [plugin library](#the-plugin-library) too.

## The descriptor

`doriax-plugin.yaml` names the plugin and holds a section for each part that needs
settings. A part is in the plugin when it has its folder or its section.

```yaml
# plugins/Haptics/doriax-plugin.yaml
name: Haptics
version: 1.2.0
minDoriax: 0.9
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
with a letter, and unique in the project, also ignoring letter case. `version`, optional,
is one to three numbers like `1.2.0`; projects that take the plugin from the
[plugin library](#the-plugin-library) record it. The keys of each section are on the page
of its part. An export refuses a plugin whose descriptor has a mistake, and says which key.
A key no part reads, like a misspelled one, is left out with a warning in exports, in Play
and in **Project Settings → Plugins**.

`minDoriax`, optional, is the oldest Doriax release the plugin works with, also one to
three numbers. An older release treats it as a mistake in the descriptor: the plugin is left
out, and the message says which version it asks for. Set it when the plugin uses something
a release added. Editors built from source between releases don't check it.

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
`double` parameter alike, and a `0.5` reaching an `int` loses its fraction. Of several
methods with the same name, the one whose parameters fit the values best runs: the exact
type first, then an integer for a floating point parameter, then a float for an integer
one. For anything richer, like a list of products, pass a JSON string.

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

## Lua modules

The `lua` part holds Lua modules the game's scripts load with `require`, by the plugin's
name and the module's path in the folder:

```lua
-- plugins/Terrain/lua/helpers.lua is
local helpers = require("Terrain.helpers")
```

They load the same way in the editor, in Play, in Debug Scene and in exports, which copy
the part's `.lua` files into the Lua folder of the game as `Terrain/helpers.lua`. A file of
the project's own Lua folder at that path, or at `lua/Terrain/helpers.lua`, comes first, and
an export refuses the two, also when only their letter case differs.

## The plugin library

A plugin used by many projects can be installed once, in this computer's plugin library,
instead of copied into each project. The library is a folder of plugin folders:

- `~/.config/doriax/plugins` on Linux, `%APPDATA%\Doriax\plugins` on Windows and
  `~/Library/Application Support/Doriax/plugins` on macOS. **Editor Settings → Plugins**
  opens it.
- The extra folders listed there, like the folder of a plugin you develop beside several
  games.

A project uses a library plugin once it ticks it in **Project Settings → Plugins → Plugin
Library**. `project.yaml` keeps the name and the version, never where the plugin is, so the
project stays the same on every computer:

```yaml
libraryPlugins:
  Terrain: 1.2.0
```

- A plugin with only an `editor` part is an editor tool: nothing of it ships, so it runs in
  every project without being ticked.
- The editor parts of library plugins are yours, so they run without the
  [trust prompt](editor-extensions.md#trusting-a-project) that a project's own ask for.
- A project plugin of the same name comes first, and the library's is left out.
- When two library folders hold a plugin of the same name, the first folder's is used: the
  library folder, then the extra folders in their order. The other one says so in the list.
- When the library has another version than the project recorded, Play and exports warn,
  and the tab offers to record it. When it lacks the plugin, exports stop and name it.
- **Copy to Project** copies a library plugin into the project's `plugins` folder on
  **OK**, where it becomes the project's own: for a team or a build server, whose computers
  don't have your library.

Exports copy the library plugins they use into what they generate, so the exported game
needs no library. A plugin in a Git repository of its own can also be added to projects as
a submodule, which keeps each one on the version it was tested with.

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
| The editor's Play | `cpp` (for the platform the editor runs on), `lua` and `editor` |
| Desktop export | `cpp` and `lua` |
| Web export | `cpp`, `lua` and `web` |
| Source Code export | All of them but `editor`, each where its platform builds |

A Source Code export puts the `cpp`, `ios` and `macos` parts in `project/plugins`, those of
library plugins in `project/plugins/library/<Name>`, the `lua` parts in the Lua folder, the
web scripts in `project/plugins/web-plugins.js` and the `android` parts in the Android
Studio workspace. Change plugins in the project and export again: what an export generates is
overwritten.
