![Imgur](http://i.imgur.com/HbdEjQPl.png) ![Imgur](http://i.imgur.com/fANW3c4l.png)


Property | Description
:--- | :---
Data Channel | Where should the wireframe data be baked into? <br> **UV3:** The fourth UV channel of the mesh. <br> **Color:** The COLOR channel of the mesh.
Distance Scale | This determines how the distance field is calculated. <br> **Default:** Normalized by dividing by the minimum distance. This solves the artefacts caused by pure barycentrics. <br> **Screen Space:** All wires have equal width in screen space. (Not supported with a smooth Wire Style) <br> **World Space:** All wires have equal width in world space. <br> **Barycentric:** Pure barycentric distance field. Choose this option when using an “Angle Threshold” baking mode. <br> **Angle Threshold:** This mode disables wires where the edges are not sharp enough. This sharpness is determined by the angle threshold.
Scene Scale | How much are the models scaled in the scene?
Import Scale | How much are the models scaled compared to what is in the source files?
Threshold Angle | (Degrees) Displays the wireframe only for edges sharper than the threshold angle.
Apply Material | Clone all source materials and replace with wireframe materials.

# Guide
Open the Wireframe Baker Window by selecting Tools > Wireframe Artist Baker or by pressing Ctrl+W on Windows or cmd+W on OS X.

![Imgur](http://i.imgur.com/ZC6QyNG.png)

Select the objects in the Project or the Hierarchy Window that need to be baked. Select folders or parent objects to batch the bake process.<br>
_<sub>Note: For models in the Project Window without normals: Unity will recalculate the mesh and erase the wireframe data when renaming, so make sure the normals are imported and not calculated. Another option is to instantiate the model into the scene and select the model from the Hierarchy Widow.</sub>_

![Imgur](http://i.imgur.com/KTAg2vz.png)

Choose your preferred settings and press the Bake button. The output assets will be placed in the folder Baked Assets.

![Imgur](http://i.imgur.com/exLYY3S.png)

Be sure to match the Distance Scale and the Data Channel for the material. If the baking mode is Angle Threshold, choose Barycentric as Distance Scale on the corresponding material.

![Imgur](http://i.imgur.com/48eaPOJ.png)