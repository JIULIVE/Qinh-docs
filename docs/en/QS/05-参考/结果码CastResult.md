# 🔢 CastResult Codes

> Previous: [Config File](config-file.md)　·　Next: [Messages](messages.md)

The enum of every cast result in QS, returned by `SkillRuntimeV2.cast()`.

---

## 1. Result codes

| Enum | Value | Description |
|---|---|---|
| `SUCCESS` | 0 | Cast succeeded |
| `SKILL_NOT_FOUND` | 1 | No such skill (bad id / not registered / invalid alias) |
| `GATE_BLOCKED` | 2 | A gate failed (cooldown / cost / requirement / permission) |
| `INSUFFICIENT_RESOURCE` | 3 | Not enough resources (mana / stamina) |
| `ON_COOLDOWN` | 4 | The skill is on cooldown |
| `MISSING_REQUIREMENT` | 5 | A requirement is missing (equipment / off-hand / specific tool) |
| `STATE_BLOCKED` | 6 | State mismatch (e.g. a key that only allows IDLE was pressed inside a combo window) |
| `GROUP_CONFLICT` | 7 | Conflict group clash (skills in the same group are inside the mutual-exclusion window) |
| `SCRIPT_BLOCKED` | 8 | Blocked by a script (`cast_skill` nesting / re-entry too deep) |
| `PLAYER_ONLY` | 9 | Players only (e.g. an NPC cast needs MM support) |
| `MISSING_TARGET` | 10 | No target (LOOK/NEAREST mode found nothing valid) |
| `UNLOCKED_ONLY` | 11 | Not unlocked (skill not learned) |
| `UNSPECIFIED` | -1 | Unspecified / unknown error |

---

## 2. Gate failure breakdown

`GATE_BLOCKED` is a composite code; the actual reason is in `castContext.lastGateResult`:

| Reason | Description |
|---|---|
| `COOLDOWN` | The skill is on cooldown |
| `RESOURCE` | Not enough resources |
| `REQUIREMENT` | A requirement isn't met |
| `REQUIREMENT_ITEM` | Wrong equipment / tool |
| `REQUIREMENT_LOCATION` | Wrong location (e.g. must be in water) |
| `REQUIREMENT_STATE` | Wrong state (e.g. must have empty hands) |
| `REQUIREMENT_PERMISSION` | Missing permission node |
| `REQUIREMENT_SKILL_LEVEL` | Skill level too low |
| `REQUIREMENT_CONDITION` | Condition expression is false |

---

## 3. Usage examples

### Java

```java
CastResult result = runtime.cast(castRequest);
if (result == CastResult.SUCCESS) {
    // Cast succeeded
} else if (result == CastResult.ON_COOLDOWN) {
    player.sendMessage("Skill is on cooldown");
} else if (result == CastResult.INSUFFICIENT_RESOURCE) {
    player.sendMessage("Not enough mana");
}
```

### Lua (MythicMobs)

```lua
-- Call through the API
local success, result = pcall(function()
    return QinhSkills.castSkill(player, skillId, triggerName, context)
end)

if not success then
    print("Cast failed: " .. tostring(result))
end
```

---

## 4. Mapping to player messages

| Result code | Message placeholder | Default text |
|---|---|---|
| `ON_COOLDOWN` | `%error_on_cooldown%` | `"技能冷却中"` |
| `INSUFFICIENT_RESOURCE` | `%error_insufficient_resource%` | `"资源不足"` |
| `MISSING_REQUIREMENT` | `%error_missing_requirement%` | `"条件不满足"` |
| `SKILL_NOT_FOUND` | `%error_skill_not_found%` | `"技能不存在"` |
| `STATE_BLOCKED` | `%error_state_blocked%` | `"状态不符"` |
| `GROUP_CONFLICT` | `%error_group_conflict%` | `"技能冲突"` |
| `UNLOCKED_ONLY` | `%error_unlocked_only%` | `"尚未习得此技能"` |

> Tip: message texts can be customized in `messages.yml` (see [Messages](messages.md)).

---

## 5. Log output

With `debug: true`, every cast prints at the `[GATE]` stage:

```
[QinhSkills][GATE] fail skill=fire_wave reason=COOLDOWN remaining=1234ms
[QinhSkills][GATE] fail skill=fire_wave reason=INSUFFICIENT_RESOURCE need=20 have=10
[QinhSkills][GATE] fail skill=fire_wave reason=REQUIREMENT_ITEM need=DIAMOND_SWORD actual=IRON_SWORD
```

---

## 6. Custom result handling

You can hook in with `SkillCastPipeline`'s `afterCast` callback:

```java
pipeline.registerAfterCast((player, request, result, context) -> {
    if (result == CastResult.ON_COOLDOWN) {
        // Your own on-cooldown notification logic
    }
});
```