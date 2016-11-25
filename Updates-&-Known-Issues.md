Should you encounter an issue, feel free to contact me (jolixmail@gmail.com).

## Fixed In Upcoming Update

* Glow emission not fading out: replace `glowCol *= fade;` with `blend *= fade;` in `WireframeArtist/Assets/Shaders/WFACG.cginc`
* Baked source models (.obj, .fbx, etc..) deleting baked-in data upon renaming, changing import settings or project building: instantiate the model into the scene and bake the scene GameObject instead.