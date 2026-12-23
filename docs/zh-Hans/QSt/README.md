# QinhStrengthen（QSt）官方文档

> **秦淮装备强化引擎** — 为 Paper / Purpur **1.21.11+**、**Java 25+** 打造的「已有装备成长」系统：强化升星、词条成长、经验强化、传承、分解与进化。
>
> 当前版本：**1.0.0**　·　别名：**/qst**（全称 `/qinhstrengthen`）　·　硬依赖：**QinhCoreLib**

---

QinhStrengthen（下称 **QSt**）只做一件事：**让玩家手里已有的装备变强**。它不造新物品（那是 QinhForge 的事），而是在装备上叠加「强化星级 + 词条成长」数据：+1、+2……+15，每升一级随机给几条属性涨数值；失败可能掉星、破损甚至摧毁；还能攒经验升星、把旧装备的星级传给新装备、把强化过的装备分解回收材料，或者在星级达标后**进化**成另一件全新的装备。

强化有**两条互不嵌套的路线**，服主按服务器风格选：

- **界面路线** —— 主城铁匠 NPC（Citizens / Typewriter 绑命令）或 `/qst open` 打开强化界面，拖入装备点「强化」；
- **沉浸路线** —— 生存玩家自己搭「强化台」多方块，把装备摆上铁砧，拿**锻造锤**一锤一锤敲出来，每一锤都有属性飘字。

进化同理：**界面进化**（`/qst evolve`、NPC）与**进化祭坛**（搭进化台、主持仪式）并存，由服主一键切换。

> 🖼️ **[图片占位]** 一张展示 QSt 的拼图：左「强化界面 +7 → +8」 中「强化砧上锻造锤敲击、飘字 +3 攻击力」 右「进化祭坛上悬浮旋转的装备」　·　建议 `assets/hero-strengthen-showcase.png`

---

## 📖 这份文档怎么读

文档按**读者角色**分区。先确认你是谁，再从对应入口进入：

| 我是… | 从这里开始 | 你会学到 |
|---|---|---|
| 🆕 **第一次接触 QSt** | [入门 → 概览](01-getting-started/overview.md) → [安装](01-getting-started/installation.md) → [快速上手](01-getting-started/quick-start.md) | QSt 是什么、怎么装、怎么让一把原版铁剑强化到 +3 |
| 🛠️ **服主 / 配置者** | [服主指南总览](02-server-guide/server-guide-overview.md) | 配方归属、成功率与失败惩罚、词条成长、经验强化、保底、强化石、界面… |
| ⚒️ **想让玩家亲手敲装备** | [沉浸式强化与进化](03-immersive-evolution/two-routes-overview.md) | 搭强化台、锻造锤节奏、逐锤飘字、进化祭坛仪式 |
| 🧙 **想做 NPC 铁匠** | [铁匠 NPC 与界面路线](03-immersive-evolution/blacksmith-npc-gui-route.md) | Citizens / Typewriter 绑 `qst open`、`qf open strengthen` |
| 💎 **装了 QinhGems / QinhItems** | [宝石与铁砧保护](02-server-guide/gems-anvil-protection.md) · [显示与 lore](02-server-guide/display-lore.md) | 宝石不丢、进化搬宝石、强化词条由 QI 合并显示 |
| 💻 **插件开发者** | [开发者 → API](04-developer/qinhstrengthenapi.md) | `QinhStrengthenAPI`、事件、后端扩展、PAPI 占位符 |
| 📚 **查命令 / 配置项** | [参考手册](05-reference/command-reference.md) | 命令树、权限、`config.yml`、配方字段速查 |
| 🩺 **强化台没反应 / 报错了** | [诊断排错](05-reference/troubleshooting.md) · [FAQ](05-reference/faq.md) | 常见坑与排查顺序 |

不确定某个术语（如「配方 / 档案 Profile」「星级 Star」「词条 Token」「原生引擎 native」「安全星」），随时翻 [术语表](05-reference/glossary.md)。

---

## ✨ 核心特性一览

- **一物一配方** — 物品变量点名或 `applies_to` 绑定，强化台自动识别「这件装备该用哪套强化档案」；QI / MI 物品自带的强化参数也能直接用。详见 [配方归属与档案](02-server-guide/recipe-binding-profiles.md)。
- **库无关原生引擎** — 强化数据写在物品自身 PDC，属性统一走 QinhCoreLib 属性管道；原版、QI、MI、NI、CE 物品都能强化，QSt 单独装也能跑。详见 [核心概念](01-getting-started/core-concepts.md)。
- **星级与成功率** — 基础率 + 逐级衰减、逐级成功率表、品质分档、公式（可写 PAPI 占位符）、上下限夹取。详见 [强化配方基础](02-server-guide/recipe-basics.md)。
- **失败惩罚** — 不惩罚 / 掉星（固定或按区间随机）/ 摧毁 / 破损代替摧毁、安全星、保护材料、死亡掉级、耐久归零降级。详见 [失败惩罚](02-server-guide/failure-penalties.md)。
- **词条成长** — 每级随机强化 N 条词条，线性 / 曲线 / 复利成长、随机区间、高斯分布、品质分档、`flat` / `percent` / `multiply` 三种作用形状、升级随机授予新属性。详见 [词条成长](02-server-guide/stat-growth.md)。
- **经验强化** — 成功攒经验、攒满升星，失败也可给经验；VIP / 活动倍率。详见 [经验强化](02-server-guide/experience-mode.md)。
- **保底与加成** — 硬保底、失败叠加成功率、幸运属性、物品自带成功率、成功石专用槽、增幅材料。详见 [保底与成功率加成](02-server-guide/pity-success-bonuses.md)。
- **强化石与道具** — 光标拿石头点装备即强化；注魂石 / 转化石打开专用界面。详见 [强化石与道具](02-server-guide/stones-items.md)。
- **注魂 · 转化 · 传承 · 分解** — 定向给某条词条 +1、把词条换成别的属性、旧装备星级传给新装备、分解退还材料。详见 [注魂转化与传承](02-server-guide/infuse-convert-inherit.md)、[分解](02-server-guide/deconstruct.md)。
- **沉浸式强化** — 搭强化台，装备摆砧上，锻造锤按节奏敲，完美节奏加成功率，每一锤飘出「锻进去」的属性。详见 [锻造锤敲击](03-immersive-evolution/hammer-strikes.md)。
- **装备进化** — 星级达标后消耗材料进化成新装备（多分支），星级 / 属性 / 宝石一并带过去；界面与祭坛两种方式。详见 [装备进化](03-immersive-evolution/equipment-evolution.md)。
- **游戏内配方编辑器** — `/qst edit <配方>` 图形化改数值、材料、词条池，一键写回文件。详见 [强化界面](02-server-guide/strengthen-gui.md)。
- **开发者友好** — `QinhStrengthenAPI`、4 个事件、可注册自定义后端、PlaceholderAPI。详见 [开发者 → API](04-developer/qinhstrengthenapi.md)。

---

## 🗺️ 完整目录

完整章节导航见**左侧侧边栏**，或从 [入门 → 概览](01-getting-started/overview.md) 开始逐章阅读。

---

## ⚠️ 运行环境要求

| 项 | 要求 |
|---|---|
| 服务端 | Paper / Purpur **1.21.11+** |
| Java | **25+** |
| 硬依赖 | **QinhCoreLib**（必须先装，否则 QSt 自动停用） |
| 可选软依赖 | QinhItems、MMOItems / MythicLib、NeigeItems、AttributePlus、PlaceholderAPI、Vault、Legendinlay；另外还会与 QinhGems、QinhForge、QinhClass 联动 |

> 软依赖缺哪个，对应能力就降级，插件照常启动。最小组合「QinhCoreLib + QinhStrengthen」就能强化原版装备。详见 [安装](01-getting-started/installation.md)。

---

## 📌 文档约定

- 形如 `applies_to`、`immersive.core-action`、`QinhStrengthenAPI` 的是**配置键 / 代码标识符**，请原样照抄，**大小写敏感**。
- 形如 `🖼️ [图片占位]` 的段落是**留给你后续补图的位置**，已标注建议文件名（放到 `assets/` 目录）。
- 代码块里的中文是**注释 / 说明**，真正写进 YAML 的请保留键名英文。
- 所有 YAML 路径默认相对于 `plugins/QinhStrengthen/`。
- 「默认关闭」的功能，文档里都会写明**怎么打开**。测试服刚装好看不到的功能，多半就是默认关闭。
