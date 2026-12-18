---
description: ComputeRender C++ API for loading and dispatching standalone compute shaders.
---

# ComputeRender

**C++ only.** Include `Doriax.h` and use `doriax::ComputeRender`. The object
owns a compute pipeline and its shader. It cannot be copied. The caller owns
the buffers and textures. See [Compute Shaders](../../manual/compute-shaders.md)
for GLSL and C++ examples.

## Methods

| C++ signature | Behaviour |
| --- | --- |
| `static bool isSupported()` | Checks the active graphics context for compute support. Returns false before graphics setup and on an engine async worker. |
| `bool load(const std::string& path)` | Loads a standalone compute `.sdat` for the active backend. Relative paths resolve against the asset directory. |
| `bool create(const ShaderData& data)` | Creates a pipeline from one compute stage. A failed load or creation leaves the previous pipeline usable. |
| `void destroy()` | Releases the shader and pipeline. Call before graphics shutdown. The destructor also releases these resources. |

### dispatch

```cpp
bool dispatch(int x, int y, int z,
              const std::vector<Storage>& buffers,
              const std::vector<Uniforms>& uniforms = {},
              const std::vector<Image>& images = {},
              const std::vector<Image>& textures = {});
```

Call on the render thread between graphics passes. Each axis specifies a
workgroup count from 1 to 65535. The shader declares the threads per group.
Pass `{}` for a program without storage buffers. A successful call submits
the work and returns `true`. It does not wait for GPU completion.

The call returns `false` if the pipeline is unavailable, a count is out of
range, or a binding fails validation. Supply each declared resource once,
in any order within its list. For an image-only shader, use
`dispatch(x, y, 1, {}, {}, {{"dest", &texture}})`.

The compiler accepts up to eight storage buffers, eight uniform blocks and
four storage images per dispatch, subject to device limits. Both 2D and 3D
images count toward the same limit. On D3D11, writable
storage buffers and storage images share eight UAV slots. Read-only buffers
do not count toward that limit.

Pass up to 16 [sampled textures](../../manual/compute-shaders.md#sample-2d-textures)
in `textures`, subject to device limits. Each GLSL texture needs a separate
sampler uniform. Bind the texture by name. Its `TextureRender` supplies the
sampler. You can combine sampled inputs with storage buffers, storage images
or both. A texture cannot appear in both `textures` and `images` in one dispatch.

Use a filtering or nonfiltering sampler for filterable float textures.
Unfilterable float textures require a nonfiltering sampler. Shadow lookups
require a depth texture with a comparison sampler. Signed and unsigned
integer textures are unsupported. Normalized formats such as RGBA8 return
floating-point samples.

## Binding types

| Type | Fields | Requirements |
| --- | --- | --- |
| `ComputeRender::Storage` | `std::string name`, `BufferRender* buffer` | GLSL block name and a live `BufferType::STORAGE_BUFFER`. Writable blocks require `BufferUsage::IMMUTABLE`. |
| `ComputeRender::Uniforms` | `std::string name`, `const void* data`, `unsigned int size` | GLSL block name, data laid out according to std140, and the block size in bytes rounded up to a multiple of 16. |
| `ComputeRender::Image` | `std::string name`, `TextureRender* texture` | GLSL uniform name and a live texture. Use `images` for storage images and `textures` for sampled inputs. Match the declared dimensions and storage format or sampler type. |

`IMMUTABLE` restricts CPU updates. A compute shader can write to the buffer.
A writable buffer may occupy only one binding per dispatch. Read-only blocks
can also use `DYNAMIC` or `STREAM` buffers.

## Storage image formats and sampling

Use these `TextureRender` methods on the render thread after graphics setup.

| C++ signature | Behaviour |
| --- | --- |
| `static bool supportsStorageImage(ColorFormat format, bool readWrite = false)` | Checks compute, sampling and image write support. Pass `true` to require image reads as well. |
| `bool createStorageImage(const std::string& label, int width, int height, ColorFormat format)` | Creates a single-mip 2D texture for compute writes and later sampling. |
| `bool createStorageImage3D(const std::string& label, int width, int height, int depth, ColorFormat format)` | Creates a single-mip volume for compute writes and later sampling. All three dimensions must fit the device's 3D texture limit. |
| `void destroyTexture()` | Releases the texture, its views and sampler. |

Use positive dimensions and destroy the previous texture before recreating it.
Bind a texture from `createStorageImage` to `image2D` and one from
`createStorageImage3D` to `image3D`, even when the volume has depth 1.
A mismatch makes `dispatch` return `false`. See the
[3D example](../../manual/compute-shaders.md#write-a-3d-storage-image).

| GLSL layout | C++ format | Sampling in a later graphics pass |
| --- | --- | --- |
| `rgba8` | `ColorFormat::RGBA` | Linear when supported, otherwise nearest |
| `rgba16f` | `ColorFormat::RGBA16F` | Linear when supported, otherwise nearest |
| `r32f` | `ColorFormat::R32F` | Always nearest |

Use `writeonly` for stores alone or omit the
access qualifier for reads and writes. OpenGL ES permits reads and writes
together only for `r32f` among these formats. Read-only images, arrays and
multisampled images are unsupported.

For portable graphics and compute shaders sampling `R32F`, use the following annotations
with your texture and sampler names. They work even when the device cannot
linearly filter 32-bit floats.

```glsl
#pragma image_sample_type u_heightTexture unfilterable_float
#pragma sampler_type u_heightSampler nonfiltering
```
