Create a new material and select a Wireframe Artist shader.

![create](http://i.imgur.com/dgcnNCT.png)

When DirectX 11 is not your target graphics API, wireframe data needs to be baked into the mesh (barycentric coordinates). If this mesh data is not available, this package provides a [wireframe baker editor extension](#wireframe-baker).

## DirectX 11
When DirectX 11 is your target Graphics API, you can just apply a wireframe shader to any Mesh Renderer. There is no need to bake wireframe data into the mesh, except for the Angle Threshold mode (see [Wireframe Baker Window](https://github.com/jolix/Wireframe-Artist/wiki/Wireframe-Baker-Window)).

## Mobile
The _Mobile_ shader will compile to either Shader Model 2.0 or 3.0 depending on your target.
Note that the _Glow_ feature is disabled with Shader Model 2.0.

## Wireframe Baker
Open the Wireframe Baker Window by selecting Tools > Wireframe Artist Baker or by pressing Ctrl+W on Windows or cmd+W on OS X.

![Imgur](http://i.imgur.com/ZC6QyNG.png)

Select the objects in the Project or the Hierarchy Window that need to be baked.

![Imgur](http://i.imgur.com/KTAg2vz.png)

Choose your preferred settings and press the Bake button. The output assets will be placed in the folder Baked Assets.

![Imgur](http://i.imgur.com/exLYY3S.png)

Be sure to match the Distance Scale and the Data Channel for the material. If the baking mode is Angle Threshold, choose Barycentric as Distance Scale on the corresponding material.

![Imgur](http://i.imgur.com/48eaPOJ.png)

## Projector
Add a [projector](https://docs.unity3d.com/Manual/class-Projector.html) to your scene. Create a projector material and apply it to the projector. Note that every object projected upon needs a baked wireframe (except for DirectX 11). The Mask property defines the projector cookie.

![Imgur](http://i.imgur.com/dGxJvNa.png)

![Imgur](http://i.imgur.com/436wZpS.png)