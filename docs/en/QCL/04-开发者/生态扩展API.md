> Previous: [Structures & Placed Blocks](structures-placed-blocks.md)　·　Next: [Glossary](../05-reference/glossary.md)

# 🧷 Ecosystem Extension API (1.4.0)

1.4.0 adds a set of small, focused public interfaces for interop between the Qinh plugins (QI / QF / QSt / QG / QC / QS). They all live in QCL, so any plugin can call them, they degrade safely when the other side is not installed, and the plugins never need to depend on each other directly.

> This page only lists the public capabilities and entry points; for parameter details, the source KDoc / method signatures are the authority. For combat see [Combat Events & Damage API](combat-events-damage-api.md); for multiblocks and placement tracking see [Structures & Placed Blocks](structures-placed-blocks.md).

---

## 💎 QinhGemsBridge: gem plugin bridge

Package: `com.qinhuai.corelib.gems`. Hooks into QinhGems' `com.qinhuai.gems.api.QinhGemsAPI` via reflection. When QG is not installed, `isAvailable()` is false and the other methods return empty / false.

| Capability | Methods |
|---|---|
| Status | `isAvailable()`, `invalidate()` (clear the cache after QG reloads) |
| Reading sockets | `hasSocketData(item)`, `readSockets(item)` (color, gem uuid, broken or not), `readMounted(item)`, `mountedGemCount(item)`, `hasMountedGems(item)` |
| The gem itself | `isGem(item)`, `gemId(item)`, `gemLevel(item)`, `applyGemLevel(item, level)`, `gemMaxLevel(item)`, `gemDisplay(id)`, `gemColor(id)`, `allGemIds()`, `knownColors()`, `socketTypes()` |
| Stats | `mountedStatLines(item, gemUuid)`, `mountedStatTotals(item)`, `canMergeStats()` |
| Salvage / transfer | `salvage(item, player)` (returns `NOT_INSTALLED` / `NO_GEMS` / `UNSUPPORTED` / `FAILED` / `OK` plus the gem list), `transferSocketData(from, to[, enchantsPreserved])`, `remountGemsTo(player, from, to[, …])`, `carrySockets(from, to[, …])`, `addSocket(item, color)` |
| Reforge | `reforgeGem(player, item)`, `reforgePreviewRows(item)` |
| Enchantments | `stripGemEnchants(item)`, `reapplyGemEnchants(item)` |

> Examples: QSt uses `gemMaxLevel` to get the level cap configured in QG when strengthening gems; QF uses `salvage` to return socketed gems to the player when salvaging gear.

---

## 🎨 Skin (appearance) tools

Package: `com.qinhuai.corelib.skin`. For "appearance / transmog" features: swap a piece of gear's look to another item's model, optionally with attribute bonuses or potion effects, and revert it later.

- `SkinDefinition.parse(id, section)`: reads a skin definition from YAML. Fields: `display`, `model` (reference of the item providing the model), `bonuses` (`attribute:min[:max[:operation]]`), `buffs` (`potion:level`), `prefix` / `suffix`, `icon`, `codex-hidden`, `description` (or `lore`).
- `SkinApplier.apply(item, def)`: returns a new item with the skin applied (null on failure); the original material / CustomModelData / item_model / name are backed up into PDC. `reapply(item)` re-paints the model; `revert(item)` returns the reverted item; `resolveModelStack(ref)` resolves the model source item.
- `SkinPdc`: `hasSkin` / `appliedId` / `read` / `clear`; `protectNamespacedKeys` lets other plugins keep skin data when they rewrite an item.

---

## 🧱 IconMenu / MenuIcon: icon menu parsing

Package: `com.qinhuai.corelib.menu`. The plugins' GUI config formats are all parsed with it:

```yaml
my_menu:
  title: "&8强化大厅"
  layout:            # character layout, one string per row; you can also write a template name to reuse a layout
    - "#########"
    - "#  S  D #"
    - "#########"
  icons:
    border: { char: "#", material: GRAY_STAINED_GLASS_PANE }   # or use slot: "*" to fill empty slots
    strengthen: { char: "S", material: ANVIL, name: "&e强化", lore: ["&7点击进入"] }
```

Icon positions (can be combined): `char` (or `chars`) for characters in the layout (spaces take no slot), `slot` / `slots` (numbers or ranges), `slot: "*"` (fill). Size priority: `rows` > number of layout rows > `size`. A `text:` section can hold custom text.

`IconMenu.parse(id, section, defaultTitle, defaultSize, templates)` → `IconMenu` (`icon(name)`, `slot(name)`, `slots(name)`, `fillIcon()`, `byType(type)`, `staticIcons()`, `overlayOn(base)` to merge with a template). `MenuIcon` supports material / item reference, name, lore, CustomModelData, amount, glow, player head / texture, ItemFlags, unbreakable and click commands.

> The exact icon keys are documented in the comments of each plugin's GUI config; the example above only shows the structure.

---

## 🖐️ ItemInteractionRegistry: "click an item with an item"

Package: `com.qinhuai.corelib.item.interaction`. Unified dispatch for when a player, in an inventory, **holds an item on the cursor and left / right-clicks another item** (for example clicking gear with a gem to socket it, or with a charm):

```kotlin
ItemInteractionRegistry.register(object : ItemInteractionHandler {
    override val id = "mygems:socket"
    override val priority = 50          // lower is asked first
    override fun tryHandle(event: InventoryClickEvent, player: Player, cursor: ItemStack, target: ItemStack): Boolean {
        if (!isMyGem(cursor)) return false
        // ...handle it, set event.isCancelled = true if needed
        ItemInteractionSupport.consumeCursor(event, cursor, 1)
        return true                       // true = handled, later handlers are not asked
    }
})
```

QCL only registers its listener on the first registration, and only handles plain left / right clicks.

---

## 📋 ItemCraftProfileManager: item growth profiles

Package: `com.qinhuai.corelib.item.craft`. Lets strengthening / forging plugins read what **another item plugin** defines about "how this gear can be upgraded / reforged":

- `ItemCraftProfileManager.profileOf(item)` → `Map` (first identifies the item source with `ItemSourceManager`, then hands it to the `ItemCraftProfileSource` with the same id); `profileOf(item, "strengthen")` returns one section. Results are cached per item (at most 256 entries, cleared when a source is registered / unregistered).
- Built-in source `MMOItemsCraftProfileSource`: reads `strengthen` (`max_star`, `template`, per-level attributes) from MMOItems upgrade templates, plus the rerollable stats `reforge.rerollable`.
- Custom sources: implement `ItemCraftProfileSource` (`id`, `isAvailable()`, `profileOf(stack)`) and `register` it.

---

## ⚙️ MMOItems / MythicMobs bridge additions

- `MMOItemsManager`: `isUnidentified` / `identify` (identification), `canUpgrade` / `upgradeLevel` / `upgradeSuccessChance` / `upgradeDestroysOnFail` / `applyUpgrade` (upgrades), `reforge(player, item)` / `reforgePreviewRows(item)` (reforge and preview).
- `MythicMobsBridge.castSkill(caster, skillName)`: makes an entity cast an MM skill.

---

## 🎭 CustomModelBridge: model bridge (ModelEngine / BetterModel)

Package: `com.qinhuai.corelib.model`.

```kotlin
val model = CustomModelBridge.spawn(entity, engine = "bettermodel", modelId = "golem", animation = "idle")
model?.playAnimation("attack")
model?.remove()
```

- `engine` accepts `modelengine` / `meg` / `me` or `bettermodel` / `bm`; when omitted (null) ModelEngine is tried first, then BetterModel.
- `anyAvailable()` / `isAvailable(type)` check availability. BetterModel can also be used directly via `BetterModelManager.spawnModel / removeModel`.

---

## 🗄️ Small data and utility updates

| Entry point | 1.4.0 change |
|---|---|
| `KvStore.putIfPresent(ns, owner, key, value)` | Only updates an existing row, never inserts; on multiple servers this means "update but never resurrect" |
| `KvStore.removeIfPresent(ns, owner, key)` | Atomic conditional delete that returns whether a row was actually deleted; with a shared database across servers it works as a "claim gate" to avoid double payouts |
| `DatabaseManager` | MySQL uses a HikariCP connection pool; batch writes run in chunks of 500 |
| `MapCodec` | New encoding is one `Base64(key)<Tab>Base64(value)` per line; reading stays compatible with the old `key=Base64(value)` format |
| `ItemMetadata.edit(item) { … }` | Batch set / get / remove PDC values within one `itemMeta` read/write, including `setString` / `setInt` / `setLong` / `setDouble` / `setBoolean` |
| `ExpressionEngine` | New functions `min` / `max` / `clamp` / `round` / `avg` / `pow` / `sign`; compiled expressions are cached (up to 512); variables that are not passed count as 0 |
| `NumberUnits.format(value)` | Abbreviates large numbers according to `number-units` in `config.yml`; a custom small-number format can be passed |
| `EconomyBridge` | New CoinsEngine provider (id `coinsengine`); negative amounts return `INVALID_AMOUNT`; an amount of 0 succeeds immediately |

---

## 🌉 Skill bridge (QI → QS) additions

- `TriggerType` adds `ON_DAMAGE` (aliases `combat_damage` / `damage_event` / `hurt`), `ON_HIT` (`combat_hit` / `hit_event` / `damage_taken`), `ON_KILL` (`kill_event` / `entity_death`) and `TICK` (`periodic` / `interval`).
- `QISkillUseEvent.extraParams`: key-value pairs (strings) parsed from the `"params": { ... }` block in the action payload JSON, so skills can read extra parameters.
- `QinhActionHandler.asyncSafe`: defaults to `false`; declares whether the handler may be called from an async thread.

See [Actions & Skill Bridge](actions-skill-bridge.md) for details.
