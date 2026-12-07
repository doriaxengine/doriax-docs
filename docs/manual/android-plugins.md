---
description: Add your own Java or Kotlin code, Android libraries, manifest entries and resources to a Doriax Android export with plugin folders, and call them from C++ or Lua with NativePlugin.
---

# Android Plugins

An Android plugin is a folder of your project with Android code the export builds into
the app: Java or Kotlin classes, libraries, manifest entries and resources. Use one to
reach what the engine has no class for, such as an analytics SDK, Play Games Services, the
share sheet, notifications or the vibrator.

The plugin lives with the project, not in the engine. A Source Code export copies it into
the generated Android Studio workspace on every export, so nothing in the workspace
template has to be edited by hand, and the plugin keeps working when Doriax is updated.
Scripts reach it through the [`NativePlugin`](../reference/classes/nativeplugin.md) class.

## A plugin folder

Any folder of the project that holds a `doriax-plugin.yaml` is a plugin. Its `android`
folder holds what goes into the Android build:

```
MyGame/
└── plugins/
    └── Vibration/
        ├── doriax-plugin.yaml      ← name, class, dependencies
        └── android/
            ├── java/               ← Java and Kotlin sources, in package folders
            ├── res/                ← Android resources (optional)
            ├── libs/               ← .jar and .aar libraries (optional)
            ├── jniLibs/            ← prebuilt .so libraries, by ABI (optional)
            ├── AndroidManifest.xml ← merged into the app's manifest (optional)
            └── proguard-rules.pro  ← keep rules for release builds (optional)
```

The folder can sit anywhere in the project and have any name; `plugins/<Name>` is only
a convention. Copying the folder into another project installs the plugin there.

The `android` folder and the descriptor never ship as assets or Lua files. Anything else
in the plugin folder is ordinary project content, so a plugin can bring a Lua module or
a C++ script that wraps its calls.

## The descriptor

```yaml
# plugins/Vibration/doriax-plugin.yaml
name: Vibration
android:
  class: com.example.vibration.VibrationPlugin
  minSdk: 26
  dependencies:
    - androidx.core:core:1.13.1
```

| Key | Required | Meaning |
| --- | --- | --- |
| `name` | Yes | The name scripts call the plugin by. Letters, digits and underscores, starting with a letter, and unique in the project |
| `android.class` | No | The plugin class, with its package. It extends `Plugin` and is what `NativePlugin` calls. Leave it out for a plugin that only adds libraries, manifest entries or resources |
| `android.namespace` | No | Java package of the plugin's `R` class. Defaults to `org.doriaxengine.plugins.<name>`, in lower case |
| `android.minSdk` | No | Lowest Android API level the plugin runs on. The export raises the app's **Min SDK** to it, with a warning |
| `android.dependencies` | No | Maven libraries, as `group:artifact:version` |
| `android.repositories` | No | `https://` URLs of extra Maven repositories. Google's and Maven Central are always there |

## The plugin class

The class extends `org.doriaxengine.doriax.Plugin`. Methods marked with `@PluginMethod`
are the ones scripts can call:

```java
// plugins/Vibration/android/java/com/example/vibration/VibrationPlugin.java
package com.example.vibration;

import android.content.Context;
import android.os.VibrationEffect;
import android.os.Vibrator;

import org.doriaxengine.doriax.Plugin;
import org.doriaxengine.doriax.PluginMethod;

public class VibrationPlugin extends Plugin {

    private Vibrator vibrator;

    @Override
    public void onCreate() {
        vibrator = (Vibrator) getActivity().getSystemService(Context.VIBRATOR_SERVICE);
    }

    @PluginMethod
    public boolean hasVibrator() {
        return vibrator.hasVibrator();
    }

    @PluginMethod
    public void vibrate(int milliseconds) {
        vibrator.vibrate(VibrationEffect.createOneShot(milliseconds, VibrationEffect.DEFAULT_AMPLITUDE));
        emit("vibrated", milliseconds);
    }
}
```

The class and the methods must be `public`, and the class needs a constructor without
arguments (the default one counts). The activity creates one instance when the app
starts. Kotlin classes work the same way: put `.kt` files in the `java` folder.

This plugin also needs the `VIBRATE` permission, which its own manifest declares:

```xml
<!-- plugins/Vibration/android/AndroidManifest.xml -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.VIBRATE" />
</manifest>
```

## Calling the plugin

`NativePlugin.call` takes the plugin name, the method name and the arguments, and returns
what the method returns:

=== "C++"

    ```cpp
    #include "NativePlugin.h"

    if (NativePlugin::has("Vibration")) {
        bool available = NativePlugin::call("Vibration", "hasVibrator").asBool();
        if (available) NativePlugin::call("Vibration", "vibrate", 200);
    }
    ```

=== "Lua"

    ```lua
    if NativePlugin.has("Vibration") then
        if NativePlugin.call("Vibration", "hasVibrator") then
            NativePlugin.call("Vibration", "vibrate", 200)
        end
    end
    ```

`NativePlugin` exists on every platform. Outside an Android export, such as on desktop,
on the web and in the editor's Play, `has` returns false and `call` returns nil, with one
warning in the log per plugin name. Check `has` first for code that runs everywhere.

### Values

Arguments and results are booleans, numbers, strings and nil:

| Lua | C++ ([`PluginValue`](../reference/classes/nativeplugin.md#pluginvalue)) | Java parameter or result |
| --- | --- | --- |
| `nil` | empty `PluginValue` | `null`, and `void` results |
| boolean | `bool` | `boolean` |
| integer | integer types | `int`, `long`, `short`, `byte` |
| float | `float`, `double` | `float`, `double` |
| string | `std::string`, `const char*` | `String` |

Numbers convert to the type the Java method declares, so a Lua `200` reaches an `int`
or a `double` parameter alike. With overloaded methods, the one whose parameters match
the values most closely is called. For anything richer, like a list of products, pass a
JSON string.

A call fails, returning nil and logging the reason to logcat under the `Doriax` tag, when
the plugin has no `@PluginMethod` with that name and those arguments, or when the method
throws.

## Events

A plugin answers later, or reports what happens on its own, with `emit`. It takes the
event name and any number of values, from any thread:

```java
emit("vibrated", milliseconds);
```

The game receives every plugin's events through `NativePlugin.onEvent`, at the start of
the next frame and on the engine thread:

=== "C++"

    ```cpp
    REGISTER_EVENT(NativePlugin::onEvent, onPluginEvent);

    void Game::onPluginEvent(std::string plugin, std::string event, std::vector<PluginValue> values) {
        if (plugin == "Vibration" && event == "vibrated") {
            Log::print("Vibrated for %lld ms", values[0].asInteger());
        }
    }
    ```

=== "Lua"

    ```lua
    RegisterEvent(self, NativePlugin.onEvent, "onPluginEvent")

    function Game:onPluginEvent(plugin, event, values)
        if plugin == "Vibration" and event == "vibrated" then
            Log.print("Vibrated for " .. values[1] .. " ms")
        end
    end
    ```

See [Events](events.md#service-events) for the registration helpers.

Events sent while the app starts, such as from `onCreate`, wait for the first frame, so
scripts of the start scene that subscribe when they start receive them. An event with
no subscriber at the time it is delivered is dropped.

## Threads

`@PluginMethod` methods run on the **engine thread**, which is not Android's UI thread.
Return quickly, since the game waits for the method. Work that touches views, shows a
dialog or starts an activity goes to the UI thread, and its result comes back as an
event:

```java
@PluginMethod
public void share(final String text) {
    getActivity().runOnUiThread(() -> {
        Intent intent = new Intent(Intent.ACTION_SEND).setType("text/plain").putExtra(Intent.EXTRA_TEXT, text);
        getActivity().startActivity(Intent.createChooser(intent, null));
    });
}
```

`NativePlugin.call` itself must come from the engine thread, where scripts run. A call
from a worker thread fails with an error in the log.

## Activity lifecycle

The activity tells every plugin what happens to it. Override what you need; all of them
run on the UI thread:

| Method | When |
| --- | --- |
| `onCreate()` | The activity was created, before the engine starts. `getActivity()` works from here on |
| `onStart()` / `onStop()` | The app became visible, or no longer is |
| `onResume()` / `onPause()` | The app came to the foreground, or left it |
| `onDestroy()` | The activity is closing |
| `onActivityResult(requestCode, resultCode, data)` | An activity the plugin started returned |
| `onRequestPermissionsResult(requestCode, permissions, grantResults)` | The player answered a permission request |
| `onNewIntent(intent)` | The running app was opened with another intent, for example from a notification or a link |

Every plugin gets every result, so pick request codes of your own and check them.

The game's activity is `singleTask`: Android never creates a second one, and an intent
for the running app arrives through `onNewIntent`.

## Libraries, manifest and resources

- **Maven libraries** go in `android.dependencies`. They are added to the plugin's module,
  and the app gets them with it.
- **Local libraries** go in `android/libs`: every `.jar` and `.aar` there is compiled
  against and packed into the app.
- **`AndroidManifest.xml`** is merged into the app's manifest by the Android build:
  permissions, `<meta-data>`, activities, services, receivers and providers. Leave the
  `package` attribute out.
- **Resources** in `android/res` are reached through the plugin's own `R` class, in the
  package given by `android.namespace`.
- **`proguard-rules.pro`** adds keep rules to release builds, which shrink and rename
  code. The plugin class and its `@PluginMethod` methods are always kept; add rules for
  what your libraries reach by reflection.

`android/build.gradle` is a reserved name: the export writes that file for the module.

## Leaving a plugin out

**Project Settings → Platforms → Android → Plugins** lists the plugins found in the
project. Untick one to keep its folder but leave it out of exports. The list also shows
what is wrong with a plugin the export would refuse, such as a descriptor without a name.

## What the export writes

For each plugin, a Source Code export:

1. Copies the `android` folder to `workspaces/androidstudio/plugins/<Name>` and writes a
   `build.gradle` there, making it an Android library module named `plugin-<Name>`.
2. Adds the module to `settings.gradle` and to the dependencies of the `app` module.
3. Registers `android.class` in the app's manifest, as the `<meta-data>` entry
   `org.doriaxengine.plugin.<Name>`.
4. Adds the plugin's repositories to the root `build.gradle`.

Edit the plugin in the project and export again; changes made inside the export are
overwritten. To work on the Java side with Android Studio's code completion, open the
exported workspace, edit there, and copy the files back.

!!! note "Android only"
    Plugins are built by Android exports. The `NativePlugin` class is the same on every
    platform, so game code written against a plugin still compiles and runs elsewhere.
