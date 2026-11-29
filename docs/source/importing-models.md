# Importing models

**OBJ / MTL** — Click **Import model…** and choose an OBJ. Keep referenced `.mtl` files and textures next to it, or use **Link MTL…** to attach a material library afterwards. Colour textures (PNG, JPEG, TIFF) are embedded in the project; images larger than 2048 px are downsampled. OBJ imports are limited to 100,000 triangles.

**GLB** — Click **Import model…** and choose a `.glb`. Materials, embedded base-colour textures, node transforms, skinning and morph targets are supported (up to 1,000,000 triangles, 192 MiB). Animated files play in a loop; use **Object > GLB ANIMATION** to pick the clip, playback mode (Loop, Once, Ping-Pong, Hold Pose), speed and offset.

Geometry and textures are embedded in the project when you apply, so you can move or delete the source files afterwards.
