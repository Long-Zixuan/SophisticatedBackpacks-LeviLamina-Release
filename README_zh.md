![LS](https://cdn.modrinth.com/data/5vV6tCDu/images/0ab34a46d9814be15d35213f5963814f865ed50d.png)

# 精妙背包

[English](README.md) | **简体中文** | [繁體中文](README_zh_tw.md) | [日本語](README_ja.md) | [更新日志](CHANGELOG_zh.md)
![平台](https://img.shields.io/badge/platform-Bedrock%20%7C%20Windows%20x64-blue)
![加载器](https://img.shields.io/badge/loader-LeviLamina%2026.60-green)

**精妙背包** 提供可升级、可高度定制的背包，让随身携带物品变得方便。背包共有多个等级，等级越高容量越大、可安装的升级也越多。它既可以**由玩家穿戴**，也可以像方块一样**放置在世界中**，兼顾实用与灵活。

本模组是 Java 版同名模组在 Minecraft **基岩版** 的移植，基于 [LeviLamina](https://github.com/LiteLDev/LeviLamina) 以**模组**形式实现。

---

## ⚠️ 项目状态

> 该项目处于起步阶段，有着许许多多的 bug 尚未解决。如果模组在您游玩时导致游戏崩溃，我在这提前和您说一声对不起，请给我一些时间就行优化。如果您向我反应 bug，我也将非常感激。

---

## 截图

| 背包 | 物品浏览 |
| --- | --- |
| ![截图 1](screenshot/img1.png) | ![截图 2](screenshot/img2.png) |
|与ProjectEL的联动|拆解台联动|
|![](screenshot/img3.png)|![](screenshot/img4.png)|
|睡袋升级：睡袋放置时|睡袋升级：睡袋收起时|
|![](screenshot/img5.png)|![](screenshot/img6.png)|

---

## 功能

- **6 个等级**的背包，等级越高容量越大、升级槽越多。
- **随身存储**：每个背包的内容物独立保存，掉落、重进世界、重开游戏都不会丢失。
- **可穿戴**：装备在胸甲栏后，玩家背后会渲染 3D 背包模型。
- **可放置**：潜行 + 右键把背包当方块放下，再右键方块即可打开。
- **升级槽**：每个背包都有独立的升级栏，可以为不同用途培养不同的背包。

## 背包等级

| 等级 | 存储格数 | 升级槽 |
| --- | ---: | ---: |
| 背包（皮革） | 27 | 1 |
| 铜制背包 | 45 | 1 |
| 铁制背包 | 54 | 2 |
| 金制背包 | 81 | 3 |
| 钻石背包 | 108 | 5 |
| 下界合金背包 | 120 | 7 |

## 升级

| 升级 | 效果 | 状态 |
| --- | --- | --- |
| **连锁挖木头升级** | 砍断一根原木时，连带挖掉相连的原木（最多 64 格） | ✅ 已实现 |
| **生命回复升级** | 缓慢恢复生命值（每 4 秒 +1 点） | ✅ 已实现 |
| **拾取升级** | 把掉落物收进背包 | ✅ 已实现 |
| **高级拾取升级** | 把掉落物收进背包（过滤格更多） | ✅ 已实现 |
| **磁铁升级** | 吸引附近的物品与经验球 | ✅ 已实现 |
| **高级磁铁升级** | 更大范围吸引物品 | ✅ 已实现 |
| **喂食升级** | 自动喂食玩家 | ✅ 已实现 |
| **高级喂食升级** | 更快地自动喂食 | ✅ 已实现 |
| **熔炼升级** | 背包内加入熔炉（输入 / 燃料 / 输出） | ✅ 已实现 |
| **烟熏升级** | 背包内加入烟熏炉（输入 / 燃料 / 输出） | ✅ 已实现 |
| **高炉升级** | 背包内加入高炉（输入 / 燃料 / 输出） | ✅ 已实现 |
| **合成升级** | 背包内加入 3×3 合成台 | ✅ 已实现 |
| **铁砧升级** | 背包内加入铁砧（合并与修复物品） | ✅ 已实现 |
| **切石机升级** | 背包内加入切石机 | ✅ 已实现 |
| **唱片机升级** | 在背包里播放唱片（目前仅支持两个唱片） | ✅ 已实现 |
| **转换桌升级** | 背包内加入转换桌（把物品转换成 EMC）；需安装 [ProjectEL](https://levimc.org/zh-Hans/mods/github.com/Long-Zixuan/EMC-LeviLamina-Release/) 模组 | ✅ 已实现 |
| **拆解台升级** | 背包内加入拆解台；需安装 [Uncrafting Table](https://levimc.org/zh-Hans/mods/github.com/Long-Zixuan/UncraftingTable-LeviLamina/) 模组 | ✅ 已实现 |
| **睡袋升级** | 在已放置的背包旁部署一张睡袋，晚上可以睡觉（不会设置重生点）；装了该升级且未部署时，背包模型上会显示卷起的红色睡袋 | ✅ 已实现 |

Java 版的更多升级正在计划中。部分升级的物品定义与图标已随资源包提供，但玩法效果尚未实现。



## 已知问题

- 早期版本仍可能崩溃 —— 欢迎反馈。

## 反馈 Bug

反馈时请尽量提供：

1. Minecraft 基岩版版本与 LeviLamina 版本。
2. 模组版本（见 release 标签）。
3. 出问题前你做了什么操作。
4. 如果崩溃了，请附上崩溃日志 / 最新日志（`logs/crash/trace_*.log`、`logs/latest.log`）。

问题反馈：<https://github.com/Long-Zixuan/SophisticatedBackpacks-LeviLamina-Release/issues>

## 致谢

- 原始 Java 版模组 **Sophisticated Backpacks**，作者 **P3pp3rF1y** —— 物品名称、贴图、模型与玩法设计均来自该项目，请遵守原项目的许可协议。
- [LeviLamina](https://github.com/LiteLDev/LeviLamina) —— 基岩版模组加载器。
- 移植与维护：[LoongLy](https://github.com/Long-Zixuan)。
