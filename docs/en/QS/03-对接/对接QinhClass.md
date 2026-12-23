# QinhClass Integration

> Previous: [QinhCoreLib Integration](qinhcorelib-integration.md)　·　Next: [Other Item Plugins](other-item-plugins.md)

QinhClass (QC) is a class / level plugin. Once it's installed, players' skill **acquisition, upgrades, slot assignment and mana** can all be managed by the class system, leaving QS to handle casting. QC integrates through QS's public API, so QS needs no extra configuration.

> For QC-side configuration (class skill tables, skill trees, skill slots, resource pools), see the [QinhClass docs](../../QC/index.md). This page covers what you'll see on the QS side.

---

## 1. Who owns what

| Concern | QC | QS |
|---|---|---|
| Where skills come from | Decided by class, level, skill points and skill tree | Only honors what's "unlocked" in the profile |
| Skill level | Writes the result of point spending and skill-tree bonuses into QS | Uses the `levels.<N>` cooldown, cost and parameters for that level |
| Skill slots | `/qclass bind`, locked slots, typed slots, per-tag limits | Casts by slot number (key slots / mouse wheel) |
| Mana / stamina | Computes max and per-second regeneration, pushes them to QS | Deducts on cast; never regenerates |
| Prerequisites / conflicts / tags | Reads `requires`, `conflicts`, `tags` from QS skills and enforces them | Stores only, never enforces |
| Cooldowns | Admin `/qclass nocooldown` clears them all at once | Tracks and enforces |

---

## 2. What QC does to QS profiles

| When | Action |
|---|---|
| Player reaches a class skill's unlock level / learns a skill | Unlocks the skill (`unlock`), writes its level (`setLevel`) |
| Class change, respec, or level too low | Locks (`lock`) skills managed by the old class and clears the matching skill slots |
| `/qclass bind` / `unbind`, locking slots | Writes / clears skill slots (`setSlot`) |
| Login, level change, attribute change, periodic regeneration | Pushes current resource value and max (`setResource` / `setResourceMax`) |
| `/qclass nocooldown` | Clears all cooldowns and charges (`clearCooldowns`) |
| Binding a skill slot | Reads whether the skill is active or passive (`isPassive`), checks whether it fits the typed-slot requirements |

So once QC is installed:

- **Stop managing class skills by hand with `/qs unlock` / `/qs lock`** — QC will revert them on its next refresh according to class rules;
- Non-class skills (quest rewards, weapon skills, etc.) can still be managed with QS commands or [Weapon Skill Auto-Unlock](../02-server-guide/weapon-skill-auto-unlock.md).

---

## 3. Skill tree metadata

These fields in QS skill files are **read specifically by QC**:

```yaml
tags: [melee, burst]            # QC's "at most N equipped skills with the same tag"
requires:                       # prerequisite: demo_slash at level 3
  demo_slash: 3
conflicts: [shield]             # conflict: can't be equipped alongside shield
hidden: false                   # whether to hide it in the skill list UI (up to the frontend to use)
```

QS enforces none of these. For field syntax, see [Skill Definition: All Fields](../02-server-guide/skill-definition-fields.md).

---

## 4. Resources

QC pushes the **max** and **current value** of class resource pools (`mana`, `stamina`, etc.) into the QS profile, and QS deducts from them when casting. Therefore:

- Resource names in skill costs (`resource.mana`) must match QC resource pool names;
- The max shown on the action bar and by `%qinhskills_mana_max%` comes from QC;
- Regeneration speed and whether resources regenerate in combat are configured in QC's resource pool.

Without QC, QS never regenerates resources; see [Cost, Conditions & Variables](../02-server-guide/cost-conditions-variables.md).

---

## 5. Skill slots and keys

A slot number bound in QC is the same number key as QS's key slots: after `/qclass bind 1 fire_wave`, sneak + 1 casts `fire_wave`. See [Key Slots & Mouse-Wheel Casting](../02-server-guide/key-slots-scroll-wheel.md).

---

## 6. Notes on the old MMOCore write-up

`integrations/QinhClass_MMOCore.md` in the plugin folder is an early QC / MMOCore comparison; statements in it such as "QC doesn't manage resources" are outdated. This page and the QC documentation are authoritative.