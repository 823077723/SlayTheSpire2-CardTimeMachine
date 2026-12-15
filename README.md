<div align="center">

<img src="docs/images/banner.jpg" alt="卡牌时光机 / Card Time Machine" width="100%">

# 卡牌时光机 · Card Time Machine

**把被削的卡，切回你喜欢的那个版本。**

[![Release](https://img.shields.io/badge/release-1.2.30-2ea44f)](../../releases)
[![Requires](https://img.shields.io/badge/requires-BaseLib-8957e5)](#安装)
[![Game](https://img.shields.io/badge/Slay%20the%20Spire%202-v0.115.0%20public--beta-1f6feb)](https://store.steampowered.com/app/2868840/)

[简体中文](#简体中文) · [English](#english)

</div>

---

## 简体中文

### 这是什么

《卡牌时光机》是一个《杀戮尖塔 2》的民间平衡回退模组。它不覆盖整个游戏版本，而是**一张卡一张卡地**把卡切回官方的历史版本：

`v0.98.3` · `v0.99.1` · `v0.103.2` · `v0.103.3` · `v0.107.1` · `v0.111.1` · `v0.113.1` · `v0.114.0`

只列出**真正变过**的版本；效果相同的版本会折叠，所以不是每张卡都有八个选项。

### 安装

1. 订阅 **BaseLib**（创意工坊 `3737335127`）。
2. 下载 [`CardTimeMachine-1.2.30.zip`](CardTimeMachine-1.2.30.zip)，解压后把整个 `CardTimeMachine` 文件夹放进：
   ```text
   ...\Slay the Spire 2\mods\CardTimeMachine\
   ```
3. 启动游戏。设置 → 模组 → 卡牌时光机。

只需要 BaseLib（1.2.9 起不再需要 CVC）。

### 使用

- **单张**：卡牌百科 → 点开一张卡 → **↑ / ↓** 切版本 → 「应用 当前版本」。
- **批量**：设置 → 模组 → 卡牌时光机，选预设（`历代最强`、`0.111.1`、`0.113.1`、`压缩抽牌`）或逐卡改下拉框。
- **卡池排除**：百科详情页「排除此卡 / 恢复此卡」；软禁用，不改已有卡组，只影响后续奖励、商店与随机生成。
- 预览不写配置，点「应用」才生效；配置存在 `mods\CardTimeMachineConfig.json`。

### 功能

- 百科内实时预览，费用、数值、关键词、描述一起切。
- 逐卡独立记录；切完立即生效，重启后保留。
- 按职业分组 + 卡名/slug 搜索（200+ 张多版本卡）。
- 整套预设，可另存自己的组合。
- 不改存档结构；仍建议备份存档。

### 注意

- 适配游戏 `v0.115.0`（`public-beta`）。0.115 的旋律系统大改，0.114 的 21 张数值牌与 7 张重做牌（恐惧、和声之盾、凝神、乐观、平稳韵律、调音、雕琢打击）都能切回旧版。
- 1.2.30 修复旧版「计划妥当」多张叠加不生效。
- 多人联机未测；需要双方同模组版本、同排除表。
- 和其它改卡牌数据/描述的模组可能冲突。

演示视频：[B 站 · 卡牌时光机](https://www.bilibili.com/video/BV1zA1xzKEXr)　更新日志：[CHANGELOG.md](CHANGELOG.md)

### 致谢

- **jiegec / Revert Anthony**：最早的逐卡回退模组与架构，部分旧实现参考改编自它：<https://github.com/jiegec/STS2RevertAnthony>
- **BaseLib**（设置页与模组基础设施）、**Mega Crit**（杀戮尖塔 2），以及所有帮忙测试、报卡名的朋友。

### 授权 / License

本仓库不提供开源许可证，发布包仅供个人游玩。第三方代码、游戏文本与素材归各自作者所有。如果你是权利方希望删除或调整署名，请开 issue。

---

## English

**Card Time Machine** is an unofficial balance-rollback mod for **Slay the Spire 2**. Roll back individual cards to any of the historical versions:

`v0.98.3` · `v0.99.1` · `v0.103.2` · `v0.103.3` · `v0.107.1` · `v0.111.1` · `v0.113.1` · `v0.114.0`

Only versions where a card actually changed are listed; identical versions fold into the newest one.

**Install** — subscribe to **BaseLib** (`3737335127`), download [`CardTimeMachine-1.2.30.zip`](CardTimeMachine-1.2.30.zip), extract the `CardTimeMachine` folder into `...\Slay the Spire 2\mods\`.

**Use** — Card Library → open a card → **↑ / ↓** → Apply. Batch via Settings → Mods → Card Time Machine. Card-pool exclusion is a soft ban (no deck changes).

**Notes** — built for game `v0.115.0` (`public-beta`); 1.2.30 fixes legacy Well-Laid Plans (0.107.1) not stacking when played multiple times; 1.2.29 fixes the legacy Astral Pulse (0.103.x) hitting twice at 14; 1.2.28 keeps the 0.114 versions of the 21 numeric-change cards and 7 reworked cards (Fear, Harmonic Shield, Locked In, Optimism, Steady Cadence, Tune, Sculpting Strike). Multiplayer untested. May conflict with other card-data mods.

Credits: **jiegec / Revert Anthony** (architecture), **BaseLib**, **Mega Crit**. No open-source license; personal use only.

---

<div align="center">

<img src="docs/images/cover.jpg" width="320" alt="卡牌时光机 封面">

**复活吧，我的爱卡。**

`KILL THE NERF · BRING THEM BACK`

</div>
