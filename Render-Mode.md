The **Render Mode** section offers three ways to view the environment. Choose **Off**, **No-Fog**, or **Unlit**; only one mode is active at a time.

| Mode | Behavior |
| --- | --- |
| **Off** | Uses the game's normal deferred rendering. |
| **No-Fog** | Adjusts the deferred rendering parameters to remove fog contribution. |
| **Unlit** | Overrides the deferred rendering pipeline to only show the base-color/albedo. |

**NOTE:** This does not affect NPCs, characters, and other special objects. This is mostly made to work with static terrain/scene objects.

## Previews

| Off | No-Fog | Unlit |
| --- | --- | --- |
| ![Scene with normal rendering](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_RenderMode_Default.png?raw=true) | ![Scene with No-Fog enabled](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_RenderMode_NoFog.png?raw=true) | ![Scene with Unlit enabled](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_RenderMode_Unlit.png?raw=true) |

## Coverage

These modes affect the shaders handled by the mod. They do not disable every lighting effect or post-processing step in the game, and they do not force distant or unloaded geometry to appear. **No-Fog** also uses the water replacement shader.
