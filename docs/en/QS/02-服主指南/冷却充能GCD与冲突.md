# Cooldowns / Charges / GCD / Conflict

> Previous: [Targeting](targeting.md)　·　Next: [Cast Modes & Channeling](cast-modes-channeling.md)

QS has four kinds of "can't cast right now" limits, checked in this order at the cast gate:

1. **The skill's own cooldown / charges** — this skill was just cast;
2. **Cooldown group** — a skill in the same group was just cast;
3. **Global cooldown (GCD)** — some skill was just cast and started a GCD;
4. **Conflict group** — **another** skill in the same conflict group was just cast (a very short window).

The first three return "skill on cooldown"; a conflict returns "skill conflict". All four limits **only take effect after a successful cast**; a failed cast (for example, an MM execution failure) starts no cooldown.

---

## 1. Skill Cooldown

```yaml
# Option A: flat (works for every skill)
cooldown_ms: 3000

# Option B: nested (only read when the ecosystem layer is valid, see the warning below)
cooldown:
  base: 3000
```

- The unit is **milliseconds**; `0` = no cooldown.
- Per-level cooldown: write it at `levels.<N>.cooldown_ms`.

```yaml
cooldown_ms: 3000
levels:
  1: { cooldown_ms: 3000 }
  2: { cooldown_ms: 2500 }
  3: { cooldown_ms: 2000 }
```

::: warning When `cooldown.base` is ignored
`cooldown.base` is only read when the skill's **ecosystem layer is valid**: it needs a legal `meta.category`, and active skills also need `trigger.primary`. If either one is missing, `cooldown.base` is ignored and the cooldown becomes 0. When in doubt, use the flat `cooldown_ms`.

Also, if a level appears under `levels` without its own `cooldown_ms`, that level falls back to the top-level `cooldown_ms` (not `cooldown.base`).
:::

Cooldowns are stored in the player profile, so they survive relogging and server restarts (kept for at most 24 hours; anything beyond that is discarded).

---

## 2. Cooldown Reduction and Cost Reduction

QS reads two attributes from QinhCoreLib's attribute system for each player:

| Attribute key | Effect | Cap |
|---|---|---|
| `cooldown_reduction` | Cooldown reduction; `0.2` = cooldown ×0.8 | 0.9 |
| `cost_reduction` | Resource cost reduction; `0.2` = `resource.*` costs ×0.8 | 0.9 |

Equipment, sets, and classes just need to grant these two attributes for them to take effect (for where attributes come from, see [QinhCoreLib Attribute System](../../QCL/02-server-guide/attribute-system.md)). `cost_reduction` only affects `resource.*`; it has no effect on `cost.health` / `cost.hunger` / `cost.items`.

Other plugins can also adjust a single skill's cooldown and costs through the API's **skill modifier**, see [API](../04-developer/api.md).

---

## 3. Charges (Multiple Uses)

```yaml
cooldown_ms: 4000
cooldown:
  charges: 2        # flat form: charges: 2
```

- With `charges` > 1, the skill can "store" N uses and only enters a real wait after N casts in a row.
- Charges **recover one at a time**: one charge returns per cooldown period until full. In the example above, after spending 2 charges, 1 returns at 4s and both at 8s.
- On first login, or if the skill has never been cast, charges start full.
- When the skill can't cast, the message is "0/2 charges (next in x.xs)".

The built-in `dash` skill uses 2 charges.

::: tip Charged skills vs. "cooldown reduction on hit / damage taken"
The `on_hit` cooldown reduction described below **does not apply to charged skills**. The API's cooldown-reduction methods (`reduceCooldownRemaining` / `reduceCooldownFlat`), however, do work on charged skills, acting on the recovery time of the "next charge".
:::

---

## 4. Cooldown Groups

```yaml
cooldown:
  group: blades      # flat form: cooldown_group: blades
  group_ms: 1500     # optional; omitted = this skill's own cooldown
```

Skills with the same `group` share a group cooldown: once any of them is cast, the **whole group** waits `group_ms`. This suits "several blade-wave skills sharing one interval".

- The group cooldown and the skill's own cooldown **coexist**; the skill can only cast once both have run out;
- Group names are case-insensitive.

---

## 5. Global Cooldown (GCD)

```yaml
gcd:
  triggers_ms: 800   # flat form: gcd_ms: 800
```

After this skill is cast, the player can't cast **any skill** for 800 ms (except those that ignore the GCD). This prevents several skills from stacking in the same instant.

```yaml
gcd:
  ignore: true       # flat form: ignore_gcd: true
```

Skills with `ignore: true` are not blocked by anyone else's GCD, and casting one **does not trigger** a GCD either. Common for mobility and survival skills.

Passive skills (and skills triggered from passives) likewise **ignore the GCD and don't trigger it**.

---

## 6. Conflict Groups

```yaml
conflict_groups: [melee_burst]
```

After a skill is cast, **other skills in the same conflict group** can't be cast within `gate.conflict_window_ms` (default 1000 ms), and the player sees "skill conflict". A skill never conflicts with itself.

In the built-in examples, `blade_slash` and `dash` are both in the `melee_burst` group: for 1 second after a slash you can't dash, and vice versa.

```yaml
# config.yml
gate:
  conflict_window_ms: 1000
```

> Note: `conflict_window_ms` is only read at server startup; restart after changing it.

::: tip Don't confuse this with conflicts
`conflict_groups` is **short-window mutual exclusion after casting**; `conflicts` in a skill definition is the **equipment-time mutual exclusion** for QinhClass — QS does not enforce it.
:::

---

## 7. Cooldown Reduction on Hit (on_hit)

```yaml
on_hit:
  cooldown_reduction_ms: 300     # each hit shaves off 0.3 seconds
  # or cooldown_reduction_pct: 0.1   # each hit shaves off 10% of the remaining cooldown
```

Every time the player **deals damage** (as determined by QinhCoreLib's attack resolution event), every skill that is on cooldown and defines `on_hit` gets its cooldown reduced. If both fields are written, only `_ms` is used.

```yaml
# config.yml
on-hit:
  enabled: true       # master switch
  throttle_ms: 250    # minimum gap between two effective reductions for the same player, so AoE / multi-hit damage can't wipe cooldowns instantly
```

- Only reduces the **skill's own** cooldown (and its cooldown group), not the GCD;
- **Does not apply to charged skills**.

---

## 8. Cooldown Ready Notification

```yaml
ready_notify: true
# or in expanded form
ready_notify:
  enabled: true
  sound: "block.note_block.pling"
  message: "&a{skill} &7已就绪"
```

When a skill's cooldown ends, QS plays a sound and shows an action bar notice, with `{skill}` replaced by the display name. Charged skills notify once per recovered charge. When `sound` / `message` are omitted, the global defaults in `config.yml` apply (the default config file doesn't include these two, so you can add them yourself):

```yaml
# config.yml
ready_notify:
  sound: "block.note_block.pling"
  message: "&a{skill} &7已就绪"
```

---

## 9. How Admins and Plugins Can Change Cooldowns

| Method | Description |
|---|---|
| API `clearCooldowns(player)` | Clears all of the player's cooldowns |
| API `reduceCooldownRemaining(player, skill, pct)` | Reduces the remaining cooldown by a percentage |
| API `reduceCooldownFlat(player, skill, ms)` | Reduces it by a fixed number of milliseconds |
| API `addSkillModifier(...)` | Changes cooldown / cost / params for a class of skills (flat, percentage, multiplicative) |

There is no clear-cooldown command in 1.0.0. See [API](../04-developer/api.md).

---

## 10. Showing Cooldowns in the UI

Placeholders (see [Placeholders](../04-developer/placeholders.md)):

| Placeholder | Contents |
|---|---|
| `%qinhskills_<skill>_ready%` | Whether the skill can be cast (`true` / `false`) |
| `%qinhskills_<skill>_cooldown%` | Remaining cooldown (seconds, one decimal) |
| `%qinhskills_<skill>_cooldown_ms%` | Remaining cooldown (milliseconds) |
| `%qinhskills_<skill>_charges%` / `_max_charges` | Current / max charges |