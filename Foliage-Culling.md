The **Foliage Culling** section hides supported trees, bushes, and grass to make routes and nearby terrain easier to inspect. It changes visibility without removing the underlying game objects or collisions.

| Mode | Behavior |
| --- | --- |
| **Off** | Uses the game's normal foliage rendering. |
| **All** | Hides foliage handled by the supported shader overrides. |
| **Proximity** | Hides supported foliage near the camera, while leaving farther foliage visible. |

Coverage depends on the foliage shaders in use; the feature does not promise to hide every plant or tree part.

## Previews

| Off | All | Proximity |
| --- | --- | --- |
| ![Foliage with normal rendering](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_FoliageCull_Default.png?raw=true) | ![Supported foliage hidden using All mode](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_FoliageCull_Full.png?raw=true) | ![Nearby foliage hidden while distant foliage remains visible](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_FoliageCull_Prox.png?raw=true) |

## Proximity Ranges

Edit `Modules/FoliageCull/FoliageCull.ini` to adjust the proximity thresholds:

```ini
[ResourceDistCullRange]
type = Buffer
data = R32_FLOAT  30  15  0 0
```

The first value is the tree/bush cull range, default **30**. The second is the grass cull range, default **15**. The final two values are unused padding. Use nonnegative values; larger ranges hide foliage farther from the camera. These are camera-depth thresholds, so they are not a precise spherical radius around the character.

## Shadow Culling

The same file exposes `global $CullShadows = 1`:

| Value | Shadow behavior |
| --- | --- |
| `0` | Never cull foliage shadows through these overrides. |
| `1` - default | Cull supported foliage shadows in **All** mode only. |
| `2` | Cull supported foliage shadows in both **All** and **Proximity** modes. |

In **Off** mode, foliage shadows are left alone for all three settings. With value `2`, Proximity mode skips the supported shadow draws entirely; shadow culling does not use the proximity ranges.
