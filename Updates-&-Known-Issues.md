Feel free to contact me (jolixmail@gmail.com) for any questions or issues you may have.

Current version: 1.00<br>
Upcoming version: 1.01

# Version 1.01

### New features

* Baking at runtime
* Unity 5.5 support

### Fixed Issues

* Glow emission is now fading out. <br> _v1.00 workaround_: Replace `glowCol *= fade;` with `blend *= fade;` in `WireframeArtist/Assets/Shaders/WFACG.cginc`

* Baked source models (.obj, .fbx, etc..) no longer delete baked-in data upon renaming, changing import settings or project building. <br> _v1.00 workaround_: instantiate the model into the scene and bake the scene GameObject instead.

* Transparency properly premultiplies alpha in Transparent rendering mode.

* Baking scene objects with too many vertices no longer causes the original mesh to be unassigned to the game object.




# Version 1.00

This is the release version.