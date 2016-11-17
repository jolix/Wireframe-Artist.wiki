[**Rendering Mode:**](https://docs.unity3d.com/Manual/StandardShaderMaterialParameterRenderingMode.html) This allows you to choose whether the object uses transparency, and if so, which type of blending mode to use. Cutout Two Sided is only supported for DirectX 11. (If you want a similar effect without DX11 choose Cutout and set Cull Mode to Off.)

**Alpha Cutoff:** Threshold for alpha cutoff when choosing a Cutout rendering mode.

## - Wireframe -

<a href="http://i.imgur.com/6jqLCIt.png" target="_blank"><img src="http://i.imgur.com/6jqLCIt.png" width=300/></a><a href="http://i.imgur.com/YstBlLb.png" target="_blank"><img src="http://i.imgur.com/YstBlLbh.png" width=400/></a>

Property | Description
:---|:---
Albedo | Wire texture and color.
UV Set | **UV0:** The wire texture will be drawn following the usual first UV channel. <br> **Barycentric:** The wire texture will be drawn with barycentric coordinates.
Opacity | Determines the opacity of the wireframe on top of the surface.
Transparency | Determines the transparency, regardless of the surface properties.
Emission | Light emission of the wireframe.
Metallic | Wire metallic property for Physically Based Rendering.
Smoothness | Wire smoothness property for Physically Based Rendering.
Lighting Mode | **Surface:** The wireframe is painted on the surface <br> **Overlay:** The wireframe lies stiff on top of the surface <br> **Unlit:** The wireframe is not affected by lights or shadows. (Best performance)
Thickness | The width of the wire.
Wire Style | **Default:** Straight rectangular wires. (Best performance) <br> **Smooth:** Smooth transitions at vertex points.
Smoothing | Determines how much to smooth out wires at vertex points.
Invert Wireframe | Wireframe gets surface properties and surface gets wireframe properties. (This will disable glow properties.)
Mask | Mask texture to hide or fade parts of the wireframe. White pixels are shown, black pixels are hidden.
Distance Scale | This determines how the distance field is calculated. Be sure the baking mode matches ([more info here](https://github.com/jolix/Wireframe-Artist/wiki/Getting-Started#wireframe-baker)). <br> **Default:** Normalized by dividing by the minimum distance. This solves the artefacts caused by pure barycentrics. <br> **Screen Space:** All wires have equal width in screen space. (Not supported with a smooth Wire Style) <br> **World Space:** All wires have equal width in world space. <br> **Barycentric:** Pure barycentric distance field. Choose this option when using an Angle Threshold baking mode.
Data Channel | Where is the wireframe data baked into? <br> **UV3:** The fourth UV channel of the mesh. <br> **Color:** The COLOR channel of the mesh.
Anti-aliasing | This will anti-alias the transition between wire and surface (not the wire texture itself). Set to 0 for best performance.

## - Surface -

![Imgur](http://i.imgur.com/sJNR6FIl.png)

This panel is based on Unity’s Standard Shader material. For more information, go to [this documentation page](https://docs.unity3d.com/Manual/StandardShaderMaterialParameters.html). Height Maps and Secondary Maps are not supported yet.

## - Glow -

Wireframe Artist allows you to add a glow or a barycentric gradient radiating from the edges. Note that the same effect can be achieved with greater control using a wireframe albedo texture with a height of 1 pixel and UV Set set to Barycentric.

![Imgur](http://i.imgur.com/sA1yASHl.png)

Property | Description
:---|:---
Enable | Enable or disable glow. (Disable for best performance)
Color | The color of the glow.
Emission | Light emitting with the color above.
Distance | The distance on the surface affected by the glow.
Power | The strength of the glow.

## - Fade -
These settings control the fading in/out of the wireframe when the camera gets close/far.

![Imgur](http://i.imgur.com/6c7wYwVl.png)

Property | Description
:---|:---
Enable | Enable or disable fading. (Disable for best performance)
Fade To | **Surface:** Fade to the surface when the camera is far away. <br> **Wire:** Fade to the wire material when the camera is far away.
Distance | Fading distance from the camera.
Transition Speed | Fading transition speed.

## - Preferences -

![Imgur](http://i.imgur.com/X4jhqdYl.png)

Property | Description
:---|:---
Use Slider Limits | Enable or disable property sliders where appropriate. This enables/disables the range limits for some float values.
Cull Mode | Backface culling mode.
ZWrite | Controls whether pixels from this material are written to the depth buffer. This option resets when changing the render mode.


