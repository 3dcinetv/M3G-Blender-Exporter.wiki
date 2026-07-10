### Image Textures
Images can only be square root of 2. Testing a non-squared proportion .png 24 bit image in a w550i sometimes freezes the device. This is because the Hardware expects M3G v1.0 compliant 8 bit PNG squared root of 2 squared image.

PNG 24 bit images work when exported using the v.1.1 format from the M3G exporter.

Blender has Repeat/Extend/Clip/Mirror as tileable options in the image node to repeat texture modes. M3G exporter can read and identify "REPEAT" as "tileable", and everything else as "Clamp". These are the only two modes available. JSR-184 has no mirrored-wrap mode at all.


### Alpha in M3G
Blender 3.6 has compatible "Alpha blending modes" with M3G.
m3g_blending custom property is now actually consumed. The JSR184 refers to it as "CompositingMode".

To access these Alpha properties, you need to write a custom property in Blender, and have Java read it after exporting the .M3G.
CompositingMode blending — and the ONLY route to ALPHA_ADD and
MODULATE/MODULATE_X2, which no Blender blend method maps to. Companion keys
(all three added to the userData blocklist):

m3g_blending — "REPLACE" | "ALPHA" | "ALPHA_ADD" | "MODULATE" |
"MODULATE_X2" (case-insensitive), or raw JSR-184 int 64–68
m3g_alpha_threshold — float 0.0–1.0 → CompositingMode.alphaThreshold
m3g_depth_write — 0/1 → depth-write enable
Lookup order: mesh path reads the material; Sprite3D path reads the object
first, then the material. Non-REPLACE overrides default depth-write OFF
(Z-fighting guard) unless m3g_depth_write says otherwise. Transparent
layer auto-promotion (ALPHA→1, ALPHA_ADD→2) applies to overrides too.
Invalid values print a console warning and fall back to the auto-mapping.