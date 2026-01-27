This section covers issues I found during the development, I/O of this addon. There are other important technical questions and considerations at the end pages of this [Sony Ericsson Developer's Guide](https://www.scribd.com/document/90014667/DW-85609-dg-java-3d-r39a)

### SCENE
Transforms should be nested in their own groups, this way you can control objects "at world transformations" and "local transformations" individually.  

If your scene appears black, you need to code in (or activate) a camera, light and a material. Old exporters preferred "blinn" as it included the minimum parameters: diffuse, shine (metalness/glossiness), normal, specular.  

### FOG
Fog has an ID object=7, the property must be applied to the material via the .m3g writer. Using near/far planes from the camera, the information is passed to the viewer (HiCorp / Wizz Works) to overlay a transparency attribute to the material. The user guide recommends using semitransparent alpha textured PLANES at 0% - 50% and 100% to directly simulate the effect in the DCC viewport (but avoid exporting, since semi-transparent planes eat up graphic resources).