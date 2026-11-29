# Troubleshooting

| Problem | Solution |
| --- | --- |
| Effect missing | Check the plug-in is in the After Effects `Plug-ins` folder, and restart After Effects. |
| "License required" on render | Activate ElementForge using a [Gumroad key or an offline license file](licensing.md). |
| Black or empty output | The composition must be 8 or 16 bpc. Make sure the scene has an object. |
| Imported OBJ is grey | Put the `.mtl` and textures beside the `.obj`, or use **Link MTL…**. |
| HDRI rejected | Panoramas must be equirectangular (2:1). |
| Controller not created | Select the layer with the effect first, then use the [controller script](animating.md#3d-controller) if needed. |
