# QinhGems（QG）官方文档

> **秦淮宝石中间件 + 纹脉玩法** — 为 Paper / Purpur **1.21.11+**、**Java 25+** 打造的「源无关」宝石镶嵌 / 强化 / 合成 / 重铸系统，外加一套独立的「纹脉」配装玩法。
>
> 当前版本：**1.0.0**　·　别名：**/qgem**（**/qg**、**/gems**）　·　硬依赖：**QinhCoreLib**

---

QinhGems（下称 **QG**）让装备**开孔、镶宝石、加属性**。它**不自己造物品**：宝石本体可以是 QinhItems / MMOItems / NeigeItems / CraftEngine / Nexo / ItemsAdder 里的任意物品，甚至是一块原版红石——QG 只负责「哪件东西算宝石、镶上去加什么」。

在这之上，QG 还有一套独立的配装玩法 **纹脉**：宝石身上随机刻着「纹」，全身宝石的纹 + 玩家自己分配的「定纹」+ 亲手敲出来的「璞玉」三边点数相加，凑够 5 / 10 / 15 点就点亮一条纹的一阶 / 二阶 / 三阶效果。配装从「堆数值」变成「算着花点数」。

> 🖼️ **[图片占位]** 一张展示 QG 的游戏内截图（镶嵌工作台 + 纹脉总览界面 + 琢玉台）　·　建议 `assets/hero-gems-showcase.png`

---

## 📖 这份文档怎么读

文档按**读者角色**分区。先确认你是谁，再从对应入口进入：

| 我是… | 从这里开始 | 你会学到 |
|---|---|---|
| 🆕 **第一次接触 QG** | [入门 → 概览](01-getting-started/overview.md) → [安装](01-getting-started/installation.md) → [5 分钟上手](01-getting-started/quick-start.md) | QG 是什么、怎么装、怎么让第一颗宝石镶上装备 |
| 🛠️ **服主 / 配置者** | [服主指南](02-server-guide/server-guide-overview.md) | 宝石定义、孔位与孔色、镶嵌拆卸、保底、强化合成重铸、共鸣、灵魂绑定… |
| 💠 **想玩纹脉** | [纹脉玩法](03-veins/veins-overview.md) | 蕴纹抽取表、点亮阶位、定纹与纹谱、璞玉与琢玉、浊纹兜底、职业纹 |
| 🔌 **宝石物品来自别的插件** | [外部物品源](02-server-guide/external-item-sources.md) | `mi:` / `qi:` / `ni:` 等引用、`stat-source`、`render-lore`、`qgem:` 物品源 |
| 💻 **插件开发者** | [开发者文档](04-developer/api.md) | `QinhGemsAPI`、事件、Provider、饰品槽扫描器、占位符 |
| 📚 **查命令 / 配置项 / 占位符** | [参考手册](05-reference/commands.md) | 命令、权限、`config.yml` 全表、资源文件 |
| 🩺 **镶不上 / 不生效 / 报错了** | [诊断排错](05-reference/troubleshooting.md) · [FAQ](05-reference/faq.md) | 常见坑与排查顺序 |

不确定某个术语（如「宿主」「孔色」「蕴纹」「定纹」「璞玉」），随时翻 [术语表](05-reference/glossary.md)。

---

## ✨ 核心特性一览

- **源无关的宝石识别** — 宝石物品来自任意物品插件或原版，QG 按物品身份认出它；原版物品由 QG 在发放时盖标记，不会「每块红石都是宝石」。详见 [外部物品源](02-server-guide/external-item-sources.md)。
- **孔位与孔色** — 孔从 QinhItems 预设、开孔器、扩孔石或管理员命令来；孔可以有颜色（红 / 蓝 / …），宝石颜色要对得上，「无色」宝石和「万能」孔不挑色。详见 [孔位与孔色](02-server-guide/sockets-colors.md)。
- **镶嵌 / 拆卸** — 界面或光标「点两下」都能镶；拆卸器分档、随机盲拆、破孔与修复、镶拆一体工作台。详见 [镶嵌与拆卸](02-server-guide/socketing-unsocketing.md)。
- **成功率体系** — 宝石自带成功率、说明里读成功率、保底曲线（单颗 / 分组共享）、会员与等级加成、分档保护符。详见 [成功率、保底与保护符](02-server-guide/rates-pity-protection.md)。
- **强化 / 合成 / 重铸** — 自带简化版，装了 QinhStrengthen / QinhForge 自动接管；经验模式、经验卷、分解返还。详见 [强化与经验卷](02-server-guide/strengthening-xp-scrolls.md) · [合成与重铸](02-server-guide/combining-reforging.md)。
- **随机属性与成长** — `roll-min / roll-max` 随机属性、按孔色变属性、随装备强化等级成长（scaling，默认关）。详见 [宝石属性与成长](02-server-guide/gem-stats-scaling.md)。
- **共鸣套装** — 全身装备上凑齐多颗同套宝石，额外给一档套装属性。详见 [共鸣套装](02-server-guide/resonance-sets.md)。
- **灵魂绑定** — 镶上绑定宝石后装备归镶嵌者，别人捡不走、拿不动、穿了也不生效。详见 [灵魂绑定](02-server-guide/soulbind.md)。
- **触发效果** — 打中 / 被打 / 右键 / 光环四种触发，药水、命令、动作前缀、QinhSkills 技能。详见 [触发效果与动作](02-server-guide/triggers-actions.md)。
- **纹脉玩法** — 蕴纹随机抽取定死、定纹免费洗点、纹谱 3-3 → 6-6 → 9-9、璞玉逐格琢玉、浊纹代价与兜底、职业纹、游戏内教程书。详见 [纹脉玩法](03-veins/veins-overview.md)。
- **全透明** — 成功率拆解预览、纹脉总览写明每条纹的点数来源，几十个 PlaceholderAPI 变量。详见 [占位符](04-developer/placeholders.md)。

---

## 🗺️ 完整目录

完整章节导航见**左侧侧边栏**，或从 [入门 → 概览](01-getting-started/overview.md) 开始逐章阅读。

---

## ⚠️ 运行环境要求

| 项 | 要求 |
|---|---|
| 服务端 | Paper / Purpur **1.21.11+** |
| Java | **25+** |
| 硬依赖 | **QinhCoreLib**（必须先装，否则 QG 不启用；浊纹兜底需 QinhCoreLib **1.4.0+**） |
| 可选软依赖 | QinhItems、QinhStrengthen、QinhForge、QinhSkills、MMOItems、NeigeItems、CraftEngine、Nexo、ItemsAdder、PlaceholderAPI、Vault |

> QG 一个软依赖都不装也能用：孔位、强化、合成、重铸都有自带的简化版。装了 QinhItems（预设孔位）/ QinhStrengthen（强化）/ QinhForge（重铸）会自动接上，不用配。详见 [安装](01-getting-started/installation.md)。

---

## 📌 文档约定

- 形如 `veins.focus.caps`、`stat-source`、`qgem:example_ruby` 的是**配置键 / 代码标识符**，请原样照抄，**大小写敏感**。
- 形如 `🖼️ [图片占位]` 的段落是**留给你后续补图的位置**，已标注建议文件名（放到 `assets/` 目录）。
- 代码块里的中文是**注释 / 说明**，真正写进 YAML 的请保留键名英文。
- 所有 YAML 路径默认相对于 `plugins/QinhGems/`。
- 玩家可见文案在 `lang/<语言>/messages.yml`（内置 `zh_cn` 与 `en_US`），语言跟随 QinhCoreLib 的设置。
