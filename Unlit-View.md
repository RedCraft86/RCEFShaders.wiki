## About

**Toggle key:** `Alt + Numpad 4`, editable under `KeyUnlitView` in `RCEFShaders.ini`

This feature changes the shading on the entire game (except the skybox, fog cards, and characters) to ditch lighting and fog effects. The entire game will directly present the BaseColor/Diffuse of objects without any changes presented by lighting, shading, or height fog. This is especially useful when navigating or overlooking areas that are full of fog or shadows.

**NOTE:** Due to the way shaders are done in this game, some areas of the map may not have the unlit effect. If you encounter such areas, you can write an [issue report](https://github.com/RedCraft86/RCEFShaders/issues) and include the location + camera facing direction (image will also help) so I can go over and fix the issue.

## Before

![](https://raw.githubusercontent.com/RedCraft86/RCEFShaders/v1.5/Previews/Unlit_Pre.png)

## After

![](https://raw.githubusercontent.com/RedCraft86/RCEFShaders/v1.5/Previews/Unlit_Post.png)
