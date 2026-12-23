# API Reference

> Previous: [API Overview](api-overview.md)　·　Next: [Events](events.md)
> Related: [Layers & Assembly](layers-assembly.md) · [Providers & Bridges](providers-bridges.md) · [Handler Development](handler-development.md)

Every public method of `com.qinhuai.items.api.QinhItemsAPI` (a Kotlin `object`), grouped by purpose. Signatures are in Kotlin; from Java go through `.INSTANCE`. Dependency setup and calling conventions are in the [API Overview](api-overview.md).

> General convention: for "not a QI item", read methods return `null` / empty collections / `false`, and write methods return `null` (or a failure code). Write methods **modify the ItemStack you pass in and return a newly rebuilt ItemStack** — put the return value back into the inventory.

---

## 1. Identification & definitions

| Signature | Description |
|---|---|
| `const val API_VERSION = 1` | API version number. |
| `isQinhItem(item: ItemStack): Boolean` | Whether the item carries QI's id tag. |
| `getItemId(item: ItemStack): String?` | The QI item id; `null` for non-QI items. |
| `getDefinition(item: ItemStack): QinhItemDefinition?` | The currently loaded definition (template) for the item's id; `null` if the definition was deleted. |
| `getProviders(item: ItemStack): Map<String, QinhProviderRef>` | The definition's `providers` payloads (third-party system data). See [Providers & Bridges](providers-bridges.md). |

---

## 2. Use restrictions

```kotlin
data class UseCheckResult(val allowed: Boolean, val reasons: List<String> = emptyList())
```

| Signature | Description |
|---|---|
| `canUse(player: Player, item: ItemStack): UseCheckResult` | Full use check: soulbinding (non-owners can't use) + each entry in the definition's `options.restrictions`. Whenever the item has any restriction entries, a `QinhItemUseCheckEvent` is fired so other plugins can add their own checks. Players with `qinhitems.bypass.restriction` always pass. `reasons` are player-facing (Chinese) messages. |
| `evaluateNativeRestriction(player: Player, raw: String): Boolean?` | Evaluates a single restriction string (e.g. `level:30`). Returns `true/false` for types QI understands natively; `null` for unknown types, or for types that need QinhClass when QinhClass isn't installed. |
| `meetsPassiveRequirements(player: Player, item: ItemStack): Boolean` | Passive check (used to decide whether equipment stats apply): bound owner + native restrictions; `class` / `classlevel` / `attribute` restrictions count as unmet when QinhClass is unavailable. **Fires no event.** |

Restriction types QI understands natively:

| Syntax | Meaning |
|---|---|
| `level:N` | Vanilla XP level ≥ N |
| `permission:node` | Has the permission |
| `world:name` | In the given world (case-insensitive) |
| `biome:a,b` | In one of the listed biomes (`minecraft:` prefix allowed) |
| `class:a,b` | Current class is in the list (needs QinhClass) |
| `classlevel:N` | Class level ≥ N (needs QinhClass) |
| `attribute:attr_id:N` | At least N points invested in that attribute (needs QinhClass) |
| Anything else (e.g. `faction:xxx`) | Not evaluated by QI; left to `QinhItemUseCheckEvent` listeners |

Server-owner syntax: [Restrictions & Protections](../02-server-guide/usage-limits-vanilla-protection.md).

---

## 3. Soulbinding & container protection

| Signature | Description |
|---|---|
| `isSoulbound(item: ItemStack): Boolean` | Whether the item is bound (has an owner). |
| `getSoulboundOwner(item: ItemStack): UUID?` | UUID of the bound owner. |
| `bindSoulbound(item: ItemStack, owner: Player, level: Int = 0)` | Binds to a player, modifying the item in place. Non-QI items can be bound too (a lore line from `soulbound.lore-format` is appended). For QI items it only writes data without rebuilding; the bound line is rendered by QI's lore layout on the next rebuild (e.g. `variables().refresh`). |
| `clearSoulbound(item: ItemStack)` | Unbinds, modifying the item in place; for non-QI items the bound lore line is removed as well. |
| `soulboundOwnerIn(contents: Collection<ItemStack?>): UUID?` | Finds the first bound item in a collection and returns its owner; with `soulbound.scan-containers` enabled it also recurses into container items such as shulker boxes. |
| `denyContainerBreak(player: Player, contents: Collection<ItemStack?>): Boolean` | One-stop "bound items inside → don't break" check: returns `false` if soulbinding is globally disabled or the player has the bypass permission; if a bound item is found, sends the player the `soulbound.messages.container` message and returns `true`. QinhRuins' loot containers use this. |

> Server-owner soulbinding config (`soulbound` section of `config/protection.yml`): [Soulbinding & Lost-and-Found](../02-server-guide/soulbinding.md).

---

## 4. Identification & broken state

| Signature | Description |
|---|---|
| `isUnidentified(item: ItemStack): Boolean` | Whether the item is in its unidentified form. |
| `setUnidentified(item: ItemStack, unidentified: Boolean): ItemStack?` | Switches between unidentified / identified and rebuilds; returns the item unchanged if it's already in that state. Returns `null` if unsealing fails. |
| `identify(item: ItemStack): ItemStack?` | Same as `setUnidentified(item, false)`. |
| `buildUnidentified(definitionId: String): ItemStack?` | Builds one unidentified item. |
| `buildUnidentified(definitionId: String, amount: Int): List<ItemStack>` | Builds `amount` independent unidentified items. |
| `isBroken(item: ItemStack): Boolean` | Whether the item is "broken" (broken items give no stats). |
| `setBroken(item: ItemStack, broken: Boolean): ItemStack?` | Sets the broken flag and rebuilds. |
| `clearBroken(item: ItemStack): ItemStack?` | Clears the broken flag on the item and (for assembled products) on installed parts, then rebuilds; returns the item unchanged if nothing changed. |

Server-owner side: [Identification & Modes](../02-server-guide/unidentified-item-modes.md).

---

## 5. Durability & repair

"Durability" in this group means the item's **vanilla durability bar** (the `max_damage` / `damage` components); `repair` also refills soft durability. Soft durability, repair materials and other server-owner concepts: [Durability & Repair](../02-server-guide/durability-repair.md).

| Signature | Description |
|---|---|
| `getDurabilityMax(item: ItemStack): Int` | Max durability, taken in order from the item's own `max_damage`, the definition's `options.max_durability`, then the part definition's max; `0` if none. |
| `hasDurability(item: ItemStack): Boolean` | Max > 0. |
| `isDurabilityHard(item: ItemStack): Boolean` | Whether it's "hard" durability (breaks when depleted). `false` when the part definition's durability mode is `SOFT`, otherwise `true`. |
| `getDurability(item: ItemStack): Int` | Current durability. |
| `setDurability(item: ItemStack, value: Int): ItemStack?` | Sets current durability (clamped to 0 – max) and rebuilds; hard-durability items reaching 0 are marked broken. |
| `damageDurability(item: ItemStack, amount: Int): ItemStack?` | Reduces durability. |
| `repairDurability(item: ItemStack): ItemStack?` | Refills vanilla durability and rebuilds; hard-durability items are un-broken as a result. |
| `repair(item: ItemStack): ItemStack?` | Full repair: refills soft and vanilla durability and clears the broken state; assembled products are repaired together with their installed parts. |
| `repairAll(item: ItemStack): ItemStack?` | Same as `repair(item)`. |
| `repairAll(item: ItemStack, amount: Int): ItemStack?` | Repairs by points (through the repair service, firing `QinhDurabilityRepairEvent` with source `API`); `amount <= 0` behaves like `repair`; returns the item unchanged if it can't be repaired. |
| `damagePart(item: ItemStack): ItemStack?` | "Breaks" an item: drops durability to 0 if it has durability, otherwise marks it broken. |
| `totalDurability(item: ItemStack): IntArray?` | Total durability of an assembled product as `[current, max]`; `null` if it isn't an assembled product. |
| `hasBrokenPart(item: ItemStack): Boolean` | Whether an assembled product has a broken part. |

---

## 6. Attribute contributions & custom stats

An "attribute contribution" records extra stats on **this specific item** (accounted per source). The combat layer includes them in equipment stats — useful when an external system "adds some stats to an item".

| Signature | Description |
|---|---|
| `setAttributeContribution(item, source: String, attributes: Map<String, String>, levelPut: Int? = null, scalePerLevel: Double = 0.0): Boolean` | Records stats under `source` (same source overwrites). Values can be numbers or ranges (`10-15` / `10~15`). `levelPut` is the item level at write time (defaults to the `star` variable); when `scalePerLevel` is non-zero, each level the item gains above `levelPut` multiplies this contribution by `1 + scalePerLevel × difference`. Has `@JvmOverloads`. |
| `clearAttributeContribution(item, source: String): Boolean` | Removes one source's contribution. |
| `getAttributeContributions(item): Map<String, Map<String, String>>` | The raw ledger: source → stats. |
| `getContributionViews(item): List<ContributionLedger.View>` | Ledger details (including `levelPut` / `scalePerLevel`). |
| `getEffectiveContributions(item): Map<String, String>` | Final contributions after level scaling and merging same-named stats. |
| `getContributionLevel(item): Int` | Current item level used for scaling (the `star` variable, 0 if absent). |
| `registerStat(stat: ItemStat): Boolean` | Registers render / merge / scale rules for a custom stat; first registration of an id wins. |
| `unregisterStat(id: String): Boolean` | Unregisters a custom stat. |
| `registeredStatIds(): Set<String>` | Ids of registered custom stats. |
| `resolveItemAttributes(item): List<AttributeEntry>` | The final attribute entries this item provides (template + baked affix / inline rolls + contributions); `AttributeEntry` is a CoreLib type. |
| `mergesStrengthenStats(): Boolean` | Whether the installed QinhStrengthen supports "merge enhancement stats into QI attribute lines". QSt uses this to decide who renders enhancement numbers. |

```kotlin
interface ItemStat {                       // com.qinhuai.items.stat
    val id: String
    val displayName: String get() = id
    fun render(value: String): String? = null           // custom lore line; null = default format
    fun merge(a: String, b: String): String? = null     // custom merge; null = add as numbers/ranges
    fun scale(value: String, factor: Double): String? = null
}
// Convenience implementation: SimpleItemStat(id, displayName, renderer, merger, scaler)
```

::: warning Note
Attribute contributions only feed **combat calculation** (equipment stats); they don't currently show up automatically in the item's attribute lore lines. If you need them displayed, have the template lore reference them through variables / layer patches.
:::

---

## 7. Skills, gems, reforge helpers

| Signature | Description |
|---|---|
| `skillIdsOf(item: ItemStack?): Set<String>` | All QinhSkills skill ids on this item (lower-cased). Three sources: `qinhskills:cast` payloads in the item's action table, skills bound to this specific item via `/qi bindskill`, and skills on installed parts of an assembled product (not counted if a part is broken). QinhSkills' "auto-unlock weapon skills" relies on this. |
| `getGemSocketColors(item: ItemStack): List<String>` | The QinhGems color of each socket from the definition's `gem-sockets` (mapping in `integrations/gem_socket_types.yml`). |
| `reforgePreviewLines(item: ItemStack): List<String>` | Reforge preview lines (MiniMessage): each rerollable stat as "current value → post-reforge range". |
| `reforgePreviewRows(item: ItemStack): List<Map<String, String>>` | Structured version of the above: each row has `name` / `range`, plus `current` when there is a current value. QinhForge builds its own lines from this. |
| `generatedAffixes(item: ItemStack): List<Map<String, Any>>` | Affix records of randomly generated items: each has `id` (stable UUID) / `pool` / `lore` / `stats`. Empty for non-random items. |

Payload forms `skillIdsOf` recognizes: a `"skill"` or `"id"` field in JSON (`{"skill":"fireball","level":1}`), `skill=fireball`, or just the skill name `fireball`. Skills in set `abilities` are **not** included.

---

## 8. Assembly facade `assembly()`

| Signature | Description |
|---|---|
| `build(definitionId: String, amount: Int = 1): ItemStack?` | Fresh generation: assigns a random seed, rolls variables, renders. Returns `null` for unknown ids / cancelled events / unresolvable materials. |
| `compile(definitionId: String, amount: Int = 1): ItemStack?` | Same as `build`. |
| `rebuild(item: ItemStack): ItemStack?` | Rebuilds from the current definition: keeps instance data (seed, rolled values, overrides, locks, binding) and layer patches, only re-renders. Returns a copy for non-QI items / deleted definitions. |
| `reforge(item, protect: Set<String> = emptySet(), keepInBand: Boolean = false, forceMax: Boolean = false): QinhVariableEngine.ReforgeResult` | Reforge: rerolls rerollable variables. Keys in `protect` stay; with `keepInBand=true` only keys whose current value is outside the template range are rerolled; `forceMax=true` takes the maximum directly. Locked keys and keys in `reforge-exclude` never take part. Fires `QinhItemReforgeEvent` and `QinhItemRerollEvent`. |
| `foreignPluginNamespaces(item: ItemStack): Set<String>` | PDC namespaces on the item that don't start with `qinh` and aren't ignored — i.e. data written by other plugins. |
| `touchedByForeignPlugin(item: ItemStack): Boolean` | The list above is non-empty. |
| `readLayerPack(item, layerId: String): QinhLayerPatchPack?` | Reads one layer patch. |
| `layerStack(item): List<QinhLayerPatchPack>` | Reads all active layer patches (ascending priority). |
| `applyLayerPatch(item, pack: QinhLayerPatchPack): Pair<ItemStack?, LayerWriteResult>` | Writes / replaces a layer patch and rebuilds. See [Layers & Assembly](layers-assembly.md). |
| `removeLayer(item, layerId: String): ItemStack` | Removes a layer patch and rebuilds. |
| `readLayer(item, namespace)` / `writeLayer(item, snapshot)` | Deprecated; use `readLayerPack` / `applyLayerPatch`. |

```kotlin
data class ReforgeResult(
    val item: ItemStack?,          // rebuilt item
    val rerolledKeys: Set<String>, // which variables were actually rerolled
    val code: InstanceWriteResult, // OK / NOT_QINH_ITEM
    val cancelled: Boolean = false,// cancelled by an event
)

enum class LayerWriteResult { OK, NOT_QINH_ITEM, DOMAIN_VIOLATION, PROVIDER_PATCH_FORBIDDEN }
```

---

## 9. Variables facade `variables()`

| Signature | Description |
|---|---|
| `get(item): Map<String, String>` | All resolved variables (template → instance → layers → runtime overrides, stacked). |
| `explain(item): Map<String, VariableTrace.Entry>` | Origin trace per variable: final value, source (`TEMPLATE` / `INSTANCE` / `LAYER` / `RUNTIME_OVERRIDE`), path, owner, history. |
| `explainLegacy(item)` | Deprecated, same as `explain`. |
| `set(item, key, value, owner = "qi_admin"): Pair<ItemStack?, InstanceWriteResult>` | Writes one runtime override and rebuilds. `owner` must be in the runtime domain. |
| `setAll(item, values: Map<String, String>, owner = "qi_admin"): Pair<ItemStack?, InstanceWriteResult>` | Writes several runtime overrides at once. |
| `lock(item, key, owner): Boolean` | Locks a variable (other owners can't write it; reforge / update rerolls skip it). The owner must be in the layer or runtime domain; returns `false` if someone else already holds the lock. Modifies the item in place, no rebuild. |
| `unlock(item, key, owner): Boolean` | Unlocks; only the locking owner can unlock. Modifies the item in place. |
| `refresh(item): ItemStack?` | Rebuilds (= `assembly().rebuild`). |

```kotlin
enum class InstanceWriteResult { OK, NOT_QINH_ITEM, LOCKED_BY_OTHER, DOMAIN_VIOLATION }
```

Server-owner variable docs: [Variables](../02-server-guide/variables.md).

---

## 10. Layers facade `layers()`

| Signature | Description |
|---|---|
| `ids(item): List<String>` | Ids of active layers. |
| `has(item, layerId): Boolean` | Whether the layer exists. |
| `read(item, layerId): QinhLayerState?` | Reads one layer's state. |
| `all(item): List<QinhLayerState>` | All layer states. |
| `string / int / long / double(item, layerId, key)` | Reads one variable of one layer and converts it; `null` if missing / not convertible. |

```kotlin
data class QinhLayerState(val id: String, val owner: String, val priority: Int, val values: Map<String, String>) {
    fun has(key: String): Boolean
    fun string(key: String): String?
    fun int(key: String): Int?
    fun long(key: String): Long?
    fun double(key: String): Double?
    fun boolean(key: String): Boolean?   // true/yes/on/1 and false/no/off/0
    fun intOr(key: String, fallback: Int): Int
    fun longOr(key: String, fallback: Long): Long
    fun doubleOr(key: String, fallback: Double): Double
    fun stringOr(key: String, fallback: String): String
}
```

---

## 11. Bridges facade `bridges()`

| Signature | Description |
|---|---|
| `providerSnapshot(item): ProviderSnapshot?` | Immutable snapshot of the item definition's providers. |
| `registerProviderBridge(bridge: QinhProviderBridge)` | Registers a Provider bridge (same `providerId` overwrites). |
| `registerBridgeHook(id: String, hook: QinhBridgeHook)` | Registers a compile hook, called after every item compile. |
| `parseProviders(snapshot: ProviderSnapshot): Map<String, BridgeParseResult>` | Calls `parse` of the matching bridge for every provider in the snapshot that has one. |

Details: [Providers & Bridges](providers-bridges.md).

---

## 12. Actions facade `actions()`

| Signature | Description |
|---|---|
| `registerHandler(handler: QinhActionHandler)` | Registers an action handler (same `handlerId` overwrites). `QinhActionHandler` is a CoreLib interface. |
| `handler(handlerId: String): QinhActionHandler?` | Looks up a registered handler. |
| `table(itemId: String): ActionTable?` | Action table by item id. |
| `tableForItem(item: ItemStack): ActionTable?` | Action table by item. |
| `dispatch(player, item, trigger: String): ActionDispatchService.DispatchReport?` | Manually dispatches one of the item's trigger bindings (by binding id), going through conditions, use restrictions, `QinhActionTriggerEvent`, cooldown, charges and costs as usual. Returns `null` when there's no table / no such binding / conditions fail / it was blocked. |
| `reloadTables(): Int` | Reloads action tables, returns the table count. |
| `tableCount(): Int` | Current number of action tables. |
| `registerPayloadSchema(handlerId, block: PayloadSchemaBuilder.() -> Unit)` | Declares a handler's payload structure so the Action Editor GUI can edit it visually. |
| `payloadSchema(handlerId): PayloadSchema?` / `hasPayloadSchema(handlerId): Boolean` | Look up a payload schema. |

```kotlin
data class DispatchReport(
    val trigger: String,
    val itemId: String,
    val results: List<Pair<ActionRef, ActionDispatchResult>>,
    val cooldownBlocked: Boolean = false,
    val remainingCooldownMs: Long = 0L,
    val qsCastResult: String? = null,   // cast result of qinhskills:cast (filled by QS)
    val consumeBlocked: Boolean = false,
)
```

Handler writing and payload schemas: [Handler Development](handler-development.md).

---

## 13. Combat facade `combat()` → `QinhCombatAPI`

`com.qinhuai.items.combat.api.QinhCombatAPI`; you can also call this object directly.

| Signature | Description |
|---|---|
| `isEnabled(): Boolean` | Whether the combat module is on (`combat.enabled` in `config/combat.yml`; off = "pure item library mode"). |
| `swingHitsVanilla(): Boolean` | Whether `combat:swing` calls a vanilla attack (`combat.swing.vanilla-hit`). |
| `registerAttributeBackend(backend: AttributeBackend)` | Registers an attribute backend with CoreLib (shared across the ecosystem). |
| `activeAttributeBackend(): AttributeBackend` | The currently active attribute backend. |
| `refreshEquipmentAttributes(player: Player): Int` | Forces a rescan of the player's equipment and reapplies stats; returns the number of sources applied. Call it after changing data that affects equipment. |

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

Attribute source names QI uses: equipment slots `qi:equip:<slot>` (e.g. `qi:equip:mainhand`), sets `qi:set:<set id>`. The backend is chosen centrally via `attribute.backend` in QinhCoreLib — see [Attribute System](../../QCL/02-server-guide/attribute-system.md).

---

## 14. Type aliases (re-exported in the `api` package)

So you can just `import com.qinhuai.items.api.*`, QI defines aliases for common types in the `api` package:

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

> Kotlin `typealias` is invisible to Java. From Java, import the real class names on the right.

The `api` package also contains the interface `QinhItemLayerContributor` (custom layer contributors, see [Layers & Assembly](layers-assembly.md)) and the data class `QinhLayerState`.

---

## 15. Common data types

### QinhItemInstanceData (`com.qinhuai.items.instance`)

Each item's own instance data, stored in its PDC:

```kotlin
data class QinhItemInstanceData(
    val values: Map<String, String>,         // values rolled at generation (incl. baked qi.gen.*)
    val overrides: Map<String, String>,      // runtime overrides
    val overrideOwners: Map<String, String>, // override key → owner
    val locks: Map<String, String>,          // variable locks key → owner
    val seed: Long?,                         // random seed
    val soulboundOwner: String?,             // bound owner UUID
    val soulboundLevel: Int,
    val unidentified: Boolean,
    val broken: Boolean,
    val durability: Int?,
    val sealed: String?,                     // data sealed while unidentified
    val contributions: Map<String, Map<String, String>>, // attribute contribution ledger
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

> Tip: calling `write` directly doesn't rebuild the item and bypasses write-domain checks. External plugins should prefer the public write paths such as `variables()` / `applyLayerPatch`.

### Action types (`com.qinhuai.items.action` / CoreLib)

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

## 16. Entry points outside `QinhItemsAPI`

These objects aren't on the facades but are useful externally:

| Object | Purpose |
|---|---|
| `com.qinhuai.items.integration.QinhIntegrationRegistry` | Integration registry: `registerLayerContributor`, `registerExternalResolver`, `registerProviderBridge`, `registerBridgeHook`, `registerActionHandler` and the matching lookups. |
| `com.qinhuai.items.item.QinhItemRegistry` | `create(id, amount)`, `createFromReference("id?unidentified", amount)` (this is what the CoreLib item source calls), `get(id)`, `allIds()`. |
| `com.qinhuai.items.combat.api.QinhCombatAPI` | See section 13. |

---

## Next steps

- [Events](events.md) — every event for generation / rebuild / reforge / use / durability
- [Layers & Assembly](layers-assembly.md) — layer patches, write domains, variable precedence
- [Providers & Bridges](providers-bridges.md) — provider payloads and bridges
