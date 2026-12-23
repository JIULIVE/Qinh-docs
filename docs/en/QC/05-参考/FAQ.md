# FAQ

> Previous: [Troubleshooting](troubleshooting.md)　·　Next: [Glossary](glossary.md)

### Does it work without QinhSkills?

Yes. Classes, levels, EXP, attribute points, skill trees, professions, parties, and boosters do not depend on QS. Without QS, skill unlocking / skill slots / skill levels have nothing to execute them; resource pools are maintained by QC itself, but there are no skills to consume them.

### How many classes can a player have at once?

Only one "active class" at a time. However, each class's level, EXP, and skill points are saved separately and do not reset when you switch back (the switch penalty only removes part of the old class's EXP within the current level; see [Class Change](../02-server-guide/class-change.md)).

### How do I set up an advanced class (Warrior → Berserker)?

In the target class's `requirements.classes`, list the prerequisite class and level (e.g. `warrior: 30`), then set `tier`. `berserker` and `archmage` in the default `classes.yml` are ready-made examples.

### How do I let players pick a class only once?

Enable [class tokens](../02-server-guide/class-change.md#class-tokens): `class-tokens.enabled: true`, `cost: 1`, `start: 1`. Once a player uses their only class token, they can no longer change class; after that, admins hand out more with `/qclass classtokens`.

### How do attribute points relate to QCL attributes?

QC does not calculate damage itself. Primary stats such as "Strength / Agility" that players add in the attribute panel are converted into QCL attributes (e.g. `physical_damage`) according to `primary-stats.yml`, and written into QCL under the source `qinhclass_attributes`. Final combat resolution is handled by the QCL attribute system. See [Attribute Points](../02-server-guide/attribute-points.md).

### Where are a class's built-in stat growth values defined?

In each class's `stats` section in `classes.yml`, using forms such as `{ base, per-level }` to grow with level, written into QCL under the source `qinhclass`. See [Class Definitions](../02-server-guide/class-definitions.md).

### I already have Parties / mcMMO parties. Do I still need `/qparty`?

No. Set `party.backend` to `parties` / `mcmmo` / `heroes`, or `auto`, and QC reads the external plugin's parties directly for EXP sharing and party bonuses; the built-in `/qparty` is disabled automatically. A restart is required after the change.

### How do I run a double-EXP weekend?

The default `boosters.yml` already includes `xp_2x` (`exp-multiplier: 2.0`, 48 hours by default). Run `/qbooster start xp_2x` from the console to enable it server-wide. See [Boosters](../03-party-progression/boosters.md).

### How do I give class EXP for votes / dungeon clears?

From the console: `qclass addexp {player} <amount>`. EXP sources with `trigger: command` in `exp.yml` can only be triggered by plugin code calling `QinhClassAPI.fireExp`; configuration alone won't make them work.

### Can QinhGems class veins be restricted by class?

Yes, use `%qinhclass_class_id%` in the vein `conditions`, e.g. `%qinhclass_class_id% == warrior`. Note: use `class_id`, not `class`; the latter returns the display name with color codes. See [Ecosystem Integration](../04-developer/ecosystem-integration.md).

### Can class weapons in the inventory still be used after switching class?

QC itself does not restrict items. For gear that "only a certain class can use", read QC's class / level in the QinhItems item use restrictions; see [Ecosystem Integration](../04-developer/ecosystem-integration.md). Item lore display is also handled by QI.

### Where is data stored? Can it be migrated?

In the `qc_*` tables of the QCL database, following QCL's database config; to migrate, move these tables along with it. See [Data Storage](../04-developer/data-storage.md).

### Can I change a player's level while they are offline?

Yes, with `/qclass offline <player> level <level>`. See [Commands](commands.md#offline).
