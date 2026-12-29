---
description: Write shader files for Doriax — hook functions that move vertices, shape the surface, remove fragments, replace the lighting or recolor UI, points, lines, the sky, water and post-process passes — with parameters, textures and varyings, run alike in every render pass.
---

# Shader Files

A **shader file** changes how something draws without replacing the engine's shaders. It
is a `.glsl` file of the project that fills **hooks**: a function that moves the vertices,
one that changes the surface before lighting, one that recolors the final pixel, and so
on. The engine calls them from its own shaders, so lighting, shadows, fog, skinning,
instancing and every [shader variant](shader-variants.md) keep working, and the depth,
shadow and G-buffer passes run the same hooks as the color pass.

A [shader graph](../editor/shader-graphs.md) (`.shader`) is the same thing drawn as
nodes: the editor turns it into a shader file and from then on nothing tells them apart.
Everything below holds for both.

For GPU calculations on buffers and 2D or 3D storage images, see [Compute Shaders](compute-shaders.md).
Those programs use a standalone `.comp` file with its own `main()` function.

## A first file

```glsl
// Waves the mesh and cuts it above a height
#pragma shader mesh

#pragma stage vertex
#pragma param float waveHeight = 0.2 [0, 2] "Height of the waves in world units"
#pragma param float waveSpeed = 2 [0, 10] "Waves per second"

// offset of each vertex, in world units
vec3 getVertexOffset(VertexContext context){
    return vec3(0.0, sin(Engine.time * params.waveSpeed + context.worldPosition.x) * params.waveHeight, 0.0);
}

#pragma stage fragment
#pragma param float cutHeight = 1000 "World height above which the mesh is cut away"
#pragma param float cutSoftness = 0.2 [0, 5] "Width of the dithered band above the cut"
#pragma coverage_shadows apply

// share of each fragment that stays, 0 to 1
float getCoverage(FragmentContext context){
    return coverageBelowHeight(context.worldPosition, params.cutHeight, params.cutSoftness);
}
```

Give it to a mesh's material (the **Shader** row of the material in Properties, or
`mesh->setShader("shaders/wave.glsl")`), and the mesh waves and is cut, in its shadow too.
The editor writes a file like this one when you create a shader from the Shader row or
the [Resources](../editor/resources.md) **New** menu, one per type.

## The format

| Line | Meaning |
| --- | --- |
| `#pragma shader <type>` | The type the file is for: `mesh`, `ui`, `points`, `lines`, `sky`, `water` or `postprocess`. The build stops when the file is given to another type. |
| `#pragma stage vertex` / `fragment` | Starts the code of that stage. What comes before the first stage line is shared by both: helpers, includes, declarations. |
| `#pragma param`, `scene`, `view` | A value the code reads, see [Declaring parameters](#declaring-parameters). |
| `#pragma param texture2D name = white linear repeat` | A texture, see [Textures](#textures). |
| `#pragma varying vec3 name` | A value the vertex stage hands to the fragment stage, see [Varyings](#varyings). |
| `#pragma shading unlit` | The mesh draws without lights, whatever the material and the scene say. |
| `#pragma surface_replaces baseColor normal` | The material's maps for those surface fields are not sampled, since `getSurface` sets them. Any of `baseColor`, `alpha`, `normal`, `metallic`, `roughness`, `occlusion`, `emissive`. |
| `#pragma coverage_shadows apply` / `keep` | Whether the shadow maps cut what the coverage hook cuts. Shadows keep the whole silhouette by default. |

A parameter declared in a stage belongs to that stage and costs uniform space and texture
slots only there. A file must define at least one hook. `#include` finds a file in the
including file's folder, then at the project root, then in the engine library, so a
shader file can call the engine's helpers and share code with other files of the project.

### Where a file goes

| Draws | Slot | Fields |
| --- | --- | --- |
| Meshes, models, sprites, tilemaps, terrains | The material, so each submesh has its own | `shader`, `shaderUniforms`, `shaderTextures` |
| UI, Points, Lines, Sky, Water | The component | `shader`, `shaderUniforms`, `shaderTextures` |
| A post-process pass | The pass | `shader`, `uniforms`, `textures` |
| A terrain's foliage layer | The layer, for all its instances | `shader` |
| Everything of a type in a scene | The scene's default shader of that type | as above |

A component without a shader of its own uses the scene default of its type, and without
one the engine's built-in shader; a foliage layer without one that sways uses
`shaders/wind.glsl` instead. A terrain takes only the shader of its own material, never the
scene default, see [Shader files on terrain](terrain.md#shader-files). See
[Custom Shaders](../editor/custom-shaders.md) for the editor side.

Projects from v0.8.5 gave a component, a scene default or a post-process pass a fork, a copy
of the engine's shaders named under `customShader`, `customDepthShader` and
`customUnderwaterShader` or by a path without extension, and a mesh its wind or see-through
under `vertexOffsetShader` and `coverageShader`. These are no longer read: when a scene loads,
the editor names each one in a warning in the Output window, with the engine file that
replaces one of the engine's effects, such as `shaders/wind.glsl`; a mesh with both effects
needs one file with both hooks. Saving the scene drops them, and an export saves every scene,
as does stopping Play when it found new shader keys, so port a fork to a shader file first.

## Mesh hooks

| Hook | Stage | Runs in |
| --- | --- | --- |
| `vec3 getVertexOffset(VertexContext context)` | vertex | every pass |
| `void getVaryings(VertexContext context, out Varyings varyings)` | vertex | every pass |
| `vec4 getClipPosition(VertexContext context, vec4 clipPosition)` | vertex | the camera passes: color, depth prepass, G-buffer; not shadow maps |
| `float getCoverage(FragmentContext context)` | fragment | every pass |
| `void getSurface(FragmentContext context, inout Surface surface)` | fragment | color and G-buffer; the depth passes run it for `surface.alpha` of a masked material. Outside the color pass the surface starts from the material's factors: the depth passes sample none of its maps but the base color, and the G-buffer neither its emissive nor its normal map |
| `vec3 getLight(FragmentContext context, Surface surface, LightContext light)` | fragment | color, once per light |
| `vec4 getColor(FragmentContext context, vec4 color)` | fragment | color, last |
| `float getDepthOffset(FragmentContext context)` | fragment | every pass but the shadow maps |

### Vertex offsets

`getVertexOffset` returns how far the vertex moves, in world units. It runs after
skinning, morph targets and instancing and before the instance distance fade.
The mesh's **Max Offset** (`vertexOffsetMax`, in the **Vertex Offset** section of the mesh) is
the longest offset: longer ones are clamped to it, and culling widens the mesh bounds and
each instance's sphere by it, so moved geometry is not cut at the screen edge or out of a
shadow cascade. With its checkbox off (0 in code) nothing is clamped and the bounds stay
those of the mesh data.
Lighting keeps the normals of the unmoved surface.

`getClipPosition` receives the projected position and returns it changed, after the
projection; it is the same code in every camera pass, so a depth prepass still matches the
color pass.

| `VertexContext` field | Meaning |
| --- | --- |
| `vec3 localPosition` | The vertex in the mesh's own space, after morph targets and skinning |
| `vec3 worldPosition` | Where it lands before the offset |
| `vec3 normal` | World space, after morph targets and skinning; (0, 1, 0) without normals |
| `vec2 uv1`, `uv2` | The UV sets as the mesh stores them; 0 without the set |
| `vec4 color` | The vertex color times the instance color; 1 without either |
| `vec4 instance` | The instance's custom value, see [Per-instance values](#per-instance-values); 0 without instancing |
| `vec3 objectPosition` | The object's origin in world space, an instance's own with instancing |
| `vec3 objectScale` | Its scale |
| `mat3 objectToWorld` | Turns a direction of the object's own axes into world space, without its scale |

A field costs an attribute or a computation only in the variants whose hooks read it.

An offset is in world space, so one along the model's own axes, as a fin or a tail that
beats, goes through `objectToWorld` and follows the object as it turns. The way back is
`inverse(context.objectToWorld)`, and not its `transpose`: the axes are no longer at right
angles when a parent with an uneven scale holds a turned object.

```glsl
#pragma shader mesh
#pragma stage vertex
#pragma param float swing = 0.15 [0, 1] "How far the tail swings to each side"

vec3 getVertexOffset(VertexContext context){
    // the fish looks to +Z, its tail is behind
    float tail = max(-context.localPosition.z, 0.0);
    float side = sin(Engine.time * 6.0 + tail * 3.0) * tail * params.swing;
    return context.objectToWorld * vec3(side, 0.0, 0.0);
}
```

### The surface

`getSurface` changes the surface the material made, before any light reaches it. The
same code runs in the G-buffer, so screen-space reflections and GTAO see the changed
normal and roughness.

| `Surface` field | Meaning |
| --- | --- |
| `vec3 baseColor` | Linear |
| `float alpha` | |
| `vec3 normal` | World space, normal maps applied |
| `float metallic`, `roughness`, `occlusion` | |
| `vec3 emissive` | Linear |

The base color and alpha include the vertex and instance color. A mesh without normals
gives the surface the flat normal of each face, toward the camera. An unlit material gives
the surface its base color and alpha only: the normal starts as (0, 1, 0), metallic as 0,
roughness and occlusion as 1, and emissive as 0. All of this holds in every pass.

| `FragmentContext` field | Meaning |
| --- | --- |
| `vec3 worldPosition` | The fragment in world space |
| `vec3 normal` | World space, facing the viewer; (0, 1, 0) without normals |
| `vec3 tangent`, `bitangent` | World space, along the first UV set's u and v: the mesh's tangents, or derived from the UVs without them, as the material's normal map uses |
| `vec2 uv1`, `uv2` | As the mesh stores them |
| `vec4 color`, `instance` | As in the vertex stage |
| `vec3 view` | Unit vector to the eye |
| `vec3 eye`, `forward` | The camera's position and view direction |
| `bool perspective` | False for an orthographic camera |
| `vec2 pixel` | The pixel counted from a corner every pass shares |
| `vec2 screenUV` | Where the fragment is in the camera's view, 0 at the top left |
| `bool frontFacing` | |
| `float nearPlane`, `farPlane` | The camera's clip planes, as distances from the eye; 0 in shadow maps |
| `mat3 worldToView` | Turns a world direction into the camera's space, z toward the eye |

### Coverage

`getCoverage` returns how much of the fragment stays: 1 keeps it and 0 removes it. In
between, opaque and alpha-tested surfaces keep a steady 4×4 dithered share of their
pixels, and blended surfaces multiply their alpha instead. The coverage and the
material's alpha test are separate tests that both have to pass. The depth prepass and
the G-buffer cut what the color pass cuts, so GTAO, reflections and depth-based
post-processing match it; the shadow maps cut it too with `#pragma coverage_shadows
apply`.

Every mesh shader file sees the shapes of `includes/coverage_helpers.glsl`:

| Helper | Returns |
| --- | --- |
| `coverageBelowHeight(worldPosition, height, softness)` | 1 below the height, 0 above, with a dithered band of the given width |
| `coverageNoise(position)` | A smooth value noise in [0, 1] |
| `coverageViewOpening(worldPosition, eye, forward, perspective, target, radius, opacity, margin)` | The see-through opening: a cone from a perspective eye, a cylinder along an orthographic view |
| `coverageDitherThreshold(pixel)` | The 4×4 pattern the coverage compares against, 0 to 1 |

### Lighting and the final color

`getLight` replaces the engine's shading of one light: it returns what that light adds,
and the engine adds the results of all lights. Ambient light, reflections and emission stay
the engine's, physically based. The engine's own diffuse term is the base color over π
times the light and N·L, so divide by 3.14 for the same brightness.

| `LightContext` field | Meaning |
| --- | --- |
| `vec3 direction` | From the surface to the light |
| `vec3 color` | Color times intensity times attenuation, linear |
| `float shadow` | 1 lit, 0 in shadow |
| `int type` | `LIGHT_DIRECTIONAL`, `LIGHT_POINT` or `LIGHT_SPOT` |

```glsl
#pragma shader mesh
#pragma stage fragment

// two bands of light, as a toon shader
vec3 getLight(FragmentContext context, Surface surface, LightContext light){
    float lit = step(0.3, max(dot(surface.normal, light.direction), 0.0) * light.shadow);
    return surface.baseColor * light.color * (0.35 + 0.65 * lit);
}
```

`getColor` receives the final linear color, after lighting and fog, and returns it
changed. `getDepthOffset` pushes the fragment's depth away from the eye by the distance it
returns, in every pass but the shadow maps.

### Scene color and depth

A mesh's fragment hooks can read what was drawn before it:

| Function | Returns |
| --- | --- |
| `vec4 sceneColor(vec2 screenUV)` | The scene behind the mesh, linear: in 3D its opaque part, in 2D everything drawn before it |
| `float sceneDepth(vec2 screenUV)` | The distance from the eye along the view to what is drawn behind, in world units |

A mesh that calls them draws with the transparent ones, after the scene it reads, and
stays out of the depth prepass and the G-buffer; its other passes read black and a far
distance. The engine copies the scene for the first such mesh and again only when a water
drew in between, so a glass pane and the river behind it both see the river.
`sceneDepth` compares with `dot(context.worldPosition - context.eye, context.forward)`,
the fragment's own distance, and `context.screenUV` is where the fragment itself is:

```glsl
#pragma shader mesh
#pragma stage fragment
#pragma param float strength = 0.03 [0, 0.2] "How far the glass bends what is behind it"

vec4 getColor(FragmentContext context, vec4 color){
    vec4 behind = sceneColor(context.screenUV + context.normal.xy * params.strength);
    return vec4(mix(behind.rgb, color.rgb, color.a), 1.0);
}
```

### Per-instance values

Each instance of an instanced mesh carries a `vec4` of its own, read as
`context.instance` in both stages, for a color, a growth stage or a random seed per
instance. Set it with `Mesh::setInstanceCustom(index, value)` or the instanced mesh's
`instances[N].custom` property. It travels in the instance matrix's spare row, so it costs
no attribute.

### Pass information

`Engine.pass` is the pass being drawn, `PASS_COLOR`, `PASS_DEPTH`, `PASS_SHADOW` or
`PASS_GBUFFER`, and each pass also defines `IN_COLOR_PASS`, `IN_DEPTH_PASS` or
`IN_GBUFFER_PASS` for code that should not be compiled elsewhere at all. A hook defined
under one of them is left out of the other passes. The `PASS_` names are the engine's in
every shader file, so a file cannot define them again.

## UI, points and lines

| Hook | Stage |
| --- | --- |
| `vec3 getVertexOffset(VertexContext context)` | vertex, offset in world units |
| `vec4 getColor(FragmentContext context, vec4 color)` | fragment, the linear color the engine would write |

| `FragmentContext` field | Meaning |
| --- | --- |
| `vec3 worldPosition` | |
| `vec2 uv1` | A point's coordinate after its rotation and texture rect; 0 on lines |
| `vec4 color` | The vertex color, 1 without |
| `vec4 textureColor` | The texture or font sample, linear; 1 without a texture |
| `vec4 tint` | The UI color, 1 on points and lines. On a rich text, white with the alpha of the text: its colors are in `color` |
| `vec2 pixel` | |
| `float character` | Place of the letter in a [rich text](rich-text.md#your-own-effects); joined letters, as in Arabic, share the one of the first. 0 elsewhere |
| `vec4 fx` | The values of the `[fx]` tag around the letter; 0 without one |

`context.character` and `context.fx` are in the vertex hook too, so one file can move and color
the letters of a text one by one.

## Sky

`vec4 getColor(FragmentContext context, vec4 color)` receives the sky color, the cube
map sample times the sky's color, linear.

| `FragmentContext` field | Meaning |
| --- | --- |
| `vec3 direction` | Of the cube map, in the sky's own space |
| `vec4 textureColor` | The cube map sample, linear |
| `vec4 tint` | The sky's color, linear |
| `vec3 sunDirection` | Toward the strongest directional light, in the sky's own space |
| `vec3 sunColor` | That light's color times its intensity, linear; black without one |
| `float sunIntensity` | That light's intensity alone; 0 without one |
| `vec2 pixel` | |

The sun follows the scene's light, so a disc drawn from it always sits where the shadows
come from:

```glsl
float disc = smoothstep(0.9985, 0.9995, dot(normalize(context.direction), context.sunDirection));
return color + vec4(context.sunColor * disc, 0.0);
```

A sky drawn by a shader file also lights the scene. The engine draws it into a cube map
and builds the [environment maps](rendering-pipeline.md#image-based-lighting-ibl) from
that, as it does from a sky texture, so meshes with **Receive IBL** and water take their
ambient light and reflections from what the shader draws. The capture is taken again when
something the shader reads changes: its parameters, the sky color, the background color
that shows where it is transparent, the scene parameters it declares, and the sun if it
reads it. A sky that changes every frame, such as one reading
`Engine.time` during Play or sampling a camera's texture, has its lighting follow ten times
a second, each time over a few frames. A slow sun or color is followed only when the light
changes by about 1%, so a day cycle costs little. Where the device renders to float
textures, the capture keeps values above 1, so a sun brighter than white lights the scene
as brightly; elsewhere it lights as white.

While the capture is drawn, `Engine.pass` is `PASS_SKY_CAPTURE`, and
`vec4 skyCapture(vec3 direction)` reads the last capture back, linear. A sky that is
expensive to work out can do it only in that pass, and the view then costs one texture read
per pixel. The capture is 256 pixels a side, so small, sharp things such as the sun's disc
are better drawn in the view, which also keeps them out of the lighting:

```glsl
if (Engine.pass == PASS_SKY_CAPTURE)
    return expensiveSky(context.direction);
return skyCapture(context.direction) + sunDisc(context.direction);
```

Where the sky is transparent, the capture has the scene's background color behind it, so a
sky with an alpha below 1 should draw itself in the view too. `skyCapture` is the engine's
name, as `sceneColor` is in mesh files: a file can add one that takes other parameters, but
not define it again.

## Water

One file fills both hooks of a water: `vec4 getColor(FragmentContext context, vec4
color)` on the surface, and `vec4 getUnderwaterColor(UnderwaterContext context, vec4
color)` on the fade a camera below the surface sees.

| `FragmentContext` field | Meaning |
| --- | --- |
| `vec3 worldPosition` | |
| `vec3 normal` | The rippled surface, world space |
| `vec3 view` | Toward the eye |
| `vec2 pixel` | |

| `UnderwaterContext` field | Meaning |
| --- | --- |
| `vec2 uv` | Of the view, 0 at the top left |
| `vec4 sceneColor` | What the camera sees before the fade, linear |
| `float pathLength` | Water the view crosses, in world units |
| `vec2 pixel` | |

## Post-process

A post-process pass runs `vec4 getColor(FragmentContext context, vec4 color)` over the
finished image of a scene, where `color` is the previous pass at this pixel. Its
`FragmentContext` has `vec2 uv` (0 at the top left) and `vec2 pixel`, and it can call:

| Function | Returns |
| --- | --- |
| `vec4 sceneColor(vec2 uv)` | The previous pass, linear |
| `float sceneDepth(vec2 uv)` | Distance from the eye to the opaque meshes, in world units, the far plane where there is none. Water and transparent meshes are not in it |
| `vec3 sceneNormal(vec2 uv)` | World space, from the G-buffer that screen-space reflections draw; needs SSR on |
| `float sceneOcclusion(vec2 uv)` | GTAO, 1 without it |

An input is bound only when the file calls its function.

```glsl
// Grays the image, more toward the edges
#pragma shader postprocess
#pragma stage fragment
#pragma param float amount = 0.8 [0, 1] "How gray the image gets"

vec4 getColor(FragmentContext context, vec4 color){
    float gray = dot(color.rgb, vec3(0.2126, 0.7152, 0.0722));
    float edge = smoothstep(0.2, 0.8, length(context.uv - 0.5) * 1.4);
    return vec4(mix(color.rgb, vec3(gray), params.amount * edge), color.a);
}
```

## Declaring parameters

Parameters are values a file reads that belong to the object, to the scene or to a
camera:

```glsl
#pragma param float strength = 0.5 [0, 2] "How far the top moves, in world units"
#pragma param vec4 tint = 1, 0.8, 0.6, 1 color
#pragma scene vec3 Wind.velocity "Air velocity in m/s"
#pragma view float SeeThrough.radius = 0 [0, 20]
```

The type is `float`, `vec2`, `vec3`, `vec4`, `int`, `ivec2`, `ivec3` or `ivec4`. The
numbers after `=` are the default, and a single number fills a whole vector. Integer
types travel as floats and are exact up to 16777216. `[min, max]` is the range of the
inspector field, `color` shows a color picker, `runtime` marks a value that a script or
the engine writes (the inspector shows it read-only), and the quoted text is the tooltip.

| Declared as | Read in GLSL as | Set on |
| --- | --- | --- |
| `#pragma param float strength` | `params.strength` | The material, the component or the pass: `setShaderUniform` |
| `#pragma scene vec3 Wind.velocity` | `Wind.velocity` | The scene: its properties, `Scene::setShaderParameter` |
| `#pragma view float SeeThrough.radius` | `SeeThrough.radius` | A camera: its properties, `Camera::setShaderParameter` |

The collection keeps unrelated values apart: `Wind.speed` and `Water.speed` are two
parameters. A collection is either a scene or a view one. The build stops with an error
that names the file and line when two declarations give a parameter different types, or
use a collection in both scopes. Changing a value rewrites a uniform block at the next
draw; it never rebuilds a shader.

### Textures

```glsl
#pragma param texture2D detail = white linear repeat "Detail map"
#pragma param textureCube environment = black linear clamp
```

The default is `white`, `black` or `normal`, the filter `nearest`, `linear` or
`trilinear` (which builds the texture's mipmaps), and the wrap `repeat`, `clamp` or
`mirror`. The code reads the texture by
its name, as GLSL does: `texture(detail, uv)`, `textureLod(detail, uv, 0.0)`. Helpers of
your own take it as `detail_texture` and `detail_sampler`, the two halves the name stands
for, so the name cannot be a word the file uses otherwise. A texture is bound in every
pass that declares it; textures that share a filter and a wrap share one sampler, so a
file's textures cost one or two samplers. Set one from the editor's texture fields, with
`setShaderTexture(name, texture)`, or from a camera's render target.

### Engine values

Three values need no declaration. A shader that reads them gets them:

| Value | Contents |
| --- | --- |
| `Engine.time` | Seconds since the scene started. The clock holds while the editor scene is stopped or paused, and while the game pauses, and starts over when Play mode stops, so each Play session begins like the exported game. For gameplay-driven time, set a parameter of your own from a script. |
| `Engine.resolution` | `xy` = width and height of the target the shader draws into, `zw` = `1 / width` and `1 / height` |
| `Engine.pass` | The pass being drawn, see [Pass information](#pass-information) |

### Where values come from

An **object parameter** reads the value set on its material, component or pass, then the
value of the scene default shader when the component inherits it, then the declared
default.

A **scene parameter** reads the runtime value a script set, then the value saved with the
scene, then the declared default.

A **view parameter** reads, for the camera a pass is drawn for:

1. the runtime value of that camera, from `Camera::setShaderParameter`;
2. the runtime value of the main view, from `Scene::setMainViewShaderParameter`, while
   that camera renders the scene;
3. the value saved on its Camera component;
4. the declared default.

Runtime values are never saved: stopping Play mode or loading the scene again brings back
the saved ones. Shadow maps are fitted to the camera that renders the scene, so a shader
sees that camera there. A reflection probe capture has no camera and reads the declared
defaults of view parameters.

## Varyings

```glsl
#pragma shader mesh
#pragma varying float height

#pragma stage vertex
void getVaryings(VertexContext context, out Varyings varyings){
    varyings.height = context.localPosition.y;
}

#pragma stage fragment
void getSurface(FragmentContext context, inout Surface surface){
    surface.baseColor *= mix(0.6, 1.0, clamp(varyings.height, 0.0, 1.0));
}
```

A varying is a `float` or `vec2`–`vec4`, written by `getVaryings` and read in the
fragment hooks as `varyings.name`. A file takes at most four, packed by the builder.

## The engine's shader files

The engine ships shader files under `shaders/`: five for meshes, two for
[skies](#sky-files) and twelve for [post-process passes](#post-process-files). The Shader row lists the ones of its type, and
its copy button puts one into the project to change it. Each calls a function of
`effects/`, which a file of your own can call too, to combine them:

| File | Parameters | What it does |
| --- | --- | --- |
| `shaders/wind.glsl` | `windSway` (0.3), `windSwayHeight` (0); scene `Wind.velocity`, `Wind.travel` | Sways the mesh in the wind, with gusts that roll downwind; `windSway(localPosition, worldPosition, sway, swayHeight)` |
| `shaders/interaction.glsl` | `pushStrength` (0.5), `pushHeight` (1); scene `Interaction.position`, `Interaction.radius` (0) | Bends the mesh away from a point; `interactionPush(localPosition, worldPosition, strength, height)` |
| `shaders/see_through.glsl` | view `SeeThrough.target`, `radius` (0), `opacity` (0.3), `margin` (0.5) | Opens a view to a target behind the mesh; `seeThrough(context)` |
| `shaders/height_clip.glsl` | scene `Clip.height` (1000), `Clip.softness` (0) | Cuts away everything above a height; `heightClip(worldPosition)` |
| `shaders/dissolve.glsl` | `dissolve` (0), `dissolveScale` (4), `dissolveEdge` (0.05) | Dissolves the mesh into world-space noise; `dissolve(worldPosition, amount, scale, edge)` |

```glsl
// Sways in the wind and is pushed aside by the player
#pragma shader mesh
#pragma stage vertex
#include "effects/wind.glsl"
#include "effects/interaction.glsl"

vec3 getVertexOffset(VertexContext context){
    return windSway(context.localPosition, context.worldPosition, 0.3, 1.0) +
           interactionPush(context.localPosition, context.worldPosition, 0.6, 1.0);
}
```

### Wind

`windSway` is the bend in 10 m/s of wind, in world units. With `windSwayHeight` above 0
the bend grows as the square of the model height up to that value, so a plant modelled
with its origin at its base keeps its foot still. The engine adds the meters of air blown
past to `Wind.travel` each update, which moves the gusts at the wind's speed without a
jump when it changes. Set the mesh's Max Offset to about `windSway × 2.5` for winds up to
15 m/s, or `windSway × 4` up to 20 m/s. Terrain [foliage layers](terrain.md) keep their
**Wind Sway** control: it runs this file on the layer's instances, or sets these two
parameters on the layer's own **Shader**.

```cpp
scene->setShaderParameter("Wind", "velocity", Vector3(5.0f, 0.0f, -2.0f));

grass.setShader("shaders/wind.glsl");
grass.setShaderUniform("windSway", 0.3f);
grass.setShaderUniform("windSwayHeight", 0.5f);
grass.setVertexOffsetMax(0.8f);
```

```lua
scene:setShaderParameter("Wind", "velocity", Vector3(12, 0, 0)) -- a gale, until cleared
scene:clearShaderParameter("Wind", "velocity")                  -- back to the saved wind
```

### See-through

The opening is a cone from the camera to a sphere of `radius` around the target, so it
keeps one size on screen, and a cylinder along the view for an orthographic camera. It is
full in its inner half and fades out in the outer half. `opacity` is what stays at the
center. Only what lies in front of the target opens, starting `margin` before it and full
at twice that, so the ground under a character stays whole. A radius of 0 turns it off.

The engine does not track the target: a script writes it each frame. The main view values
go to whichever camera renders the scene, so a camera switch keeps the opening:

```lua
scene:setMainViewShaderParameter("SeeThrough", "target", player:getWorldPosition() + Vector3(0, 0.9, 0))
scene:setMainViewShaderParameter("SeeThrough", "radius", 2.5)
```

With two players on split cameras, give each camera its own target with
`camera:setShaderParameter("SeeThrough", "target", ...)`.

### Dissolve, height cut and push

```lua
-- fade a defeated enemy out over a second, shadow included
enemy:setShader("shaders/dissolve.glsl")
enemy:setShaderUniform("dissolve", math.min(elapsed, 1.0))

-- hide the floors above the player in every building of the scene
scene:setShaderParameter("Clip", "height", player:getWorldPosition().y + 2.5)

-- grass bends away from the player
scene:setShaderParameter("Interaction", "position", player:getWorldPosition())
scene:setShaderParameter("Interaction", "radius", 1.5)
```

### Post-process files

These go in a scene's [post-process passes](../editor/custom-shaders.md#post-process-passes),
one per pass, and several can run one after another:

| File | Parameters | What it does |
| --- | --- | --- |
| `shaders/vignette.glsl` | `intensity` (0.4), `radius` (0.5), `softness` (0.5), `roundness` (0), `tint` (black) | Darkens or tints the corners; `vignette(uv, color, intensity, radius, softness, roundness, tint)` |
| `shaders/film_grain.glsl` | `amount` (0.08), `size` (1.5), `speed` (24), `highlights` (0.5) | Moving grain, fainter in the bright parts; `filmGrain(pixel, color, amount, size, speed, highlights)` |
| `shaders/scanlines.glsl` | `lines` (240), `intensity` (0.35), `scroll` (0) | Dark lines across the image; `scanlines(uv, color, lines, intensity, scroll)` |
| `shaders/chromatic_aberration.glsl` | `strength` (0.003), `radial` (1) | Splits red and blue apart toward the edges; `chromaticAberration(uv, color, strength, radial)` |
| `shaders/crt.glsl` | `curvature` (0.15), `scanlines` (0.3), `lines` (240), `mask` (0.25), `bleed` (0.002), `vignette` (0.3), `brightness` (1.15) | A curved tube with scanlines, a phosphor mask and dark corners; `crt(uv, pixel, curvature, scanlines, lines, mask, bleed, vignette, brightness)` |
| `shaders/vhs.glsl` | `distortion` (0.3), `colorBleed` (0.004), `noise` (0.15), `tracking` (0.2), `dropouts` (0.3) | A worn tape: wobbling lines, smeared color, snow, a rolling band of torn lines and white dropouts; `vhs(uv, distortion, colorBleed, noise, tracking, dropouts)` |
| `shaders/depth_of_field.glsl` | `focusDistance` (10), `focusRange` (5), `falloff` (10), `blur` (6), `quality` (16) | Blurs what lies nearer or farther than the focus distance; `depthOfField(uv, color, focusDistance, focusRange, falloff, blur, quality)` |
| `shaders/outline.glsl` | `lineColor` (black), `thickness` (2), `depthSensitivity` (0.5), `colorSensitivity` (0), `fadeDistance` (0) | Lines along silhouettes and creases, and along color changes if asked; `outline(uv, color, lineColor, thickness, depthSensitivity, colorSensitivity, fadeDistance)` |
| `shaders/pixelate.glsl` | `pixelSize` (4), `colorLevels` (0), `dither` (0) | Large square pixels, with fewer shades and ordered dithering if asked; `pixelate(uv, color, pixelSize, colorLevels, dither)` |
| `shaders/color_adjustments.glsl` | `brightness` (1), `contrast` (1), `saturation` (1), `hueShift` (0), `tint` (white) | Brightness, contrast, saturation, hue and tint, worked on the colors as the screen shows them; `colorAdjustments(color, brightness, contrast, saturation, hueShift, tint)` |
| `shaders/sharpen.glsl` | `strength` (0.5) | Brings out fine detail, less where the contrast is already high, so edges do not get halos; `sharpen(uv, color, strength)` |
| `shaders/antialiasing.glsl` | `threshold` (0.125), `softness` (0.75) | Smooths jagged edges, on geometry, in textures and in what a shader draws, in one pass over the finished image as FXAA does; `antialias(uv, color, threshold, softness)` |

Sizes in pixels, like the depth of field's `blur`, are for a view 1080 pixels high and
scale with the view, so the look holds at any window size and with a fixed game
resolution. Grain, scanline scroll and the VHS tape move with `Engine.time`, which stands
still in the editor outside Play.

Put the anti-aliasing first in the chain, before a pass that adds detail or resizes pixels:
grain, scanlines and large pixels are edges to it too, and it would soften them. It sees
one frame only, so it smooths the steps of an edge but cannot bring back a wire thinner
than a pixel that breaks up in the distance. It costs a few texture reads where the image
is even and up to about forty along an edge.

The depth of field keeps everything within `focusRange` of `focusDistance` sharp, and the
blur grows to `blur` over the next `falloff` units. It reads the scene depth, so it is
for 3D scenes: the sky counts as the far plane and blurs with the background, and in a
2D scene, where nothing writes the depth, the whole image blurs evenly. `quality` is the
number of samples per pixel; 16 covers a radius of about 8, wider blurs need more.

```lua
-- keep the player in focus
local distance = (player:getWorldPosition() - camera:getWorldPosition()):length()
scene:setPostProcessUniform(0, "focusDistance", distance)
```

The outline draws a line where the depth jumps, at a silhouette, and where the surface
turns, at a crease. A higher `depthSensitivity` catches smaller jumps and gentler turns: at
1 even the facets of a low-poly sphere show. It works from the scene depth, so it outlines
opaque 3D meshes and leaves out transparent ones. In 2D, where nothing writes the depth,
`colorSensitivity` draws the lines where the brightness changes instead. Above 0 it does
the same in 3D, which also outlines texture detail. `fadeDistance` removes the lines from
far away, where they would crowd together.

With `colorLevels` at 2 or more, the pixelate pass keeps that many shades of each color
channel, and `dither` mixes neighboring shades in a fixed pattern instead of banding.

`effects/scene_blur.glsl` adds `sceneBlur(uv, radius, samples)`, the scene averaged over a
disc, which the graphs know as the Scene Blur node; it works in a mesh file too, for a
frosted glass. In [post-process graphs](../editor/shader-graphs.md), Vignette, Film Grain and
Scanlines are nodes of the Effect category that take a color and return it, so one graph
can chain them in a single pass. Each pass reads and writes the whole image, so two effects in one file cost
one pass instead of two:

```glsl
// A CRT screen with film grain, in one pass
#pragma shader postprocess
#pragma stage fragment
#include "effects/crt.glsl"
#include "effects/film_grain.glsl"

vec4 getColor(FragmentContext context, vec4 color){
    vec4 tube = crt(context.uv, context.pixel, 0.15, 0.3, 240.0, 0.25, 0.002, 0.3, 1.15);
    return filmGrain(context.pixel, tube, 0.08, 1.5, 24.0, 0.5);
}
```

### Sky files

These go in a Sky's Shader row, or in the scene's default sky shader:

| File | Parameters | What it does |
| --- | --- | --- |
| `shaders/gradient_sky.glsl` | `zenithColor`, `horizonColor`, `groundColor`, `skyCurve` (0.5), `groundCurve` (0.1), `sunSize` (2), `sunGlow` (0.3), `sunGlowSize` (30), `energy` (1) | Three colors that meet at the horizon, with the sun's disc and a glow around it; `gradientSky(direction, sunDirection, sunColor, zenith, horizon, ground, skyCurve, groundCurve, sunSize, sunGlow, sunGlowSize)` |
| `shaders/physical_sky.glsl` | `intensity` (1.5), `airColor`, `airDensity` (1), `haze` (1), `hazeGlow` (0.8), `ozone` (1), `groundColor`, `sunSize` (1), `altitude` (0.1), `samples` (16) | Sunlight scattered by the air: blue days, red sunsets and twilight; `physicalSky(air, direction, sunDirection, altitude, samples)` and `physicalSun(air, direction, sunDirection, sunSize, altitude)`, with `air` from `earthAtmosphere(airColor, airDensity, haze, hazeGlow, ozone, groundColor)` |

Both put the sun where the scene's strongest directional light comes from. The gradient
keeps its colors at any hour, and the light only adds the disc and the glow. The physical
sky follows the light: aim it near the horizon for a sunset, and below it for dusk. It
needs a directional light, and without one it stays black. It takes the light's intensity
but not its color, since the air colors the sunlight itself: the light's color is left for
what it lights, so a red evening light set as the sun goes down does not redden the sky twice.

The physical sky follows Sébastien Hillaire's atmosphere model: air that scatters blue
more than red, haze that glows around the sun, and an ozone layer that keeps twilight
blue. `intensity` scales it to the light's intensity. Since the sky also lights the scene,
it sets how bright the shade is next to the sunlit sides: at 1.5, with the light of 4 the
editor gives new lights, the two stay close to their proportion on a clear day. With
[tone mapping](rendering-pipeline.md#hdr-and-tone-mapping) the blue deepens, as in a photograph.

The air is worked out only into the [capture](#sky), again when the light or a parameter
changes, and the view reads it back and adds the sun, so drawing it costs about as much as
a plain sky. A sky made transparent by its color's alpha works its air out in the view
instead. `samples` is the number of steps along each direction of the capture; more
smooth the horizon. A sun that moves every frame, as in a day cycle, has its sky taken
again when the change could be seen, ten times a second at most, and its disc follows every
frame.

## In the editor

The Shader row of a material, a component, a scene default or a post-process pass makes,
picks, opens and removes shader files, and lists the engine's; below it, the file's
**Parameters** show the fields its `#pragma param` lines declare, with their ranges,
colors and tooltips. Saving a file rebuilds every shader that uses it, and the parameter
fields follow. The scene properties list the scene parameters its shaders declare, and a
camera's properties its view parameters. See [Custom Shaders](../editor/custom-shaders.md).

## Limits

Each compiled variant must fit the backends' limits, which the builder checks, naming the
variant and the count when one is passed: 16 textures and 16 samplers per stage, 8 uniform
blocks per stage outside OpenGL, and 15 varyings on WebGL 2. A shader file adds at most
one or two samplers and four varyings to what the engine uses. Where the sky color of the
[fog](rendering-pipeline.md#fog) would be the texture too many, the variant builds
without it and the fog keeps its color.

Sprites drawing with one shader file share a draw call while its hooks read only what
stays the same once they are batched in world space: not the local position, the
object's position or scale, or the normal. See
[Sprite batching](rendering-pipeline.md#sprite-batching) for the rest.

## Export

Saving a scene records the shader variants its components use, and an export compiles
those for every backend and ships them; the games carry no shader compiler. A shader that
only appears at runtime, such as a script giving a mesh `shaders/dissolve.glsl`, goes in
the export overrides like any other variant, the file after `@`:

```text
mesh:Uv1,Puc,Nor@shaders/dissolve.glsl
depth:Uv1@shaders/dissolve.glsl
```

The same specs work with `doriax-editor export --shader`.
