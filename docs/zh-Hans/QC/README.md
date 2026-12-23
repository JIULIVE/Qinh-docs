# QinhClass（QC）官方文档

> **秦淮 RPG 职业进度核心** — 为 Paper / Purpur **1.21.11+**、**Java 25+** 打造的职业 / 等级 / 经验 / 加点 / 技能树系统。
>
> 当前版本：**1.0.0**　·　别名：**/qc**、**/qclass**、**/qinhclass**　·　硬依赖：**QinhCoreLib**

---

QinhClass（下称 **QC**）是秦淮生态的**玩家职业层**：玩家选一个职业（战士 / 法师 / 游侠……），靠杀怪、挖矿、钓鱼、合成等行为攒经验升级；每升一级拿到属性点、技能点、技能树点，自己决定往哪里加；职业等级再驱动 QinhSkills 的技能解锁与技能等级、驱动法力 / 耐力上限与回复，并把职业属性统一喂给 QinhCoreLib 的属性引擎。

QC **只管"成长"，不算伤害**。它把数值交给 QinhCoreLib 的属性管道去结算，把技能交给 QinhSkills 去释放，把"什么职业能用什么装备"交给 QinhItems 去判定——每个模块各管一摊。

> 🖼️ **[图片占位]** 一张展示 QC 职业菜单 / 升级标题 / 技能树界面的游戏内截图　·　建议 `assets/hero-class-menu.png`

---

## 📖 这份文档怎么读

文档按**读者角色**分区。先确认你是谁，再从对应入口进入：

| 我是… | 从这里开始 | 你会学到 |
|---|---|---|
| 🆕 **第一次接触 QC** | [入门 → 概览](01-getting-started/overview.md) → [安装](01-getting-started/installation.md) → [快速上手](01-getting-started/quick-start.md) | QC 是什么、怎么装、怎么让玩家选上第一个职业并升级 |
| 🛠️ **服主 / 配置者** | [服主指南](02-server-guide/server-guide-overview.md) | 职业定义、经验来源、防刷、加点、技能槽、技能树、专精、转职、洗点、奖励、GUI |
| 👥 **想做组队 / 生活职业 / 活动加成** | [组队与经验分享](03-party-progression/party-exp-sharing.md) · [副职业](03-party-progression/professions.md) · [加成 Booster](03-party-progression/boosters.md) | 队伍分经验、防挂机蹭级、矿工 / 渔夫轨道、全服双倍经验 |
| 🔗 **要和 QS / QI / QG 等联动** | [生态对接](04-developer/ecosystem-integration.md) | 职业技能、职业装备限制、职业纹条件、锻造 / 强化读职业等级 |
| 💻 **插件开发者** | [API](04-developer/api.md) | `QinhClassAPI`、事件、PlaceholderAPI 占位符、数据表 |
| 📚 **查命令 / 权限 / 配置项** | [参考手册](05-reference/commands.md) | `/qclass` `/qparty` `/qbooster` 命令树、权限、全部配置文件 |
| 🩺 **玩家不涨经验 / 选不了职业** | [诊断排错](05-reference/troubleshooting.md) · [FAQ](05-reference/faq.md) | 常见坑与排查顺序 |

不确定某个术语（如「职业点」「重置代币」「专精」「技能树点」「副职业」），随时翻 [术语表](05-reference/glossary.md)。

---

## ✨ 核心特性一览

- **多职业、进度分开存** — 每个职业的等级 / 经验 / 加点各存一份，换职业不清零，换回来接着练。详见 [职业定义](02-server-guide/class-definitions.md)。
- **事件驱动的经验系统** — 杀怪、挖矿、钓鱼、合成、冶炼、繁殖、驯服、成就、附魔、进食、造成 / 受到伤害……13 种触发器，每条经验源可写公式、限职业、加条件、加冷却。详见 [经验与等级](02-server-guide/experience-levels.md)。
- **防刷经验** — 刷怪笼怪物、玩家自放方块（含刷石机 / 活塞推动）、可互逆合成（铁锭↔铁块）默认都不给经验。详见 [防刷经验](02-server-guide/anti-farm.md)。
- **主属性加点** — 力量 / 体质 / 智力 / 敏捷 / 幸运，每点按公式喂进 QinhCoreLib 属性管道。详见 [属性点与主属性](02-server-guide/attribute-points.md)。
- **QinhSkills 技能接管** — 按职业等级自动解锁技能、驱动技能等级；技能槽分通用 / 主动 / 被动、可硬绑锁定；技能点自主加点；标签装备上限。详见 [技能与技能槽](02-server-guide/skills-slots.md)。
- **技能树（天赋树）** — 坐标布点的 GUI 天赋树，强 / 软 / 互斥前置、专精分支根、邻接自动连线、投点奖励。详见 [技能树](02-server-guide/skill-trees.md)。
- **专精流派** — 同职业内二选一的属性流派（守护者 / 狂刃）。详见 [专精](02-server-guide/specializations.md)。
- **法力 / 耐力资源池** — QC 负责上限与回复（属性驱动、脱战回蓝、按缺失比例加速），扣费交给 QS。详见 [资源池](02-server-guide/resource-pools.md)。
- **转职体系** — 阶位、前置职业、权限、PAPI 条件、转职材料、换职代价与惩罚、转职冷却、职业点硬限、默认职业。详见 [转职与换职](02-server-guide/class-change.md)。
- **洗点** — 属性 / 技能 / 技能树 / 专精四种重置，各自可设代价，可用重置代币抵扣。详见 [洗点与重置](02-server-guide/respec.md)。
- **升级奖励 + 概率保底池** — 每级 / 里程碑 / 周期奖励，带硬保底与几何软保底。详见 [升级奖励](02-server-guide/level-up-rewards.md)。
- **升级特效** — 标题、音效、粒子，可挂 ModelEngine / BetterModel 骨骼模型。详见 [升级特效](02-server-guide/level-up-effects.md)。
- **组队** — 内置 `/qparty` 或接管 Parties / mcMMO / Heroes 的队伍；经验分享、防挂机蹭级、组队属性 buff。详见 [组队与经验分享](03-party-progression/party-exp-sharing.md)。
- **副职业** — 矿工 / 渔夫 / 农夫等账户级生活轨道。详见 [副职业](03-party-progression/professions.md)。
- **加成 Booster** — 限时经验倍率 / 回蓝倍率 / 属性 / 命令奖励，重启自动恢复。详见 [加成 Booster](03-party-progression/boosters.md)。
- **可自定义 GUI** — 主菜单、职业选择、技能、属性、专精、副职业界面全部是 yml，跑在 QinhCoreLib 的 GUI 框架上。详见 [职业 GUI](02-server-guide/class-gui.md)。
- **API + 事件 + 占位符** — `QinhClassAPI`、7 个事件、三十多个 `%qinhclass_...%` 占位符（另有按技能 / 副职业 / 资源池动态拼接的前缀）、等级排行榜。详见 [开发者文档](04-developer/api.md)。

---

## 🗺️ 完整目录

完整章节导航见**左侧侧边栏**，或从 [入门 → 概览](01-getting-started/overview.md) 开始逐章阅读。

---

## ⚠️ 运行环境要求

| 项 | 要求 |
|---|---|
| 服务端 | Paper / Purpur **1.21.11+** |
| Java | **25+** |
| 硬依赖 | **QinhCoreLib**（必须先装，否则 QC 不启用；玩家数据存在 QCL 的数据库里） |
| 可选软依赖 | QinhSkills、QinhItems、PlaceholderAPI、MythicMobs、ModelEngine、BetterModel、AttributePlus；组队后端可选 Parties / mcMMO / Heroes |

> 没装 QinhSkills 时，职业 / 经验 / 加点 / 资源池照常工作，只是技能解锁、技能槽、技能加点这些"技能侧"功能不可用；法力 / 耐力由 QC 自己存。详见 [安装](01-getting-started/installation.md)。

---

## 📌 文档约定

- 形如 `default-class`、`QinhClassAPI`、`%qinhclass_level%` 的是**代码标识符 / 配置键**，请原样照抄，**大小写敏感**。
- 形如 `🖼️ [图片占位]` 的段落是**留给你后续补图的位置**，已标注建议文件名（放到 `assets/` 目录）。
- 代码块里的中文是**注释 / 说明**，真正写进 YAML 的请保留键名英文。
- 所有 YAML 路径默认相对于 `plugins/QinhClass/`。
- 文中「默认关闭」的功能都给了开启方法；测试服默认配置下看不到它们是正常的。
