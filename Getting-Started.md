Create a new material and select a Wireframe Artist shader.

![create](http://i.imgur.com/dgcnNCT.png)

When shader model 4.0 (including DirectX 11) is not your target graphics API, wireframe data needs to be baked into the mesh (barycentric coordinates). If this mesh data is not available, this package provides a [wireframe baker editor extension](#wireframe-baker).

## DirectX 11 (Shader Model 4.0)
When shader model 4.0 is your target Graphics API, you can just apply a wireframe shader to any Mesh Renderer. 
This shader will ignore wireframe data baked into the mesh. 

* Not supported on DX9, DX11 9.x (WinPhone), OpenGL ES 2.0/3.0/3.1, Metal. <br>
* Supported on DX11+, OpenGL 3.2+, OpenGL ES 3.1+AEP, PS4/XB1 consoles. <br>

Note: To enable the **Angle Threshold** feature, use a Non-DX11 shader and bake the wireframe (see [Wireframe Baker](https://github.com/jolix/Wireframe-Artist/wiki/Wireframe-Baker)).


## Mobile
This shader is a limited diffuse shader using the built-in Lambert lighting model. The _Fade_ and _Anti-aliasing_ features are not supported to increase performance.
The mobile shader will compile to either [shader model 2.0](https://docs.unity3d.com/Manual/SL-ShaderCompileTargets.html) or 3.0 depending on your target.
Note that the _Glow_ feature is disabled with shader model 2.0.

## Unlit
The Unlit shader, as the name suggests, is not affected by lights at all. PBR properties like smoothness, emission and metallic are disabled.

## VR
All Wireframe Artist shaders support VR, because they are based on Unity's built-in shaders. 
When performance is important, it is recommended to disable the _Glow_, _Fade_ and _Anti-aliasing_ features (disable AA by setting it to 0). The _Mobile_ and the _Unlit_ wireframe shaders have the best performance.

## Projector
Add a [projector](https://docs.unity3d.com/Manual/class-Projector.html) to your scene. Create a projector material and apply it to the projector. Note that every object projected upon needs a baked wireframe (except for DirectX 11). The Mask property defines the projector cookie.

![Imgur](http://i.imgur.com/dGxJvNa.png)

![Imgur](http://i.imgur.com/436wZpS.png)

# Wireframe Baker

[**Baking Tutorial Video**]( https://www.youtube.com/watch?v=47zsxo5c33w) (baking not required for DX11, except _Angle Threshold_ mode)

Open the Wireframe Baker Window by selecting Tools > Wireframe Artist Baker or by pressing Ctrl+W on Windows or cmd+W on OS X.

![Imgur](http://i.imgur.com/ZC6QyNG.png)

Select the objects in the Project or the Hierarchy Window that need to be baked. Select folders or parent objects to batch the bake process.<br>
_<sub>Note: For models in the Project Window without normals: Unity will recalculate the mesh and erase the wireframe data when renaming, so make sure the normals are imported and not calculated. Another option is to instantiate the model into the scene and select the model from the Hierarchy Widow.</sub>_

![Imgur](http://i.imgur.com/KTAg2vz.png)

Choose your preferred settings and press the Bake button. The output assets will be placed in the folder Baked Assets.

![Imgur](http://i.imgur.com/exLYY3S.png)

Be sure to match the Distance Scale and the Data Channel for the material. If the baking mode is Angle Threshold, choose Barycentric as Distance Scale on the corresponding material.

![Imgur](http://i.imgur.com/48eaPOJ.png)

## Baking at Run-time

It is also possible to bake meshes at run-time. This is especially useful for procedural generation. 
 
#### WireframeBaker.Convert

public static Mesh **Convert**(Mesh **mesh**, BakingMode **bakingMode**, Channel **channel**, float **thresholdAngle**=0, float **sceneScale**=1, float **importScale**=1)

Parameter | Description
:--- | :---
mesh | The mesh to bake a wireframe into.
bakingmode | This determines how the distance field is calculated. <br> **Default:** Normalized by dividing by the minimum distance. This solves the artefacts caused by pure barycentrics. <br> **Screen Space:** All wires have equal width in screen space. (Not supported with a smooth Wire Style) <br> **World Space:** All wires have equal width in world space. <br> **Barycentric:** Pure barycentric distance field. Choose this option when using an “Angle Threshold” baking mode. <br> **Angle Threshold:** This mode disables wires where the edges are not sharp enough. This sharpness is determined by the angle threshold.
channel | Where should the wireframe data be baked into? <br> **UV3:** The fourth UV channel of the mesh. <br> **Color:** The COLOR channel of the mesh.
thresholdAngle | (Degrees) Displays the wireframe only for edges sharper than the threshold angle.
sceneScale | How much are the models scaled in the scene?
importScale | How much are the models scaled compared to what is in the source files?

Example:

    using WireframeArtist
    ...
    mesh = WireframeBaker.Convert(mesh, BakingMode.AngleThreshold, Channel.UV3, thresholdAngle:20);