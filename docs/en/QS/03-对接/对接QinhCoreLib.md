# QinhCoreLib Integration

> Previous: [MythicMobs Integration](mythicmobs-integration.md)　·　Next: [QinhClass Integration](qinhclass-integration.md)

QinhCoreLib (QCL) is QS's **only hard dependency**. QS doesn't implement attributes, databases or a script engine itself — it borrows all of it from QCL. This page lists which QCL capabilities QS uses and what you need to configure on the QCL side.

---

## 1. QCL capabilities QS uses

| QCL capability | What QS uses it for | What the server owner needs to do |
|---|---|---|
| **Cast events** (`QISkillUseEvent`) | The unified entry point for every cast source | Nothing |
| **Action handlers** | Registering `qinhskills:cast` with QinhItems | Make sure only one QCL is installed server-wide |
| **Attribute system** | Cooldown reduction, cost reduction, `attr_` conditions, parameter expressions, MM variables, the `buff` action, channeling slowdown | Configure attribute sources (gear, class, etc.) in QCL |
| **Damage types** | Settling MM skill damage according to `damage_type` | Nothing (QCL's damage-bonus / mitigation attributes are tunable) |
| **Attack settlement events** | Cooldown reduction on hit (`on_hit`) | Nothing |
| **Database** | Storing player skill profiles (table `qs_profiles`) | Configure SQLite or MySQL in QCL |
| **Script engine** | `pre_js` / `post_js`, namespace `qinhskills` | Make sure QCL's JavaScript support is working |
| **Team bridge** | Auto-targeting skipping teammates, the `mmoCanTarget` conditions | Install a team plugin (QinhClass, for example) |
| **Placeholder bridge** | Registering `%qinhskills_*%` | Install PlaceholderAPI |

---

## 2. Attributes

QS reads the player's **total** value in the QCL attribute system (gear, class and buffs all added together).

### Attributes QS uses for specific purposes

| Attribute key | Use |
|---|---|
| `cooldown_reduction` | Skill cooldown reduction, capped at 0.9 |
| `cost_reduction` | Resource cost reduction, capped at 0.9 |
| `movement_speed` | Temporarily slowed during channeling / wind-up (`channel.movement_slow`) |

### Using any attribute in a skill

| Where | Syntax | Example |
|---|---|---|
| Condition | `attr_<attribute key>` | `"attr_magic_attack:>=100"` |
| Parameter expression | Just the attribute key | `damage: "=20 + magic_attack * 0.5"` |
| MM skill | `<skill.var.<attribute key>>` | `<skill.var.magic_attack>` |
| Inline action | `buff` adds a temporary attribute | `"magic_attack;50;flat;10;burst"` |

For which attributes exist and how to define your own, see the [QinhCoreLib attribute system](../../QCL/02-server-guide/attribute-system.md).

---

## 3. Damage types

A skill's `execution.damage_type` decides how damage dealt by MM during that cast is settled:

| Value | Type | Which attributes apply |
|---|---|---|
| `physical` / `物理` | Physical | `physical_damage`, physical crit, etc. |
| `magic` / `法术` | Magic | `magic_attack`, `magic_damage`, magic crit, etc. |
| `skill` / `技能` (default) | Skill | `skill_attack`, `skill_damage`, skill crit, etc. |
| `true` / `真实` | True | `true_attack`, `true_damage`, pierces defense |
| `projectile` / `远程` | Ranged (projectile) | Projectile-related attributes |

The exact formulas are up to QCL; see the [QinhCoreLib attribute system](../../QCL/02-server-guide/attribute-system.md).

---

## 4. Database

QS player profiles (unlocks, levels, skill slots, resources, variables, cooldowns, charges) live in QCL's database connection, in the table `qs_profiles`. QS itself has **no** database configuration:

- QCL on SQLite → QS data lives in that same SQLite file;
- QCL on MySQL → when several servers share one database, player skill profiles are shared across servers automatically.

While the database isn't ready, QS enters "degraded mode": player profiles exist only in memory and are lost on logout, with warnings logged in the background. See [Data Storage](../04-developer/data-storage.md); for the QCL-side setup see [QinhCoreLib Data Storage & Placeholders](../../QCL/04-developer/data-placeholders.md).

---

## 5. Scripts

`pre_js` / `post_js` run on QCL's GraalJS engine. QS registers the namespace `qinhskills`, which maps to the folder `plugins/QinhSkills/scripts/`. For how to write them see [Scripts](../02-server-guide/scripting.md); for the engine itself see [QinhCoreLib Scripting Intro](../../QCL/02-server-guide/scripting-intro.md).

---

## 6. For developers: cast events and handlers

If another plugin wants to trigger QS skills "the way QinhItems does", there are two options:

1. Call QS's API (recommended; see [API](../04-developer/api.md));
2. Fire `QISkillUseEvent` through QCL's skill bridge (QS listens at `NORMAL` priority).

For the QCL-side interface, see [QinhCoreLib Actions & Skill Bridge](../../QCL/04-developer/actions-skill-bridge.md).