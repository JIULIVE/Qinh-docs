# API

> Previous: [Forge Guide](../03-workshop-immersive/forge-guide.md)　·　Next: [Events](events.md)

This page is for plugin developers: how to depend on QF and which methods it exposes. QF's public facade is the Kotlin singleton `com.qinhuai.forge.api.QinhForgeAPI` (from Java, use `QinhForgeAPI.INSTANCE.xxx()`).

---

## 1. Depending on QF

QF is already installed on the server at runtime, so you only need a **compile-time dependency** (`provided`) — don't shade it into your own jar:

```xml
<dependency>
    <groupId>com.qinhuai</groupId>
    <artifactId>QinhForge</artifactId>
    <version>1.0.0</version>
    <scope>provided</scope>
</dependency>
```

Add `softdepend: [QinhForge]` (or `depend`) to your `plugin.yml`. QF hard-depends on QinhCoreLib, so some signatures include CoreLib types.

---

## 2. Stations and recipes

| Method | Description |
|---|---|
| `station(id): ForgeStation?` | Get a station |
| `stations(): Collection<ForgeStation>` | All stations |
| `registerStation(station)` | Register a station from code (kept across reloads) |
| `registerRecipe(stationId, recipe)` | Append a recipe to a station (kept across reloads) |

## 3. Opening GUIs and forging

| Method | Description |
|---|---|
| `openStation(player, stationId)` | Open the station GUI (forge station or recipe wall, depending on the station type) |
| `openInvest(player, stationId, recipeId)` | Open the flexible-recipe investment bench |
| `craft(player, stationId, recipeId): ForgeResult` | Forge once without opening a GUI (runs the full checks; timed recipes are queued) |
| `craftBatch(player, stationId, recipeId, times): BatchResult` | Batch forging; `BatchResult(crafted, queued, last)`, `any()` = succeeded at least once |

`ForgeResult.code` values: `OK` `QUEUED` `STATION_NOT_FOUND` `RECIPE_NOT_FOUND` `NO_MATERIALS` `NO_MONEY` `NO_PERMISSION` `CONDITION_NOT_MET` `OUTPUT_FAILED` `INVENTORY_FULL` `QUEUE_FULL` `LOCKED_LEVEL` `NOT_LEARNED` `NO_FUEL` `ON_COOLDOWN` `DAILY_LIMIT` `MODULE_DISABLED`. It also has `outputs` (list of outputs), `unmetConditions`, `tier` (the quality tier rolled) and `message`.

## 4. Working on items

| Method | Description |
|---|---|
| `reforge(player, item)` | Reforge using the global `reforge` config (takes materials and money, subject to `applies-to`) |
| `repair(player, item)` | Repair using the global `repair` config |
| `disassemble(player, item)` | Disassemble using the global disassembly table |
| `setOperationLocked(item, locked)` / `isOperationLocked(item)` | Lock an item: once locked, it can't be reforged, disassembled or processed (QSt also treats it as not strengthenable). Good for quest gear and bound gear |

The return value is each service's `Result`, with fields such as `code` and the new `item`.

## 5. Consumables

| Method | Description |
|---|---|
| `markReforgeConsumable(item, ref = "all")` | Mark an item as a reforge stone |
| `markRepairConsumable(item, power, ref = "all")` | Mark as a repair stone (repair power `power`) |
| `markDisassembleConsumable(item, ref = "all")` | Mark as a disassembly hammer |
| `isConsumable(item)` / `consumableType(item)` | Check / read the type (`REFORGE` / `REPAIR` / `DISASSEMBLE`) |

## 6. Blueprints and progression

| Method | Description |
|---|---|
| `markBlueprint(item, recipeId)` | Stamp an item as a blueprint |
| `blueprintRecipe(item): String?` | Read the recipe id a blueprint maps to |
| `hasLearned(player, recipeId)` / `learn(player, recipeId)` | Check / learn |
| `forgeLevel(player)` / `forgeXp(player)` / `addForgeXp(player, amount)` | Forge level and XP |
| `craftCount(player)` | Total number of forges |
| `queueSize(player)` / `queueReadyCount(player)` | Number of queue entries / number of completed entries |

---

## 7. Reskin API: `QinhForgeSkinAPI`

`com.qinhuai.forge.skin.QinhForgeSkinAPI`:

| Method | Description |
|---|---|
| `registerSkin(def)` | Register a skin from code |
| `getSkin(id)` / `allSkins()` / `visibleSkins()` | Look up skins |
| `isSkinned(item)` / `appliedSkinId(item)` | Whether an item is reskinned / which skin it has |
| `applySkin(item, id)` / `applySkin(item, def)` | Apply a skin and return the new item |
| `revertSkin(item)` | Revert |
| `refresh(player)` | Immediately rescan the skin bonuses on that player's equipment |

---

## 8. Custom reforge backend

Implement `com.qinhuai.forge.backend.ReforgeBackend` (`id`, `isAvailable()`, `supports(item)`, `supportsForceMax()`, `reforge(...)`), register it with `ReforgeBackendRegistry.register(backend)`, then add your `id` to `reforge.backends.prefer-order` in `config.yml` to set its priority.

---

## 9. QI action handlers

When QinhItems is installed, QF registers two QI actions: `forge:open` (argument = station id / `workshop`) and `forge:assemble`. See [Station Binding & NPCs](../03-workshop-immersive/station-binding-npcs.md).

## 10. Example

```kotlin
// Quest reward: forge a sword for the player directly (runs the full checks and takes materials)
val result = QinhForgeAPI.craft(player, "default_forge", "quenched_sword")
if (result.code == ForgeResultCode.OK) {
    player.sendMessage("锻造成功，品质：${result.tier?.id ?: "无"}")
}

// Lock quest gear so it can't be reforged / disassembled
QinhForgeAPI.setOperationLocked(questSword, true)
```
