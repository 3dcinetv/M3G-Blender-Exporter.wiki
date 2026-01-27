## Development Notes and Known Issues

This section documents issues, observations, and debugging data encountered during the development and I/O stages of this add-on.

Additional technical considerations related to Java ME 3D rendering and device behavior are documented in the *Sony Ericsson Developer’s Guide – Java 3D*:
[Sony Ericsson Developer's Guide](https://www.scribd.com/document/90014667/DW-85609-dg-java-3d-r39a)

---

## DEBUG (Blender Console) Data

### BYTE — Binary / File-Level

- Section building (header, content, external references)
- Object ID assignment
- File size calculation
- Checksum / Adler32
- M3G version detection (1.0 vs 1.1)

---

### WORLD — Scene Container

- World object creation
- Background color (sRGB → linear conversion)
- Active camera reference
- Scene hierarchy (parent / child relationships)
- Group and Transform node construction

---

### CAMERA — Camera Properties  
*(Separated from WORLD)*

- Projection type (Perspective / Parallel)
- Field of View (FOV)
- Near clip plane  
  *(critical for Z-buffer accuracy)*
- Far clip plane  
  *(critical for Z-buffer accuracy)*
- Near / Far ratio  
  *(NearClip / FarClip — affects Z-buffer precision)*
- Aspect ratio
- Active camera status

---

### LIGHT — Lighting

- Light type (Ambient / Directional / Omni / Spot)
- Color (sRGB → linear conversion)
- Intensity  
  *(Blender watts → M3G multiplier conversion)*
- Attenuation model  
  *(constant / linear / quadratic)*
- Spot angle and exponent (spot lights only)
- Position / Transform

---

### MESH — Geometry & Appearance

#### Geometry
- Vertex counts:
  - Positions
  - Normals
  - UVs
  - Vertex colors
- Triangle strip count

#### Material Properties
- Diffuse color
- Ambient color
- Emissive color
- Specular color
- Shininess
- `vertexColorTrackingEnabled` status

#### Texture Properties
- Image dimensions  
  *(power-of-two validation)*
- Blending mode  
  *(MODULATE / REPLACE / etc.)*
- Wrapping mode

#### Combined State
- Vertex color + texture interaction  
  *(which combination is active)*

---

### FOG — Fog / Atmosphere

- Fog mode  
  *(LINEAR vs EXPONENTIAL)*
- Near distance  
  *(where fog begins)*
- Far distance  
  *(where fog reaches full opacity)*
- Density  
  *(exponential mode only)*
- Fog color
- Depth test enabled  
  *(from CompositingMode)*
- Depth write enabled  
  *(from CompositingMode)*
- Appearance bindings  
  *(critical: fog only applies if explicitly linked to an Appearance)*

---

# **TROUBLESHOOTING**

### Scene Setup

- Transforms should be nested within dedicated Group nodes.  
  This allows independent control of **world-space transformations** and **local object transformations**.

- If a scene renders completely black, ensure the following are present and active:
  - An **active Camera**, at least 1 Light, and a Material assigned to a mesh.

  Legacy exporters often defaulted to *Blinn* shading models because they provided the minimum required parameters:
  - Diffuse
  - Specular
  - Shininess
  - Normal

---

### Fog Behavior

- Fog is serialized as an object with a fixed ID (`object = 7`).
- The fog object must be explicitly applied to a Material via the `.m3g` writer.
- Near and far plane values are derived from the Camera and passed to the viewer
  (e.g. HiCorp, Wizz Works), which applies transparency at render time.

- The user guide recommends simulating fog in the DCC viewport using semi-transparent
  alpha planes at:0%, 50%, and 100% (near, intersecting, far planes, but do not export these planes; semi-transparent geometry significantly increases rendering cost on target devices).
