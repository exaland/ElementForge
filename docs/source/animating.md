# Animating

## Effect Controls

Object transforms, camera, light and material parameters are ordinary After Effects parameters — keyframe them or drive them with expressions. Extra objects have their own **Object N - Animation** groups (Position, Rotation, Uniform Scale), added to the pose set in Scene Setup.

## 3D controller

Click **Create 3D Controller** (or **Apply & Animate** in Scene Setup) to create an **ElementForge 3D** null. Animate its Position, Rotation and Scale with standard AE keyframes (press **P**, **R**, **S**). Presets such as a 360° turn are available in **AFTER EFFECTS ANIMATION**. If the controller cannot be created automatically, run **File > Scripts > Run Script File…** with `ElementForge_Create_Controller.jsx` from the plug-in's `Contents/Resources` folder.
