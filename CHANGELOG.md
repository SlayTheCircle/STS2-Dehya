# 变更记录

本文件记录玩家与贡献者能够感知的变化。遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)；版本号以模组清单为来源，约定见[版本约定](docs/dev/versioning.md)，历史内部测试 ZIP 名称不构成正式发行版本。Release 工作流按 tag 从本文件提取对应 `## [版本]` 段落作为发行说明正文，段落缺失或为空即中止构建——发版前先完成 Unreleased 到版本段的整理。段内按 新增／变更／修复／移除 组织，不记录提交流水账。

## [Unreleased]

## [0.1.4] - 2026-12-20

### 工坊摘要 / Workshop summary

适配游戏测试版 0.115.0、RitsuLib 0.6.24+ 与 Random Foreseer 0.20.x，保留正式版 0.111.1 支持。

Adapt for game Beta 0.115.0, RitsuLib 0.6.24+, and Random Foreseer 0.20.x while keeping stable 0.111.1 support.

### 兼容 / Compatibility

- 支持游戏正式版 0.111.1 和测试版 0.115.0，依赖 RitsuLib 0.6.24 或更高版本（Beta 0.115.0 沿用 RitsuLib 0.114.0 ABI 基线）。
- Supports game versions 0.111.1 stable and 0.115.0 beta. Requires RitsuLib 0.6.24 or newer (beta 0.115.0 uses the RitsuLib 0.114.0 ABI baseline).
- 适配游戏 0.115.0 的 `ModifyHpLostAfterOsty` 新签名（新增 `DamagePreviewTiming` 参数），并保留 0.111.1 兼容分支。
- Adapts `DeathlessDefiancePower.ModifyHpLostAfterOsty` to the new `DamagePreviewTiming` parameter in game 0.115.0 while keeping the 0.111.1 branch.
- 可选的 Random Foreseer 适配在测试版 0.115.0 切换至 0.20.x 接口（`CombatActionPredictionProjection` 及三参数 `Predict`），正式版仍接受 0.13.21 起的 0.13.x。
- Updates the optional Random Foreseer adapter on beta 0.115.0 to the 0.20.x interface (`CombatActionPredictionProjection` and 3-parameter `Predict`); stable keeps 0.13.x starting at 0.13.21.

## [0.1.3] - 2026-11-30

### 兼容 / Compatibility

- 支持游戏正式版 0.111.1 和测试版 0.114.0，依赖 RitsuLib 0.6.16 或更高版本。
- Supports game versions 0.111.1 stable and 0.114.0 beta. Requires RitsuLib 0.6.16 or newer.
- 可选的 Random Foreseer 适配已在正式版 0.13.21 和测试版 0.17.1 验证。适配会检查接口，遇到不兼容版本时角色仍可游玩。
- Optional Random Foreseer integration was verified with 0.13.21 on stable and 0.17.1 on beta. The character remains playable if the prediction adapter cannot bind.
- 修正迎头猛击和血溅沙场的代表性预测。
- Fixes representative Head-on Slam and Bloodied Battlefield previews.

## [0.1.2] - 2026-11-14

### Compatibility

- 将活跃游戏目标调整为 0.107.1／0.113.0，升级 RitsuLib 最低依赖至 0.6.12，并更新变体打包与构建配置。
- Target game versions 0.107.1 / 0.113.0, require RitsuLib 0.6.12 or newer, and update variant packaging and build configuration.
- 测试分支以 0.113.0 替代 0.111.0；保留 0.107.1 稳定分支支持。更新前请关闭游戏，并先更新 RitsuLib。
- The beta target moves from 0.111.0 to 0.113.0 while stable 0.107.1 remains supported. Close the game and update RitsuLib before installing.


## [0.1.1] - 2026-10-06

### 修复

- 变体打包流程结束后不再遗留平铺中间态目录 `mods-dist/<ModId>/`：该目录内容恒为最后一个构建目标的产物，中性目录名易被误当作通用产物装配到错误游戏版本（实证：压测环境将 0.107.1 目标 DLL 装入 0.111.0 运行时，攻击管线抛 MissingMethodException）。打包产物以 `variants/<目标>/` 与三份 ZIP 为准；单目标 `build.sh` 的平铺输出不受影响。

## [0.1.0] - 2026-10-06

首个公开版本。

### 新增

- 从 STS2-Template 快照派生工程基座：模组身份、双目标编译（0.107.1/0.111.0 DLL 零错误）、七件源码审计、参数化脚本、变体 Loader 与工坊双目标发布布局、tag 触发的草稿 Release 工作流与文档三分体系。
- 角色接线：迪希雅（HP 80）、设计案初始卡组与初始遗物「尚有余温的臂铠」（欧洛巴斯之触进阶替换「炽热燃烧的臂铠」）。
- 实装全部设计案卡牌 88 张（初始 4/普通 19/罕见 36/稀有 27/先古 2，含 X 费、三件套计算卡、SavedProperty 成长卡）与全部遗物 6 件（初始/进阶/特殊 4）。
- 药水 2 种（甘甜清泉/佣兵酒壶）；新增事件 3 个（运输委托/危险旅伴/灼眼烈焰）与原版事件追加选项 3 个（垃圾堆/灵魂嫁接者/巨大花卉）。
- 美术管线全量接入：155 项派生资产（卡图/图标/遗物/药水/事件肖像/角色 UI/联机手势），角色档案 UI 槽全部换用自有资产。
- 自定义 Power 家族与机制内核：生命损失观察、费用阈值触发、金币经济、动态力量、荆棘回响（Harmony）等，含跨版本 Compat 垫片。
- 中英双文本地化全套（卡牌/能力/遗物/药水/事件/世界线/先古对话/关键词）。
- 世界线四章（委托/水土不服/攀登/建筑师）：章节解锁接线与三池门控、纪元立绘（世界线四图 + 缩略图派生）。
- 先古之民对话 9 族 51 行（涅奥/达弗/佩尔/欧洛巴斯/特兹卡塔拉/诺奴佩普/瓦库/建筑师，及参照原版补写的坦克斯），双语，设计者已验收定稿。
- Charlotte 式多形态立绘：战斗/商店/休息点/图标/选人背景/卡牌拖尾/能量计自建场景（角色表现层全自有），战斗小人五态切换（站立/剑斩/挥拳/技能/受击，剑斩=≥1费、挥拳=0费按结算费用判定）；炽焰金主题（卡框/拖尾/能量球）。
- 花名册 88 张全录，roster deferred 清零。

### 已知边界

- 游戏内验收：表现层与试玩反馈已处置（死亡姿态/朝向符号/主题色/音效回退等）；2026-10-06 全量内容审查的修复已游戏内复测通过；世界线全流程与事件的定向验收试玩待后续补录。
- 内容开发 SOP（继承自模板）：从设计稿到可玩 Mod 的推荐路径（指导性质）。
