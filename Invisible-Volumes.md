# Invisible Volumes

The **Hidden Volumes** section of the menu displays geometry that is normally invisible. Use it to inspect obstacles and zone boundaries while planning an Out-of-Bounds route.

Select the correct **Active Scene** first: **Valley-4** or **Wuling**. Each option can be toggled independently. These overlays show the supplied geometry; they do not disable collisions or zone behavior, and they are not a guarantee that every volume or currently active trigger is represented.

## Invisible Walls - `Invis-Walls`

Displays supported invisible-wall geometry in cyan, making it easier to spot barriers that could obstruct a zipline route.

**NOTE:** This feature does not make a distinction between zip-passable invisible walls and completely solid ones.

| Off | On |
| --- | --- |
| ![Invisible walls hidden](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_InvisWall_Off.png?raw=true) | ![Invisible walls displayed in cyan](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_InvisWall_On.png?raw=true) |

## Eviction Borders - `Evict-Borders`

Displays the boundaries of Eviction Zones. The surfaces use different colors for their facing axes, helping distinguish the sides of the volume. Use these borders to inspect where an eviction boundary lies before routing through the area.

| Off | On |
| --- | --- |
| ![Eviction borders hidden](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_ZoneEvict_Off.png?raw=true) | ![Eviction borders displayed with axis colors](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_ZoneEvict_On.png?raw=true) |

## Death Zones - `Kill-Zones`

Displays supported death-zone geometry in red. This helps identify hazardous volumes around or below the playable environment.

| Off | On |
| --- | --- |
| ![Kill zones hidden](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_ZoneKill_Off.png?raw=true) | ![Kill zones displayed in red](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_ZoneKill_On.png?raw=true) |

## Teleport Zones - `TP-Zones`

Displays supported teleport-zone geometry in purple. This help show areas that will forcefully teleport the player away with no warning.

**NOTE:** Valley 4 has no such zones in the map.

| Off | On |
| --- | --- |
| ![Teleport zones hidden](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_ZoneTP_Off.png?raw=true) | ![Teleport zones displayed in purple](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_ZoneTP_On.png?raw=true) |

## Display Settings

Invisible walls, kill zones, and teleport zones have a default maximum display distance of **400** game-world units. Their module INI files expose the color and distance settings; a distance of `0` removes the limit. Eviction borders instead expose per-axis colors and opacity.

Each volume module also has a `$selfDepthTest` setting. Enabling it hides farther surfaces behind nearer surfaces of that category. It defaults to enabled for eviction borders and disabled for the other three categories.

If these features do not draw at all, see the [known issue](Home#known-issues).
