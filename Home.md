# Welcome to the M3G-Blender-Exporter wiki!

_Why preserving and rebuilding the M3G pipeline matters_

The .m3g format (JSR184) is the first standardized 3D runtime integrated directly into Java ME devices: defining a complete scene graph, animation model, lighting system, and binary asset layout intended to run under strict CPU, memory, and bandwidth constraints. While the JSR-184 format was later superseded by derived and containerized pipelines, the original M3G authoring toolchain has effectively disappeared, making it difficult to generate valid assets that behave correctly in real runtimes, emulators, and historical viewers. 
**Rebuilding a modern M3G exporter for Blender** restores access to this lost production layer, allowing developers and 3D technical artists to generate byte-correct assets, study how early mobile 3D engines handled transforms, materials, and animation under constrained hardware, and reuse those techniques for retro development, emulation, tooling research, and digital preservation. **This project exists to make the M3G format usable again as a practical runtime target.**

![M3G_Export_Preview2.png](https://github.com/3dcinetv/M3G-Blender-Exporter/blob/main/Screenshots/M3G_Export_Preview2.png)

# Known Issues & Limitations

This page documents known limitations, constraints, and non-goals of the M3G Blender Exporter.  
These limitations arise from a combination of **JSR-184 (M3G) specification constraints**, **2004–2005 mobile hardware capabilities**, and **intentional exporter design decisions**.

Items listed here are not considered bugs unless explicitly stated otherwise.

---

## Scope and Historical Context

M3G (JSR-184) targets early Java ME–era mobile devices (2003–2005), including feature phones with highly constrained CPUs, minimal RAM, and limited storage.

The exporter prioritizes **spec compliance and hardware realism** over modern rendering expectations.

If a feature did not exist, was impractical, or was inconsistently supported on real devices of the era, it is either unsupported or explicitly limited.

---

## Spec-Level (JSR-184) Limitations

These limitations are mandated by the M3G specification and cannot be worked around.

- **Fixed-function rendering pipeline**  
  No programmable shaders. No custom lighting models. No per-pixel operations.

- **Limited material model**  
  Materials support basic diffuse, ambient, emissive, and specular terms.  
  No physically based rendering. No energy conservation. No custom BRDFs.

- **Texture formats**  
  PNG and JPEG are the primary supported formats.  
  Alpha support is inconsistent across devices and often expensive.

- **Texture resolution constraints**  
  Typical devices support textures in the range of **32×32 to 128×128**.  
  Larger textures may fail silently, downscale, or cause runtime errors.

- **No render-to-texture**  
  Offscreen rendering, dynamic textures, and framebuffer effects are not supported.

- **Limited matrix precision**  
  Fixed-point or low-precision floating-point math is common.  
  Large worlds, extreme transforms, or deep hierarchies may accumulate error.

---

## 2004–2005 Mobile Hardware Constraints

These are not theoretical limits — they reflect real-world devices.

- **Very low polygon budgets**  
  Practical scene limits are often **hundreds to a few thousand triangles total**, not per mesh.

- **CPU-bound transformation**  
  Many devices perform vertex transforms on the CPU.  
  High vertex counts directly impact frame rate.

- **Minimal RAM**  
  Typical heap sizes range from **128 KB to 1–2 MB**.  
  Scene complexity must be aggressively constrained.

- **Limited texture memory**  
  Texture memory is often shared with system RAM.  
  Excessive or large textures quickly exhaust resources.

- **No guaranteed hardware Z-buffer**  
  Depth precision issues and overdraw are common.  
  Scene ordering may matter more than expected.

- **Slow I/O and loading**  
  Large `.m3g` files increase startup time significantly.  
  Streaming is limited or nonexistent.

---

## Geometry and Mesh Limitations

- **Simple meshes recommended**  
  Highly detailed meshes, dense topology, or sculpt-derived geometry are unsuitable.

- **No support for modern mesh features**  
  No tessellation, no subdivision surfaces, no geometry shaders.

- **Limited vertex attributes**  
  Only position, normal, color, and texture coordinates are supported.  
  Custom vertex attributes are not supported.

- **Vertex colors**  
  Supported, but often used as a substitute for textures.  
  Alpha via vertex color may be unreliable across devices.

---

## Texture and Material Limitations

- **Low-resolution textures expected**  
  Textures should be aggressively downscaled and atlased where possible.

- **Single-texture workflows preferred**  
  Multi-texturing support exists in the spec but is inconsistently implemented on devices.

- **Alpha blending is expensive**  
  Overuse of transparency significantly impacts performance.

- **No modern filtering guarantees**  
  Mipmapping, bilinear filtering, and anisotropy are device-dependent.

---

## Animation Constraints

- **Skeletal animation is limited**  
  Small bone counts are strongly recommended.

- **Keyframe animation preferred**  
  Complex interpolation increases CPU cost.

- **No runtime procedural animation**  
  All animation data must be pre-authored.

- **Precision loss over time**  
  Long or looping animations may exhibit drift on some devices.

---

## Exporter-Specific Limitations

These are current limitations of the exporter itself.

- **Modern Blender features are ignored**  
  Geometry nodes, modifiers requiring runtime evaluation, and non-applied modifiers are not supported.

- **Material conversion is lossy**  
  Complex Blender materials are reduced to the closest M3G-compatible representation.

- **No automatic optimization pass**  
  The exporter does not currently perform aggressive mesh decimation or texture resizing.

- **Validation is minimal**  
  Export success does not guarantee runtime success on all devices.

---

## Non-Goals

The following are explicitly out of scope for this project:

- Feature parity with modern engines
- Visual fidelity beyond historical hardware limits
- Automatic “modern-to-mobile” asset conversion
- Emulation of device-specific rendering quirks
- Support for post-2005 Java ME extensions unless explicitly documented

---

## Issue Tracking

Live bugs, regressions, and exporter defects are tracked via GitHub Issues.  
Architectural constraints, spec limitations, and historical hardware realities are documented here and are not tracked as bugs.
