## About

**Toggle key:** `Alt + Numpad 5`, editable under `KeyHideFoliage` in `RCEFShaders.ini`

This feature prevents the foliage in the game from rendering. Especially useful when climbing mountains in Wuling as they can get quite dense with bushes and trees.

**NOTE:** Since there are many foliage hashes, not all foliage may be covered. If there are any missing, create an [issue report](https://github.com/RedCraft86/RCEFShaders/issues) and include the location + camera facing direction (image will also help) so I can go over and fix the issue.

**Known Issue:** Due to what is assumed to be Level-of-Detail (LoD) transitions, the foliage may flicker in and out as you get closer or further away from them. There is an experimental hash located in `RCEFShaders/Modules/HideFoliage.ini` but it seems to cause severe issues related to the motion vectors on the screen. Someone smarter should probably try to handle this instead.

## Before

![](https://raw.githubusercontent.com/RedCraft86/RCEFShaders/v1.5/Previews/Foliage_Pre.png)

## After

![](https://raw.githubusercontent.com/RedCraft86/RCEFShaders/v1.5/Previews/Foliage_Post.png)
