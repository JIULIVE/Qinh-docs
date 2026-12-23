# QinhSkills（QS）官方文档

> **秦淮技能运行时** — 为 Paper / Purpur **1.21.11+**、**Java 25+** 打造的「技能大脑」。
>
> 当前版本：**1.0.0**　·　别名：**/qs**（`/qskills`、`/qskill`）　·　硬依赖：**QinhCoreLib**

---

QinhSkills（下称 **QS**）是秦淮 RPG 生态里的**技能引擎**。它只管一件事：**玩家这一下操作，能不能放技能、放哪个、放之前要过哪些关**——解锁、冷却、充能、全局冷却、资源消耗、释放条件、自动索敌、连招、吟唱读条、开关技能、被动触发，全部由 QS 判定。

QS **故意不画粒子、不算伤害、不做位移**。真正「放出来是什么样」交给 **MythicMobs（MM）** 执行；伤害数值交给 **QinhCoreLib 属性系统**（或 AttributePlus 等属性插件）结算。只想发提示、放音效、给自己上个增益的小技能，可以用 QS 自带的**内联动作**，连 MM 都不用写。

> 一句话记住分工：**物品负责「按下」，QS 负责「能不能放」，MythicMobs 负责「放出来啥样」，属性系统负责「打多少」。**

🖼️ **[图片占位]** 一张展示技能释放（右键武器 → 动作栏提示 → MM 火焰特效）的连续截图　·　建议 `assets/hero-skill-cast.png`

---

## 📖 这份文档怎么读

文档按**读者角色**分区。先确认你是谁，再从对应入口进入：

| 我是… | 从这里开始 | 你会学到 |
|---|---|---|
| 🆕 **第一次接触 QS** | [概览](01-getting-started/overview.md) → [安装](01-getting-started/installation.md) → [5 分钟上手](01-getting-started/quick-start.md) | QS 是什么、怎么装、怎么放出第一个技能 |
| 🧠 **想搞懂一次施法到底经历了什么** | [核心概念](01-getting-started/core-concepts.md) · [施法管线](02-server-guide/cast-pipeline.md) | 输入 → 技能图 → 门控 → 执行 → 后处理 |
| 🛠️ **服主 / 写技能的** | [技能文件结构](02-server-guide/skill-file-structure.md) → [技能定义全字段](02-server-guide/skill-definition-fields.md) | 用 YAML 写技能：触发、目标、冷却、消耗、条件… |
| 🎬 **想做连招 / 蓄力 / 开关 / 被动** | [技能图与连招](02-server-guide/graph-combos.md) · [施法模式与吟唱](02-server-guide/cast-modes-channeling.md) · [被动技能](02-server-guide/passive-skills.md) | 进阶玩法逐个拆解 |
| 🔓 **管玩家能用哪些技能** | [技能解锁与档案](02-server-guide/unlocking-profiles.md) · [武器技能自动解锁](02-server-guide/weapon-skill-auto-unlock.md) | 解锁 / 上锁 / 等级 / 技能槽，拿到武器即学会技能 |
| 🔌 **要把技能接到物品 / 职业上** | [对接总览](03-integration/integration-overview.md) | QinhItems 原生动作、MythicMobs、QinhClass、命令桥 |
| 💻 **插件开发者** | [API](04-developer/api.md) · [事件](04-developer/events.md) | `QinhSkillsAPI`、施法事件、占位符、数据存储 |
| 📚 **查命令 / 配置 / 报错** | [命令](05-reference/commands.md) · [配置文件](05-reference/config-file.md) · [诊断排错](05-reference/troubleshooting.md) | 命令树、`config.yml` 全键、结果码、FAQ |

不确定某个术语（如「技能图」「门控」「连招窗口」「直放」），随时翻 [术语表](05-reference/glossary.md)。

---

## ✨ 核心特性一览

- **统一施法管线** — 物品按键、命令、API、按键槽、被动事件，全部汇入同一条管线：输入归一 → 状态机 → 技能图 → 执行计划 → 门控 → 执行 → 后处理。详见 [施法管线](02-server-guide/cast-pipeline.md)。
- **门控（Gate）** — 解锁、冷却 / 充能、冷却组、全局冷却（GCD）、资源、生命 / 饱食度 / 物品代价、冲突组、声明式释放条件，逐项校验，任一不过即拦下并提示原因。详见 [冷却充能 GCD 与冲突](02-server-guide/cooldown-charges-gcd-conflicts.md)、[消耗条件与变量](02-server-guide/cost-conditions-variables.md)。
- **自动索敌** — `LOOK / NEAREST / FARTHEST / LOWEST_HP / HIGHEST_HP / RANDOM / AREA`，可限范围、夹角、视线、目标类型与数量，选好的目标作为 MM 的 `@Target` 传入。详见 [目标与索敌](02-server-guide/targeting.md)。
- **技能图与连招** — 每个技能一张图：按什么键、在什么状态下走哪个节点；`combos` 定义「右→右→左」这类输入序列触发终结技。详见 [技能图与连招](02-server-guide/graph-combos.md)。
- **三种施法模式 + 前摇** — `instant` 瞬发 / `channel` 吟唱读条 / `toggle` 开关（可持续扣费），另有可打断的前摇 `cast_delay_ticks`。详见 [施法模式与吟唱](02-server-guide/cast-modes-channeling.md)。
- **22 种被动触发** — 受伤、攻击、击杀、低血、周期、射箭、弹射物命中、进出战斗、穿脱装备、挖掘、放置、进食……带概率、限流与防重入。详见 [被动技能](02-server-guide/passive-skills.md)。
- **技能档案** — 每个玩家的解锁、等级、技能槽、资源、冷却、充能、变量，存进 QinhCoreLib 数据库（SQLite / MySQL）。详见 [技能解锁与档案](02-server-guide/unlocking-profiles.md)。
- **武器技能获得即解锁** — 拿到带技能的 QinhItems 物品（含组装武器的部件技能）就永久学会；手持触发时即使尚未解锁也直接放行。详见 [武器技能自动解锁](02-server-guide/weapon-skill-auto-unlock.md)。
- **内联动作** — 消息、动作栏、标题、音效、药水、临时属性增益、命令、写变量、串接技能、延迟、条件分支、权重随机、聊天输入捕获，不写 MM 也能做简单技能。详见 [内联动作](02-server-guide/inline-actions.md)。
- **MythicMobs 执行桥** — 自动给每个技能生成 MM 占位技能，开箱即可验证链路；**你写了同名 MM 技能就用你的，绝不覆盖**。技能参数、属性快照、目标全部注入 MM。详见 [对接 MythicMobs](03-integration/mythicmobs-integration.md)。
- **可观测** — `/qs list`、`/qs info`、`/qs protocol`、`debug` 全链路 trace、内置 `/qs test` 自检；PlaceholderAPI 暴露冷却 / 充能 / 资源 / 吟唱进度给 HUD。详见 [占位符](04-developer/placeholders.md)、[诊断排错](05-reference/troubleshooting.md)。

---

## 🗺️ 完整目录

完整章节导航见**左侧侧边栏**，或从 [入门 → 概览](01-getting-started/overview.md) 开始逐章阅读。

---

## ⚠️ 运行环境要求

| 项 | 要求 |
|---|---|
| 服务端 | Paper / Purpur **1.21.11+** |
| Java | **25+** |
| 硬依赖 | **QinhCoreLib**（必须先装，否则 QS 不启用） |
| 可选软依赖 | **MythicMobs**（技能表现）、**QinhItems**（物品触发、武器技能解锁）、**PlaceholderAPI**（占位符）、**AttributePlus**（伤害数值，可选） |

> 没装 MythicMobs 也能启动：门控照常判定，但需要 MM 执行的技能会以「技能释放失败」告终，只有纯内联动作技能能放。装上 MM 后，QS 会自动生成占位技能，触发时聊天栏出现 `[QinhSkills] 技能名` 就说明链路通了。详见 [安装](01-getting-started/installation.md)。

---

## 📌 文档约定

- 形如 `qinhskills:cast`、`target.mode`、`RIGHT_CLICK`、`QinhSkillsAPI` 的是**代码标识符 / 配置键 / 枚举值**，请原样照抄，**大小写敏感**（枚举值读取时不分大小写，但建议统一大写）。
- 形如 `🖼️ [图片占位]` 的段落是**留给你后续补图的位置**，已标注建议文件名（放到 `assets/` 目录）。
- 代码块里的中文是**注释 / 说明**，真正写进 YAML 的请保留键名英文。
- 技能文件默认在 `plugins/QinhSkills/skills/<分类>/`，技能图在 `plugins/QinhSkills/graphs/<分类>/`，MM 技能在 `plugins/MythicMobs/skills/`。
- 时间单位：键名带 `_ms` 的是**毫秒**，带 `_ticks` 的是**游戏刻**（20 tick = 1 秒），`_seconds` 是秒。
