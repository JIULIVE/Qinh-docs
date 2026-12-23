# API 完整参考

> 上一页：[API 概览与接入](api-overview.md)　·　下一页：[事件大全](events.md)
> 相关：[层与装配](layers-assembly.md) · [Provider 与桥](providers-bridges.md) · [动作处理器开发](handler-development.md)

`com.qinhuai.items.api.QinhItemsAPI`（Kotlin `object`）全部公开方法，按功能分组。签名为 Kotlin 写法，Java 调用请带 `.INSTANCE`。依赖方式与调用约定见 [API 概览](api-overview.md)。

> 通用约定：「不是 QI 物品」时，读方法返回 `null` / 空集合 / `false`；写方法返回 `null`（或带失败码）。写方法会**改动传入的 ItemStack 并返回重建后的新 ItemStack**，请把返回值写回背包。

---

## 1. 识别与定义

| 签名 | 说明 |
|---|---|
| `const val API_VERSION = 1` | API 版本号。 |
| `isQinhItem(item: ItemStack): Boolean` | 物品是否带 QI 的 id 标记。 |
| `getItemId(item: ItemStack): String?` | 取 QI 物品 id；非 QI 物品返回 `null`。 |
| `getDefinition(item: ItemStack): QinhItemDefinition?` | 按物品 id 取当前已加载的定义（模板）；定义被删除时返回 `null`。 |
| `getProviders(item: ItemStack): Map<String, QinhProviderRef>` | 取定义上的 `providers` 载荷（第三方系统数据），见 [Provider 与桥](providers-bridges.md)。 |

---

## 2. 使用限制

```kotlin
data class UseCheckResult(val allowed: Boolean, val reasons: List<String> = emptyList())
```

| 签名 | 说明 |
|---|---|
| `canUse(player: Player, item: ItemStack): UseCheckResult` | 完整使用检查：灵魂绑定（非主人不能用）+ 定义里 `options.restrictions` 逐条判定；只要物品有限制条目，就会抛出 `QinhItemUseCheckEvent` 让其他插件补充判定。拥有 `qinhitems.bypass.restriction` 权限直接放行。`reasons` 是给玩家看的中文原因。 |
| `evaluateNativeRestriction(player: Player, raw: String): Boolean?` | 只判定单条限制字符串（如 `level:30`）。QI 原生能判的返回 `true/false`；不认识的类型、或需要 QinhClass 但 QinhClass 未装时返回 `null`。 |
| `meetsPassiveRequirements(player: Player, item: ItemStack): Boolean` | 被动判定（装备属性是否生效时用）：绑定主人 + 原生限制；`class` / `classlevel` / `attribute` 类限制在 QinhClass 不可用时视为不满足。**不抛事件**。 |

QI 原生认识的限制类型：

| 写法 | 含义 |
|---|---|
| `level:N` | 原版经验等级 ≥ N |
| `permission:节点` | 有该权限 |
| `world:世界名` | 在指定世界（不区分大小写） |
| `biome:a,b` | 在列出的生物群系之一（可带 `minecraft:`） |
| `class:a,b` | 当前职业在列表中（需 QinhClass） |
| `classlevel:N` | 职业等级 ≥ N（需 QinhClass） |
| `attribute:属性id:N` | 该属性已投入点数 ≥ N（需 QinhClass） |
| 其他（如 `faction:xxx`） | QI 不判，交给 `QinhItemUseCheckEvent` 的监听者 |

服主侧写法见 [使用限制与原版保护](../02-server-guide/usage-limits-vanilla-protection.md)。

---

## 3. 灵魂绑定与容器保护

| 签名 | 说明 |
|---|---|
| `isSoulbound(item: ItemStack): Boolean` | 是否已绑定（有主人）。 |
| `getSoulboundOwner(item: ItemStack): UUID?` | 绑定主人的 UUID。 |
| `bindSoulbound(item: ItemStack, owner: Player, level: Int = 0)` | 绑定到玩家，直接改传入物品。非 QI 物品也能绑（会追加一行 `soulbound.lore-format` 配置的 lore）；QI 物品只写数据不重建，绑定行在下一次重建（如 `variables().refresh`）时由 QI 的 lore 排版渲染。 |
| `clearSoulbound(item: ItemStack)` | 解除绑定，直接改传入物品；非 QI 物品会同时去掉那行绑定 lore。 |
| `soulboundOwnerIn(contents: Collection<ItemStack?>): UUID?` | 在一组物品里找第一件绑定物，返回其主人；`soulbound.scan-containers` 开启时会递归扫描潜影盒等容器物品的内部。 |
| `denyContainerBreak(player: Player, contents: Collection<ItemStack?>): Boolean` | 「这组内容里有绑定物 → 不许破坏」的一站式判断：灵魂绑定总开关关闭或玩家有绕过权限时返回 `false`；找到绑定物时给玩家发 `soulbound.messages.container` 提示并返回 `true`。QinhRuins 的战利品容器就用它。 |

> 绑定的服主配置（`config/protection.yml` 的 `soulbound` 段）见 [灵魂绑定与失物找回](../02-server-guide/soulbinding.md)。

---

## 4. 鉴定与损坏

| 签名 | 说明 |
|---|---|
| `isUnidentified(item: ItemStack): Boolean` | 是否处于未鉴定形态。 |
| `setUnidentified(item: ItemStack, unidentified: Boolean): ItemStack?` | 切换未鉴定 / 已鉴定并重建；已是目标状态时原样返回。解封失败返回 `null`。 |
| `identify(item: ItemStack): ItemStack?` | 等同 `setUnidentified(item, false)`。 |
| `buildUnidentified(definitionId: String): ItemStack?` | 造一个未鉴定的物品（数量 1）。 |
| `buildUnidentified(definitionId: String, amount: Int): List<ItemStack>` | 造 `amount` 个各自独立的未鉴定物品。 |
| `isBroken(item: ItemStack): Boolean` | 是否处于「损坏」状态（损坏物品属性不生效）。 |
| `setBroken(item: ItemStack, broken: Boolean): ItemStack?` | 设置损坏标记并重建。 |
| `clearBroken(item: ItemStack): ItemStack?` | 清除本体及（组装成品）已装部件的损坏标记并重建；没有任何变化时原样返回。 |

服主侧说明见 [未鉴定与物品模式](../02-server-guide/unidentified-item-modes.md)。

---

## 5. 耐久与修复

这一组的「耐久」指物品的**原版耐久条**（`max_damage` / `damage` 组件）；`repair` 还会顺带补满软耐久。软耐久、修复材料等服主侧概念见 [耐久与修复](../02-server-guide/durability-repair.md)。

| 签名 | 说明 |
|---|---|
| `getDurabilityMax(item: ItemStack): Int` | 耐久上限：依次取物品自身的 `max_damage`、定义的 `options.max_durability`、部件定义的耐久上限；都没有返回 `0`。 |
| `hasDurability(item: ItemStack): Boolean` | 上限 > 0。 |
| `isDurabilityHard(item: ItemStack): Boolean` | 是否「硬耐久」（耗尽即损坏）。部件定义里耐久模式为 `SOFT` 时返回 `false`，其他情况 `true`。 |
| `getDurability(item: ItemStack): Int` | 当前耐久。 |
| `setDurability(item: ItemStack, value: Int): ItemStack?` | 设置当前耐久（自动夹到 0 ~ 上限）并重建；硬耐久物品降到 0 会被标记为损坏。 |
| `damageDurability(item: ItemStack, amount: Int): ItemStack?` | 扣耐久。 |
| `repairDurability(item: ItemStack): ItemStack?` | 原版耐久补满并重建；硬耐久物品会随之解除损坏。 |
| `repair(item: ItemStack): ItemStack?` | 全面修复：补满软耐久、原版耐久，清除损坏；组装成品连同已装部件一起修复。 |
| `repairAll(item: ItemStack): ItemStack?` | 等同 `repair(item)`。 |
| `repairAll(item: ItemStack, amount: Int): ItemStack?` | 按点数修复（走修复服务，会抛 `QinhDurabilityRepairEvent`，来源 `API`）；`amount <= 0` 时等同 `repair`；修不了时原样返回。 |
| `damagePart(item: ItemStack): ItemStack?` | 「打坏」一件物品：有耐久的把耐久降到 0，没有耐久的直接标记损坏。 |
| `totalDurability(item: ItemStack): IntArray?` | 组装成品的总耐久 `[当前, 上限]`；不是组装成品返回 `null`。 |
| `hasBrokenPart(item: ItemStack): Boolean` | 组装成品是否有已损坏的部件。 |

---

## 6. 属性贡献与自定义属性

「属性贡献」是给**这一件物品**记一笔额外属性（按来源分账），会被战斗层计入装备属性，适合「外部系统给物品加了点属性」这类需求。

| 签名 | 说明 |
|---|---|
| `setAttributeContribution(item, source: String, attributes: Map<String, String>, levelPut: Int? = null, scalePerLevel: Double = 0.0): Boolean` | 记一笔来源为 `source` 的属性（同来源覆盖）。值可写数字或区间（`10-15` / `10~15`）。`levelPut` 为写入时的物品等级（默认取变量 `star`），`scalePerLevel` 不为 0 时，物品等级每比写入时高 1 级，这笔贡献乘以 `1 + scalePerLevel × 差值`。带 `@JvmOverloads`。 |
| `clearAttributeContribution(item, source: String): Boolean` | 删掉一个来源的贡献。 |
| `getAttributeContributions(item): Map<String, Map<String, String>>` | 原始账本：来源 → 属性表。 |
| `getContributionViews(item): List<ContributionLedger.View>` | 账本明细（含 `levelPut` / `scalePerLevel`）。 |
| `getEffectiveContributions(item): Map<String, String>` | 按当前等级缩放、同名属性合并后的最终贡献。 |
| `getContributionLevel(item): Int` | 当前用于缩放的物品等级（变量 `star`，没有则 0）。 |
| `registerStat(stat: ItemStat): Boolean` | 注册自定义属性的渲染 / 合并 / 缩放规则；同 id 先注册者胜出。 |
| `unregisterStat(id: String): Boolean` | 注销自定义属性。 |
| `registeredStatIds(): Set<String>` | 已注册的自定义属性 id。 |
| `resolveItemAttributes(item): List<AttributeEntry>` | 这件物品最终会提供的属性条目（模板 + 词缀 / 内联摇号固化值 + 属性贡献），`AttributeEntry` 是 CoreLib 类型。 |
| `mergesStrengthenStats(): Boolean` | 当前装的 QinhStrengthen 是否支持「强化词条并入 QI 属性行」。QSt 据此决定由谁渲染强化数值。 |

```kotlin
interface ItemStat {                       // com.qinhuai.items.stat
    val id: String
    val displayName: String get() = id
    fun render(value: String): String? = null           // 自定义 lore 行，null = 用默认格式
    fun merge(a: String, b: String): String? = null     // 自定义合并，null = 按数字/区间相加
    fun scale(value: String, factor: Double): String? = null
}
// 便捷实现：SimpleItemStat(id, displayName, renderer, merger, scaler)
```

::: warning 注意
属性贡献只进入**战斗结算**（装备属性），目前不会自动出现在物品 lore 的属性行里。需要显示时，请另外通过变量 / 层补丁让模板 lore 引用。
:::

---

## 7. 技能、宝石、重铸辅助

| 签名 | 说明 |
|---|---|
| `skillIdsOf(item: ItemStack?): Set<String>` | 这件物品带的全部 QinhSkills 技能 id（小写）。来源三处：物品动作表里 `qinhskills:cast` 的载荷、`/qi bindskill` 绑在这一件物品上的技能、组装成品已装部件带的技能（有损坏部件时不算）。QinhSkills 的「武器技能自动解锁」就靠它。 |
| `getGemSocketColors(item: ItemStack): List<String>` | 按定义的 `gem-sockets` 列出每个孔对应的 QinhGems 颜色（映射见 `integrations/gem_socket_types.yml`）。 |
| `reforgePreviewLines(item: ItemStack): List<String>` | 重铸预览行（MiniMessage）：逐条列出可重掷属性的「当前值 → 重铸后范围」。 |
| `reforgePreviewRows(item: ItemStack): List<Map<String, String>>` | 同上的结构化版本：每条含 `name` / `range`，有当前值时还有 `current`。QinhForge 用它按自己的模板拼行。 |
| `generatedAffixes(item: ItemStack): List<Map<String, Any>>` | 随机生成物的词缀记录：每条含 `id`（稳定 UUID）/ `pool` / `lore` / `stats`。非随机生成物返回空表。 |

`skillIdsOf` 识别的载荷写法：JSON 里的 `"skill"` 或 `"id"` 字段（`{"skill":"fireball","level":1}`）、`skill=fireball`，或直接写技能名 `fireball`。套装 `abilities` 里的技能**不**计入。

---

## 8. 装配门面 `assembly()`

| 签名 | 说明 |
|---|---|
| `build(definitionId: String, amount: Int = 1): ItemStack?` | 全新生成：分配随机种子、首摇变量、渲染。id 不存在 / 事件取消 / 材质解析失败返回 `null`。 |
| `compile(definitionId: String, amount: Int = 1): ItemStack?` | 与 `build` 相同。 |
| `rebuild(item: ItemStack): ItemStack?` | 按当前定义重建：保留实例数据（种子、已摇值、覆盖、锁、绑定）与层补丁，只重新渲染。非 QI 物品 / 定义已删除时返回副本。 |
| `reforge(item, protect: Set<String> = emptySet(), keepInBand: Boolean = false, forceMax: Boolean = false): QinhVariableEngine.ReforgeResult` | 重铸：重掷可重掷变量。`protect` 里的键不动；`keepInBand=true` 时只重掷「当前值已不在模板范围内」的键；`forceMax=true` 直接取最大值。被锁定、`reforge-exclude` 里的键不参与。会抛 `QinhItemReforgeEvent` 与 `QinhItemRerollEvent`。 |
| `foreignPluginNamespaces(item: ItemStack): Set<String>` | 物品 PDC 里「非 qinh 开头、也没被忽略」的命名空间列表——即别家插件写过的数据。 |
| `touchedByForeignPlugin(item: ItemStack): Boolean` | 上面的列表非空。 |
| `readLayerPack(item, layerId: String): QinhLayerPatchPack?` | 读一个层补丁。 |
| `layerStack(item): List<QinhLayerPatchPack>` | 读全部已生效层补丁（按 priority 升序）。 |
| `applyLayerPatch(item, pack: QinhLayerPatchPack): Pair<ItemStack?, LayerWriteResult>` | 写入 / 覆盖一个层补丁并重建。见 [层与装配](layers-assembly.md)。 |
| `removeLayer(item, layerId: String): ItemStack` | 删除一个层补丁并重建。 |
| `readLayer(item, namespace)` / `writeLayer(item, snapshot)` | 已弃用，改用 `readLayerPack` / `applyLayerPatch`。 |

```kotlin
data class ReforgeResult(
    val item: ItemStack?,          // 重建后的物品
    val rerolledKeys: Set<String>, // 实际重掷了哪些变量
    val code: InstanceWriteResult, // OK / NOT_QINH_ITEM
    val cancelled: Boolean = false,// 被事件取消
)

enum class LayerWriteResult { OK, NOT_QINH_ITEM, DOMAIN_VIOLATION, PROVIDER_PATCH_FORBIDDEN }
```

---

## 9. 变量门面 `variables()`

| 签名 | 说明 |
|---|---|
| `get(item): Map<String, String>` | 解析后的全部变量（模板 → 实例 → 层 → 运行时覆盖 叠加后的结果）。 |
| `explain(item): Map<String, VariableTrace.Entry>` | 每个变量的来源溯源：最终值、来源（`TEMPLATE` / `INSTANCE` / `LAYER` / `RUNTIME_OVERRIDE`）、路径、owner、历史。 |
| `explainLegacy(item)` | 已弃用，同 `explain`。 |
| `set(item, key, value, owner = "qi_admin"): Pair<ItemStack?, InstanceWriteResult>` | 写一条运行时覆盖并重建。`owner` 必须属于运行时域。 |
| `setAll(item, values: Map<String, String>, owner = "qi_admin"): Pair<ItemStack?, InstanceWriteResult>` | 批量写运行时覆盖。 |
| `lock(item, key, owner): Boolean` | 给变量加锁（锁住后其他 owner 写不进、重铸 / 更新重掷也跳过）。owner 需属于层域或运行时域；已被别人锁住返回 `false`。直接改传入物品，不重建。 |
| `unlock(item, key, owner): Boolean` | 解锁，只有加锁的 owner 能解。直接改传入物品。 |
| `refresh(item): ItemStack?` | 重建（= `assembly().rebuild`）。 |

```kotlin
enum class InstanceWriteResult { OK, NOT_QINH_ITEM, LOCKED_BY_OTHER, DOMAIN_VIOLATION }
```

服主向的变量说明见 [变量引擎](../02-server-guide/variables.md)。

---

## 10. 层门面 `layers()`

| 签名 | 说明 |
|---|---|
| `ids(item): List<String>` | 已生效的层 id。 |
| `has(item, layerId): Boolean` | 是否有这个层。 |
| `read(item, layerId): QinhLayerState?` | 读一个层的状态。 |
| `all(item): List<QinhLayerState>` | 全部层状态。 |
| `string / int / long / double(item, layerId, key)` | 直接读某层某变量并转类型，读不到 / 转不了返回 `null`。 |

```kotlin
data class QinhLayerState(val id: String, val owner: String, val priority: Int, val values: Map<String, String>) {
    fun has(key: String): Boolean
    fun string(key: String): String?
    fun int(key: String): Int?
    fun long(key: String): Long?
    fun double(key: String): Double?
    fun boolean(key: String): Boolean?   // true/yes/on/1 与 false/no/off/0
    fun intOr(key: String, fallback: Int): Int
    fun longOr(key: String, fallback: Long): Long
    fun doubleOr(key: String, fallback: Double): Double
    fun stringOr(key: String, fallback: String): String
}
```

---

## 11. 桥门面 `bridges()`

| 签名 | 说明 |
|---|---|
| `providerSnapshot(item): ProviderSnapshot?` | 物品定义的 providers 不可变快照。 |
| `registerProviderBridge(bridge: QinhProviderBridge)` | 注册 Provider 桥（同 `providerId` 覆盖）。 |
| `registerBridgeHook(id: String, hook: QinhBridgeHook)` | 注册编译钩子，每次物品编译完成后回调。 |
| `parseProviders(snapshot: ProviderSnapshot): Map<String, BridgeParseResult>` | 对快照里每个有对应桥的 provider 调桥的 `parse`。 |

详见 [Provider 与桥](providers-bridges.md)。

---

## 12. 动作门面 `actions()`

| 签名 | 说明 |
|---|---|
| `registerHandler(handler: QinhActionHandler)` | 注册动作处理器（同 `handlerId` 覆盖）。`QinhActionHandler` 是 CoreLib 接口。 |
| `handler(handlerId: String): QinhActionHandler?` | 查已注册的处理器。 |
| `table(itemId: String): ActionTable?` | 按物品 id 取动作表。 |
| `tableForItem(item: ItemStack): ActionTable?` | 按物品取动作表。 |
| `dispatch(player, item, trigger: String): ActionDispatchService.DispatchReport?` | 手动派发物品的某个触发绑定（按绑定 id）：照常走条件、使用限制、`QinhActionTriggerEvent`、冷却、充能、消耗。没有表 / 没有该绑定 / 条件不满足 / 被拦截时返回 `null`。 |
| `reloadTables(): Int` | 重载动作表，返回表数量。 |
| `tableCount(): Int` | 当前动作表数量。 |
| `registerPayloadSchema(handlerId, block: PayloadSchemaBuilder.() -> Unit)` | 给处理器登记载荷结构，让动作编辑器 GUI 能可视化编辑。 |
| `payloadSchema(handlerId): PayloadSchema?` / `hasPayloadSchema(handlerId): Boolean` | 查载荷结构。 |

```kotlin
data class DispatchReport(
    val trigger: String,
    val itemId: String,
    val results: List<Pair<ActionRef, ActionDispatchResult>>,
    val cooldownBlocked: Boolean = false,
    val remainingCooldownMs: Long = 0L,
    val qsCastResult: String? = null,   // qinhskills:cast 的施法结果（QS 回填）
    val consumeBlocked: Boolean = false,
)
```

处理器的写法、载荷 schema 见 [动作处理器开发](handler-development.md)。

---

## 13. 战斗门面 `combat()` → `QinhCombatAPI`

`com.qinhuai.items.combat.api.QinhCombatAPI`，也可以直接调用这个对象。

| 签名 | 说明 |
|---|---|
| `isEnabled(): Boolean` | 战斗模块是否开启（`config/combat.yml` 的 `combat.enabled`，关闭即「纯物品库模式」）。 |
| `swingHitsVanilla(): Boolean` | `combat:swing` 挥击时是否调用原版攻击（`combat.swing.vanilla-hit`）。 |
| `registerAttributeBackend(backend: AttributeBackend)` | 向 CoreLib 注册一个属性后端（全生态共用）。 |
| `activeAttributeBackend(): AttributeBackend` | 当前生效的属性后端。 |
| `refreshEquipmentAttributes(player: Player): Int` | 强制重扫玩家装备并重新应用属性，返回应用的来源数。改了玩家装备数据后调一次。 |

```kotlin
interface AttributeBackend {                 // com.qinhuai.corelib.attribute
    val id: String
    fun isAvailable(): Boolean
    fun apply(entity: LivingEntity, source: String, entries: List<AttributeEntry>): Boolean
    fun remove(entity: LivingEntity, source: String): Boolean
    fun total(entity: LivingEntity, key: String): Double = 0.0
    fun totals(entity: LivingEntity): Map<String, Double> = emptyMap()
}
```

QI 用的属性来源名：装备槽 `qi:equip:<槽位>`（如 `qi:equip:mainhand`）、套装 `qi:set:<套装id>`。后端选择在 QinhCoreLib 的 `attribute.backend` 统一配置，见 [属性系统](../../QCL/02-server-guide/attribute-system.md)。

---

## 14. 类型别名（`api` 包再导出）

为了让你只 `import com.qinhuai.items.api.*`，QI 在 `api` 包里给常用类型起了别名：

```kotlin
// QinhActionBridges.kt
typealias ActionRef               = com.qinhuai.items.action.ActionRef
typealias ActionTable             = com.qinhuai.items.action.ActionTable
typealias ActionTriggerDef        = com.qinhuai.items.action.ActionTriggerDef
typealias QinhActionHandler       = com.qinhuai.corelib.action.QinhActionHandler
typealias QinhActionContext       = com.qinhuai.corelib.action.QinhActionContext
typealias ActionDispatchResult    = com.qinhuai.corelib.action.ActionDispatchResult
typealias QinhActionTriggerEvent  = com.qinhuai.items.action.QinhActionTriggerEvent
typealias QinhActionDispatchedEvent = com.qinhuai.items.action.QinhActionDispatchedEvent
typealias QISkillUseEvent         = com.qinhuai.corelib.action.skill.QISkillUseEvent
typealias QISkillBridge           = com.qinhuai.corelib.action.skill.QISkillBridge

// QinhItemBridges.kt
typealias QinhProviderBridge      = com.qinhuai.items.bridge.QinhProviderBridge
typealias QinhExternalItemResolver = com.qinhuai.items.bridge.QinhExternalItemResolver
typealias QinhBridgeHook          = com.qinhuai.items.bridge.QinhBridgeHook
typealias ProviderSnapshot        = com.qinhuai.items.bridge.ProviderSnapshot
typealias BridgeParseResult       = com.qinhuai.items.bridge.BridgeParseResult
typealias QinhItemCompiledEvent   = com.qinhuai.items.bridge.QinhItemCompiledEvent
```

> Kotlin 的 `typealias` 对 Java 不可见。Java 侧请 import 右边的真实类名。

`api` 包里另有接口 `QinhItemLayerContributor`（自定义层贡献者，见 [层与装配](layers-assembly.md)）和数据类 `QinhLayerState`。

---

## 15. 常用数据类型

### QinhItemInstanceData（`com.qinhuai.items.instance`）

每件物品自己的实例数据，存在物品 PDC 里：

```kotlin
data class QinhItemInstanceData(
    val values: Map<String, String>,         // 生成时摇出的值（含 qi.gen.* 固化值）
    val overrides: Map<String, String>,      // 运行时覆盖
    val overrideOwners: Map<String, String>, // 覆盖键 → owner
    val locks: Map<String, String>,          // 变量锁 键 → owner
    val seed: Long?,                         // 随机种子
    val soulboundOwner: String?,             // 绑定主人 UUID
    val soulboundLevel: Int,
    val unidentified: Boolean,
    val broken: Boolean,
    val durability: Int?,
    val sealed: String?,                     // 未鉴定时被封存的数据
    val contributions: Map<String, Map<String, String>>, // 属性贡献账本
    val contributionMeta: Map<String, ContributionMeta>,
) {
    companion object {
        const val OWNER_QI_CORE  = "qi_core"
        const val OWNER_QI_ADMIN = "qi_admin"
        const val OWNER_QI_UI    = "qi_ui"
        fun read(item: ItemStack): QinhItemInstanceData
        fun write(item: ItemStack, data: QinhItemInstanceData)
    }
}
```

> 提示：直接 `write` 不会重建物品，也绕过了写域检查。外部插件请优先用 `variables()` / `applyLayerPatch` 等公开写法。

### 动作相关（`com.qinhuai.items.action` / CoreLib）

```kotlin
data class ActionRef(val handlerId: String, val payload: String, val meta: Map<String, String> = emptyMap())
data class ActionTriggerDef(val trigger: String, val cooldownMs: Long = 0L, val refs: List<ActionRef> = emptyList(),
                            val conditions: List<String> = emptyList(), val consume: List<String> = emptyList())
data class ActionTable(val itemId: String, val bindings: List<ActionTriggerBinding>) {
    val triggers: Map<String, ActionTriggerDef>
    fun binding(bindingId: String): ActionTriggerBinding?
}

// CoreLib
enum class ActionDispatchResult { HANDLED, NOT_HANDLED, HANDLER_UNAVAILABLE }
data class QinhActionContext(
    val trigger: String, val player: Player, val item: ItemStack, val itemId: String,
    val handlerId: String, val payload: String, val compileEpoch: Long? = null,
    val providerSnapshot: Any? = null, val triggerType: TriggerType? = null, val rawContext: RawSkillContext? = null,
)
```

---

## 16. `QinhItemsAPI` 之外的入口

以下对象不在门面上，但有对外价值：

| 对象 | 用途 |
|---|---|
| `com.qinhuai.items.integration.QinhIntegrationRegistry` | 集成注册表：`registerLayerContributor`、`registerExternalResolver`、`registerProviderBridge`、`registerBridgeHook`、`registerActionHandler` 及对应查询方法。 |
| `com.qinhuai.items.item.QinhItemRegistry` | `create(id, amount)`、`createFromReference("id?unidentified", amount)`（CoreLib 物品源就是调它）、`get(id)`、`allIds()`。 |
| `com.qinhuai.items.combat.api.QinhCombatAPI` | 见第 13 节。 |

---

## 下一步

- [事件大全](events.md) — 生成 / 重建 / 重铸 / 使用 / 耐久等全部事件
- [层与装配](layers-assembly.md) — 层补丁、写域、变量优先级
- [Provider 与桥](providers-bridges.md) — providers 载荷与桥接
