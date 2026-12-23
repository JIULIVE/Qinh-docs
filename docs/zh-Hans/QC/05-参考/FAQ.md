# FAQ

> 上一页：[诊断与排错](troubleshooting.md)　·　下一页：[术语表](glossary.md)

### 不装 QinhSkills 能用吗？

能。职业、等级、经验、属性点、技能树、副职业、组队、加成都不依赖 QS。缺 QS 时，技能解锁 / 技能槽 / 技能等级没有执行端；资源池由 QC 自己维护数值，但没有技能去消耗它。

### 一个玩家能同时有几个职业？

同一时间只有一个"当前职业"。但每个职业的等级、经验、技能点各自保存，换回去不会归零（换职惩罚只扣旧职业当前级内的一部分经验，见 [转职与换职](../02-server-guide/class-change.md)）。

### 怎么做"转职"（战士 → 狂战士）？

在目标职业的 `requirements.classes` 里写前置职业与等级（如 `warrior: 30`），再配上 `tier`。默认 `classes.yml` 里的 `berserker` 和 `archmage` 就是现成示范。

### 怎么让玩家只能选一次职业？

开启 [职业点](../02-server-guide/class-change.md#class-tokens)：`class-tokens.enabled: true`、`cost: 1`、`start: 1`。玩家用完唯一的职业点后就不能再转职，之后由管理员 `/qclass classtokens` 发放。

### 属性点和 QCL 属性是什么关系？

QC 不自己算伤害。玩家在属性面板加的"力量 / 敏捷"等主属性，会按 `primary-stats.yml` 换算成 QCL 属性（如 `physical_damage`），以来源 `qinhclass_attributes` 写入 QCL。最终战斗结算由 QCL 属性系统负责。见 [属性点与主属性](../02-server-guide/attribute-points.md)。

### 职业自带的属性成长写在哪？

`classes.yml` 每个职业的 `stats` 段，用 `{ base, per-level }` 等写法随等级成长，以来源 `qinhclass` 写入 QCL。见 [职业定义](../02-server-guide/class-definitions.md)。

### 我已经有 Parties / mcMMO 的队伍了，还要用 `/qparty` 吗？

不用。把 `party.backend` 设成 `parties` / `mcmmo` / `heroes`，或 `auto`，QC 会直接读取外部插件的队伍做经验分享和组队加成，内置 `/qparty` 自动禁用。改完要重启。

### 怎么发双倍经验周末？

默认 `boosters.yml` 已经带了 `xp_2x`（`exp-multiplier: 2.0`，默认 48 小时），控制台执行 `/qbooster start xp_2x` 即全服开启。见 [加成 Booster](../03-party-progression/boosters.md)。

### 投票 / 副本通关怎么给职业经验？

控制台 `qclass addexp {player} <数量>`。`exp.yml` 里 `trigger: command` 的经验源只能由插件代码调用 `QinhClassAPI.fireExp` 触发，单纯配置无法生效。

### QinhGems 的职业纹能按职业限制吗？

可以，在纹脉的 `conditions` 里用 `%qinhclass_class_id%` 做条件，例如 `%qinhclass_class_id% == warrior`。注意用 `class_id` 而不是 `class`：后者返回带颜色码的显示名。见 [生态对接](../04-developer/ecosystem-integration.md)。

### 换职业后背包里的职业武器还能用吗？

QC 本身不限制物品。需要"只有某职业能用"的装备，在 QinhItems 物品的使用限制里读 QC 的职业 / 等级，见 [生态对接](../04-developer/ecosystem-integration.md)；物品 lore 的显示也归 QI 管。

### 数据存在哪？能迁移吗？

存在 QCL 数据库的 `qc_*` 表里，跟随 QCL 的数据库配置；迁移时连同这几张表一起搬即可。见 [数据存储](../04-developer/data-storage.md)。

### 玩家离线时能改他的等级吗？

可以，用 `/qclass offline <玩家> level <等级>`。见 [命令大全](commands.md#offline)。
