# ❓ FAQ

> Previous: [Troubleshooting](troubleshooting.md)　·　Next: [Glossary](glossary.md)

Frequently asked questions and answers.

---

## 1. Core concepts

### Q1: What's the difference between QS v1 and v2?

| Item | v1 | v2 |
|---|---|---|
| Entry point | `SkillRuntime` | `SkillRuntimeV2` |
| Cast chain | Calls the MythicMobs API directly | `SkillCastPipeline`, stage by stage |
| Passive triggers | 22 fixed events | The same 22, but `passive_triggers` is configurable |
| Data storage | `PlayerSkillProfile` | `PlayerSkillProfile` (extended fields) |
| MM bridge | MythicBridge | RuntimeBridge (API/YAML dual mode) |

**Migration advice**: v2 is backwards compatible with v1 skill file format, but rewriting your config is recommended so you can take advantage of the new features.

---

### Q2: Why does QS need MythicMobs?

QS **doesn't implement skill effects itself** — it forwards skill requests to MythicMobs. Because:

1. **Decoupling**: QS decides "when to cast", MM decides "how it plays"
2. **Reuse**: MM's 100+ mechanics (damage/particle/sound/summon) are available immediately
3. **Ecosystem**: it shares the MM skill ecosystem with QinhItems/QinhClass

---

### Q3: Can QS run without MM?

Yes! QS supports **inline actions**:

```yaml
# A skill that doesn't need MythicMobs
cast:
  actions:
    - message "&eTest effect"
    - particle: heart
    - sound: entity.player.levelup
```

But you **can't use MM-exclusive mechanics** (such as summon, projectile, conditionals).

---

## 2. Configuration and usage

### Q4: Must skill files be named `xxx.yml`?

Yes. The plugin reads `.yml` files from `plugins/QinhSkills/skills/`, and the file name is the skill id.

---

### Q5: How do I make a skill work only during the day / in rain / at a specific location?

Use `gate.conditions.expression`:

```yaml
gate:
  conditions:
    expression: "%time% >= 0 && %time% <= 12000"  # daytime
    # expression: "%weather% == rain"  # rain
    # expression: "%location_x% > 100"  # X > 100
```

Available placeholders: `%time%`, `%weather%`, `%location_x/y/z%`, `%world%`, `%health%`, `%level%`, and more.

---

### Q6: Why doesn't the skill show up in the action bar?

Check:
1. `config.yml.actionbar.enabled: true`
2. `slots.active_count: 5` (at least 1)
3. `/qclass bind 1 fire_wave` (bound to a slot)

---

### Q7: How do I reset a player's skill cooldowns / levels?

```bash
/qs reset <player>
```

Or in code:

```java
PlayerSkillProfile profile = SkillRuntimeV2.getInstance().getProfile(player);
profile.resetCooldowns();
profile.setLevel(skillId, 1);
profile.save();
```

---

### Q8: How do I permanently unlock a skill for a player?

Option 1: admin command

```bash
/qs cast fire_wave  # cast while ignoring cooldown/cost
```

Option 2: item binding

```yaml
# QinhItems item actions
actions:
  - qinhskills:cast fire_wave  # permanently unlocks when used
```

Option 3: code

```java
PlayerSkillProfile profile = SkillRuntimeV2.getInstance().getProfile(player);
profile.unlockSkill("fire_wave");
profile.setLevel("fire_wave", 5);
profile.save();
```

---

## 3. Advanced features

### Q9: How do I build a "combo"?

Skill file:

```yaml
id: combo_slash
type: MAIN
combo:
  input: "R L R"        # right-left-right
  timeout_ms: 1500      # total timeout
  max_delay_ms: 500     # max gap between inputs
nodes:
  - id: default
    triggers: [combo]   # note: the trigger key is "combo"
    cast:
      actions:
        - message "&aCombo succeeded!"
```

How to use it: press `R→L→R` quickly (all 3 presses within 1.5 seconds).

---

### Q10: What is a passive skill's `chance`?

`chance: 0.3` means a **30% chance to trigger**. When it doesn't trigger:

- Default behaviour: no cooldown, and the next event of the same kind rolls again
- `passive.chance_fail_cooldown: true`: even a failed roll starts a short cooldown

---

### Q11: How do I implement "cooldown refund on hit"?

```yaml
nodes:
  - id: default
    triggers: [RIGHT_CLICK]
    gate:
      cooldown_ms: 10000
    cast:
      actions:
        - damage: 5
    on_hit:
      cooldown_reduction_ms: 3000  # 3 seconds off the cooldown per hit
```

---

### Q12: What are `conflict_groups`?

Skills in the same group are mutually exclusive. Config:

```yaml
# config.yml
gate:
  conflict_window_ms: 1000  # 1-second window

# skill file
gate:
  conflict_groups: [fire, ice]
```

After casting `fire_wave` (which belongs to the `fire` group), other skills in the same group can't be cast for 1 second.

---

## 4. Performance and tuning

### Q13: Do lots of passive skills hurt performance?

They can. Suggestions:

1. `passive.tick_interval_ticks: 20` (1 second) is already the finest granularity
2. `passive.min_reentry_ms: 50` stops high-frequency events from flooding the plugin
3. Give high-frequency triggers (like `ON_BLOCK_BREAK`) a `cooldown_ms`

---

### Q14: How do I turn off combat state tracking (`combat_timeout_ms`)?

```yaml
passive:
  combat_timeout_ms: 0  # off
```

---

## 5. Debugging and diagnosis

### Q15: How do I see a skill's full cast chain?

Turn on `debug: true` and cast; the log prints:

```
[EVENT] → [INPUT] → [STATE] → [GRAPH] → [COMBO] → [PLAN] → [GATE] → [EXEC] → [POST]
```

Each stage prints its current state and result.

---

### Q16: How do I test skills without relying on a player?

Use the built-in `/qs test` self-test:

```bash
/qs test chain_primary_ok   # test the basic chain
/qs test chain_gate_fail    # test a gate failure
/qs test full               # the full self-test suite
```

---

## 6. Integration with other plugins

### Q17: How do QS and QinhItems work together?

QinhItems (QI) handles:
- Binding skills in the item editor
- `qinhskills:cast` in item actions
- Equipment / off-hand / weapon condition checks

QS handles:
- Triggering casts
- Cooldowns / resources / gates
- The MythicMobs bridge

---

### Q18: How do QS and QinhClass work together?

QinhClass (QC) handles:
- Calculating the mana cap and natural regeneration
- Pushing resource values (`mana`) to QS

QS handles:
- Charging skill costs (`resource_costs.mana`)
- Displaying mana

**Division of resource duties**: QC computes the cap and regeneration; QS only charges costs and never regenerates.

---

### Q19: How do I let a MythicMobs skill read QS variables?

Through MythicMobs' variable system:

```yaml
# MythicMobs skill
my_skill:
  mechanics:
    - message "Current level: {level}"
    - damage "{damage_multiplier * %qinhskills_level_fire_wave%}"
```

QS variable format: `%qinhskills_<variable name>%`

Available variables: `%qinhskills_in_combat%`, `%qinhskills_level_xxx%`, `%qinhskills_xxx%` (custom variables)

---

## 7. Development

### Q20: How do I cast through the API?

```java
SkillRuntimeV2 runtime = SkillRuntimeV2.getInstance();

CastRequest request = CastRequest.builder()
    .skillId("fire_wave")
    .casterId(player.getUniqueId())
    .triggerName("RIGHT_CLICK")
    .context(CastContext.empty())
    .build();

CastResult result = runtime.cast(request);
```

---

### Q21: How do I listen for skill cast events?

```java
@EventHandler
public void onSkillCast(SkillCastEvent event) {
    if (event.getResult() == CastResult.SUCCESS) {
        // Cast succeeded
    }
}
```

---

### Q22: How do I change a player's skill level?

```java
PlayerSkillProfile profile = SkillRuntimeV2.getInstance().getProfile(player);
profile.setLevel("fire_wave", 10);  // set to level 10
profile.save();
```

---

## 8. Versions and upgrades

### Q23: Do I need to wipe player data when upgrading QS?

**No.** The data files `plugins/QinhSkills/data/*.yml` are backwards compatible.

Still, it's recommended to:
1. Back up `plugins/QinhSkills/` first
2. Run `/qs reload` after upgrading

---

### Q24: What are the breaking changes in v2?

| v1 | v2 | How to migrate |
|---|---|---|
| `SkillRuntime` | `SkillRuntimeV2` | Swap the class name |
| `SkillGraph` constructor | `SkillGraphV2` | Swap the class name |
| `trigger: "KEY_SLOT"` | `triggers: [KEY_SLOT]` | Turn it into a list |
| No `passive_triggers` | Must be configured explicitly | Add `passive_triggers: [ON_DAMAGED]` |

Skill file (YAML) format is fully compatible.

---

## 9. Performance benchmarks

### Q25: What's QS's performance overhead?

Measured numbers (1.8.8, 100 players online):

| Item | Overhead |
|---|---|
| Active cast | ~2ms |
| Passive trigger (TICK) | ~0.5ms/tick |
| Cooldown check | ~0.1ms/player |
| Memory usage | ~5MB (100 players) |

After tuning (`min_reentry_ms: 50` + `chance_fail_cooldown: false`):

| Item | Overhead |
|---|---|
| High-frequency passives (mining) | ~0.1ms/event |
| Low-chance passives (1% chance) | ~0.005ms/event |

---

## 10. Other

### Q26: Does it integrate with PlaceholderAPI?

Yes! Placeholders QS exposes:

| Placeholder | Description |
|---|---|
| `%qinhskills_level_<skill>%` | Skill level |
| `%qinhskills_cooldown_<skill>%` | Remaining cooldown (milliseconds) |
| `%qinhskills_in_combat%` | Whether the player is in combat |
| `%qinhskills_mana%` | Current mana |
| `%qinhskills_mana_max%` | Maximum mana |

> Note: PlaceholderAPI must be installed, with the QS expansion registered.

---

### Q27: Does it support Spigot/Paper/Fabric?

- **Spigot**: yes (1.8.8 – 1.20.4)
- **Paper**: yes (recommended, better performance)
- **Fabric**: **not supported** (requires the Spigot API)

---

### Q28: How do I back up player data?

```bash
# Back up the whole plugin folder
tar -czf qinhskills-backup.tar.gz plugins/QinhSkills/

# Or just the player data
cp -r plugins/QinhSkills/data/ data-backup/
```