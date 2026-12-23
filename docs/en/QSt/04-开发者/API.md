# QinhStrengthenAPI

> In: [Developer](index.md)　·　See also: [Events](events.md) · [Custom Backends](custom-backends.md) · [Ecosystem Integration](ecosystem-integration.md) · [PlaceholderAPI Placeholders](placeholderapi-placeholders.md) · [Data Storage](data-storage.md)
> Back: [Core Concepts](../01-getting-started/core-concepts.md)

This page is for plugin developers: how to depend on QSt, where the entry point is, and which methods it exposes. QSt's public facade is the singleton `QinhStrengthenAPI`, which covers "look up recipes / preview / strengthen / open the various GUIs / read and write strengthening data on items". For terminology see [Core Concepts](../01-getting-started/core-concepts.md).

---

## 1. Depending on QSt

QSt is already installed on the server at runtime, so you only need a **compile-time dependency** (`provided`). Do not shade it into your own jar. QSt has a hard dependency on **QinhCoreLib (QCL)**, and some events (`QinhHostLevelChangeEvent`) come from CoreLib.

### Install into your local Maven repository

```bash
mvn install:install-file -Dfile=QinhStrengthen-1.0.0.jar -DgroupId=com.qinhuai -DartifactId=QinhStrengthen -Dversion=1.0.0 -Dpackaging=jar
```

### pom.xml

```xml
<dependency>
  <groupId>com.qinhuai</groupId>
  <artifactId>QinhStrengthen</artifactId>
  <version>1.0.0</version>
  <scope>provided</scope>
</dependency>
```

> If compilation complains that `com.qinhuai.corelib.*` is missing, install-file **QinhCoreLib** as well and reference it with `provided` scope.

### plugin.yml

```yaml
softdepend: [QinhStrengthen]
```

Use `softdepend` to make sure QSt loads first; before calling the API you can check whether it is present with `Bukkit.getPluginManager().getPlugin("QinhStrengthen")`.

---

## 2. Entry point

```
Package: com.qinhuai.strengthen.api
Class:   QinhStrengthenAPI   (Kotlin object singleton)
```

- **Kotlin** calls it directly: `QinhStrengthenAPI.recipes()`
- **Java** goes through `.INSTANCE`: `QinhStrengthenAPI.INSTANCE.recipes()`

> ⚠️ The methods are not annotated with `@JvmOverloads`. For Kotlin parameters with default values (such as `recipeId` in `openGui`), Java callers **must pass every argument**.

---

## 3. Recipes and backends

| Method | Returns | Description |
|---|---|---|
| `registerRecipe(recipe: StrengthenRecipe)` | — | Register a recipe from code. The id is case-insensitive; it survives `/qst reload` (a reload re-applies code-registered recipes on top, and a code recipe overrides a file recipe with the same id) |
| `registerBackend(backend: StrengthenBackend)` | — | Register a custom growth backend, see [Custom Backends](custom-backends.md) |
| `backends()` | `List<StrengthenBackend>` | The backends that are currently **available** (`isAvailable()` is true) |
| `recipe(id)` | `StrengthenRecipe?` | Get a recipe by id |
| `recipes()` | `Collection<StrengthenRecipe>` | All loaded recipes |
| `profileFor(item)` | `StrengthenRecipe?` | The recipe profile this item **actually uses** (resolved by the [recipe binding](../02-server-guide/recipe-binding-profiles.md) rules, with the item library's own strengthening parameters already merged in); returns `null` if the item cannot be strengthened |
| `maxStar(item, recipeId = "")` | `Int` | The recipe's star cap; when `recipeId` is empty it resolves profile → `default-recipe`, and returns 0 if neither exists |

`StrengthenRecipe` is a data class in the `com.qinhuai.strengthen.model` package. Its fields map one-to-one to the recipe YAML (`maxStar`, `baseSuccessRate`, `materials`, ...), and everything except `id` and `display` has a default value.

---

## 4. Preview and execution

| Method | Returns | Description |
|---|---|---|
| `preview(player, item, recipeId)` | `StrengthenPreview` | Read-only preview; consumes nothing |
| `strengthen(player, item, recipeId)` | `StrengthenResult` | Perform one strengthen: takes materials / money from the player's inventory according to the recipe, rolls success or failure, and runs failure penalties, pity, events and actions |
| `deconstruct(player, item, recipeId)` | `StrengthenResult` | Deconstruct; returns `DECONSTRUCT_DISABLED` if the recipe does not have `deconstruct` enabled |
| `inherit(player, target, source, recipeId)` | `StrengthenResult` | Inherit: transfer the strengthening of `source` onto `target` (the recipe must be `operation: inherit`) |

### Main fields of `StrengthenPreview`

| Field | Meaning |
|---|---|
| `recipeId` / `currentStar` / `nextStar` / `maxStar` | Recipe, current star, next star, cap |
| `successRate` | Success rate for this attempt (0–1, bonuses and pity already included) |
| `cost` | Money cost for this attempt |
| `canAttempt` / `reason` | Whether strengthening is possible; if not, the reason code (e.g. `recipe_not_found`, `broken_item`, `assembled_product`) |
| `safe` / `destroyOnFail` / `failDropStar` | Whether failure is safe, whether it destroys the item, how many stars it drops |
| `protectionAvailable` / `boostBonus` | Whether protection materials are all present, how much success rate the boost materials add |
| `conditionLines` / `unmetConditions` | Condition display lines, unmet conditions |

### Main fields of `StrengthenResult`

| Field | Meaning |
|---|---|
| `code` | Result code. `OK` means the flow ran to completion (**it does not mean success**; check `success` for that) |
| `success` | Whether this attempt succeeded |
| `previousStar` / `newStar` | Star level before and after |
| `item` | The resulting item. **The caller is responsible for putting it back into the player's inventory**; it is `null` when the item was destroyed |
| `failOutcome` | `NONE` / `DROP_STAR` (dropped a star) / `PROTECTED` (blocked by protection materials) / `DESTROYED` (destroyed) / `BROKEN` (broken) |
| `rate` | The success rate actually used |
| `xpMode` / `xpGained` / `xpInto` / `xpReq` | Experience mode related |
| `gemCount` | Number of gems involved (when blocked by gems) |
| `unmetConditions` | Unmet conditions |

Common `code` values: `OK`, `NO_BACKEND`, `UNSUPPORTED_ITEM`, `RECIPE_NOT_FOUND`, `MAX_STAR`, `NO_MATERIALS`, `NO_MONEY`, `STACKED` (the item is stacked), `CANCELLED` (the event was cancelled), `REQUIREMENT` (blocked by a requirement check), `LOCKED`, `ASSEMBLED_PRODUCT`, `BROKEN_ITEM`, `NOT_UNIDENTIFIED` (not identified), `ON_COOLDOWN`, `DAILY_LIMIT`, `GEMS_MOUNTED`, `GEMS_ON_TARGET`, `CONDITION`, `DECONSTRUCT_DISABLED`, `NOTHING_TO_DECONSTRUCT`. `QI_UNAVAILABLE` / `NOT_QI_ITEM` are deprecated (renamed to `NO_BACKEND` / `UNSUPPORTED_ITEM`).

```kotlin
val hand = player.inventory.itemInMainHand
val recipe = QinhStrengthenAPI.profileFor(hand) ?: return
val result = QinhStrengthenAPI.strengthen(player, hand, recipe.id)
if (result.code == StrengthenResultCode.OK) {
    player.inventory.setItemInMainHand(result.item)   // item is null when destroyed → clears the main hand
}
```

---

## 5. Opening GUIs

| Method | Returns | Description |
|---|---|---|
| `openGui(player, recipeId = "", item = null)` | — | Open the strengthen GUI; when `recipeId` is empty it resolves item profile → `default-recipe` |
| `openGuiAuto(player, item)` | — | Open the strengthen GUI with the recipe detected automatically from the item |
| `openAnvil(player, item = null)` | — | Same as above (legacy name, equivalent to `openGuiAuto`) |
| `openInfuse(player, recipeId, item)` | `Boolean` | Open the infuse GUI; it **takes one** matching `item` out of the player's inventory and puts it into the GUI, and gives it back if opening fails |
| `openConvert(player, recipeId, item)` | `Boolean` | Open the convert GUI, same rules as above |
| `openMerge(player, recipeId)` | `Boolean` | Open the inherit GUI |
| `openEvolution(player, item = null)` | `Boolean` | Open the evolution GUI (requires `evolution.enabled: true`) |
| `openDeconstruct(player, recipeId = null, item = null)` | `Boolean` | Open the deconstruct GUI |

> If you want an NPC / menu to open the strengthening **hub**, it is easier to just run the command `qst open` (with an empty hand it opens the hub), see [Blacksmith NPC & GUI Route](../03-immersive-evolution/blacksmith-npc-gui-route.md).

---

## 6. Strengthening data on items

| Method | Returns | Description |
|---|---|---|
| `strengthenLevel(item)` | `Int` | The **highest** strengthen level recorded by the native engine on the item (the max across recipes); 0 if none |
| `strengthenTotals(item)` | `Map<String, Double>` | Accumulated strengthening bonus per stat token (summed across all recipes) |
| `strengthenLoreTotals(item)` | `Map<String, Double>` | Totals for lore display; only includes `flat` stat entries |
| `strengthenLoreParts(item)` | `Map<String, List<Double>>` | Breakdown for lore display: one three-element `[flat, percent, multiply]` list per token (QI reads this when rendering strengthening lore) |
| `hasStrengthenData(item)` | `Boolean` | Whether the item carries valid strengthening data (level > 0 or has stat entries) |
| `transferStrengthenData(source, target)` | `ItemStack` | Copy the strengthening data of `source` (including pity progress) onto a copy of `target` and return it |
| `isBroken(item)` | `Boolean` | Whether the item is in the broken state |
| `setBroken(item, broken)` | `ItemStack` | Set the broken state; when `fail.broken-propagate-library: true` and the item is a QI item, it is synced to QI's broken system |
| `repair(item)` | `ItemStack` | Repair a broken item, equivalent to `setBroken(item, false)` |

> Native engine data all lives in the item's PDC; the format is described in [Data Storage](data-storage.md). For recipes using the `qinhitems` / `mmoitems` backends, the star level is stored in the respective item library, and `strengthenLevel` cannot read it.

---

## 7. Strengthen stones and operation items

| Method | Returns | Description |
|---|---|---|
| `markStone(item, recipeId, success = 1.0, uses = 0)` | `ItemStack` | Mark an item as a strengthen stone for a recipe; `success` is a success rate multiplier, and `uses > 1` makes a multi-use stone |
| `isStone(item)` / `stoneRecipe(item)` / `stoneUses(item)` | — | Whether it is a strengthen stone, its bound recipe, remaining charges |
| `markOperationItem(item, recipeId)` | `ItemStack` | Mark as an operation item: the player clicks it onto equipment in their inventory to open that recipe's infuse / convert GUI (the recipe must be `infuse` / `convert`) |
| `operationRecipe(item)` | `String?` | Read the recipe bound to an operation item |
| `setOperationLocked(item, locked)` / `isOperationLocked(item)` | — | Lock an item: a locked item cannot be strengthened, infused, converted, inherited, deconstructed or evolved (returns `LOCKED`) |

For usage see [Stones & Items](../02-server-guide/stones-items.md).

---

## 8. Item success rate

| Method | Returns | Description |
|---|---|---|
| `setItemSuccessRate(item, multiplier)` | `ItemStack` | Write a success rate multiplier onto a single item (clamped to 0–5) |
| `itemSuccessRate(item)` | `Double?` | Read the multiplier; `null` if never written |
| `clearItemSuccessRate(item)` | `ItemStack` | Clear it |

> This multiplier only takes part in the calculation when `item-success-rate.enabled: true` in `config.yml` (off by default). See [Pity & Success Bonuses](../02-server-guide/pity-success-bonuses.md).

---

## 9. Experience mode

| Method | Returns | Description |
|---|---|---|
| `strengthenXp(item)` | `Long` | Experience accumulated so far |
| `strengthenXpRequirement(item)` | `Long` | Experience needed for the next star |
| `strengthenXpPercent(item)` | `Double` | Progress percentage (0–100) |
| `setStrengthenXp(item, xp, recipeId = null)` | `ItemStack` | Write experience (values below 0 are treated as 0) |
| `strengthenXpMultiplier(player)` | `Double` | The player's effective experience multiplier (base × highest permission value × server-wide temporary multiplier) |
| `setStrengthenXpMultiplier(value)` | — | Set the server-wide temporary multiplier, equivalent to `/qst xp multiplier`; resets to 1.0 on reload / restart |

See [Experience Mode](../02-server-guide/experience-mode.md).

---

## 10. Pity progress

| Method | Returns | Description |
|---|---|---|
| `strengthenPity(item, recipeId)` | `Int` | Consecutive failure count for that recipe |
| `allStrengthenPity(item)` | `Map<String, Int>` | Failure counts for all recipes |
| `setStrengthenPity(item, recipeId, count)` | `ItemStack` | Write the count |
| `restoreStrengthenPity(item, counts)` | `ItemStack` | Write counts back in bulk (commonly used for "keep pity progress after swapping the item") |
| `strengthenPityThreshold(item, recipeId)` | `Int` | Hard pity threshold |
| `strengthenPityRemaining(item, recipeId)` | `Int` | How many attempts remain until hard pity |

See [Pity & Success Bonuses](../02-server-guide/pity-success-bonuses.md).

---

## Next steps

- Listen for strengthening results → [Events](events.md)
- Hook your own item library into strengthening → [Custom Backends](custom-backends.md)
