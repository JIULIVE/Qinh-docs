# MythicMobs Integration

> Previous: [QinhItems Integration](qinhitems-integration.md)　·　Next: [QinhCoreLib Integration](qinhcorelib-integration.md)

MythicMobs (MM) provides a skill's **actual presentation**: particles, sounds, damage, movement, projectiles. Once every one of QS's gates passes, QS invokes the MM skill with the player as the caster and passes along the parameters and targets.

---

## 1. Which MM skill QS uses

In priority order:

1. `mythic` / `mythic_skill` on the skill graph node;
2. `execution.mythic_skill` in the skill definition (or the flat `mythic_skill`);
3. an auto-generated graph (when there's no graph file) uses the skill ID as the MM skill name.

```yaml
# QS skill
id: fire_wave
execution:
  mythic_skill: fire_wave
```

```yaml
# under plugins/MythicMobs/skills/
fire_wave:
  Cooldown: 0               # cooldown is handled by QS
  Skills:
  - effect:particles{particle=flame;amount=40;hS=1.5;vS=0.4} @Self
  - damage{amount=<skill.var.damage>} @EntitiesInRadius{r=4}
```

::: tip Don't write cooldowns in MM skills
Cooldowns and costs live in QS. Set the MM skill's `Cooldown` to 0, or the two cooldowns stack and the cooldown message the player sees won't line up.
:::

---

## 2. What gets passed to MM

### Caster and targets

- Caster = the player;
- With `target:` configured for automatic targeting, the chosen target is passed in as the trigger / target (use `@Target` in MM), or as a target set when there are several; see [Targeting](../02-server-guide/targeting.md);
- Without it, targets are left to the MM skill's own targeters (`@Self`, `@EntitiesInRadius`, …).

### Variables

Read them in MM as `<skill.var.name>`. They cover skill parameters (`variables` + level parameters + `params` supplied by the item), the caster's QinhCoreLib attributes, `toggle_state`, `target_type`, and more. The full list is in [Cost, Conditions & Variables](../02-server-guide/cost-conditions-variables.md).

```yaml
fire_wave:
  Skills:
  - damage{amount=<skill.var.damage>} @EntitiesInRadius{r=<skill.var.radius>}
  - message{m="&7Spell damage: <skill.var.magic_attack>"} @Self
```

::: warning There is no `level` or `player` variable
You **cannot** read `<skill.var.level>` or `<skill.var.player>` in MM. Use `<skill.var.playerName>` for the caster's name (or MM's own `<caster.name>`); for values that change with level, write them in `levels.<N>.params` and pass them. The `<skill.var.level>` / `<skill.var.player>` mentioned in the comments of QS's bundled `integrations/mythic/QinhSkillsEcosystem.yml` are not available in 1.0.0.
:::

### Damage type

Damage the MM skill deals during this cast is settled by the QinhCoreLib attribute system according to the skill's `execution.damage_type` (default `skill`):

```yaml
execution:
  mythic_skill: fire_wave
  damage_type: magic     # physical / magic / skill / true / projectile; Chinese names work too
```

Each type draws on different damage-bonus, crit and mitigation attributes; see [QinhCoreLib Integration](qinhcorelib-integration.md).

---

## 3. What if the MM skill doesn't exist? The skill bridge

About three seconds after QS starts, when MM is enabled, and on `/qs reload`, QS checks every MM skill name referenced by skill definitions and graph files:

| Case | What QS does |
|---|---|
| MM already has the skill | Leaves it alone and uses it (recorded as external) |
| MM doesn't have it | Registers a **placeholder skill** that, when cast, only shows `[QinhSkills] <skill name>` in chat |

Placeholders let you **configure QS first and write MM later**: before the MM skill exists, casting shows the placeholder so you can confirm that gating, cooldowns and costs behave correctly; once you write a same-named MM skill and run `/mm reload` followed by `/qs reload`, QS removes the placeholder automatically.

```yaml
# config.yml
mythic:
  bridge_enabled: true                 # master switch
  bridge_mode: AUTO                    # AUTO (recommended) / API_MODE / YAML_STUB
  bridge_debug: false                  # log the outcome for each skill
  bridge_verify_after_register: true   # verify that MM can find it after registering
  bridge_verify_cast: false            # reserved; no effect in 1.0.0
  bridge_mythic_yaml_file: QinhSkillsBridge.yml
  bridge_stub_mechanic: 'message{m="&7[QinhSkills] &f{skill}"} @Self'   # placeholder content; {skill} = skill name
```

| Mode | Behaviour |
|---|---|
| `AUTO` | Try the MM API first; on failure, write `plugins/MythicMobs/skills/QinhSkillsBridge.yml` and have MM reload its skills |
| `API_MODE` | API only; log a warning on failure, never write a file |
| `YAML_STUB` | Write the file only, then have MM load it |

Related files:

- `plugins/QinhSkills/mythic-bridge/qinhskills-bridge.yml`: QS's own placeholder list;
- `plugins/MythicMobs/skills/QinhSkillsBridge.yml`: the placeholder skills written for MM (generated only when needed).

> Tip: QS **never overwrites** a same-named skill you wrote in MM. If you don't want placeholders, set `bridge_enabled` to `false` — casts that reference a nonexistent MM skill will then report "skill cast failed" and refund the resources.

The startup log prints a summary:

```
[QinhSkills][MythicBridge] mode=AUTO total=8 external=6 api=2 yaml=0 failed=0
```

A `failed` count above 0 means some skill neither existed nor got a placeholder; turn on `bridge_debug` to see which. If placeholders stop working after `/mm reload`, run `/qs reload` once to resync.

---

## 4. When MM execution fails

| Case | Result |
|---|---|
| MM not installed / not enabled | Every skill that needs MM reports "skill cast failed" and refunds resources; pure inline-action skills are unaffected |
| The MM skill returns a failure or throws | "skill cast failed", resources refunded, no cooldown started |
| MM succeeds but inline actions fail | The MM effect already happened; no refund; message "skill partially failed to execute" |

---

## 5. Target eligibility conditions (without MythicLib)

Many MM skills use `?mmoCanTarget` / `?canTarget` to decide "can this target be hit"; those conditions are normally supplied by MythicLib. **Without MythicLib installed**, QS registers same-named conditions with these rules:

- You can't target yourself, dead entities or armor stands;
- Non-player mobs: allowed;
- Players: offensive skills (default `OFFENSE_SKILL` / `OFFENSE_ACTION`) can only hit **players not on your team**, and only if the world has PvP enabled; support skills (`SUPPORT_SKILL` / `SUPPORT_ACTION`) can only affect **teammates** (or any player when PvP is off in the world).

```yaml
- damage{amount=20} @EntitiesInRadius{r=5} ?mmoCanTarget{interact=OFFENSE_SKILL}
- heal{amount=10} @PlayersInRadius{r=8} ?mmoCanTarget{interact=SUPPORT_SKILL}
```

Team relationships come from QinhCoreLib's team bridge (QinhClass parties, for example). With MythicLib installed, MythicLib's own implementation is used.

---

## 6. Bundled example

`plugins/QinhSkills/integrations/mythic/QinhSkillsEcosystem.yml` holds MM skill examples for the bundled skills (`fire_wave`, `blade_slash`, `dash`, `shield`, and so on). Copy it into `plugins/MythicMobs/skills/` and run `/mm reload` to give the bundled skills real effects. See [Bundled Skills & Examples](../05-reference/bundled-skills-examples.md).
