The **Misc** section contains independent **Hide-UI** and **Coordinates** toggles.

## Hide Game UI - `Hide-UI`

Skips supported game-UI shaders to clear the view for screenshots without needing photo-mode. It hides drawing rather than disabling the underlying interface, so hidden controls may still respond to input. Coverage depends on which UI shaders are used.

The RCEFShaders menu is drawn separately; use **Alt + End** to close it when taking a screenshot.

| Off | On |
| --- | --- |
| ![Game interface visible](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_HideUI_Off.png?raw=true) | ![Supported game interface elements hidden](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_HideUI_On.png?raw=true) |

## Coordinate Display - `Coordinates`

Displays an X, Y, Z readout over the game screen. Its position is saved, and it can be moved by clicking and dragging the small central handle shown below.

| Preview |
| --- |
| ![Coordinate readout over the game screen](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_ShowCoords_Full.png?raw=true) |
| Drag Control |
| ![Highlighted central drag area for moving the coordinate readout](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_ShowCoords_Control.png?raw=true) |

The current readout comes from a **lighting-volume anchor** in the game's rendering data. Its accuracy as the character's position is verified as of the 1.6.x update.
