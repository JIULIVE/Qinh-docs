# 对接 QinhCoreLib

> 上一页：[对接 MythicMobs](mythicmobs-integration.md)　·　下一页：[对接 QinhClass](qinhclass-integration.md)

QinhCoreLib（QCL）是 QS 的**唯一硬依赖**。QS 不自己实现属性、数据库、脚本引擎，全部借用 QCL。本页列出 QS 用到了 QCL 的哪些能力，以及服主需要在 QCL 那边配置什么。

---

## 一、QS 用到的 QCL 能力

| QCL 能力 | QS 用它做什么 | 服主需要做的 |
|---|---|---|
| **施法事件**（`QISkillUseEvent`） | 所有施法来源的统一入口 | 无 |
| **动作 handler** | 向 QinhItems 注册 `qinhskills:cast` | 确保全服只有一份 QCL |
| **属性系统** | 冷却缩减、消耗缩减、`attr_` 条件、参数表达式、MM 变量、`buff` 动作、吟唱减速 | 在 QCL 里配置属性来源（装备、职业等） |
| **伤害类型** | 按 `damage_type` 结算 MM 技能伤害 | 无（可调 QCL 的增伤 / 减免属性） |
| **攻击结算事件** | 命中减冷却（`on_hit`） | 无 |
| **数据库** | 存放玩家技能档案（表 `qs_profiles`） | 在 QCL 配置 SQLite 或 MySQL |
| **脚本引擎** | `pre_js` / `post_js`，命名空间 `qinhskills` | 确保 QCL 的 JavaScript 可用 |
| **组队桥** | 自动索敌跳过队友、`mmoCanTarget` 条件 | 装了组队插件（如 QinhClass）即可 |
| **占位符桥** | 注册 `%qinhskills_*%` | 装 PlaceholderAPI |

---

## 二、属性

QS 会读取玩家在 QCL 属性系统里的**总值**（装备、职业、增益全部加起来后的值）。

### QS 有特殊用途的属性

| 属性键 | 用途 |
|---|---|
| `cooldown_reduction` | 技能冷却缩减，上限 0.9 |
| `cost_reduction` | 资源消耗缩减，上限 0.9 |
| `movement_speed` | 吟唱 / 前摇期间被临时减速（`channel.movement_slow`） |

### 在技能里使用任意属性

| 位置 | 写法 | 示例 |
|---|---|---|
| 条件 | `attr_<属性键>` | `"attr_magic_attack:>=100"` |
| 参数表达式 | 直接写属性键 | `damage: "=20 + magic_attack * 0.5"` |
| MM 技能 | `<skill.var.<属性键>>` | `<skill.var.magic_attack>` |
| 内联动作 | `buff` 加临时属性 | `"magic_attack;50;flat;10;burst"` |

属性有哪些、怎么自定义，见 [QinhCoreLib 属性系统](../../QCL/02-server-guide/attribute-system.md)。

---

## 三、伤害类型

技能的 `execution.damage_type` 决定这次施法中 MM 造成的伤害按哪种类型结算：

| 写法 | 类型 | 吃哪类属性 |
|---|---|---|
| `physical` / `物理` | 物理 | `physical_damage`、物理暴击等 |
| `magic` / `法术` | 法术 | `magic_attack`、`magic_damage`、法术暴击等 |
| `skill` / `技能`（默认） | 技能 | `skill_attack`、`skill_damage`、技能暴击等 |
| `true` / `真实` | 真实 | `true_attack`、`true_damage`，穿透防御 |
| `projectile` / `远程` | 远程（投射物） | 投射物相关属性 |

具体公式由 QCL 决定，见 [QinhCoreLib 属性系统](../../QCL/02-server-guide/attribute-system.md)。

---

## 四、数据库

QS 的玩家档案（解锁、等级、技能槽、资源、变量、冷却、充能）存在 QCL 的数据库连接里，表名 `qs_profiles`。QS 本身**没有**数据库配置项：

- QCL 用 SQLite → QS 数据也在那个 SQLite 文件里；
- QCL 用 MySQL → 多个子服共用同一个库时，玩家技能档案自动跨服共享。

数据库未就绪时 QS 会进入「降级模式」：玩家档案只存在内存，下线即丢失，后台会有警告。详见 [数据存储](../04-开发者/数据存储.md)，QCL 侧配置见 [QinhCoreLib 数据存储与占位符](../../QCL/04-开发者/数据存储与占位符.md)。

---

## 五、脚本

`pre_js` / `post_js` 由 QCL 的 GraalJS 引擎执行。QS 注册了命名空间 `qinhskills`，对应目录 `plugins/QinhSkills/scripts/`。写法见 [脚本](../02-server-guide/scripting.md)，引擎本身见 [QinhCoreLib 脚本入门](../../QCL/02-server-guide/scripting-intro.md)。

---

## 六、给开发者：施法事件与 handler

其它插件想「像 QinhItems 一样」触发 QS 技能，有两条路：

1. 调用 QS 的 API（推荐，见 [API](../04-开发者/API.md)）；
2. 通过 QCL 的技能桥发出 `QISkillUseEvent`（QS 以 `NORMAL` 优先级监听）。

QCL 侧的接口说明见 [QinhCoreLib 动作与技能桥](../../QCL/04-开发者/动作与技能桥.md)。
