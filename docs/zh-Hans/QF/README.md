# QinhForge（QF）官方文档

> **秦淮锻造** — 为 Paper / Purpur **1.21.11+**、**Java 25+** 打造的锻造 / 重铸 / 修复 / 拆解 / 组装 / 换皮一体化工坊插件。
>
> 当前版本：**1.0.0**　·　别名：**/qf**（全称 `/qinhforge`），工坊 **/qinhworkshop**（`/gongfang`、`/qws`）　·　硬依赖：**QinhCoreLib**

---

QinhForge（下称 **QF**）负责秦淮生态里「**用材料造东西**」以及「**对已有装备动手**」的那一半：锻造新装备、重掷随机属性、修复耐久、鉴定未知物品、拆回材料、把零件组装成武器、给装备换外观。

QF 有**两条并存、互不嵌套的玩法路线**：

- **界面路线** — 主城铁匠 NPC（用 Citizens / Typewriter 绑命令）、绑定方块、`/qf open`、秦淮工坊总菜单。点按钮锻造、耗时配方进队列、背包里拖石头直接用。
- **沉浸式路线** — 生存服玩家自己按蓝图**搭多方块锻炉**，把材料**一个个摆上锻砧**，拿**锻造锤**按节奏敲，炉温、火候、每一锤锻进去的属性都会实时飘字。

> 🖼️ **[图片占位]** 一张对比图：左边是「秦淮工坊」总菜单界面，右边是玩家在沉浸锻炉的铁砧前举锤敲击、上方飘出「+3 攻击力」　·　建议 `assets/hero-forge-showcase.png`

---

## 📖 这份文档怎么读

| 我是… | 从这里开始 | 你会学到 |
|---|---|---|
| 🆕 **第一次接触 QF** | [入门 → 概览](01-getting-started/overview.md) → [安装](01-getting-started/installation.md) → [5 分钟上手](01-getting-started/quick-start.md) | QF 是什么、怎么装、怎么锻出第一件装备 |
| 🛠️ **服主 / 配置者** | [服主指南](02-server-guide/server-guide-overview.md) | 锻造站与配方、队列、图纸、品质、重铸 / 修复 / 鉴定 / 拆解、组装、换皮 |
| 🏙️ **想做主城铁匠 NPC** | [站点绑定与 NPC](03-workshop-immersive/station-binding-npcs.md) · [工坊总菜单](03-workshop-immersive/workshop-hub.md) | `/qf open <目标> [玩家]` 绑 NPC、`/qf bind` 绑方块 |
| 🔨 **想做沉浸式锻造** | [两条路线概览](03-workshop-immersive/two-routes-overview.md) → [多方块锻炉](03-workshop-immersive/multiblock-furnaces.md) → [锻砧与锻造锤](03-workshop-immersive/anvil-forge-hammer.md) | 搭炉、放料、敲锤节奏、炉温火候、逐锤属性 |
| 🔗 **和 QI / QSt / QG 一起用** | [生态联动](02-server-guide/ecosystem-integration.md) | 锻造层写入 QI、保强化星级、宝石保护、拼装部件 |
| 💻 **插件开发者** | [开发者文档](04-developer/api.md) | `QinhForgeAPI`、事件、占位符、数据存储 |
| 📚 **查命令 / 权限 / 配置** | [参考手册](05-reference/commands.md) | 命令树、权限节点、`config.yml` 全字段 |
| 🩺 **出问题了** | [诊断排错](05-reference/troubleshooting.md) · [FAQ](05-reference/faq.md) | 常见报错与排查思路 |

不确定某个术语（如「锻造站」「柔性投料」「锻砧」「火候」「图纸」）？随时翻 [术语表](05-reference/glossary.md)。

---

## ✨ 核心特性一览

- **锻造站 + 配方** — 一个 `stations/*.yml` 就是一座锻造站；材料、产出都用 QCL 物品引用（原版 / QI / MI / CE / IA / Nexo…），支持多产物、概率副产物、纯效果配方、站点继承。详见 [锻造站与配方](02-server-guide/stations-recipes.md)。
- **锻造队列与批量锻造** — 耗时配方进入队列倒计时，离线也照常计时；`[次数 ±]` 按钮或 Shift 一路连造。详见 [锻造界面与队列](02-server-guide/forge-gui-queue.md)。
- **图纸与锻造等级** — 图纸可以盖在任意物品上；锻造等级、经验曲线、熟练度公式、反刷经验。详见 [图纸与锻造等级](02-server-guide/blueprints-forge-level.md)。
- **品质与柔性投料** — 按投料的品质、数量、配比、锻造等级、职业等级算分，决定品质档和属性倍率。详见 [品质与柔性投料](02-server-guide/quality-flexible-recipes.md)。
- **重铸 / 修复 / 鉴定 / 拆解** — 每种都能做成独立的「配方墙」工作台，也能 `/qf hand` 直接对主手操作；重铸支持保底、失败率、保强化星级。详见 [重铸](02-server-guide/reforge.md) 等页。
- **背包里直接用** — 重铸石 / 修复石 / 拆解锤拿起来点一下装备就生效（PDC 标记或身份绑定）。详见 [消耗品](02-server-guide/consumables.md)。
- **组装工作站** — QI 拼装武器的部件组装 / 整把拆回，带耗时队列与部件损坏。详见 [组装工作站](02-server-guide/assembly-station.md)。
- **换皮** — 皮肤令牌一键换外观，附带属性加成与药水效果，可还原。详见 [换皮](02-server-guide/reskin.md)。
- **秦淮工坊总菜单** — 一个界面导航锻造 / 强化 / 宝石 / 鉴定 / 重铸 / 修复 / 拆解，手持装备时能用的入口自动发光。详见 [工坊总菜单](03-workshop-immersive/workshop-hub.md)。
- **沉浸式锻造** — 多方块锻炉 + 锻砧 + 锻造锤、节奏判定、炉温 / 火候、逐锤属性飘字、物主与领地保护。详见 [锻砧与锻造锤](03-workshop-immersive/anvil-forge-hammer.md)。
- **开放接口** — `QinhForgeAPI`、8 个事件、PlaceholderAPI、QI 动作 `forge:open` / `forge:assemble`。详见 [开发者文档](04-developer/api.md)。

---

## ⚠️ 运行环境要求

| 项 | 要求 |
|---|---|
| 服务端 | Paper / Purpur **1.21.11+** |
| Java | **25+** |
| 硬依赖 | **QinhCoreLib**（必须先装，否则 QF 不启用） |
| 可选软依赖 | QinhItems、QinhStrengthen、QinhClass / MMOCore、MMOItems / MythicLib、Vault、PlaceholderAPI、QinhSkills、MythicMobs；QinhGems、CraftEngine / ItemsAdder / Nexo 在运行时自动识别 |

> QF 自己**不造物品、不造 NPC**：材料和产物是谁家的物品就交给谁（通过 QCL 物品引用）；装备的 lore 渲染归 QinhItems 管，QF 只往 QI 物品里写一层 `forge` 数据。详见 [核心概念](01-getting-started/core-concepts.md)。

---

## 📌 文档约定

- 形如 `qinhforge.use`、`immersive.strike-stats`、`QinhForgeAPI` 的是**权限节点 / 配置键 / 代码标识符**，请原样照抄，**大小写敏感**。
- 形如 `🖼️ [图片占位]` 的段落是**留给你后续补图的位置**，已标注建议文件名（放到 `assets/` 目录）。
- 所有 YAML 路径默认相对于 `plugins/QinhForge/`。
- 玩家可见的提示文案在 `lang/<语言>/*.yml`（内置 `zh_cn` 与 `en_US`，语言跟随 QinhCoreLib 的语言设置）。
