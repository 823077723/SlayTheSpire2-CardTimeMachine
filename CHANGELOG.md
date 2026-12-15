## 1.2.30 — stable / 正式版

- **修复：计划妥当（Well-Laid Plans）旧版重复打出不叠加**。`v0.107.1` 的 `WellLaidPlansPower` 是 `Counter`（每张累加 Amount），而当前版是 `Single` 整手保留；旧补丁在 `PowerCmd.Apply` 之后又 `SetAmount(RetainAmount.BaseValue)`，把已叠的层数覆盖成最后一张牌的值（2+1 变 1）。现在删掉该覆盖行、保留旧版标记，`PowerCmd.Apply` 自己会累加，2+1 与 1+2 都得到 3 张。
- 版本 1.2.30；其余卡牌数值与行为未变。

## 1.2.29 — stable / 正式版

- **修复：星界脉冲（Astral Pulse）旧版打两下**。`v0.103.x` 的这张卡只有 14 点伤害、没有连击变量，表里不声明就连击沿用新版的 2 —— 显示 14、实际打出 14×2。现在在数据生成器里把该版本固定为 `HitCount 1`，以后重生成不会再被冲掉。
- 起因：1.2.28 为适配 0.115 重跑了数据生成器，把上次手工加的覆盖冲掉了；这次改的是生成器本身。
- 全量复核 273 条版本记录里「新版有、旧版没有」的 58 处变量，其余 57 处都已被行为补丁或自定义卡覆盖，真正漏掉的只有星界脉冲这一张。
- 版本 1.2.29；除这一张卡外，其余卡牌数值与行为未变。

## 1.2.28 — stable / 正式版

- 适配游戏 **v0.115.0**（旋律系统改版）：0.115 成为「最新版本」，模组随之重新编译。
- 新增 `v0.114.0` 旧版选项：21 张数值改动牌（苦闷、双重射击、散雨射击、死亡行军、取箭神技等）。
- 新增 `v0.114.0` 旧版选项：7 张玩法重做牌，行为为手写复刻 —— 恐惧、和声之盾、凝神、乐观、
  平稳韵律、调音（含旧版 TunePower）、雕琢打击。
- 0.114 的旧文案从官方 0.114 包提取补齐（14 种语言、3237 条），不再回落到新版文案。
- 0.115 的 MelodyCmd API 改名（MelodiesThisTurn 移除），旧版补丁改用 HasWah/HasCho/HasKi 求和。

## 1.2.27 — stable / 正式版

- 修复：卡牌百科在切到「最新版本」时丢失新版关键词（典型症状是打碎的卡面少了「消耗」）。
  预览克隆是复制卡库里的原件再改版本，复制时把原件已经按旧版裁过的关键词集合带了过来；
  切换版本时只清了数值与费用缓存，没清关键词缓存。现在两者都清，每个副本按自己的版本重算。
- 只改缓存清理这一个函数，卡牌数据与行为补丁未变动。

# Changelog

## 1.2.25 — stable / 正式版
- **毒性爆发（Outbreak）旧版补回真实现（`v0.107.1`，0.98–0.107 同实现）**：1 费能力，自身上毒计数——每当你给予敌人 3 次中毒，就对所有敌人造成 11（升级 15）点伤害。之前这张卡只有数据表条目、没有行为补丁，选旧版实际还在跑 0.114 的「群体 9 中毒 + 立即引爆」。现在在 mod 内复刻了旧的 `OutbreakPower` 并接管 `OnPlay`。
- **战鼓（Drum of Battle）旧版补回真实现（`v0.103.3`）**：0 费，抽 2（升级 3）张牌并获得 1 层战鼓；战鼓的效果是**每回合开始时消耗抽牌堆顶 1 张牌**，旧版没有「被消耗给能量」。（触发点是 `Hook.BeforeHandDraw` → `BeforeHandDrawLate`，在回合开始抽手牌之前。）
- **牺牲（Sacrifice）旧版格挡改为 2 倍（`v0.103.3`）**：0.103.3 是「奥斯提最大生命 ×2」，0.114 改成 ×3；之前表里缺这条数值，旧版一直按 3 倍算。
- **三张卡的旧版描述改成机制文案**（14 语言）：毒性爆发「每当你给予敌人 3 次中毒时，对所有敌人造成 11 点伤害」、战鼓「抽 2 张牌。之后每回合开始时，消耗抽牌堆顶的 1 张牌」，不再出现「获得 11 层毒性爆发 / 获得 1 层战鼓」这类照变量名直译、看不出效果的字。
- 全量审计了 252 条版本记录：引用 0.114 已删除能力（power）的卡只有毒性与战鼓两张，均已补齐；其余差异属 API 改名或纯特效。
- 版本 1.2.25；除上述三张外，其余卡牌行为与数据未变。

## 1.2.22 — stable / 正式版

- **迷雾（Haze）旧版找回「奇巧」**：`v0.107.1` 的迷雾在原版里带 `CardKeyword.Sly`（逐版本反编译确认：v0.98.3 / v0.99.1 / v0.103.2 / v0.107.1 都有，0.111 起改成 2 费加虚弱才去掉）。1.2.8 曾把这条词条当成「多余的错误」移除，其实是错判；现在手写版本条目补回 `Keywords = new[] { "Sly" }`，卡面词条与「奇巧」的相关判定一起恢复。
- **同步（Synchronize）「2/3 不消耗」说法复核**：那是官方 0.110 测试版的数据，包已下架、拿不到；本 mod 覆盖的 8 个可下载版本里，同步只有两种形态（`v0.107.1`：每种球 2 集中、带消耗；`v0.111.1` 起：每种球 1 集中、升级再 +1、无消耗），所以不做改动。
- 顺手重写了 Steam 创意工坊描述：中英逐段一一对应，并恢复了「为什么做这个 mod」那段文言文自述。
- 版本 1.2.22；数值表未变动，其余卡牌行为不受影响。

## 1.2.18 — stable / 正式版

- **计划妥当（Well Laid Plans）旧版不再卡死**：0.114 的结束回合流程里，`CardSelectCmd.FromHand` 会顺手撤销玩家的「已就绪」状态，旧版在结束回合阶段弹选牌窗口时整个回合就卡住了。现在改为**在结束回合之前**选牌并打上单回合保留标记，再正常结束回合。
- **铸剑（Refine Blade）只认本场铸出的剑**：`ForgeCmd.GetSovereignBlades` 现在过滤掉非本场生成的君王之剑。牌组里被调试指令或旧存档带进来的 Token 不会再顶掉新铸的剑（之前表现为「铸完剑在抽牌堆、手牌里没有新剑」）。
- 补上旧版计划妥当的选牌提示文本（之前界面显示 `powers.WELL_LAID_PLANS_POWER.selectionScreenPrompt` 原始键名）。
- 版本 1.2.18；数值表未变动，其余卡牌行为不受影响。

## 1.2.14 — stable / 正式版

- **双重射击（Twin Shot）补 v0.113.1 旧版**：改名前的「快速射击」形态，1 费、Uncommon、3 点伤害 3 次，升级 3×4；`OnPlay` 与当前完全同构，只覆盖数值、稀有度与升级（命中 +1）。
- **Cinder 0.99**：改为逐行复刻旧实现，从抽牌堆顶消耗 1 张；`CardCmd.Exhaust` 失败时直接移入消耗堆并记日志；移除 0.103.3 重复版本项。
- 被遗忘的仪式 v0.111.1、墨影小刀 v0.111.1、迷雾/跟踪/同步/幻景/叽诗句旧版补全；14 语言描述同步。
- 版本 1.2.14；DLL/PCK 与 1.2.13 相同，仅补数据/描述。

## 1.2.13 — stable / 正式版

- **Cinder**：0.99 版本改为直接执行原实现（抽牌堆顶消耗 1 张），不再用超时跳过；异常时兜底移入消耗堆并记录日志。
- 移除 `cinder v0.103.3`（与当前 0.114 逻辑相同）。

## 1.2.10 — stable / 正式版

- Fixed **Borrowed Time** (`v0.99.1`): the old implementation read `DynamicVars.Doom`, which no longer exists on the 0.114 card model, threw `InvalidCastException`, and never applied Doom. The card now applies the fixed 0.99 value of **3 Doom**.
- Made the Doom application bounded (2-second guard) and non-blocking, with explicit start/applied/timeout/energy log lines; the play pipeline always finishes and the card leaves the play area.
- Scoped the remaining legacy `IsVersion` checks to the card being previewed/played, so previewing another version no longer inherits the globally selected version.
- Added `tools/check_patches.py` to catch Task-prefix patches that skip without assigning `__result`, and card patches that still use a global version check.

## 1.2.9 — stable / 正式版

- **Removed the CVC / Cross-Version Compatibility dependency.** The mod now requires **BaseLib only**; 1.2.8 and earlier still expected CVC.
- Rewrote the Steam Workshop description with a dedicated **card-pool exclusion** section: how to exclude/restore from the card library, the settings search, preset bans, the red “Excluded” badge, and the exact scope (rewards / shops / random generation, not existing decks, not hard-coded grants, multiplayer needs matching lists).
- No card-behaviour changes: the DLL/PCK are identical to 1.2.8; this release is the BaseLib-only manifest + documentation update.

## 1.2.8 — stable / 正式版

- Fixed **Ki Verse** (`v0.113.1`) upgrade: upgrading now correctly gives **2 stacks** instead of 1. The manual version was not marked as custom, so the generic upgrade patch skipped `UpgradeValueBy(1)`.
- Old-version coverage added for **Haze**, **Tracking**, **Synchronize**, **Eidolon** and **Ki Verse**:
  - Haze `v0.107.1`: 3 cost, 4/6 Poison to all enemies, no Weak; removed the wrong Sly keyword.
  - Tracking `v0.99.1`: first application gives 2 stacks (+100%), later applications give 1.
  - Synchronize `v0.107.1`: 1 cost, Exhaust, 2 Focus per orb type; upgrade only removes Exhaust.
  - Eidolon `v0.107.1`: exhaust your hand, gain 1 Intangible if at least 9 cards were exhausted.
  - Ki Verse `v0.113.1`: Wah / Cho / Ki all count for the extra play.
- Added the matching old descriptions for the five cards above.

## 1.2.7

- Merged the reported-card fixes for Haze, Tracking, Synchronize, Eidolon and Ki Verse; fixed a JSON encoding issue while updating the manifest.

## 1.2.6 — stable / 正式版

- Fixed **Tune** (`v0.113.1`) status tooltip: it now describes the old “next cards cost 0” effect instead of the 0.114 “upgrade random cards” text.
- Fixed the **Tune** bug where playing a Ki card left cards stuck in the play area instead of moving to the discard pile. The skipped `TunePower.AfterCardPlayed` patch now returns a completed `Task` instead of `null`.
- Re-tested **Defy** and **Debilitate** old-version upgrades.

## 1.2.5

- Fixed the **empty card library** caused by the Tune free-card cost patch touching canonical card models during the library’s sort; canonical models are now skipped.

## 1.2.4

- Restored the old **Tune** (`v0.113.1`) `TunePower` behaviour: after a turn with a Ki card, the next N cards cost 0. `FreeCardPower` was removed in 0.114, so this is tracked with a counter.

## 1.2.3 — stable / 正式版

- Hardened Harmony bootstrap: the Memento Mori keyword patch now targets `CardModel` and filters by card type; each patch class is applied inside its own `try/catch`, so one broken patch can no longer abort the whole mod.
- Fixed old-version upgrade values for **13 cards / 15 values**, including **Defy**: `v0.98.3` / `v0.99.1` upgrades now correctly give **7 Block and 2 Weak** instead of 1 Weak.
- Card-pool exclusion and preset bans are now part of the stable build.
- Requires **BaseLib** and **CVC - Cross-Version Compatibility**.

## 1.2.2

- Fixed parsing of `DynamicVars.Weak`-style upgrade values (`XxxPower` variable names) that had been silently treated as unchanged.
- Regenerated the version table: 218 cards / 252 version records.

## 1.2.1 — experimental / 实验版

- Added **card-pool exclusion**: any card can be marked **Excluded** in its card-library detail view and will stop appearing in future card rewards, shops and random generation.
- Added preset bans: **Save preset** now stores both card versions and the exclusion list; applying that preset restores both.
- Added the exclusion list and search UI to the settings page.
- Fixed the oversized **Save preset** dialog that pushed its OK button off-screen.
- This is an **experimental preview**. Stable remains **1.0.6**; the GitHub release for 1.2.1 is marked as a pre-release.

## 1.0.6

- Fixed **Rocket Punch** version behaviour:
  - `v0.99.1`: 0 cost this turn or until played (expires at end of turn).
  - `v0.107.1`: 0 cost until played (persists across turns).
- Added a separate `v0.99.1` option for Rocket Punch.

## 1.0.5

- Fixed **Voltaic** (`v0.99.1`): upgraded version no longer keeps **Exhaust**.
- Keyword patching now respects keywords removed by the current card's upgrade.

## 1.0.4

- Added old behaviour for **Sovereign Blade**, **Seeking Edge**, **Summon Forth**, and **Huddle Up**.
- Left **Misery**, **Drum of Battle**, and **Outbreak** unchanged (their old Power classes were removed in 0.114).
- Confirmed **Shining Strike** was already equivalent in 0.114.

## 1.0.3

- Fixed **Tune** (`v0.113.1`): upgrade now reduces cost by 1.

## 1.0.2

- Fixed **Simpleton**, **Fusion**, **Mirage**, and **Recall** cost upgrades.
- Fixed old versions of **Arsenal**, **Quiver**, and **Speedster** incorrectly gaining **Innate** on upgrade.
- Preserved aim/target preview values instead of resetting them to base damage.

## 1.0.1

- Added generic upgrade-cost handling for cards without their own `OnUpgrade` override (e.g. **Stoke**).

## 1.0.0

- First public release.
- 218 cards / 251 version records across 8 official balance versions.
- Card-library preview with ↑/↓ switching and apply button.
- Per-class settings, presets, and auto “Strongest” preset.
