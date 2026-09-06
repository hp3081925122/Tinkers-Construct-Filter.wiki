[English](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Getting-Started) | [简体中文](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Getting-Started-zh-CN)

# Getting started

## Choose the matching files

| Minecraft | Loader | Java | Tinkers' Construct requirement in the inspected metadata |
|---|---|---|---|
| 1.19.2 | Forge | 17 | Exactly 3.8.5.58 |
| 1.20.1 | Forge | 17 | 3.11.2.166 or newer, for Minecraft 1.20.1 |

Install Tinkers' Construct and its matching required dependencies, including Mantle. The installed JAR's metadata is authoritative if requirements change in a later release.

KubeJS is optional: browsing does not require scripts. The inspected metadata requests KubeJS **1902.6.2-build.73+** on 1.19.2 or **2001.6.5-build.16+** on 1.20.1 when it is installed. Keep KubeJS and its dependencies on the same Minecraft/loader version.

## Open the catalog

1. Put the matching mod files into the selected instance's `mods` folder and start Minecraft.
2. Enter a world and open the Tinkers' **Tinker Station** interface.
3. Click **Material / Part Browser**, added beside the station interface.
4. Select Materials, Parts, Modifiers, or Tinkers Traits on the left.

The verified entry point is the station button; no dedicated keyboard shortcut is documented. Closing the catalog returns to its parent screen.

If the catalog is waiting for material data, allow the world's Tinkers' data to load. If it never finishes, check the game log rather than assuming the material list is empty.

## Language

Minecraft's language setting controls the mod's translated labels. The Wiki's language links only change documentation pages; they do not change the game language.

## Before testing development features

Check the [feature status](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Home). A script using a new method cannot make an older JAR implement that method. Updating documentation also does not update your installed mod.

---

[Wiki home](https://github.com/hp3081925122/Tinkers-Construct-Filter/wiki/Home) · [Report an issue](https://github.com/hp3081925122/Tinkers-Construct-Filter/issues)
