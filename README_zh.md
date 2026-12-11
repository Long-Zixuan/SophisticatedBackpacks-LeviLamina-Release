![LS](https://cdn.modrinth.com/data/5vV6tCDu/images/0ab34a46d9814be15d35213f5963814f865ed50d.png)

# 精妙背包

[English](README.md) | **中文** | [更新日志](CHANGELOG_zh.md)

![版本](https://img.shields.io/badge/version-0.1.0-orange)
![平台](https://img.shields.io/badge/platform-Bedrock%20%7C%20Windows%20x64-blue)
![加载器](https://img.shields.io/badge/loader-LeviLamina%2026.60-green)
![类型](https://img.shields.io/badge/side-client-lightgrey)

**精妙背包** 提供可升级、可高度定制的背包，让随身携带物品变得方便。背包共有多个等级，等级越高容量越大、可安装的升级也越多。它既可以**由玩家穿戴**，也可以像方块一样**放置在世界中**，兼顾实用与灵活。

本模组是 Java 版同名模组在 Minecraft **基岩版** 的移植，基于 [LeviLamina](https://github.com/LiteLDev/LeviLamina) 以**客户端模组**形式实现。

---

## ⚠️ 项目状态

> 该项目处于起步阶段，有着许许多多的 bug 尚未解决。如果模组在您游玩时导致游戏崩溃，我在这提前和您说一声对不起，请给我一些时间就行优化。如果您向我反应 bug，我也将非常感激。

---

## 截图

| 背包 | 物品浏览 |
| --- | --- |
| ![截图 1](screenshot/img1.png) | ![截图 2](screenshot/img2.png) |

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

Java 版的更多升级正在计划中。部分升级的物品定义与图标已随资源包提供，但玩法效果尚未实现。



## 已知问题

- 物品图标由游戏物品渲染器绘制，某些分辨率下图标缩放与层级可能仍然异常。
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
