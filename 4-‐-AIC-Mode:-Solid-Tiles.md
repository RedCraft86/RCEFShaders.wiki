## Info
**AIC Tiles** are part of the AIC System that the game uses. These grids are where you actually place facilities when deploying them in the world.

As these tiles are technically not 3D objects themselves and are instead projections that project down to the nearest surface, they tend to not render if the ground is of a special type of translucency shader or completely invisible. This feature solves this issue by making the tiles render as cubes rather than making projections.

**Note:** This feature is really only useful on invisible terrain as in other cases, it really just makes it harder to see. There are also layering issues so you may want to enable [[foliage culling|Foliage-Culling]] to make things easier to see when using it properly.

**Known Issue:** This feature does not affect tiles within outpost Sub-PAC areas as it is likely those use a different shader.

**Requirement:** You must be **in AIC Mod holding ANY facility**. Not doing this will cause the tiles to not render.

## Normal
**This is on an invisible mountain!**

![Normal](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_SolidTile_Off.png)

## Solid
**This is on an invisible mountain!**

![Solid](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Features/Feat_SolidTile_On.png)