---
description: TextStyles API reference (C++ and Lua).
---

# TextStyles

**C++ type:** `TextStyles`

## Description

The named styles of [rich texts](../../manual/rich-text.md#named-styles): `[style=item]` in a text stands for the tags of the style `item`. The ones a whole project shares are set in **Project Settings → Text Styles**; a script adds or replaces them while the game runs, and every text that shows follows the change.

All methods are static.

### Methods

| Type | Name | Langs |
| --- | --- | --- |
| void | [set](#set) | C++ \| Lua |
| std::string | [get](#get) | C++ \| Lua |
| void | [remove](#remove-clear) | C++ \| Lua |
| void | [clear](#remove-clear) | C++ \| Lua |

## Method details

### set

* static void **set**(const std::string& name, const std::string& tags)

Adds a style or changes one. `tags` are opening tags for letters, effects and paragraphs, written together. Links, hints, icons, tables and other styles can't be part of it.

=== "C++"
    ```cpp
    TextStyles::set("item", "[b][color=gold]");
    label.setText("You found the [style=item]Old Sword[/style]!");
    ```

=== "Lua"
    ```lua
    TextStyles.set("item", "[b][color=gold]")
    label.text = "You found the [style=item]Old Sword[/style]!"
    ```

---

### get

* static std::string **get**(const std::string& name)

The tags of a style, or an empty string.

---

### remove / clear

* static void **remove**(const std::string& name)
* static void **clear**()

Takes one style away, or all of them. Texts that use a style that is gone show its tag as it is written.
