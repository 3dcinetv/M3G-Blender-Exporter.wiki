### Minimal Shipping
M3G Format requires a byte-compliant header. The file must contain a camera, a light, and an ambient color. All of these elements are contained in a "world" node. This is the minimum required hierarchy. The Blender .m3g exporter does this for you, although you cannot access the "world" node. It's intrinsic to the data structure. Blender can access the camera and light through the Outliner. The Ambient light can be accessed as the "world" color in the World property tab.
* Your LIGHT should be visible in the scene (outliner / visibility on)
* Your CAMERA should be visible in the scene (outliner / visibility on)
* Your World color should be other than black to see the environment / contrast with your object correctly (try blue first).


### M3G Viewers
Your 3D scene only renders THROUGH the camera in the WizzWorks M3G viewer.  
HiCorp M3G viewer doesn't require the camera to represent the scene.

### JSR184 revision
M3G Format issues and defined limits (2004-2005) version 1.0 - 1.1


### Building for Legacy Hardware or Emulation devices
As of 2026, you can use **virtual emulation** without hardware constraints from 2004. The 64k triangles at one single time on screen is the only restriction, this is due to the math used to process the API drawcalls. Other than that:
* No limit for world size (below the tri count)
* No limit for mp3 audio (no more choking between graphic and audio sharing processing calls)
* No limit for multi-loading instances / packages. (Camera culling is strongly advised)
* No limit for screen size (total tri count on screen below 64k)
* No limit for texture resolution (keep textures below 1000x1000 pixels for full levels)

We'll update the .m3g exporter to flag an .m3g between LEGACY / EMULATION behavior.


### Animation
This exporter supports the Blender metarig as default bone rig hierarchy and its naming convention. However, because of the .m3g limitations, DO NOT KEY BONE SCALING. You can only key bone animation for rotation and location per JSR184 requirement.