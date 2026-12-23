# FAQ

> 所属：[参考手册](index.md)　·　相关：[诊断排错](troubleshooting.md) · [术语表](glossary.md)　·　返回：[首页](../index.md)

---

### QSt 必须配合 QinhItems 用吗？

不必。QSt 只硬依赖 QinhCoreLib。原生引擎把强化数据写在物品 PDC 上、属性经 QCL 生效，原版物品、MMOItems、NeigeItems、CraftEngine 等物品都能直接强化。装了 QI 会多一些联动（物品自带强化档案、`strengthen:open` 动作、lore 合并）。

### 界面强化和沉浸式强化选哪个？

两条路线**并存、规则完全一样**（同一套配方、成功率、材料、失败惩罚），只是操作方式不同：界面路线是点按钮，沉浸式是搭强化台、拿锤子敲。可以都开，让玩家自己选。见 [两条路线概览](../03-immersive-evolution/two-routes-overview.md)。

### 铁匠 NPC 怎么做？

QSt 不自己造 NPC。用 Citizens 或 Typewriter 建一个 NPC，绑定命令 `qst open`（以玩家身份）即可；需要控制台执行时用 QinhForge 的 `qf open strengthen <玩家>`。见 [铁匠 NPC 与界面路线](../03-immersive-evolution/blacksmith-npc-gui-route.md)。

### 强化后的属性写在哪？会不会被别的插件刷掉？

写在物品 PDC 上（`qinhstrengthen:op.<配方>`），由 QSt 按装备槽位推送给 QCL 属性管道，不改原版属性修饰符。重铸、改名等操作只要保留 PDC 就不会丢；QinhForge 重铸默认会把强化数据迁回产物。

### 一件装备能同时用多套配方吗？

能。每套配方的数据单独存（`op.<配方>`），属性按词条相加。常见组合是一条 `level_up` 强化 + 一条 `infuse` 注魂。

### 强化 lore 的格式在哪改？

- QI 物品：强化 lore 由 **QI 渲染**，在 QI 的 `display.yml` → `strengthen-lore` 段改（例如 `percent` / `multiply` 词条显示成后缀还是折算进数值）；
- 其他物品：QSt 就地改写属性行数字，名字后缀、行末增量、汇总行在 QSt `config.yml` 的 `display` 段改。

见 [显示与 lore](../02-server-guide/display-lore.md)。

### 默认关闭的功能有哪些？怎么开？

| 功能 | 开启方式 |
|---|---|
| 硬保底 | `pity.enabled: true` |
| 物品级成功率 | `item-success-rate.enabled: true` |
| 成功石专用槽 | `success-stone.enabled: true` |
| 二次确认 | `confirm.enabled: true` |
| 操作日志 | `logging.enabled: true` |
| 强化动画 | `gui.animation.enabled: true` |
| 破损代替摧毁 | `fail.broken-instead-of-destroy: true` |
| 需求检查事件 | `requirement-check: true` |
| 装备进化 | `evolution.enabled: true` |
| 未绑定配方对所有物品生效 | `recipes.allow-unbound: true` |
| lore 汇总行 / 行末增量 | `display.show-delta: true` / `display.stat-changes: true` |
| 经验进度写在物品上 | `strengthen-xp.display.on-item: true` |
| 分解 | 在配方里加 `deconstruct:` 段并 `enabled: true` |
| 随机授予新属性 | 配方 `give_random_stats.enabled: true` |

全部改完 `/qst reload`。

### 强化失败会把装备弄没吗？

取决于配方：`fail_mode: keep` 只损失材料；`downgrade` 掉星；`destroy` 摧毁。想要「高风险但不真删装备」，开 `fail.broken-instead-of-destroy: true`，摧毁改为破损（可修复）。见 [失败惩罚](../02-server-guide/failure-penalties.md)。

### 玩家拿强化装备去原版铁砧会怎样？

默认改名、附魔、修耐久放行（原版铁砧会保留左侧物品数据）；把强化装备当右侧材料吃掉、或结果会丢失强化数据时会被拦下。见 [宝石与铁砧保护](../02-server-guide/gems-anvil-protection.md)。

### 进化后强化星级还在吗？

由进化分支的 `keep_star` 决定。镶的宝石在 QinhGems 支持时会按颜色重新镶到新装备上，落不下的退回背包。见 [装备进化](../03-immersive-evolution/equipment-evolution.md)。

### 进化祭坛和进化界面能同时用吗？

能。`evolution.core-action` 只决定「右键进化台核心」做什么（`altar` 祭坛仪式 / `gui` 打开界面）；`/qst evolve`、绑定的进化方块、NPC 始终打开界面。

### 鉴定在哪？

已迁到 QinhForge：`/qf identify` 或锻造台的鉴定入口。QSt 只负责拦截未鉴定物品。

### 怎么做 VIP 双倍强化经验？

在 `strengthen-xp.multiplier.permissions` 里配权限 → 倍率，再给 VIP 组对应权限；全服活动用 `/qst xp multiplier 2.0`。见 [经验强化](../02-server-guide/experience-mode.md)。

### 改了配方需要重启吗？

不需要，`/qst reload` 即可。配方、进化路线、界面、语言、结构蓝图都会重载。

### 可以用 PlaceholderAPI 显示星级吗？

可以，`%qinhstrengthen_held_star%` 等，见 [占位符](../04-developer/placeholderapi-placeholders.md)。
