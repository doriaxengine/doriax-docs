---
description: TextureData API reference (C++ and Lua).
---

# TextureData

CPU pixel buffer for textures. Copying one with `dataOwned` set duplicates its pixels, so
the copy outlives the original. Any other copy points at the same pixels.

A `.hdr` image loads as `ColorFormat::RGB9E5`, four bytes a pixel that keep what is brighter
than white. `convertHDRToRGBA` turns it into 8 bits a channel for code that reads the pixels
of any image: what was brighter than white becomes white.

## Properties

| Name | Languages |
| --- | --- |
| `dataOwned` | C++ \| Lua |
| `svgScale` | C++ \| Lua |

## Methods

| Name | Languages |
| --- | --- |
| `loadTextureFromFile` | C++ \| Lua |
| `releaseImageData` | C++ \| Lua |
| `hasAlpha` | C++ \| Lua |
| `resizePowerOfTwo` | C++ \| Lua |
| `fitPowerOfTwo` | C++ \| Lua |
| `resize` | C++ \| Lua |
| `crop` | C++ \| Lua |
| `fitSize` | C++ \| Lua |
| `flipVertical` | C++ \| Lua |
| `convertHDRToRGBA` | C++ \| Lua |
| `getColorComponent` | C++ \| Lua |
| `getWidth` | C++ \| Lua |
| `getHeight` | C++ \| Lua |
| `getOriginalWidth` | C++ \| Lua |
| `getOriginalHeight` | C++ \| Lua |
| `getSize` | C++ \| Lua |
| `getColorFormat` | C++ \| Lua |
| `getChannels` | C++ \| Lua |
| `getData` | C++ \| Lua |
| `isTransparent` | C++ \| Lua |
| `getMinNearestPowerOfTwo` | C++ \| Lua |
