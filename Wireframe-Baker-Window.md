![Imgur](http://i.imgur.com/HbdEjQPl.png) ![Imgur](http://i.imgur.com/fANW3c4l.png)


Property | Description
:--- | :---
Data Channel | Where should the wireframe data be baked into? <br> **UV3:** The fourth UV channel of the mesh. <br> **Color:** The COLOR channel of the mesh.
Distance Scale | This determines how the distance field is calculated. <br> **Default:** Normalized by dividing by the minimum distance. This solves the artefacts caused by pure barycentrics. <br> **Screen Space:** All wires have equal width in screen space. (Not supported with a smooth Wire Style) <br> **World Space:** All wires have equal width in world space. <br> **Barycentric:** Pure barycentric distance field. Choose this option when using an “Angle Threshold” baking mode. <br> **Angle Threshold:** This mode disables wires where the edges are not sharp enough. This sharpness is determined by the angle threshold.
Scene Scale | How much are the models scaled in the scene?
Import Scale | How much are the models scaled compared to what is in the source files?
Threshold Angle | (Degrees) Displays the wireframe only for edges sharper than the threshold angle.
Apply Material | Clone all source materials and replace with wireframe materials.
