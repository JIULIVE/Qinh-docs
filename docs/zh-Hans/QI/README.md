# QinhItems（QI）官方文档

> **秦淮原生物品库** — 为 Paper / Purpur **1.21.11+**、**Java 25+** 打造的 RPG 物品引擎：物品定义、随机词条、动作技能、组装武器、灵魂绑定、掉落表，以及全生态统一的 lore 渲染。
>
> 当前版本：**1.0.0**　·　别名：**/qi**、**/qitems**（根命令 `/qinhitems`）　·　硬依赖：**QinhCoreLib**

---

QinhItems（下称 **QI**）让你用 YAML 或游戏内 GUI 造出任意 RPG 物品：一把**随机摇数值**的传说武器、一件**凑齐触发套装技能**的护甲、一枚**右键放技能**的法杖、一把**由刀身 / 护手 / 刀柄拼起来、外观跟着部件变**的组装武士刀——数值交给 QinhCoreLib 的属性后端结算，物品本身只管「长什么样、带什么数据、什么时候触发什么」。

QI 还是秦淮生态里**物品 lore 的唯一渲染者**：锻造（QF）、强化（QSt）、宝石（QG）都把数据写进 QI，由 QI 统一把基础值、宝石、强化词条合并成一行行属性，玩家不会看到两套插件各画各的 lore。

> 🖼️ **[图片占位]** 一张展示 QI 物品悬浮 lore（品质行 / 属性行含强化后缀 / 宝石孔 / 套装行 / 灵魂绑定行）的游戏内截图　·　建议 `assets/hero-item-lore.png`

---

## 📖 这份文档怎么读

| 我是… | 从这里开始 | 你会学到 |
|---|---|---|
| 🆕 **第一次接触 QI** | [概览](01-getting-started/overview.md) → [安装](01-getting-started/installation.md) → [5 分钟上手](01-getting-started/quick-start.md) | QI 是什么、怎么装、怎么造出第一件物品 |
| 🛠️ **服主 / 配置者** | [服主指南总览](02-server-guide/index.md) | 物品定义、品质、属性、变量、词缀、套装、宝石、组装武器、绑定、掉落… |
| ⚡ **想让物品放技能 / 触发效果** | [动作系统概览](02-server-guide/action-system/overview.md) · [技能绑定](02-服主指南/动作系统/技能绑定.md) | 触发器、处理器、流程控制、冷却消耗、绑 QinhSkills 技能 |
| 🗡️ **想做「拼装武器」** | [组装武器](02-server-guide/assembled-weapons-parts.md) · [组合外观](02-server-guide/composed-appearance.md) | 部件、组装 / 拆解、部件技能、按部件自动拼接 3D 模型 |
| 🎨 **想调 lore 长相** | [Lore 排版与渲染](02-server-guide/lore-layout-rendering.md) | 排版锚点、强化 / 宝石数值合并显示、PAPI 动态 lore |
| 🎮 **不想手写 YAML** | [编辑器概览](03-editor-gui/overview.md) | `/qi editor` 可视化编辑物品、动作、套装、组装武器 |
| 💻 **插件开发者** | [API 概览](04-developer/api-overview.md) | `QinhItemsAPI`、事件、自定义处理器、层补丁、生态对接 |
| 📚 **查命令 / 配置 / 占位符** | [命令大全](05-reference/commands.md) · [配置文件全解](05-reference/config.md) | 命令树、权限、全部配置键、PAPI |
| 🩺 **出问题了** | [诊断与排错](05-reference/diagnostics.md) · [FAQ](05-reference/faq.md) | `/qi diagnose`、`/qi trace`、常见坑 |

术语不熟（如「层 Layer」「段 Section」「部件 Part」「重建 Rebuild」）随时翻 [术语表](05-reference/glossary.md)。

---

## ✨ 核心特性一览

- **YAML 物品定义** — 一个文件一类物品、一个顶层键一件物品；材质可用原版或 CraftEngine / ItemsAdder / Nexo 等外部物品源。详见 [物品定义](02-server-guide/item-definition.md)。
- **56 种内置物品类型 + 能力矩阵** — 类型决定生效槽位与可用功能，可继承、可自定义。详见 [物品类型](02-server-guide/item-types.md)。
- **品质与随机** — 品质档位、词缀容量、变量节点（高斯 / 权重 / 等级缩放 / 表达式 / 脚本）、词缀与段池、随机物品生成、未鉴定物品。详见 [变量引擎](02-server-guide/variables.md)、[随机物品生成](02-server-guide/random-generation.md)。
- **统一 lore 渲染** — 可配置的排版锚点、`#属性#` 锚点、PAPI 动态刷新；强化词条与宝石数值合并进同一属性行（后缀或折算两种显示）。详见 [Lore 排版与渲染](02-server-guide/lore-layout-rendering.md)。
- **动作系统** — 几十种触发器 × 内置处理器，带流程控制（条件 / 概率 / 延迟 / 重复 / 变量 / 聊天输入 / JS 脚本）、冷却、充能、消耗。详见 [动作系统概览](02-server-guide/action-system/overview.md)。
- **技能绑定** — 物品动作调 QinhSkills 技能、`/qi bindskill` 给任意物品实例绑技能、组装部件自带技能。详见 [技能绑定](02-服主指南/动作系统/技能绑定.md)。
- **组装武器** — 部件拼成品、属性 / 品质 / 附魔 / 耐久按部件汇总、拆解退回、部件技能；组合外观按部件自动拼 3D 模型并自愈。详见 [组装武器](02-server-guide/assembled-weapons-parts.md)。
- **武器规格与补正** — 属性补正（S~E）、属性需求、双手武器（F 键切换握持、锁副手）。详见 [武器规格、补正与双手](02-server-guide/weapon-specs-scaling.md)。
- **耐久与修复** — 软耐久（默认关）、破损锁定 / 降级、修复道具。详见 [耐久与修复](02-server-guide/durability-repair.md)。
- **灵魂绑定与失物找回** — 禁丢弃 / 禁拾取 / 容器防破坏、死亡保留、崩服找回、回收站 GUI。详见 [灵魂绑定与失物找回](02-server-guide/soulbinding.md)。
- **套装与宝石孔** — 件数阶梯加成与套装技能；QinhGems / Legendinlay / MagicGem 三种宝石后端。详见 [套装](02-server-guide/sets.md)、[宝石孔](02-server-guide/gem-sockets.md)。
- **掉落表与战利品包** — 原版怪 / 方块掉落、自放方块不掉、掉落描边与悬浮名、MythicMobs 掉落。详见 [掉落表与战利品包](02-server-guide/loot-tables.md)。
- **物品更新** — 版本号 / 内容哈希检测过期、更新策略按需重掷、重建回吐不吞物品。详见 [物品更新与刷新](02-server-guide/item-updates.md)。
- **游戏内编辑器 + 稳定 API** — `/qi editor` 全流程可视化；`QinhItemsAPI`、事件、层补丁、自定义处理器。详见 [编辑器概览](03-editor-gui/overview.md)、[API 概览](04-developer/api-overview.md)。

---

## ⚠️ 运行环境要求

| 项 | 要求 |
|---|---|
| 服务端 | Paper / Purpur **1.21.11+**（`api-version: 1.21`，插件描述标注兼容到 26.2.x） |
| Java | **25+** |
| 硬依赖 | **QinhCoreLib**（必须先装，否则 QI 不启用） |
| 可选软依赖 | AttributePlus、QinhSkills、QinhForge、QinhStrengthen、PlaceholderAPI、MythicMobs、CraftEngine、ItemsAdder、Nexo、LegendCore、Legendinlay、MagicGem |

> 不装 AttributePlus 也有完整的属性与伤害：属性默认由 QinhCoreLib 原生后端结算（后端在 QCL 的 `attribute.backend` 切换）。其余软依赖缺哪个，对应功能静默降级。详见 [安装与环境](01-getting-started/installation.md)。

---

## 📌 文档约定

- 形如 `options.bind_on_acquire`、`QinhItemsAPI`、`qi:message` 的是**配置键 / 代码标识符**，原样照抄，**大小写敏感**（物品 ID 与品质名除外，它们不区分大小写）。
- 所有 YAML 路径默认相对于 `plugins/QinhItems/`。
- `🖼️ [图片占位]` 段落是留给后续补图的位置，已标注建议文件名。
- 改完配置大多数用 `/qi reload` 即可生效；需要重启的键会在文中单独标出。
