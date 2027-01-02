![LS](https://cdn.modrinth.com/data/5vV6tCDu/images/0ab34a46d9814be15d35213f5963814f865ed50d.png)

# Sophisticated Backpacks

**English** | [简体中文](README_zh.md) | [繁體中文](README_zh_tw.md) | [日本語](README_ja.md) | [Changelog](CHANGELOG.md)
![Platform](https://img.shields.io/badge/platform-Bedrock%20%7C%20Windows%20x64-blue)
![Loader](https://img.shields.io/badge/loader-LeviLamina%2026.60-green)

Sophisticated Backpacks introduces upgradable and highly customizable backpacks designed for convenient portable storage. Backpacks come in multiple tiers, each offering increased capacity and support for more upgrades that enhance functionality. They can be worn by the player or placed in the world like a block, making them both functional and flexible.

This is a port of the Java Edition mod to Minecraft **Bedrock Edition**, implemented as a mod on top of [LeviLamina](https://github.com/LiteLDev/LeviLamina).

---

## ⚠️ Project Status

> This project is in a very early stage and still has many unresolved bugs. If the mod crashes your game, I sincerely apologize in advance — please give me some time to improve it. Bug reports are highly appreciated.

---

## Screenshots

| Backpack | Browsing items |
| --- | --- |
| ![screenshot 1](screenshot/img1.png) | ![screenshot 2](screenshot/img2.png) |
| EMC |Uncrafting Table|
|![](screenshot/img3.png)|![](screenshot/img4.png)|
|Sleeping Upgrade: Sleeping Bag Deployed|Sleeping Upgrade: Sleeping Bag Packed|
|![](screenshot/img5.png)|![](screenshot/img6.png)|

---

## Features

- **6 tiers** of backpacks, each with a larger storage and more upgrade slots.

- **Portable storage** — contents are stored per backpack and persist across drops, world reloads and sessions.

- **Wearable** — equip a backpack in the chest armor slot; a 3D backpack model is rendered on the player's back.

- **Placeable** — sneak-use a backpack to place it in the world as a block, and right-click the block to open it.

- **Upgrade slots** — each backpack has its own upgrade column, so different backpacks can be built for different jobs.

  

## Backpack Tiers

| Tier | Storage slots | Upgrade slots |
| --- | ---: | ---: |
| Backpack (leather) | 27 | 1 |
| Copper Backpack | 45 | 1 |
| Iron Backpack | 54 | 2 |
| Gold Backpack | 81 | 3 |
| Diamond Backpack | 108 | 5 |
| Netherite Backpack | 120 | 7 |

## Upgrades

| Upgrade | Effect | Status |
| --- | --- | --- |
| **Tree Feller Upgrade** | Breaking a log also fells the connected logs (up to 64 blocks) | ✅ Working |
| **Health Regen Upgrade** | Slowly regenerates health (+1 HP every 4 seconds) | ✅ Working |
| **Pickup Upgrade** | Picks up dropped items into the backpack | ✅ Working |
| **Advanced Pickup Upgrade** | Picks up dropped items into the backpack (larger filter) | ✅ Working |
| **Magnet Upgrade** | Pulls nearby items and experience orbs toward you | ✅ Working |
| **Advanced Magnet Upgrade** | Pulls items from a larger radius | ✅ Working |
| **Feeding Upgrade** | Automatically feeds the player from the backpack | ✅ Working |
| **Advanced Feeding Upgrade** | Automatically feeds the player faster | ✅ Working |
| **Smelting Upgrade** | Adds a furnace (input / fuel / output) to the backpack | ✅ Working |
| **Smoking Upgrade** | Adds a smoker (input / fuel / output) to the backpack | ✅ Working |
| **Blasting Upgrade** | Adds a blast furnace (input / fuel / output) to the backpack | ✅ Working |
| **Crafting Upgrade** | Adds a 3×3 crafting table to the backpack | ✅ Working |
| **Anvil Upgrade** | Adds an anvil to the backpack (combine and repair items) | ✅ Working |
| **Stonecutter Upgrade** | Adds a stonecutter to the backpack | ✅ Working |
| **Jukebox Upgrade** | Plays music discs from the backpack（Only support 2 discs） | ✅ Working |
| **Transmutation Table Upgrade** | Adds a transmutation table to the backpack (burn items into EMC, then exchange EMC for items); requires the [ProjectEL](https://levimc.org/zh-Hans/mods/github.com/Long-Zixuan/EMC-LeviLamina-Release/) mod | ✅ Working |
| **Uncrafting Table upgrade** | Adds a uncrafting table to the backpack；Require the [Uncrafting Table](https://levimc.org/zh-Hans/mods/github.com/Long-Zixuan/UncraftingTable-LeviLamina/) mod | ✅ Working |
| **Sleeping Upgrade** | Adds a deployable sleeping bag to the backpack: deploy it beside a placed backpack from the upgrade tab and sleep in it at night (it doesn't change your spawn point). While the upgrade is installed and not deployed, a rolled red sleeping bag is shown on the backpack model. | ✅ Working |

More upgrades from the Java Edition mod are planned. Item definitions and icons for further upgrades already exist in the pack, but their gameplay effects are not implemented yet.

## Known Issues

- Crashes are still possible in early versions — please report them.

## Reporting Bugs

When reporting a bug, please include:

1. Your Minecraft Bedrock version and LeviLamina version.
2. The mod version (see the release tag).
3. What you did right before the issue.
4. The crash log / latest log (`logs/crash/trace_*.log`, `logs/latest.log`) if the game crashed.

Issues: <https://github.com/Long-Zixuan/SophisticatedBackpacks-LeviLamina-Release/issues>

## Credits

- Original Java Edition mod **Sophisticated Backpacks** by **P3pp3rF1y** — item names, textures, models and game design originate from that project. Please respect the original project's license.
- [LeviLamina](https://github.com/LiteLDev/LeviLamina) — Bedrock mod loader.
- Ported and maintained by LoongLy
