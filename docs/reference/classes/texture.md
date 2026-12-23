---
description: Texture API reference (C++ and Lua).
---

# Texture

**C++ type:** `Texture`

## Description

Represents a GPU texture resource. `Texture` supports 2D textures, cube maps, and framebuffer textures, covering the full range from loading a simple PNG file to driving a render-to-texture pipeline.

A `Texture` object is a lightweight handle; the actual GPU resource is managed internally by the texture pool and shared between objects that reference the same file path. Textures are loaded lazily — the GPU upload happens the first time the texture is needed for rendering.

`Texture` is most commonly used as a field in [Material](material.md) or passed to `Mesh::setTexture()`.

### Properties

| Type | Name | Default | Langs |
| --- | --- | --- | --- |
| [TextureFilter](#texturefilter) | [minFilter](#minfilter-magfilter) | `LINEAR` | C++ \| Lua |
| [TextureFilter](#texturefilter) | [magFilter](#minfilter-magfilter) | `LINEAR` | C++ \| Lua |
| [TextureWrap](#texturewrap) | [wrapU](#wrapu-wrapv) | `REPEAT` | C++ \| Lua |
| [TextureWrap](#texturewrap) | [wrapV](#wrapu-wrapv) | `REPEAT` | C++ \| Lua |
| float | [svgScale](#svgscale) | `1.0` | C++ \| Lua |
| [TextureAlphaBorder](#texturealphaborder) | [alphaBorder](#alphaborder) | `AUTO` | C++ \| Lua |
| bool | [releaseDataAfterLoad](#releasedataafterload) | `true` | C++ \| Lua |

### Methods

| Type | Name | Langs |
| --- | --- | --- |
| void | [setPath](#setpath) | C++ \| Lua |
| void | [setData](#setdata) | C++ \| Lua |
| void | [setId](#setid) | C++ \| Lua |
| void | [setCubeMap](#setcubemap) | C++ |
| void | [setCubePaths](#setcubepaths) | C++ \| Lua |
| void | [setCubeDatas](#setcubedatas) | C++ |
| void | [setFramebuffer](#setframebuffer) | C++ \| Lua |
| [TextureLoadResult](textureloadresult.md) | [load](#load) | C++ \| Lua |
| void | [destroy](#destroy) | C++ \| Lua |
| std::string | [getPath](#getpath) | C++ \| Lua |
| std::string | [getId](#getid) | C++ \| Lua |
| unsigned int | [getWidth](#getwidth-getheight) | C++ \| Lua |
| unsigned int | [getHeight](#getwidth-getheight) | C++ \| Lua |
| bool | [isTransparent](#istransparent) | C++ \| Lua |
| bool | [isCubeMap](#iscubemap) | C++ \| Lua |
| bool | [empty](#empty) | C++ \| Lua |
| bool | [isFramebuffer](#isframebuffer) | C++ \| Lua |
| bool | [isFramebufferOutdated](#isframebufferoutdated) | C++ \| Lua |
| void | [releaseData](#releasedata) | C++ \| Lua |
| static std::vector&lt;std::string&gt; | [getLoadedFiles](#getloadedfiles) | C++ |
| static bool | [reloadFile](#reloadfile) | C++ |

## Enumerations

### TextureFilter

Filtering modes applied when the texture is sampled at a scale different from its native resolution.

* **NEAREST** — No interpolation (nearest-neighbour). Produces a pixelated look; useful for pixel art.
* **LINEAR** — Bilinear interpolation between the four nearest texels.
* **NEAREST_MIPMAP_NEAREST** — Nearest-neighbour within the nearest mipmap level.
* **NEAREST_MIPMAP_LINEAR** — Nearest-neighbour, with linear interpolation between mipmap levels.
* **LINEAR_MIPMAP_NEAREST** — Bilinear within the nearest mipmap level.
* **LINEAR_MIPMAP_LINEAR** — Trilinear filtering (bilinear + mipmap interpolation). Smooth at any distance, but soft on surfaces seen at a low angle.
* **LINEAR_MIPMAP_ANISOTROPIC** — Trilinear filtering with anisotropic sampling, which keeps a surface seen at a low angle, such as the ground, sharp into the distance. The number of samples is [Engine.maxAnisotropy](engine.md#maxanisotropy), and with it at 1 this is the same as `LINEAR_MIPMAP_LINEAR`. It needs a `LINEAR` magnification filter.

---

### TextureWrap

Controls what happens when UV coordinates fall outside the `[0, 1]` range.

* **REPEAT** — The texture tiles continuously. Default for most use cases.
* **MIRRORED_REPEAT** — The texture tiles but mirrors on every repeat, producing a seamless look.
* **CLAMP_TO_EDGE** — UV values are clamped; the edge pixel is stretched.
* **CLAMP_TO_BORDER** — UV values outside `[0, 1]` sample a fixed border colour.

---

### TextureAlphaBorder

Whether an image loaded from a file gets its [alpha border](#alphaborder) fixed.

* **AUTO** — Fixed on sprites, tilemaps, polygons, UI and particles, kept everywhere else.
* **FIX** — Always fixed.
* **KEEP** — Loaded as the file stores it.

---

## Property details

### minFilter / magFilter

* *Setter*: void **setMinFilter**([TextureFilter](#texturefilter) filter)
* *Getter*: [TextureFilter](#texturefilter) **getMinFilter**() const
* *Setter*: void **setMagFilter**([TextureFilter](#texturefilter) filter)
* *Getter*: [TextureFilter](#texturefilter) **getMagFilter**() const

`minFilter` applies when the texture is rendered smaller than its native resolution (minification). `magFilter` applies when it is rendered larger (magnification). Only `NEAREST` and `LINEAR` are valid values for `magFilter`.

---

### wrapU / wrapV

* *Setter*: void **setWrapU**([TextureWrap](#texturewrap) wrapU)
* *Getter*: [TextureWrap](#texturewrap) **getWrapU**() const
* *Setter*: void **setWrapV**([TextureWrap](#texturewrap) wrapV)
* *Getter*: [TextureWrap](#texturewrap) **getWrapV**() const

Wrapping mode along the horizontal (U) and vertical (V) texture coordinates.

A new `Texture` repeats. Sprites, tilemaps, UI images and buttons clamp theirs to the edge
instead: with `REPEAT`, linear filtering blends the opposite edge into the border of a
scaled image, which shows as a thin line along it. In C++, `Texture(wrapU, wrapV)` starts
an empty texture with its wrap. Scenes from v0.8.5 keep the wrap they saved.

Filter and wrap modes are part of the GPU texture, so an image used with different
settings is uploaded once for each combination.

---

### svgScale

* *Setter*: void **setSvgScale**(float scale)
* *Getter*: float **getSvgScale**() const

Rasterization scale for `.svg` path sources (`2.0` = twice the intrinsic resolution). Has no
effect on raster images or framebuffer textures. Invalid values (zero or negative) snap back
to `1.0`.

The scale is part of the texture's identity: the same SVG file at two different scales
produces two independent GPU textures, so different slots can share one file at different
resolutions. Changing the scale on an SVG source releases the current GPU texture and
reloads at the new resolution.

=== "C++"
    ```cpp
    Texture icon("ui/icon.svg");
    icon.setSvgScale(4.0f);  // a 24x24 SVG rasterizes as 96x96
    ```

=== "Lua"
    ```lua
    local icon = Texture("ui/icon.svg")
    icon.svgScale = 4  -- a 24x24 SVG rasterizes as 96x96
    ```

---

### alphaBorder

* *Setter*: void **setAlphaBorder**([TextureAlphaBorder](#texturealphaborder) alphaBorder)
* *Getter*: [TextureAlphaBorder](#texturealphaborder) **getAlphaBorder**() const

Linear filtering also reads the color of fully transparent pixels next to visible ones, which image editors often save as black, and shows it as a grey or dark outline around the image. With the fix, those pixels take the color of their visible neighbors when the file loads, up to 4 pixels out. Alpha and visible pixels do not change.

`AUTO` fixes it where the image is drawn with transparency (sprites, tilemaps, polygons, UI and particles) and keeps the file as is elsewhere. That protects 3D materials drawn opaque, whose alpha is ignored and whose transparent pixels are visible, and data maps that store other values in their channels. Set `FIX` for a 3D texture that is alpha tested or blended, such as foliage.

Like [svgScale](#svgscale), the fix is part of the texture's identity: the same file fixed and kept is two GPU textures. It only applies to textures loaded from a file.

=== "C++"
    ```cpp
    Texture leaves("models/leaves.png");
    leaves.setAlphaBorder(TextureAlphaBorder::FIX);
    ```

=== "Lua"
    ```lua
    local leaves = Texture("models/leaves.png")
    leaves.alphaBorder = TextureAlphaBorder.FIX
    ```

---

### releaseDataAfterLoad

* *Setter*: void **setReleaseDataAfterLoad**(bool release)
* *Getter*: bool **isReleaseDataAfterLoad**() const

Frees the CPU-side pixel data as soon as the texture reaches the GPU. `true` by default, but textures built from a [TextureData](texturedata.md) keep their pixels: the `Texture(id, data)` constructor, [setData](#setdata) and [setCubeDatas](#setcubedatas) all clear the flag, as does [setFramebuffer](#setframebuffer). Setting it back on hands those pixels to the texture, so don't free them yourself. See [releaseData](#releasedata) to free the pixels on demand.

---

## Method details

### setPath

* void **setPath**(const std::string& path)

Sets the file path for a 2D texture. The file is not loaded immediately; loading is deferred to the first time the texture is needed for rendering.

Setting the path it already has reads the file again when no other texture uses it, so set it only when it changes, not in every frame.

=== "C++"
    ```cpp
    Texture tex;
    tex.setPath("textures/wall.png");
    material.baseColorTexture = tex;
    ```

=== "Lua"
    ```lua
    local tex = Texture()
    tex:setPath("textures/wall.png")
    Log.print("Texture path: " .. tex:getPath())
    ```

`Material` fields are read-only in Lua. To assign this path to a mesh, use
`mesh:setTexture(tex:getPath())`.

Alternatively, pass the path directly to the constructor: `Texture("textures/wall.png")`.

Setting a new path resets [svgScale](#svgscale) to `1.0`. The legacy form
`"icon.svg?svgScale=4"` is still accepted: the suffix is absorbed into the `svgScale`
property and `getPath()` returns the clean file path.

---

### setData

* void **setData**(const std::string& id, TextureData data)

Creates a texture from in-memory pixel data ([TextureData](texturedata.md)). The `id` is an arbitrary string used as a cache key; using the same id for identical pixel data avoids uploading duplicates.

=== "C++"
    ```cpp
    TextureData td;
    td.loadTextureFromFile("textures/icon.png");

    Texture tex;
    tex.setData("icon", td);
    ```

=== "Lua"
    ```lua
    local td = TextureData()
    td:loadTextureFromFile("textures/icon.png")

    local tex = Texture()
    tex:setData("icon", td)
    ```

---

### setId

* void **setId**(const std::string& id)

Manually assigns a cache key without providing pixel data. Useful for referencing a texture that is already in the pool from another code path.

---

### setCubeMap

* void **setCubeMap**(const std::string& path)

Loads the six faces of a cube map from a single image, told by its shape:

| Shape | Layout |
| --- | --- |
| 4:3 or 3:4 | A horizontal or vertical cross of the six faces. |
| 2:1 | A panorama (equirectangular), with `-Z` in its middle. |

Any other shape is an error. A `.hdr` image keeps its high dynamic range.

---

### setCubePaths

* void **setCubePaths**(const std::string& front, const std::string& back, const std::string& left, const std::string& right, const std::string& up, const std::string& down)

Loads a cube map from six individual image files. Typically used for skyboxes or environment reflections.

=== "C++"
    ```cpp
    Texture sky;
    sky.setCubePaths("sky/px.png", "sky/nx.png",
                     "sky/ny.png", "sky/py.png",
                     "sky/pz.png", "sky/nz.png");
    ```

=== "Lua"
    ```lua
    local sky = Texture()
    sky:setCubePaths("sky/px.png", "sky/nx.png",
                     "sky/ny.png", "sky/py.png",
                     "sky/pz.png", "sky/nz.png")
    ```

---

### setCubeDatas

* void **setCubeDatas**(const std::string& id, TextureData front, TextureData back, TextureData left, TextureData right, TextureData up, TextureData down)

Creates a cube-map texture from six in-memory [TextureData](texturedata.md) faces. The `id` is used as a pool cache key.

---

### setFramebuffer

* void **setFramebuffer**([Framebuffer](framebuffer.md)* framebuffer)

Points the texture at a render target so it can be sampled like any other texture. Also clears [releaseDataAfterLoad](#releasedataafterload), unlike the `Texture(Framebuffer*)` constructor, which leaves it set.

---

### load

* [TextureLoadResult](textureloadresult.md) **load**()

Forces an immediate CPU-side load of the texture data from disk. This is normally not required because loading is deferred, but you can call it to pre-warm assets during a loading screen.

---

### destroy

* void **destroy**()

Releases the GPU resource and removes the texture from the pool. After calling this, the texture object is empty.

---

### getPath

* std::string **getPath**(size_t index = 0) const

Returns the file path associated with this texture. For cube maps, `index` selects the face (0 = front, 1 = back, 2 = left, 3 = right, 4 = up, 5 = down).

---

### getId

* std::string **getId**() const

Returns the internal cache key used to identify this texture in the pool. For an SVG source
with a non-default [svgScale](#svgscale), the id encodes the scale (`"icon.svg?svgScale=4"`)
because each scale is a separate pool entry; use [getPath](#getpath) when you need the plain
file path.

---

### getWidth / getHeight

* unsigned int **getWidth**() const
* unsigned int **getHeight**() const

Returns the pixel dimensions of the loaded texture. Returns `0` if the texture has not been loaded yet.

---

### isTransparent

* bool **isTransparent**() const

Returns `true` if the texture image contains pixels with alpha below `1.0`. Used internally by the engine to determine whether the owning mesh should be rendered in the transparent pass.

---

### isCubeMap

* bool **isCubeMap**() const

Returns `true` if this texture is a cube map (six faces).

---

### empty

* bool **empty**() const

Returns `true` if no path, data, or framebuffer has been assigned to this texture.

---

### isFramebufferOutdated

* bool **isFramebufferOutdated**() const

Returns `true` when the render target has been resized or recreated since the texture last bound it, so the caller knows to rebind.

---

### isFramebuffer

* bool **isFramebuffer**() const

Returns `true` if this texture was created from a [Framebuffer](framebuffer.md) (render-to-texture).

---

### releaseData

* void **releaseData**()

Frees the CPU-side pixel data after it has been uploaded to the GPU. Reduces memory usage on platforms with limited RAM. The texture remains valid for rendering.

---

### getLoadedFiles

* static std::vector&lt;std::string&gt; **getLoadedFiles**()

Returns the image files, each once, of the 2D textures on the GPU that [reloadFile](#reloadfile) can read again.

---

### reloadFile

* static bool **reloadFile**(const std::string& path, bool& reshaped)

Reads an image file again into every 2D texture loaded from it, with `path` as given to [setPath](#setpath). The GPU textures keep their handles, so whatever draws them shows the new pixels on the next frame. Returns `true` when a texture took the new image, and sets `reshaped` when the image also changed size or transparency: sprites, UI images and materials built from it must then be rebuilt, which the editor does for its scenes. A file that cannot be read leaves the textures as they were. Textures that keep their pixels on the CPU (see [releaseDataAfterLoad](#releasedataafterload)) and cube maps are left as they are. Call it on the main thread: from a loading thread it does nothing.
