---
description: ComputeRender C++ API for loading and dispatching standalone compute shaders.
---

# ComputeRender

**C++ only.** Include `Doriax.h` and use `doriax::ComputeRender`. The object
owns a compute pipeline and its shader. It cannot be copied. The caller owns
the storage buffers. See [Compute Shaders](../../manual/compute-shaders.md)
for a complete GLSL and C++ example.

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
              const std::vector<Uniforms>& uniforms = {});
```

Call on the render thread between graphics passes. Each axis specifies a
workgroup count from 1 to 65535. The shader declares the threads per group.
Pass `{}` for a program without storage buffers. A successful call submits
the work and returns `true`. It does not wait for GPU completion.

The call returns `false` if the pipeline is unavailable, a count is out of
range, or the supplied blocks fail validation. Supply each declared block
once, in any order. The compiler supports up to eight storage buffers and
eight uniform blocks, subject to device limits. Textures, samplers and storage
images are currently unsupported.

## Binding types

| Type | Fields | Requirements |
| --- | --- | --- |
| `ComputeRender::Storage` | `std::string name`, `BufferRender* buffer` | GLSL block name and a live `BufferType::STORAGE_BUFFER`. Writable blocks require `BufferUsage::IMMUTABLE`. |
| `ComputeRender::Uniforms` | `std::string name`, `const void* data`, `unsigned int size` | GLSL block name, data laid out according to std140, and the block size in bytes rounded up to a multiple of 16. |

`IMMUTABLE` restricts CPU updates. A compute shader can write to the buffer.
A writable buffer may occupy only one binding per dispatch. Read-only blocks
can also use `DYNAMIC` or `STREAM` buffers.
