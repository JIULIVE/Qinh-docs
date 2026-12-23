# QinhGemsAPI

> Previous: [Overview GUI & Tutorial](../03-veins/overview-gui-tutorial.md)　·　Next: [Events](events.md)

`com.qinhuai.gems.api.QinhGemsAPI` is QG's stable public entry point (a Kotlin `object`, `API_VERSION = 1`). Add `QinhGems` to `depend` or `softdepend` in your `plugin.yml`.

```kotlin
import com.qinhuai.gems.api.QinhGemsAPI

if (QinhGemsAPI.isGem(item)) {
    val id = QinhGemsAPI.getGemId(item)
    val stats = QinhGemsAPI.getGemStats(item)   // Map<stat name, value>
}
```

From Java, call it via `QinhGemsAPI.INSTANCE.xxx(...)`.

---

## 1. Gem recognition and reading

| Method | Returns | Description |
|---|---|---|
| `isGem(item)` | `Boolean` | Whether it's a gem |
| `getGemId(item)` | `String?` | Gem definition id |
| `getGemUuid(item)` | `String?` | Instance UUID |
| `getGemLevel(item)` | `Int` | Current level (0 for non-gems) |
| `getGemColor(item)` | `String?` | Color |
| `getGemStats(item)` | `Map<String, Double>` | The instance's actual stats |
| `getGemInstance(item)` | `GemInstance?` | Full instance (id / uuid / level / color / stats / veinData) |
| `getDefinition(gemId)` | `GemDefinition?` | Gem definition |
| `allGemIds()` | `Set<String>` | All gem ids |
| `socketColors()` | `Map<String, String>` | Color key → display name |

## 2. Issuing

| Method | Description |
|---|---|
| `createGem(gemId, player?, amount = 1)` | Creates one gem (or a stack of stackable gems), rolling random stats and veins |
| `createGems(gemId, player?, amount = 1)` | Creates multiple gems; when not stackable, each one is independent |
| `rollStatsForLevel(gemId, level)` | Rolls a set of stats for the given level according to the definition |
| `applyLevel(item, newLevel)` | Sets the gem directly to a given level (recalculating stats by formula) |

## 3. Socketing / unsocketing / sockets

| Method | Description |
|---|---|
| `socket(player, target, gemItem, protectionItem?)` | Runs the full socketing flow (including checks, success rate, events, and fees), returns `SocketResult` |
| `unsocket(player, target, gemUuid, extractorItem?)` | Unsockets one gem, returns `UnsocketResult` |
| `addSocket(target, color)` | Adds a socket to an item (`""` = wildcard socket) |
| `getSocketData(target)` / `hasSocketData(target)` | Reads socket data (`SocketData`: `sockets` + `mounted`) |
| `getMountedGems(target)` / `hasMountedGems(target)` | List of socketed gems / whether there are any |
| `mountedStatLines(target, gemUuid)` | Stat display lines for a specific socketed gem |
| `mountedStatTotals(target)` / `mountedStatTotals(target, player)` | Totals of all gem stats on the host (with player, scaling etc. is included) |
| `getGemSocketRate(gemItem)` / `setGemSocketRate(gemItem, rate)` | Reads / writes this gem instance's own socketing success rate (highest priority) |
| `transferSocketData(from, to[, enchantsPreserved])` | Copies socket data as-is to another item (including the soulbind owner) |
| `remountGemsTo(player, from, to[, enchantsPreserved])` | Moves gems over when gear evolves (rules in [Socketing & Unsocketing](../02-server-guide/socketing-unsocketing.md)); `canRemount()` is always `true` |
| `salvageGems(player, target)` | Without any probability roll, takes all gems off the host and returns them as items (sockets opened by socket-granting gems are removed too) |
| `salvageGemsTo(player, target)` | Same as above, and puts them directly into the player's inventory |
| `stripGemEnchants(target)` / `reapplyGemEnchants(target)` | Strips / reapplies enchantments added by enchantment gems |
| `refreshAttributes(player)` | Immediately recalculates the player's gem stats |
| `refreshItemDisplay(item)` | Refreshes the host's socket lore |

## 4. Strengthening / combining / reforging / decomposing

| Method | Description |
|---|---|
| `strengthenGem(player, item)` | Strengthens once, returns `GemStrengthenResult` |
| `gemXp(item)` / `gemXpRequirement(item)` / `gemXpPercent(item)` / `gemXpDelegated(item)` | Strengthening XP progress; `Delegated` = whether QSt has taken over |
| `gemPityThreshold(item)` / `gemPityRemaining(item)` / `gemPityDelegated(item)` | Strengthening pity |
| `maxLevelOfGem(item)` | Level cap |
| `combineGem(player, gemSlot)` | Combines using the gem in a given inventory slot as the main ingredient |
| `combineResultId(gemId)` | Which id combining this gem yields |
| `reforgeGem(player, item)` / `reforgePreviewRows(item)` | Reforge / reforge preview rows |
| `gemInvestedXp(item)` | Strengthening investment (XP) in this gem |
| `decomposeGem(player, item)` | Decompose |
| `xpScrollValue(item)` / `giveXpScrolls(player, xp)` | XP scroll face value / issue scrolls by denomination |

## 5. Resonance

| Method | Description |
|---|---|
| `activeResonance(player)` | Currently active resonance (`ActiveResonance`: set / tier / piece count) |

## 6. Veins

| Method | Returns | Description |
|---|---|---|
| `veinsEnabled()` | `Boolean` | Veins is enabled and at least one vein is defined |
| `allVeinIds()` | `Set<String>` | All vein ids |
| `gemVeinPoints(item)` | `Map<String, Int>` | Vein points on this gem (or raw jade) |
| `isJade(item)` | `Boolean` | Whether it's raw jade |
| `jadeCarveRate(item)` | `Double` | Success rate for the raw jade's next facet |
| `veinPoints(player)` | `Map<String, Int>` | The player's total points per vein from all three sources |
| `veinStage(player, veinId)` | `Int` | The currently active stage of this vein (0 if not lit or conditions aren't met) |
| `activeVeinIds(player)` | `List<String>` | Veins that are lit |

## 7. Extension registration

| Method | Description |
|---|---|
| `registerStrengthenProvider` / `unregisterStrengthenProvider` | Take over strengthening |
| `registerCombineProvider` / `unregisterCombineProvider` | Take over combining |
| `registerResonanceProvider` / `unregisterResonanceProvider` | Take over settlement of resonance stats |
| `registerAccessoryScanner(scanner)` / `unregisterAccessoryScanner(id)` | Register an accessory slot scanner |

See [Providers & Extensions](providers-extensions.md) for details.

---

## Item source

QG registers the item source `qgem:<gem id>` (alias `qg:`) with QinhCoreLib. Other plugins can resolve this reference through QCL's `ItemManagerAPI` to get a freshly issued gem, without depending on QG directly.
