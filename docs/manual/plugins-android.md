---
description: The android part of a plugin - Java or Kotlin code, Android libraries, manifest entries and resources that Source Code exports build into the app, called through NativePlugin.
---

# Android Plugins

The `android` part of a [plugin](plugins.md) holds Android code a Source Code export builds
into the app: Java or Kotlin classes, libraries, manifest entries and resources. Use one to
reach what the engine has no class for, such as an analytics SDK, Play Games Services, the
share sheet, notifications or the vibrator. Scripts call it through
[`NativePlugin`](../reference/classes/nativeplugin.md), as described in
[Plugins](plugins.md#calling-a-plugin).

## The android folder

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

## The android section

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

## Values in Java

| Value | Java parameter or result |
| --- | --- |
| nil | `null`, and `void` results |
| boolean | `boolean` |
| integer | `int`, `long`, `short`, `byte` |
| number | `float`, `double` |
| string | `String` |

A call that fails logs why to logcat under the `Doriax` tag: the plugin has no
`@PluginMethod` with that name taking those values, or the method threw.

`emit(event, values...)` sends an [event](plugins.md#events); a value that is not a
boolean, number or string goes as its text.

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
| `onCreate()` | The activity is being created, before the engine starts. `getActivity()` works from here on, but the activity has no views yet: add views in `onStart()` |
| `onStart()` / `onStop()` | The app became visible, or no longer is |
| `onResume()` / `onPause()` | The app came to the foreground, or left it |
| `onDestroy()` | The activity is closing |
| `onActivityResult(requestCode, resultCode, data)` | An activity the plugin started returned |
| `onRequestPermissionsResult(requestCode, permissions, grantResults)` | The player answered a permission request |
| `onNewIntent(intent)` | The running app was opened with another intent, for example from a notification or a link. `getActivity().getIntent()` returns it too |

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

The [C++ part](plugins-cpp.md) of a plugin builds into Android apps too, as part of the
native library; where a plugin has both, its `android` part answers.
