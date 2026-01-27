# SCENE
Transforms should be nested in their own groups, this way you can control objects "at world transformations" and "local transformations" individually
If your scene appears black, you need to code in (or activate) a camera, light and a material. Old exporters preferred "blinn" as it included the minimum parameters: diffuse, shine (metalness/glossiness), normal, specular.