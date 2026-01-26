# M3G Format Technical Description

This document describes the **Mobile 3D Graphics (M3G) file format** used by the Java Mobile 3D Graphics API (JSR-184). The `.m3g` format is a binary serialization of scene data and runtime objects intended for efficient execution on constrained Java ME devices. Unlike text formats, it encodes structure, resources, and references directly in a compact form.

---

## Purpose

The M3G format was designed to allow 3D scene graphs, geometry, animations, and associated resources to be **transmitted, stored, and loaded with minimal runtime cost**. It was standardized so that content could be authored once and run consistently across devices with:
- limited heap memory
- CPU-bound rendering pipelines
- low bandwidth wireless delivery
- unpredictable garbage collection costs

These constraints shaped the format definition and its structural layout.

---

## High-Level Structure

An `.m3g` file consists of a sequence of **typed records** representing objects and their fields. The primary components include:

### Header
- Version and format identifier
- Endianness marker
- Object count

### Object Block
Each object block includes:
- Object type identifier
- Instance ID
- Property fields (typed)
- Inter-object references

Objects types include, but are not limited to:
- Scene graph nodes (World, Group, Node)
- Geometry containers (Mesh, VertexArray, IndexBuffer)
- Materials and textures
- Cameras and lights
- Animation controllers

References between objects are by **stable object IDs**, not by external paths. This enables internal reuse and avoids redundant data transmission.

---

## Geometry Representation

Geometry in M3G is decomposed into:
- **Vertex attributes** (position, normal, texture coordinates, optional color)
- **Index lists** defining primitive topology

Vertex arrays use fixed-point or low-precision floating representation to reduce size and avoid platform incompatibilities. Indexed geometry is used to maximize reuse of vertices and minimize storage.

Animations are stored separately and reference node transforms by object ID. Keyframe streams are quantized for size and performance.

---

## Resource Sharing

Resources such as meshes, materials, textures, and animation data may be **shared across multiple nodes** via references. This reduces file size and runtime memory usage.

Textures embedded in M3G are typically encoded in supported formats (e.g., PNG) and referenced by associated material objects.

---

## Load Time Semantics

When an `.m3g` file is loaded:
1. The format parser reads the binary stream and builds a lookup of all object records.
2. Objects are instantiated in memory according to the type and fields encoded.
3. Inter-object references are resolved using object IDs.
4. If any mandatory field or reference cannot be resolved, the loader throws an error.

There is **no execution of code during load time**. The parser constructs a static object graph that is ready for rendering or traversal.

---

## Runtime Behavior

Once loaded, the runtime graph representation can be queried and rendered directly by the Java ME 3D engine.

Important behaviors include:
- Pre-computed scene relationships (parent/child transforms)
- Material and texture state is known before first draw call
- Animation controllers interpolate keyframes without allocation
- No further parsing or reconstruction is needed during runtime

These behaviors minimize runtime allocation and reduce instability on devices with limited GC performance.

---

## Metadata Embedding

M3G supports **custom metadata fields** on objects or world nodes. This allows authors to store:
- string tags
- numeric parameters
- configuration flags

These metadata entries can be read by a runtime application (e.g., Java ME game logic) without the need for external configuration files, simplifying asset pipelines.

---

## Known Constraints

- Vertex attribute precision is limited by fixed-point or low floating precision due to hardware constraints.
- No programmable shader support; rendering is fixed-function.
- Textures are limited to formats and resolutions supported by target devices.

These constraints are part of the original design and reflect the target environment of early mobile 3D hardware.

---

## Summary

M3G is a **binary, scene graph-centric format** that encodes 3D content in a way that minimizes runtime cost and maximizes device consistency. It achieves this by:
- strictly typed binary records
- internal ID-based object referencing
- static scene layout
- embedded resource sharing
- avoidance of runtime allocation

This makes `.m3g` suitable for constrained environments where predictable loading and execution behavior is essential.
