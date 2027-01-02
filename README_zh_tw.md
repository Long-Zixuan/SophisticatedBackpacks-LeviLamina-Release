![LS](https://cdn.modrinth.com/data/5vV6tCDu/images/0ab34a46d9814be15d35213f5963814f865ed50d.png)

# 精妙背包

[English](README.md) | [简体中文](README_zh.md) | **繁體中文** | [日本語](README_ja.md) | [更新日誌](CHANGELOG_zh.md)
![平台](https://img.shields.io/badge/platform-Bedrock%20%7C%20Windows%20x64-blue)
![載入器](https://img.shields.io/badge/loader-LeviLamina%2026.60-green)

**精妙背包** 提供可升級、可高度自訂的背包，讓隨身攜帶物品變得方便。背包共有數個等級，等級越高容量越大、可安裝的升級也越多。它既可以**由玩家穿戴**，也可以像方塊一樣**放置在世界中**，實用又靈活。

本模組是 Java 版同名模組在 Minecraft **基岩版** 的移植，基於 [LeviLamina](https://github.com/LiteLDev/LeviLamina) 以**模組**形式實作。

---

## ⚠️ 專案狀態

> 本專案仍在早期階段，還有許多未解決的 bug。若模組在您遊玩時造成遊戲崩潰，先在這裡向您說聲抱歉，請給我一些時間進行優化。如果您回報 bug，我也非常感謝。

---

## 截圖

| 背包 | 物品瀏覽 |
| --- | --- |
| ![截圖 1](screenshot/img1.png) | ![截圖 2](screenshot/img2.png) |
|與 ProjectEL 的聯動|拆解台聯動|
|![](screenshot/img3.png)|![](screenshot/img4.png)|
|睡袋升級：睡袋放置時|睡袋升級：睡袋收起時|
|![](screenshot/img5.png)|![](screenshot/img6.png)|

---

## 功能

- **6 個等級**的背包，等級越高容量越大、升級槽越多。
- **隨身儲存**：每個背包的內容物獨立保存，掉落、重進世界、重開遊戲都不會消失。
- **可穿戴**：裝備在胸甲欄後，玩家背後會渲染 3D 背包模型。
- **可放置**：潛行 + 右鍵把背包當方塊放下，再右鍵方塊即可開啟。
- **升級槽**：每個背包都有獨立的升級欄，可以為不同用途培養不同的背包。

## 背包等級

| 等級 | 儲存格數 | 升級槽 |
| --- | ---: | ---: |
| 背包（皮革） | 27 | 1 |
| 銅製背包 | 45 | 1 |
| 鐵製背包 | 54 | 2 |
| 金製背包 | 81 | 3 |
| 鑽石背包 | 108 | 5 |
| 獄髓背包 | 120 | 7 |

## 升級

| 升級 | 效果 | 狀態 |
| --- | --- | --- |
| **連鎖伐木升級** | 砍斷原木時，連帶砍掉相連的原木（最多 64 格） | ✅ 已實作 |
| **生命恢復升級** | 緩慢恢復生命值（每 4 秒 +1 點） | ✅ 已實作 |
| **拾取升級** | 將掉落物收進背包 | ✅ 已實作 |
| **高級拾取升級** | 將掉落物收進背包（過濾格更多） | ✅ 已實作 |
| **磁鐵升級** | 吸引附近的物品與經驗球 | ✅ 已實作 |
| **高級磁鐵升級** | 以更大範圍吸引物品 | ✅ 已實作 |
| **餵食升級** | 自動餵食玩家 | ✅ 已實作 |
| **高級餵食升級** | 更快地自動餵食 | ✅ 已實作 |
| **熔煉升級** | 背包內加入熔爐（輸入 / 燃料 / 輸出） | ✅ 已實作 |
| **煙燻升級** | 背包內加入煙燻爐（輸入 / 燃料 / 輸出） | ✅ 已實作 |
| **高爐升級** | 背包內加入高爐（輸入 / 燃料 / 輸出） | ✅ 已實作 |
| **合成升級** | 背包內加入 3×3 工作台 | ✅ 已實作 |
| **鐵砧升級** | 背包內加入鐵砧（合併與修復物品） | ✅ 已實作 |
| **切石機升級** | 背包內加入切石機 | ✅ 已實作 |
| **唱片機升級** | 在背包裡播放唱片（目前僅支援兩張唱片） | ✅ 已實作 |
| **轉化桌升級** | 背包內加入轉化桌（把物品轉換成 EMC）；需安裝 [ProjectEL](https://levimc.org/zh-Hans/mods/github.com/Long-Zixuan/EMC-LeviLamina-Release/) 模組 | ✅ 已實作 |
| **拆解台升級** | 背包內加入拆解台；需安裝 [Uncrafting Table](https://levimc.org/zh-Hans/mods/github.com/Long-Zixuan/UncraftingTable-LeviLamina/) 模組 | ✅ 已實作 |
| **睡袋升級** | 在已放置的背包旁部署一張睡袋，晚上可以睡覺（不會設定重生點）；安裝後、尚未部署時，背包模型上會顯示捲起的紅色睡袋 | ✅ 已實作 |

Java 版的更多升級正在計劃中。部分升級的物品定義與圖示已隨資源包提供，但玩法效果尚未實作。

## 已知問題

- 早期版本仍可能崩潰 —— 歡迎回報。

## 回報 Bug

回報時請盡量提供：

1. Minecraft 基岩版版本與 LeviLamina 版本。
2. 模組版本（見 release 標籤）。
3. 出問題前你做了什麼操作。
4. 如果崩潰了，請附上崩潰日誌 / 最新日誌（`logs/crash/trace_*.log`、`logs/latest.log`）。

問題回報：<https://github.com/Long-Zixuan/SophisticatedBackpacks-LeviLamina-Release/issues>

## 致謝

- 原始 Java 版模組 **Sophisticated Backpacks**，作者 **P3pp3rF1y** —— 物品名稱、貼圖、模型與玩法設計均來自該專案，請遵守原專案的授權條款。
- [LeviLamina](https://github.com/LiteLDev/LeviLamina) —— 基岩版模組載入器。
- 移植與維護：[LoongLy](https://github.com/Long-Zixuan)。
