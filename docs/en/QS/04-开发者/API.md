# API

> Previous: [Other Item Plugins](../03-integration/other-item-plugins.md)　·　Next: [Events](events.md)

QS exposes its public API through a single object, `com.qinhuai.skills.api.QinhSkillsAPI`. Every method must be called on the **main thread**.

---

## 1. Adding the dependency

QS 1.0.0 is not published to a public Maven repository. Add `QinhSkills-1.0.0.jar` as a `compileOnly` / `provided` dependency and declare it in your `plugin.yml`:

```yaml
softdepend: [QinhSkills]     # or depend
```

Kotlin calls the object directly; Java goes through `INSTANCE`:

```kotlin
QinhSkillsAPI.castDetailed(player, "fire_wave")
```

```java
QinhSkillsAPI.INSTANCE.castDetailed(player, "fire_wave");
```

> Tip: if you'd rather not take a compile-time dependency, call it by reflection the way QinhClass does (`Class.forName("com.qinhuai.skills.api.QinhSkillsAPI")`, then grab `INSTANCE`).

Throughout the parameters below, `skillIdOrPayload` accepts either a skill id or a QinhItems-style payload (for example the JSON `{"skill":"fire_wave"}`).

---

## 2. Casting

| Method | Returns | Description |
|---|---|---|
| `castDetailed(player, payload)` | `CastResult` | Casts the skill and returns a result code |
| `castDetailed(player, payload, params)` | `CastResult` | Same, with extra parameters (`Map<String, String>`) passed to MM as variables; these override skill parameters of the same name |
| `cast(player, payload)` | `Boolean` | `true` only on `SUCCESS` (a cast that starts channeling returns `CHANNELING`, i.e. `false`) |
| `cast(player, payload, params)` | `Boolean` | Same, with extra parameters |
| `castSkill(player, skillId)` | `CastResult` | Equivalent to `castDetailed(player, skillId)` |

```kotlin
when (QinhSkillsAPI.castDetailed(player, "fire_wave", mapOf("damage" to "40"))) {
    CastResult.SUCCESS, CastResult.CHANNELING -> { /* cast or started channeling */ }
    CastResult.ON_COOLDOWN -> { /* on cooldown; the player has already been notified */ }
    else -> {}
}
```

A cast through the API is a **direct cast**: it ignores the trigger key and the current state and goes straight to the skill graph's entry node. All the usual gates — unlock, cooldown, cost — still apply. For what each result code means, see [CastResult Codes](../05-reference/castresult-codes.md).

---

## 3. Skill definition queries

| Method | Returns | Description |
|---|---|---|
| `resolvePayloadSkillId(payload)` | `String?` | Resolves the skill id (lowercase) out of a payload |
| `hasSkillDefinition(id)` | `Boolean` | Whether QS has a definition file for this skill |
| `isPassive(id)` | `Boolean` | Whether it's a passive skill (top-level `type: passive`) |
| `getSkillMaxLevel(id)` | `Int` | Maximum level; 0 if undefined |
| `getSkillTags(id)` | `Set<String>` | Tags |
| `isSkillHidden(id)` | `Boolean` | The `hidden` flag |
| `getSkillRequires(id)` | `Map<String, Int>` | Prerequisite skill → minimum level |
| `getSkillConflicts(id)` | `Set<String>` | Skills that are mutually exclusive while equipped |

---

## 4. Player profiles

| Method | Description |
|---|---|
| `isUnlocked(player, id)` | Whether the skill is unlocked |
| `unlock(player, id)` / `lock(player, id)` | Unlock / lock (does not check whether the skill exists) |
| `getSkillLevel(player, id)` | Skill level (1 when unset) |
| `setLevel(player, id, level)` | Sets the level (minimum 1; clamped to `max_level` again at cast time) |
| `setSlot(player, slot, id)` | Sets a skill slot; pass `null` as `id` to clear it |
| `meetsSkillRequires(player, id)` | Whether all prerequisites are met |
| `unmetSkillRequires(player, id)` | Prerequisites that aren't met (skill → required level) |
| `getResolvedParams(player, id)` | All parameters resolved for this player at their current level (expressions, profile variables and modifiers included) |
| `getResolvedParam(player, id, key)` | A single parameter |

---

## 5. Resources

| Method | Description |
|---|---|
| `getResource(player, key)` | Current value of a resource |
| `getResources(player)` | Snapshot of every resource |
| `setResource(player, key, amount)` | Writes the current value; clamped to 0 – cap once a cap is set |
| `setResourceMax(player, key, max)` | Sets the cap; `max ≤ 0` clears it, and the current value is pulled down under the new cap |
| `getResourceMax(player, key)` | The cap (0 = not set) |

> Tip: caps live in memory only and are never saved to the database — the plugin that owns the resource (QinhClass, for instance) has to push them after the player logs in. `setResource` does not save immediately either; the value is written at logout or with the next scheduled save.

---

## 6. Cooldowns

| Method | Returns | Description |
|---|---|---|
| `clearCooldowns(player)` | — | Clears every cooldown, cooldown group, GCD and charge |
| `reduceCooldownRemaining(player, id, pct)` | `Long` | Cuts the remaining cooldown by a percentage (0–1); returns the milliseconds actually removed |
| `reduceCooldownFlat(player, id, ms)` | `Long` | Cuts a fixed number of milliseconds |

A reduction also applies to the skill's cooldown group; for a charge skill it applies to the recharge time of the **next** charge. Any scheduled "ready" notification is rescheduled accordingly.

---

## 7. Skill modifiers

| Method | Description |
|---|---|
| `addSkillModifier(player, source, selector, param, op, value)` | Adds a modifier; the same `source + selector + param` overwrites the old value |
| `removeSkillModifierSource(player, source)` | Removes every modifier from that source; returns whether anything was removed |
| `removeSkillModifierSource(uuid, source)` | Same, for a player who may be offline |

- `selector`: `all`, a skill id, a group name (`combo_group` / `cooldown.group` / conflict group), `category:<category>`, or `tag:<tag>`;
- `param`: `cooldown`, `cost`, `<resource name>_cost`, or any numeric parameter name;
- `op`: `flat` (default), `pct` / `%`, `mult` / `x` / `*`;
- Formula: (base + sum of flat) × (1 + sum of pct) × ∏(1 + mult).

```kotlin
// Talent: every combat-category skill gets -15% cooldown and +20% damage
QinhSkillsAPI.addSkillModifier(player, "talent:fury", "category:combat", "cooldown", "pct", -0.15)
QinhSkillsAPI.addSkillModifier(player, "talent:fury", "category:combat", "damage", "pct", 0.20)
// Remove the talent
QinhSkillsAPI.removeSkillModifierSource(player, "talent:fury")
```

Modifiers live in memory only and are dropped when the player logs out, so your plugin has to add them again on login.

---

## 8. Silence

| Method | Description |
|---|---|
| `silence(player, durationMs)` | Locks all of the player's skills for a period: interrupts any channel / wind-up immediately and force-disables every toggle skill |
| `isSilenced(player)` | Whether the player is currently silenced |
| `unsilence(player)` | Lifts the silence immediately |

While silenced, a cast from any source returns `SILENCED`, and the player is told that their skills are sealed and cannot be used. The command form is `/qs silence` in [Commands](../05-reference/commands.md).

---

## 9. What not to do

- Don't call QS's internal cast service classes directly — bypassing the events skips the skill graph and the state machine;
- Don't call the API from an async thread;
- Don't depend on any package outside `com.qinhuai.skills.api`; internal classes can change at any time.
