# QinhClassAPI

> Previous: [Boosters](../03-party-progression/boosters.md)　·　Next: [Events](events.md)

`com.qinhuai.clazz.api.QinhClassAPI` is a Kotlin `object` (use `QinhClassAPI.INSTANCE` from Java). Add `QinhClass` to `depend` or `softdepend` in your `plugin.yml`.

```kotlin
import com.qinhuai.clazz.api.QinhClassAPI

if (QinhClassAPI.hasClass(player) && QinhClassAPI.getLevel(player) >= 30) {
    // ...
}
```

```java
// Java
int level = QinhClassAPI.INSTANCE.getLevel(player);
```

::: tip Tip
Don't want a compile-time dependency on QC? The other Qinhuai modules (QI / QF / QR) all call `QinhClassAPI.INSTANCE` via reflection by method name. You can do the same, and your plugin degrades gracefully when QC is absent.
:::

---

## 1. Classes & Levels

| Method | Returns | Description |
|---|---|---|
| `getClassId(player)` | `String?` | Active class id; null if the player has no class |
| `getClassDisplayName(player)` | `String?` | Active class display name (raw config text, including `&` color codes) |
| `hasClass(player)` | `Boolean` | Whether the player has a class |
| `isClass(player, classId)` | `Boolean` | Whether the active class matches the given id (case-insensitive) |
| `getLevel(player)` | `Int` | Active class level (returns 1 if no class) |
| `getExp(player)` | `Long` | EXP accumulated in the current level |
| `getExpForNextLevel(player)` | `Long` | EXP required for the next level (0 at max level) |
| `isMaxLevel(player)` | `Boolean` | Whether the player is at max level |
| `selectClass(player, classId)` | `Boolean` | Makes the player select / change class, **applying all rules** (requirements, cooldown, class tokens, materials, class change penalty); returns true on success |
| `canSelectClass(player, classId)` | `Boolean` | Whether the requirements are met (permission / prerequisite class / conditions; excludes cooldown and materials) |
| `requirementFailure(player, classId)` | `String?` | Returns null if requirements are met, otherwise the player-facing reason (in Chinese) |
| `getClassTokens(player)` / `giveClassTokens(player, amount)` | `Int` / — | Read / add or subtract class tokens (may be negative; floor of 0) |

---

## 2. EXP

| Method | Description |
|---|---|
| `addExp(player, amount: Long)` | Adds directly to the active class, **no multipliers, no sharing**; triggers level-ups and rewards. Returns whether the player leveled up |
| `awardExp(player, amount: Double, applyMultiplier = true)` | Grants EXP. With `applyMultiplier=true` it is multiplied by the global multiplier × Booster × `additional_experience`; **participates in party sharing** and fires `PlayerExperienceGainEvent` (source=`api`). Returns the EXP actually credited |
| `fireExp(player, trigger, matchKey, vars = emptyMap())` | Runs through the `exp.yml` EXP source pipeline (matching / formula / conditions / cooldown / profession track / multipliers / sharing). Most commonly used with `trigger = "command"` |
| `takeExp(player, amount: Long)` | Removes EXP, dropping levels one by one if not enough. Returns whether anything changed |
| `giveLevels(player, levels: Int)` | Raises the player by a number of levels (converted to equivalent EXP and run through the level-up / reward pipeline) |

`fireExp` example (paired with a `command` source in `exp.yml`):

```yaml
# exp.yml
sources:
  dungeon_clear:
    trigger: command
    match: [dungeon_clear]
    amount: "300 + 50 * level"
```

```kotlin
QinhClassAPI.fireExp(player, "command", "dungeon_clear")
// Custom variables:
QinhClassAPI.fireExp(player, "command", "boss_kill", mapOf("boss_level" to 40.0))
```

This way the server owner tunes the EXP values in `exp.yml`, and your plugin only handles "triggering".

---

## 3. Skills (requires QinhSkills)

| Method | Description |
|---|---|
| `getSkillLevel(player, skillId)` | The skill's level in QS (driven by QC) |
| `getSkillParam(player, skillId, key)` | A value (e.g. `damage`) resolved by QS at the current level, as a string |
| `getSkillParams(player, skillId)` | All resolved values as `Map<String, String>` |

---

## 4. Attribute Points & Specializations

| Method | Description |
|---|---|
| `getAttributePoints(player)` | Unspent attribute points |
| `getAttributeInvested(player, attrId)` | Points invested in a primary stat |
| `giveAttributePoints(player, amount)` | Add / subtract attribute points (recorded as bonus points) |
| `allocateAttribute(player, attrId, amount = 1)` | Allocates points on the player's behalf; returns null on success, otherwise a reason (in Chinese) |
| `getSpecializationId(player)` | Specialization id of the active class |
| `chooseSpecialization(player, specId)` | Chooses a specialization; returns null on success |

---

## 5. Resource Pools

| Method | Description |
|---|---|
| `getResource(player, key)` | Current value |
| `getResourceMax(player, key)` | Maximum |
| `hasResource(player, key, amount)` | Current value ≥ amount |
| `spendResource(player, key, amount)` | Deducts; returns false without deducting if insufficient |
| `giveResource(player, key, amount)` | Restores, automatically capped at the maximum |

`key` is the resource pool name (`mana`, `stamina`, or a custom pool). When QS is installed, the values in QS are read and written.

---

## 6. Party & Professions

| Method | Description |
|---|---|
| `isInParty(player)` | Whether the player is in a party (per the current party backend) |
| `partyMemberCount(player)` | Party size (including offline members) |
| `getProfessionLevel(player, professionId)` | Profession level (1 if never trained) |
| `getProfessionExp(player, professionId)` | Profession EXP in the current level |
| `addProfessionExp(player, professionId, amount: Long)` | Adds profession EXP directly (**no multipliers**); returns whether it leveled up |

---

## 7. Notes

- All methods should be called on the **main thread**. When EXP is settled from an async thread, the `additional_experience` bonus is skipped and a console notice is printed.
- The player must be online. For offline players' data, use the `/qclass offline` command or read the database directly (see [Data Storage](data-storage.md)).
- To intercept / modify EXP or block class changes, listen to the [Events](events.md).
- Methods with default parameters (`awardExp`, `fireExp`, `allocateAttribute`) have no generated Java overloads; pass all arguments when calling from Java.
