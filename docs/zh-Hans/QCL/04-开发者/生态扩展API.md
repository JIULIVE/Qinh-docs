> 上一页：[多方块结构与放置追踪](structures-placed-blocks.md)　·　下一页：[术语表](../05-reference/glossary.md)

# 🧷 生态扩展 API（1.4.0）

1.4.0 为秦淮各插件（QI / QF / QSt / QG / QC / QS）之间的互通补了一批「小而专」的公共接口。它们都放在 QCL 里，好处是：任何一个插件都可以调用，另一方没装时安全降级，彼此之间不需要直接依赖。

> 本页只列对外能力与入口，参数细节以源码 KDoc / 方法签名为准。战斗相关的见 [战斗事件与伤害 API](combat-events-damage-api.md)，多方块与放置追踪见 [多方块结构与放置追踪](structures-placed-blocks.md)。

---

## 💎 QinhGemsBridge — 宝石插件桥

包：`com.qinhuai.corelib.gems`。反射对接 QinhGems 的 `com.qinhuai.gems.api.QinhGemsAPI`；QG 没装时 `isAvailable()` 为 false，其余方法返回空 / false。

| 能力 | 方法 |
|---|---|
| 状态 | `isAvailable()`、`invalidate()`（QG 重载后清缓存） |
| 读插槽 | `hasSocketData(item)`、`readSockets(item)`（颜色、宝石 uuid、是否破损）、`readMounted(item)`、`mountedGemCount(item)`、`hasMountedGems(item)` |
| 宝石本身 | `isGem(item)`、`gemId(item)`、`gemLevel(item)`、`applyGemLevel(item, level)`、`gemMaxLevel(item)`、`gemDisplay(id)`、`gemColor(id)`、`allGemIds()`、`knownColors()`、`socketTypes()` |
| 属性 | `mountedStatLines(item, gemUuid)`、`mountedStatTotals(item)`、`canMergeStats()` |
| 拆解 / 转移 | `salvage(item, player)`（返回 `NOT_INSTALLED` / `NO_GEMS` / `UNSUPPORTED` / `FAILED` / `OK` + 宝石列表）、`transferSocketData(from, to[, enchantsPreserved])`、`remountGemsTo(player, from, to[, …])`、`carrySockets(from, to[, …])`、`addSocket(item, color)` |
| 重铸 | `reforgeGem(player, item)`、`reforgePreviewRows(item)` |
| 附魔 | `stripGemEnchants(item)`、`reapplyGemEnchants(item)` |

> 例：QSt 强化宝石时用 `gemMaxLevel` 取 QG 配置的等级上限；QF 拆解装备时用 `salvage` 把镶嵌的宝石退给玩家。

---

## 🎨 皮肤（换外观）工具

包：`com.qinhuai.corelib.skin`。给「外观 / 幻化」类玩法用：把一件装备的外观换成另一件物品的模型，同时附带属性加成或药水效果，并且能还原。

- `SkinDefinition.parse(id, section)`：从 YAML 读皮肤定义。字段：`display`、`model`（模型来源物品引用）、`bonuses`（`属性:最小[:最大[:运算]]`）、`buffs`（`药水:等级`）、`prefix` / `suffix`、`icon`、`codex-hidden`、`description`（或 `lore`）。
- `SkinApplier.apply(item, def)`：返回套好皮肤的新物品（失败为 null），原材质 / CustomModelData / item_model / 名字备份进 PDC；`reapply(item)` 重刷模型；`revert(item)` 返回还原后的物品；`resolveModelStack(ref)` 解析模型来源物品。
- `SkinPdc`：`hasSkin` / `appliedId` / `read` / `clear`，`protectNamespacedKeys` 供其它插件在重写物品时保留皮肤数据。

---

## 🧱 IconMenu / MenuIcon — 图标菜单解析

包：`com.qinhuai.corelib.menu`。各插件的 GUI 配置格式统一用它解析：

```yaml
my_menu:
  title: "&8强化大厅"
  layout:            # 字符布局，几行就是几行高；也可以写模板名引用已有布局
    - "#########"
    - "#  S  D #"
    - "#########"
  icons:
    border: { char: "#", material: GRAY_STAINED_GLASS_PANE }   # 也可用 slot: "*" 铺满空位
    strengthen: { char: "S", material: ANVIL, name: "&e强化", lore: ["&7点击进入"] }
```

图标位置可写（可叠加）：`char`（或 `chars`）对应 layout 里的字符（空格不占位）、`slot` / `slots`（数字或区间）、`slot: "*"`（填充）。尺寸优先级：`rows` > layout 行数 > `size`。另可写 `text:` 段存放自定义文本。

`IconMenu.parse(id, section, defaultTitle, defaultSize, templates)` → `IconMenu`（`icon(name)`、`slot(name)`、`slots(name)`、`fillIcon()`、`byType(type)`、`staticIcons()`、`overlayOn(base)` 合并模板）。`MenuIcon` 支持材质 / 物品引用、名字、lore、CustomModelData、数量、发光、玩家头 / 贴图、ItemFlag、无法破坏、点击命令。

> 具体图标键名以各插件 GUI 配置的注释为准；上例仅示意结构。

---

## 🖐️ ItemInteractionRegistry — 「拿着物品点物品」

包：`com.qinhuai.corelib.item.interaction`。玩家在背包里**拿着一个物品（光标）左 / 右键点另一个物品**时的统一分发（例如拿宝石点装备镶嵌、拿符咒点装备）：

```kotlin
ItemInteractionRegistry.register(object : ItemInteractionHandler {
    override val id = "mygems:socket"
    override val priority = 50          // 越小越先问
    override fun tryHandle(event: InventoryClickEvent, player: Player, cursor: ItemStack, target: ItemStack): Boolean {
        if (!isMyGem(cursor)) return false
        // ...处理，必要时 event.isCancelled = true
        ItemInteractionSupport.consumeCursor(event, cursor, 1)
        return true                       // true = 已处理，后面的处理器不再询问
    }
})
```

第一次注册时 QCL 才挂监听；只处理普通左键 / 右键。

---

## 📋 ItemCraftProfileManager — 物品成长档案

包：`com.qinhuai.corelib.item.craft`。让强化 / 锻造插件读到**别家物品插件**里定义的「这件装备能怎么强化 / 重铸」：

- `ItemCraftProfileManager.profileOf(item)` → `Map`（先用 `ItemSourceManager` 识别物品来源，再交给 id 相同的 `ItemCraftProfileSource`），`profileOf(item, "strengthen")` 取某一段；结果按物品缓存（最多 256 条，注册 / 注销来源时清空）。
- 内置来源 `MMOItemsCraftProfileSource`：从 MMOItems 的升级模板读出 `strengthen`（`max_star`、`template`、每级属性）与可重铸属性 `reforge.rerollable`。
- 自定义来源：实现 `ItemCraftProfileSource`（`id`、`isAvailable()`、`profileOf(stack)`）后 `register`。

---

## ⚙️ MMOItems / MythicMobs 桥新增

- `MMOItemsManager`：`isUnidentified` / `identify`（鉴定）、`canUpgrade` / `upgradeLevel` / `upgradeSuccessChance` / `upgradeDestroysOnFail` / `applyUpgrade`（升级）、`reforge(player, item)` / `reforgePreviewRows(item)`（重铸与预览）。
- `MythicMobsBridge.castSkill(caster, skillName)`：让实体施放一个 MM 技能。

---

## 🎭 CustomModelBridge — 模型桥（ModelEngine / BetterModel）

包：`com.qinhuai.corelib.model`。

```kotlin
val model = CustomModelBridge.spawn(entity, engine = "bettermodel", modelId = "golem", animation = "idle")
model?.playAnimation("attack")
model?.remove()
```

- `engine` 可写 `modelengine` / `meg` / `me`、`bettermodel` / `bm`；不写（null）时先试 ModelEngine 再试 BetterModel。
- `anyAvailable()` / `isAvailable(type)` 检查可用性。BetterModel 也可以直接用 `BetterModelManager.spawnModel / removeModel`。

---

## 🗄️ 数据与工具的小更新

| 入口 | 1.4.0 变化 |
|---|---|
| `KvStore.putIfPresent(ns, owner, key, value)` | 只更新已存在的行，不插入；多服下「只改不复活」 |
| `KvStore.removeIfPresent(ns, owner, key)` | 原子条件删除，返回是否真的删到了行；多服共享数据库时可当作「抢占闸」避免重复结算 |
| `DatabaseManager` | MySQL 走 HikariCP 连接池；批量写入按每 500 条分块执行 |
| `MapCodec` | 新编码每行 `Base64(键)<Tab>Base64(值)`，读取兼容旧的 `键=Base64(值)` 格式 |
| `ItemMetadata.edit(item) { … }` | 一次 `itemMeta` 读写里批量 set / get / remove PDC，含 `setString` / `setInt` / `setLong` / `setDouble` / `setBoolean` |
| `ExpressionEngine` | 新函数 `min` / `max` / `clamp` / `round` / `avg` / `pow` / `sign`；编译结果缓存（最多 512 条）；没传的变量按 0 处理 |
| `NumberUnits.format(value)` | 按 `config.yml` 的 `number-units` 缩写大数字，可传自定义小数字格式 |
| `EconomyBridge` | 新增 CoinsEngine 提供者（id `coinsengine`）；负数金额返回 `INVALID_AMOUNT`；0 金额直接成功 |

---

## 🌉 技能桥（QI → QS）新增

- `TriggerType` 新增 `ON_DAMAGE`（别名 `combat_damage` / `damage_event` / `hurt`）、`ON_HIT`（`combat_hit` / `hit_event` / `damage_taken`）、`ON_KILL`（`kill_event` / `entity_death`）、`TICK`（`periodic` / `interval`）。
- `QISkillUseEvent.extraParams`：从动作 payload 的 JSON 里解析 `"params": { ... }` 块得到的键值（字符串），供技能读取额外参数。
- `QinhActionHandler.asyncSafe`：默认 `false`，声明处理器是否可在异步线程调用。

详见 [动作与技能桥](actions-skill-bridge.md)。
