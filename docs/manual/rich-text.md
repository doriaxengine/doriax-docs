---
description: Rich text in Doriax — BBCode tags for styles, icons, links, tooltips, effects, lists and tables, plus the typewriter, chat logs and text selection.
---

# Rich Text

A [Text](../reference/classes/text.md) draws its string in one style. With **Rich Text** on, it
reads BBCode tags, so one text can mix colors, fonts, sizes, icons, links and moving letters:

```text
The [b]old sword[/b] deals [color=gold]12[/color] [img=fire] fire damage.
```

![A quest log with a title, icons, a link, a numbered list and a table, drawn by one text](../assets/screenshots/rich-text.png)

??? note "The tags of this picture"
    ```text
    [center][size=36][outline_size=3][outline_color=#5a2d00][b][color=gold]The Old Lighthouse[/color][/b][/outline_color][/outline_size][/size]
    [i]The light went out [color=#8fb8ff]three nights[/color] ago.[/i][/center]

    Press [img=e height=26] to talk to the [url=keeper][color=#8fd3ff]keeper[/color][/url]. He pays [img=coin height=24] [color=gold][b]120[/b][/color] and [img=potion height=26] [b]x2[/b]
    [ol]
    Find the [color=gold][b]lamp oil[/b][/color] [img=oil height=24]
    Climb the tower, [s color=#ff7a66]by the stairs[/s] by the rope
    Light the [rainbow freq=0.6]great lamp[/rainbow]
    [/ol]

    [table=3][cell=1 bg=#2a3448 padding=10,4,10,4][b]Item[/b][/cell][cell bg=#2a3448 padding=10,4,10,4][b]Cost[/b][/cell][cell bg=#2a3448 padding=10,4,10,4][b]Left[/b][/cell]
    [cell=1 bg=#161c28 padding=10,4,10,4]Lamp oil[/cell][cell bg=#161c28 padding=10,4,10,4][right]8[/right][/cell][cell bg=#161c28 padding=10,4,10,4][right]3[/right][/cell]
    [cell=1 bg=#161c28 padding=10,4,10,4]Rope, [color=#9aa4b2]20 m[/color][/cell][cell bg=#161c28 padding=10,4,10,4][right]15[/right][/cell][cell bg=#161c28 padding=10,4,10,4][color=#ff7a66][right]0[/right][/color][/cell][/table]
    ```

=== "Lua"

    ```lua
    local label = Text(scene)
    label.richText = true
    label.text = "The [b]old sword[/b] deals [color=gold]12[/color] damage."
    ```

=== "C++"

    ```cpp
    Text label(&scene);
    label.setRichText(true);
    label.setText("The [b]old sword[/b] deals [color=gold]12[/color] damage.");
    ```

In the editor, check **Rich Text** in the **TextComponent** section of
[Properties](../editor/properties.md#rich-text). Buttons over the text box put the tags
around the selected part, with pickers for colors, icons and effects.

Everything else works as in a plain text: wrapping, a fixed size, anchors, joined Arabic letters
and mixed writing directions. With **Rich Text** off, the brackets show as they are.

## How tags work

- `[tag]` opens, `[/tag]` closes. Tags nest, and they close in the reverse order: `[b][i]text[/i][/b]`.
- A value goes after `=`, and options after a space: `[color=gold]`, `[wave amp=30 freq=2]`. Quotes
  are needed only for a value with spaces: `[font="fonts/My Font.ttf"]`.
- A tag the text does not know, or one that closes nothing, stays visible as it was written. The
  Properties panel lists them under the fields of the text, so a typing mistake is easy to spot.
- Tags left open end with the text.
- `[lb]` and `[rb]` write a `[` and a `]`.

### Text from players

A name or a chat message can hold brackets. Pass it through `escapeTags` before putting it
between tags, so it can't change the rest of the text:

=== "Lua"

    ```lua
    chat:appendText("\n[b]" .. Text.escapeTags(name) .. "[/b]: " .. Text.escapeTags(message))
    ```

=== "C++"

    ```cpp
    chat.appendText("\n[b]" + Text::escapeTags(name) + "[/b]: " + Text::escapeTags(message));
    ```

## Letters

| Tag | Result |
| --- | --- |
| `[b]` | Bold |
| `[i]` | Italic |
| `[u]` | Underlined; `[u color=red]` gives the line its own color |
| `[s]` | Struck through; takes `color` too |
| `[color=gold]` | Color of the letters |
| `[bgcolor=#333]` | Color behind them |
| `[fgcolor=black]` | Color over them, to hide a spoiler |
| `[size=32]` | Size in pixels, up to 512, or a part of the text's own size: `[size=150%]`. `[font_size=32]` is the same |
| `[font=fonts/Title.ttf]` | Another font file, with an optional `size=` |
| `[outline_size=3]` | Width of the outline, in pixels or `%` of the font size |
| `[outline_color=black]` | Color of the outline |

Colors are names, like `gold`, `tomato` or `skyblue`, or `#` with 3, 4, 6 or 8 hexadecimal digits:
`#f80`, `#ff8800`, and `#ff880080` with half the alpha. Letters without their own color follow the
[color](../reference/classes/text.md#color) of the text, so one label can still be tinted or faded
as a whole.

Each size and each outline width is drawn once and kept in the texture of the font. To make a text
grow or shrink smoothly, change its scale instead of its size.

??? note "All color names"
    aqua, beige, black, blue, brown, coral, crimson, cyan, darkblue, darkgray, darkgreen, darkorange,
    darkred, deeppink, deepskyblue, dimgray, dodgerblue, firebrick, forestgreen, fuchsia, gold,
    goldenrod, gray, green, hotpink, indigo, ivory, khaki, lavender, lightblue, lightgray, lightgreen,
    lime, limegreen, magenta, maroon, navy, olive, orange, orangered, orchid, pink, plum, purple, red,
    royalblue, salmon, silver, skyblue, slategray, springgreen, steelblue, tan, teal, tomato, turquoise,
    violet, wheat, white, yellow

### Bold and italic fonts

Bold and italic work with any font: the engine thickens and slants the one in use. For the real
faces of a family, set them once on the text, and `[b]` and `[i]` use them:

=== "Lua"

    ```lua
    label.font = "fonts/Lora-Regular.ttf"
    label.boldFont = "fonts/Lora-Bold.ttf"
    label.italicFont = "fonts/Lora-Italic.ttf"
    label.boldItalicFont = "fonts/Lora-BoldItalic.ttf"
    ```

=== "C++"

    ```cpp
    label.setFont("fonts/Lora-Regular.ttf");
    label.setBoldFont("fonts/Lora-Bold.ttf");
    label.setItalicFont("fonts/Lora-Italic.ttf");
    label.setBoldItalicFont("fonts/Lora-BoldItalic.ttf");
    ```

### Outline and shadow

A whole text can have an outline and a shadow, rich or not, with **Outline Size**, **Outline
Color**, **Shadow Offset** and **Shadow Color** in Properties, or
[outlineSize](../reference/classes/text.md#outlinesize-outlinecolor) and
[shadowColor](../reference/classes/text.md#shadowcolor-shadowoffset) in a script. The tags above
change the outline of a part.

## Paragraphs

| Tag | Result |
| --- | --- |
| `[left]` `[center]` `[right]` `[fill]` | Alignment; `fill` stretches the lines to both edges |
| `[indent]` | One step to the right |
| `[ul]` | Bulleted list, one item for each line; `[ul bullet=★]` changes the mark |
| `[ol]` | Numbered list; `type=` is `1`, `a`, `A`, `i` or `I` |
| `[br]` | Line break that stays in the same list item |

```text
[center][b]To do[/b][/center]
[ol]
Find the [color=gold]key[/color]
Open the door
[ul]
Quietly
[/ul]
[/ol]
```

Alignment uses the width of the element, so give the text a
[fixed width](../reference/classes/text.md#fixedwidth-fixedheight) or anchors that stretch it. The
**Align** property sets the alignment of paragraphs without a tag, in plain texts too.

## Icons and images

`[img=sword]` shows the icon named `sword` of the **Icons** texture of the text. The easiest source
is a [sprite sheet](../editor/sprite-sheets.md): drop the sheet on the **Icons** row and every image
packed in it is available by its name. Icons then come from one texture, so they cost a single
extra draw call however many there are.

An image file also works by its path, as `[img=ui/coin.png]`, `[img]ui/coin.png[/img]` or, with a
size first, `[img=32x32]ui/coin.png[/img]`. A path or name with a space goes in quotes,
`[img="ui/Big Coin.png"]`, and the editor writes them when it renames a file. A name made only of a
number, or of two with an `x` between, reads as a size: write it as `[img]16[/img]`. The icon
picker and a rename in the editor write that form for such names.

| Option | Result |
| --- | --- |
| `height=40`, `width=40` | Size in pixels, or `%` of the font size. One of them keeps the proportion |
| `align=` | `center` (default), `top`, `baseline` or `bottom` of the line |
| `color=` | Color multiplied with the image |
| `tint` | Takes the color of the letters around it |

Without a size, an icon is as tall as the font size. A script names parts of its own
texture with [addIcon](../reference/classes/text.md#icontexture):

=== "Lua"

    ```lua
    label.iconTexture = "ui/buttons.png"
    label:addIcon("a", Rect(0, 0, 32, 32))
    label:addIcon("b", Rect(32, 0, 32, 32))
    label.text = "Press [img=a] to jump"
    ```

=== "C++"

    ```cpp
    label.setIconTexture("ui/buttons.png");
    label.addIcon("a", Rect(0, 0, 32, 32));
    label.addIcon("b", Rect(32, 0, 32, 32));
    label.setText("Press [img=a] to jump");
    ```

## Links

`[url=shop]buy more[/url]` makes the words clickable, and `shop` is what the game gets. The value
is any text: an item, a page of a help screen, or an address to open. `[url]sword[/url]` uses its own
words as the value.

=== "Lua"

    ```lua
    function Help:init()
        self.page = Text(self.scene, self.entity)
        RegisterEvent(self, self.page:getTextComponent().onLinkClick, "onLink")
    end

    function Help:onLink(link)
        self.page.text = pages[link]
    end
    ```

=== "C++"

    ```cpp
    Help::Help(Scene* scene, Entity entity): ScriptBase(scene, entity) {
        REGISTER_COMPONENT_EVENT(TextComponent, onLinkClick, onLink);
    }

    Help::~Help() {
        UNREGISTER_COMPONENT_EVENT(TextComponent, onLinkClick, onLink);
    }

    void Help::onLink(std::string link) {
        Text(getScene(), getEntity()).setText(pages[link]);
    }
    ```

`onLinkEnter` and `onLinkLeave` tell when the mouse comes and goes. Links are underlined;
`[url=shop underline=hover]` shows the line only under the mouse, and `underline=never` shows none.
A text takes the mouse only where it has links, so it never blocks a button behind it; a
[selectable](#selecting-and-copying) text takes it over its whole area. A link or hint answers
only on letters that show: not the ones `visibleCharacters` still hides, nor the lines a fixed
size cuts off.

## Hints

`[hint=Burns for 3 seconds]fire damage[/hint]` shows its text in a small box when the mouse stays
on the words. The box uses the fonts of the text, wraps when it is long and stays inside the canvas.

To draw your own, handle `onHintEnter`, which gets the hint, and `onHintLeave`. While
`onHintEnter` has a handler, the built-in box doesn't show.

## Effects

| Tag | Letters | Options and defaults |
| --- | --- | --- |
| `[wave]` | go up and down | `amp=20` height, `freq=5` speed |
| `[shake]` | tremble | `level=5` strength, `rate=20` changes per second |
| `[tornado]` | move in circles | `radius=10`, `freq=1` speed |
| `[rainbow]` | run through the colors | `freq=1` how close the colors are, `sat=0.8`, `val=0.8`, `speed=1` |
| `[pulse]` | fade to a color and back | `color=#ffffff40`, `freq=1` speed, `ease=-2` curve |
| `[fade]` | get more transparent | `start=0` letters kept, `length=10` letters until none is left |

The moving ones run in the vertex shader, so the text is not laid out again each frame; what they
cost on the GPU depends on the effects and on how much text shows. `[fade]` is worked out once, with
the layout. Tags
combine: `[wave][rainbow]text[/rainbow][/wave]`. A text can have up to 8 effects with different
settings, used as many times as needed. They move while the game plays; the Scene View shows
them still.

Letters of a joined script, like Arabic, move together so the word doesn't break.
`connected=0` lets them go apart.

### Your own effects

A [shader file](shader-files.md#ui-points-and-lines) or a [shader graph](../editor/shader-graphs.md)
on the text moves and colors its letters. `context.character` is the place of the letter in the text,
and `[fx=1,0.5]` gives up to four numbers to the letters inside it, in `context.fx`:

```glsl
#pragma shader ui

#pragma stage vertex
vec3 getVertexOffset(VertexContext context){
    // [fx] gives the height in pixels, 0 outside of it, and up is negative on a canvas
    float jump = abs(sin(Engine.time * 4.0 + context.character * 0.5));
    return vec3(0.0, -jump * context.fx.x, 0.0);
}
```

```text
Get [fx=8]ready[/fx] and [fx=20]GO![/fx]
```

## Tables

`[table=2]` has two columns, and each `[cell]` fills the next place, row by row:

```text
[table=2]
[cell bg=#333 padding=6,2,6,2][b]Item[/b][/cell][cell bg=#333 padding=6,2,6,2][b]Cost[/b][/cell]
[cell padding=6,2,6,2]Sword[/cell][cell padding=6,2,6,2][right]120[/right][/cell]
[/table]
```

Cells hold anything a text does, with lists and other tables too. Columns are as wide as their
content, and a fixed width shrinks them to fit.

| Option of `[cell]` | Result |
| --- | --- |
| `[cell=1]` or `expand=1` | Takes a share of the width the columns leave free |
| `bg=#333` | Background color |
| `border=gray` | Line around it |
| `padding=6` | Space inside, one number or left, top, right and bottom |

## Named styles

When the same look repeats, name it. **Project → Project Settings → Text Styles** holds a list of
names and tags for the whole project, and `[style=name]` stands for them:

| Name | Tags |
| --- | --- |
| `item` | `[b][color=gold]` |
| `warning` | `[color=#ff5544][shake rate=10]` |

```text
You found the [style=item]Old Sword[/style]!
```

Changing a style changes every text that uses it, in the editor and in a running game. A script can
add its own with [TextStyles](../reference/classes/textstyles.md), for a colorblind palette or a theme:

=== "Lua"

    ```lua
    TextStyles.set("item", "[b][color=#66ccff]")
    ```

=== "C++"

    ```cpp
    TextStyles::set("item", "[b][color=#66ccff]");
    ```

Links, hints, icons and tables stay in the text itself.

## Typewriter

[visibleCharacters](../reference/classes/text.md#visiblecharacters) is how many letters show, and
`-1` shows all. The text is laid out whole, so words don't jump to the next line while they appear.
Links, hints, selecting and Ctrl+C only reach the letters that show. The examples need
**Rich Text** on in the Text, or `richText = true` from the script.
Count with [getNumChars](../reference/classes/text.md#getnumchars), which leaves the tags out:

=== "Lua"

    ```lua
    ---@class Dialogue: LuaScript
    local Dialogue = {}

    function Dialogue:init()
        self.label = Text(self.scene, self.entity)
        RegisterEngineEvent(self, "onUpdate")
        RegisterEngineEvent(self, "onMouseDown")
        self:say("The [color=gold]key[/color] is [shake]not[/shake] here.")
    end

    function Dialogue:say(text)
        self.label.text = text
        self.label.visibleCharacters = 0
        self.shown = 0
    end

    function Dialogue:onUpdate()
        self.shown = self.shown + 30 * Engine.deltatime  -- letters per second
        self.label.visibleCharacters = math.min(math.floor(self.shown), self.label:getNumChars())
    end

    -- A click shows the rest at once
    function Dialogue:onMouseDown()
        self.shown = self.label:getNumChars()
    end

    return Dialogue
    ```

=== "C++"

    ```cpp
    void Dialogue::say(const std::string& text) {
        Text label(getScene(), getEntity());
        label.setText(text);
        label.setVisibleCharacters(0);
        shown = 0;
    }

    void Dialogue::onUpdate() {
        Text label(getScene(), getEntity());
        shown += 30 * Engine::getDeltatime();  // letters per second
        label.setVisibleCharacters(std::min((int)shown, (int)label.getNumChars()));
    }

    // A click shows the rest at once
    void Dialogue::onMouseDown(int button, float x, float y, int mods) {
        shown = Text(getScene(), getEntity()).getNumChars();
    }
    ```

Changing `visibleCharacters` builds nothing again: the same geometry is drawn up to that letter.

## Chat and logs

Put the text in a [ScrollView](../reference/classes/scrollview.md) with **Follow End** on, and add
lines with `appendText`. The view scrolls down by itself until the player scrolls up to read:

=== "Lua"

    ```lua
    self.log:appendText("\n[color=gold]" .. Text.escapeTags(player) .. "[/color] joined")
    ```

=== "C++"

    ```cpp
    log.appendText("\n[color=gold]" + Text::escapeTags(player) + "[/color] joined");
    ```

Paragraphs that did not change keep their shaping and wrapping, but each append still reads the
whole text and builds its mesh again, so the cost grows with the log. Keep a chat to the last few
hundred lines.

## Selecting and copying

Check **Selectable** to let the player select part of a text, rich or plain, with the mouse: drag,
double-click a word, Shift+click to extend, Ctrl+A for all of it and Ctrl+C to copy
(Command on a Mac). The copied text has no tags. Inside a ScrollView, a drag that goes past the edge
scrolls it. A press elsewhere drops the selection, except on a button, so a **Copy** button can read
[getSelectedText](../reference/classes/text.md#select-selectall-deselect) and hand it to
[System.setClipboardText](../reference/classes/system.md#setclipboardtext-getclipboardtext).

The player selects and copies only what `visibleCharacters` shows. Lines that a fixed size cuts off
are still part of the text, so Ctrl+A takes them too. Setting another text drops the selection;
`appendText` keeps it. From a script, `select` and `getSelectedText` reach the whole text.

## Coming from other engines

| Godot `RichTextLabel` | Doriax |
| --- | --- |
| `bbcode_enabled`, `text` | `richText`, `text` |
| `append_text()` | `appendText()` |
| `get_parsed_text()` | `getPlainText()` |
| `visible_characters` | `visibleCharacters` |
| `meta_clicked` | `onLinkClick` |
| `selection_enabled` | `selectable` |
| Custom `RichTextEffect` | `[fx]` and a shader |
| `scroll_following` | `followEnd` of the [ScrollView](../reference/classes/scrollview.md) around it |

The tags on this page have Godot's names, and one that is not here stays as typed.
Check a text that uses images, tables or nested tags. From Unity's TextMesh Pro, `<color=red>`
becomes `[color=red]`, `<link="id">` becomes `[url=id]`, `<sprite name="coin">` becomes `[img=coin]`
and `<style="H1">` becomes `[style=H1]`.
