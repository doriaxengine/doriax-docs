---
description: The web part of a plugin - JavaScript that web exports run before the engine, called from Lua and C++ through NativePlugin, with tags for the page's head.
---

# Web Plugins

The `web` part of a [plugin](plugins.md) is JavaScript that web exports run before the
engine starts: a class that browser APIs and web SDKs are reached through, called with
[`NativePlugin`](../reference/classes/nativeplugin.md) like any other part.

## The web folder

```
plugins/Share/
├── doriax-plugin.yaml
└── web/
    ├── share.js       ← the plugin class
    ├── helpers.js     ← more scripts (optional)
    └── head.html      ← added to the page's <head> (optional)
```

Every `.js` file of the folder, in any subfolder, runs in path order, in a scope of the
plugin's own: names one plugin declares don't clash with another's. `head.html` is added to
the `<head>` of the exported page, after **Head Include** from the
[Web settings](../editor/project-settings.md#web), for the `<script>` tag of an SDK the
plugin uses.

## The web section

```yaml
name: Share
web:
  class: SharePlugin
```

| Key | Required | Meaning |
| --- | --- | --- |
| `web.class` | No | The `DoriaxPlugin` subclass the scripts declare. Leave it out for a part that only adds scripts or tags |

## The plugin class

The class extends `DoriaxPlugin`. Every method it has can be called, except those of
`DoriaxPlugin` itself:

```js
// plugins/Share/web/share.js
class SharePlugin extends DoriaxPlugin {
    onCreate() {
        this.emit("ready", typeof navigator.share === "function");
    }

    canShare() {
        return typeof navigator.share === "function";
    }

    share(text, url) {
        navigator.share({text: text, url: url})
            .then(() => this.emit("shared"))
            .catch((error) => this.emit("failed", String(error)));
    }
}
```

The export creates one object of the class, sets its `name` and calls `onCreate()`, while
the page loads and before the engine starts.

Methods run on the page's thread, which runs the engine, and must return right away: the
game can't wait for a promise. A method that returns one gets nil and a warning in the
console; report the result with an event instead, as `share` does above.

| Method | When |
| --- | --- |
| `onCreate()` | The object was created, before the engine starts |
| `onPause()` / `onResume()` | The game paused or resumed: the page was hidden or shown again, or a web portal paused it, like for an ad |
| `emit(event, ...values)` | Sends an [event](plugins.md#events). Events sent before the engine starts wait for it |

### Values in JavaScript

Booleans, numbers and strings arrive as they are, and nil as `null`. JavaScript has one
number type, so a method gets `2` for both the Lua integer `2` and the float `2.0`, and a
whole number it returns reaches the game as an integer. A returned object or array reaches
the game as its JSON text, and `undefined` as nil.

A method that throws returns nil and logs the error to the browser console, as does a call
of a method the class doesn't have.

A plugin whose scripts throw while the page loads is left out, and the error goes to the
console; the other plugins and the game still start. A syntax error, though, stops every
script of the export, as in any page, and the game doesn't start: the console says where.

## What the export writes

A web export, and a Source Code export for its web builds, writes the scripts of every
web plugin into `project/plugins/web-plugins.js`, each plugin in its own scope and ending
with its registration, after the `DoriaxPlugin` class. The Emscripten build runs that file
before the engine (`--pre-js`), so it works with a custom HTML shell too.

The `cpp` part of a plugin builds into web exports as well; where a plugin has both, its
`web` part answers.
