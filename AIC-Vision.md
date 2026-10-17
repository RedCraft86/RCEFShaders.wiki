The **AIC Vision** section makes the game's AIC region and tile visuals easier to inspect. **Full-Regions** and **Solid-Tiles** are independent toggles and can be used together.

These options change rendering only. They do not enlarge the actual buildable area or make an invalid tile valid.

## Full Regions - `Full-Regions`

Replaces the supported AIC region shader with a cyan fill and animated diagonal stripes. This makes the region surfaces easier to follow while examining its extent.

The override still follows the game's visibility and opacity controls. It does not reveal region geometry that the game never draws.

| Off | On |
| --- | --- |
| ![Default AIC region rendering](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_AICFullRegion_Off.png?raw=true) | ![AIC region surfaces with cyan fill and diagonal stripes](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_AICFullRegion_On.png?raw=true) |

## Solid Tiles - `Solid-Tiles`

Replaces the supported AIC tile effect with solid-looking slices. The default colors are purple for invalid tiles and yellow for valid tiles, based on the game's tile color information.

This feature was created to make invisible pieces of terrain that still has AIC tiles easier to see and navigate. Previews show one such example.

| Off | On |
| --- | --- |
| ![Default AIC tile rendering](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_AICSolidTile_Off.png?raw=true) | ![AIC tiles rendered as solid slices](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_AICSolidTile_On.png?raw=true) |

## Appearance Settings

The region shader's **Editable params** control stripe and fill colors, opacity, stripe width, gap, angle, and movement speed.  
The tile shader's corresponding settings control its colors, opacity, slice dimensions, and side shading.

These are shader-file settings under `Modules/AICMode/Shaders`, rather than options in the in-game menu.
