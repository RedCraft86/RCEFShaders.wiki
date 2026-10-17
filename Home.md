**RCEFShaders** (formerly RCEFVision) is a suite of special shaders and overrides that are aimed towards setting up advanced Out-of-Bounds ziplines (an activity otherwise known as "Zipmaxxing") in a certain anime game about factories and bird people who ask you for 30k.

**GameBanana Page**: https://gamebanana.com/mods/685376

## Getting Started

RCEFShaders is an EFMI mod made for game version **1.6+**. See [Installation](Installation) for setup instructions.

Press **Alt + End** to open or close the interactive menu. Click an option to change it, and drag the yellow handle to move the menu. Select the map you are currently exploring under **Active Scene**: **Valley-4** or **Wuling**.

<img src="https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/OptionMenu.png?raw=true" alt="Interactive menu" width="600">

## Available Features
* [Invisible Volumes](Invisible-Volumes)
* [AIC Vision](AIC-Vision)
* [Foliage Culling](Foliage-Culling)
* [Render Mode](Render-Mode)
* [Miscellaneous](Miscellaneous)

## Features **NOT** Planned

* **Visualize Respawn / "Safe" Zones:** Zones that save a respawn point for when you die or leave a protocol space.  
  Their zone data is server-side, so this feature is excluded until a reliable extraction source exists.

## Known Issues

For some reason, the features under **Invisible Volumes** will not work for some users even though the shader states are no different for them and the mod still issues the same draw calls. We are currently unsure what causes this, so people facing this problem will have to deal with it for now. There is no known fix at present.

## Disclosure

RCEFShaders works through local shader overrides and visual overlays provided by EFMI. Its features do not make unauthorized server requests or modify server-side game data. They change how the game is displayed, rather than altering gameplay data or patching the base game's files. Showing a wall or zone does not disable it, and changing AIC visuals does not grant additional building permissions.
