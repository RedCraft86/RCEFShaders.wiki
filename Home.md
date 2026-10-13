## About
**RCEFShaders** (formerly RCEFVision) is a suite of special shaders and overrides that are aimed towards setting up advanced Out-of-Bounds ziplines (an activity otherwise known as "Zipmaxxing") in a certain anime game about factories and bird people who ask you for 30k.

**GameBanana Page**: https://gamebanana.com/mods/685376

## Toggle Menu
Starting from version `1.6.0`, RCEFShaders will use a special toggle menu to enable/disable features rather than blind keybinds.  
The menu can be opened by pressing `Alt + End` and have interactive buttons to toggle features or drag it around.

![Toggle Menu](https://github.com/RedCraft86/RCEFBackend/blob/main/Previews/Menu.png)

## Features
**Invisible Volumes**
* [[Show Invisible Walls|Show-Invisible-Walls]]
* [[Show Death/Kill Zones|Show-Kill-Zones]]
* [[Show Teleport Zones|Show-TP-Zones]]

**AIC System**
* [[Solid AIC Region|Solid-AIC-Region]]
* [[Solid AIC Tiles|Solid-AIC-Tiles]]

**Miscellaneous**
* [[Foliage Culling|Foliage-Culling]]
* [[Unlit View|Unlit-View]]
* [[Hide Game UI|Hide-Game-UI]]
* [[Show Coordinates|Coordinates]]

## Features **NOT** Adding
* Ability to see Eviction Zones in regions that come after Yinglung Pass  
_This feature is excluded as eviction zone data isn't available in the game client and is checked server-side._
* Ability to see Respawn/"Safe" Zones or the opposite-equivlent. (zones that save a respawn point when you die or leave a protocol space)  
_This feature is excluded for the same reason as Eviction Zones._

## Known Issues
For some reason, the features under **Invisible Volumes** will not work for some users even though the states of shaders are not different for them and the mod still calls the same draw calls. We are currently unsure what causes this so people who are facing this problem will just have to deal with it for now.

## Mod Disclosure
RCEFShaders and EFMI/XXMI required to load it does not affect the base games in ways that constitute "cheating" or "maliciously modifying client data." All this mod does is intercept calls in your GPU and modify them so your screens show things differently. It does not touch game memory or processes in ways that would modify any numerical data or create unauthorized requests.  
In other words, this mod changes your GPU render certain things and Endfield *just happens* to get modified due to matching hashes. :)