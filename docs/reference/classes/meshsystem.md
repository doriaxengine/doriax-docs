---
description: MeshSystem API reference (C++ and Lua).
---

# MeshSystem

**Inherits:** [SubSystem](subsystem.md)

Creates meshes, loads models, builds sprites and tilemaps.

## Methods

| Name | Languages |
| --- | --- |
| `createPlane` | C++ \| Lua |
| `createWall` | C++ \| Lua |
| `createBox` | C++ \| Lua |
| `createSphere` | C++ \| Lua |
| `createCylinder` | C++ \| Lua |
| `createCapsule` | C++ \| Lua |
| `createTorus` | C++ \| Lua |
| `createSprite` | C++ |
| `setSpriteFrameRect` | C++ |
| `canMergeStaticModel` | C++ |
| `canEditModelHierarchy` | C++ |
| `canEditModelPart` | C++ |
| `hasCustomMeshParenting` | C++ |
| `getModelNodeDefaultParents` | C++ |
| `loadGLTF` | C++ \| Lua |
| `loadOBJ` | C++ \| Lua |
| `createInstancedMesh` | C++ \| Lua |
| `removeInstancedMesh` | C++ \| Lua |
| `hasInstancedMesh` | C++ \| Lua |
| `hasPendingAsyncModelLoads` | C++ \| Lua |
| `isAsyncModelLoadPending` | C++ \| Lua |
| `cancelAsyncModelLoad` | C++ \| Lua |
| `cancelAsyncModelLoads` | C++ \| Lua |
| `cancelAllAsyncModelLoads` | C++ |

## Sprite geometry

`bool createSprite(SpriteComponent& sprite, MeshComponent& mesh, CameraComponent& camera)`
builds a sprite quad in the supplied mesh using the camera type to position it.
If the texture dimensions are still loading, the method returns `false` and leaves
the existing vertex buffer intact. Retry after the texture loads. The editor uses
this C++ method to determine [shader variants](../../manual/shader-variants.md)
before the sprite has been drawn.

## Sprite frame rectangles

`static void setSpriteFrameRect(MeshComponent& mesh, SpriteComponent& sprite, Rect frameRect)`
applies a frame rectangle to the sprite's first submesh. Both components must belong
to the same sprite. This C++ helper is shared by `Sprite::setFrame()` and sprite
animation updates; gameplay code normally uses [Sprite.setFrame](sprite.md#setframe).

Rectangles with all four values in `[0, 1]` are treated as UVs. Other rectangles
are converted from pixels using the texture dimensions. If dimensions are not yet
available, the helper stores one pending rectangle on the sprite for mesh updates
to retry. Subsequent calls replace that request; requests are not queued. Frame
selection also works before the sprite geometry has been built. Applying a rectangle
sets the sprite's `needUpdateBatch`, so a sprite drawn from a kept copy shows the new frame.

## Static model hierarchy

`bool canMergeStaticModel(const ModelComponent& model, std::string* reason = nullptr) const` reports whether a loaded GLTF can flatten its mesh nodes into the root entity (`ModelComponent::mergeStaticMeshes`). Returns `false` with an optional reason for skinned, animated, morph-target, or single-node models, and when the flatten would exceed the root submesh limit. Animated models and models with more than one skin import a full node tree rather than mesh children only — see [3D Graphics — GLTF node hierarchy](../../manual/3d-graphics.md#gltf-node-hierarchy) and [Merging static model meshes](../../manual/3d-graphics.md#merging-static-model-meshes).

`bool canEditModelHierarchy(const ModelComponent& model, std::string* reason = nullptr) const` reports whether the model's child mesh entities may be reparented at all. Returns `false` with an optional reason while the model is still loading and when it has no separate mesh parts (a single mesh or a merged model).

`bool canEditModelPart(const ModelComponent& model, Entity part, std::string* reason = nullptr) const` reports whether one part — or a plain entity grouping parts — may leave the place the file gave it. Returns `false` with the reason for joints, parts with joints below them, parts with their own translation, rotation, or scale keyframes, and rigid (unskinned) parts whose glTF ancestry contains an animated node. Skinned parts always pass, since their placement comes from the joints. The editor uses both methods to decide which parts can be [rearranged in the Structure panel](../../editor/structure.md#organizing-the-parts-of-a-model).

`std::map<int, Entity> getModelNodeDefaultParents(Entity modelEntity, const ModelComponent& model) const` maps each glTF node index to the entity the file parents that node under: its parent node's entity on the full node-tree path, or the model entity itself on the child-mesh path. `bool hasCustomMeshParenting(Entity modelEntity, const ModelComponent& model) const` is `true` when any mesh part sits under a different parent than that.

## Asynchronous model-load control

These methods inspect or stop model loads started by the asynchronous resource
pipeline. All but `cancelAllAsyncModelLoads` are also bound to Lua:

| Method | Scope |
| --- | --- |
| `bool hasPendingAsyncModelLoads() const` | Reports whether this system's scene has pending model work |
| `bool isAsyncModelLoadPending(Entity entity, const std::string& filename) const` | Reports whether the named model is pending for this system's scene |
| `void cancelAsyncModelLoad(Entity entity, const std::string& filename)` | Stops the named pending load from being applied |
| `void cancelAsyncModelLoads()` | Stops all pending model loads for this system's scene |
| `static void cancelAllAsyncModelLoads()` | Stops pending model loads across all scenes |

Cancellation does not wait: a model still queued never starts, and one a worker is
already decoding finishes in the background with its result thrown away. Its resource build
is marked as failed at once. `cancelAllAsyncModelLoads` still waits for the decodes in
progress, those cancelled before included, as project and engine teardown need.
