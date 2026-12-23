# QinhItems Integration

> Previous: [Integration Overview](integration-overview.md)　·　Next: [MythicMobs Integration](mythicmobs-integration.md)

QinhItems (QI) turns player actions (right-click, sneak left-click, taking a hit…) into "cast a particular skill"; QS handles the gating and the execution. The two connect through QinhCoreLib's action handler **`qinhskills:cast`**.

> For items, actions, assembly and sets on the QI side, see the [QinhItems docs](../../QI/index.md); for skill binding from QI's point of view, see [QinhItems Skill Binding](../../QI/02-服主指南/动作系统/技能绑定.md). This page covers only the QS-relevant parts.

---

## 1. Automatic connection

Once both plugins are installed, there is nothing else to configure. Look for this in the startup log:

```
[QinhSkills] 已向 QinhItems 注册 handler qinhskills:cast
```

That means the handler has been registered with QinhItems. If QS loads before QI, you'll instead see "QinhItems 尚未启用，等其启用后自动注册 handler" (QinhItems isn't enabled yet; the handler will register automatically once it is) — that's normal.

---

## 2. Item actions: casting a skill from a keypress

```yaml
# an item file under plugins/QinhItems/items/
demo_fire_blade:
  type: weapon
  material: golden_sword
  display_name: "<gold>Flame Blade</gold>"
  actions:
    triggers:
      left_click:
        trigger:
          atom: left_click
        refs:
          - handler: qinhskills:cast
            payload: "blade_slash"
      shift_right_click:
        trigger:
          atom: shift_right_click
        refs:
          - handler: qinhskills:cast
            payload: "dash"
```

::: warning Use the expanded form
The handler name `qinhskills:cast` contains a colon, so it **must** be written as two lines, `handler:` plus `payload:`. The single-line shorthand `- qinhskills:cast: blade_slash` does not work.
:::

### The three payload formats

| Format | Example | Description |
|---|---|---|
| Skill ID | `"blade_slash"` | Most common; you can also use an alias (QS `config.yml`'s `aliases`) or a node ID from a skill graph |
| Skill ID + mode | `"fire_wave:RIGHT_CLICK"` | The part after the colon is the mode name; the 1.0.0 cast pipeline ignores it, so this is the same as writing just the ID |
| JSON | `'{"skill":"fire_wave","params":{"damage":"30"}}'` | Can carry `params`, which are passed to the MM skill (see below) |

### Using `params` to give one skill different values

`params` in the JSON form are passed to the MM skill as variables and **override** same-named parameters in the skill definition:

```yaml
refs:
  - handler: qinhskills:cast
    payload: '{"skill":"fire_wave","params":{"damage":"30","radius":"4"}}'
```

Read them in MM with `<skill.var.damage>`. That way a "bronze sword" and a "legendary sword" can share one `fire_wave` skill and only differ in the numbers.

> Tip: `params` go to MythicMobs only; they never show up in inline action `{var_xxx}` or in script variables. Values accept plain text and numbers only (no commas, quotes or braces).

### Trigger names and the skill graph

An item's trigger name becomes the trigger type verbatim (`left_click` → `LEFT_CLICK`), and QS uses it to find a node in the skill graph. **If the graph has no node for that trigger key, the cast is silently dropped** — it does not fall back to the entry node. See [Cast Sources](../02-server-guide/cast-sources.md) for the mapping and the rules.

The least painful approach: make the item's key match the skill's `trigger.primary`, or use `SHIFT_RIGHT_CLICK`, which auto-generated graphs always include.

### Where to put the cooldown

QI actions can carry their own `cooldown`, but **skill cooldowns belong in the QS skill file**. Writing both stacks them, and the messages the player sees stop matching.

---

## 3. Part skills on assembled weapons

In QI's assembly system, a part can carry its own skills, which merge into the finished product:

```yaml
# plugins/QinhItems/assembly/parts.yml
ex_katana_blade:
  slot: blade
  skills:
    - id: iai_slash
      ref: 'qinhskills:cast{skill=iai_slash}'
      trigger: right_click        # defaults to right_click
      cooldown: 12s               # QI-side cooldown; better left to QS
```

| Form | Meaning |
|---|---|
| `skill: <skill id>` | Just the skill ID; `ref` can be omitted |
| `ref: 'qinhskills:cast{skill=x}'` | Explicit form |
| `ref: 'qinhskills:cast{skill=x,damage=40}'` | Extra key/value pairs are passed to MM as `params` (as in the previous section) |

- With the product in hand, skills fire on their `trigger`;
- If **any installed part breaks**, every part skill on the product stops working;
- Part skills are also picked up by [Weapon Skill Auto-Unlock](../02-server-guide/weapon-skill-auto-unlock.md).

::: warning Part skills need a QS definition too
The `iai_slash` and `arcane_bolt` examples shipped with QI have **no** matching skill files in QS, so pressing the key does **nothing at all** (silently). Define same-named skills (with matching MM skills) under QS's `skills/` first.
:::

---

## 4. Set skills

QI sets (`sets/sets.yml`) unlock keypress skills or combat-event skills once the required piece count is equipped:

```yaml
abilities:
  - trigger: right_click
    cooldown: 8s
    actions:
      - {handler: "qinhskills:cast", payload: "mage_arcane_burst"}
  - trigger: on_kill            # fires automatically on a kill
    actions:
      - {handler: "qinhskills:cast", payload: "warrior_bloodburst"}
```

When triggering from events like `on_kill` / `on_damage` / `on_hit`, the corresponding `ON_KILL` / `ON_DAMAGE` / `ON_HIT` must also appear in the `triggers` of the QS graph node.

---

## 5. Editor binding and instance binding

- **Item editor**: bind a QS skill to a trigger key visually (the skill list reads QS's loaded skills directly); saving is the same as writing a `qinhskills:cast` action.
- **Instance binding**: `/qi bindskill` writes the skill into **one specific item's** data, so only that item has it, and it travels with the item.

Both are picked up by weapon skill auto-unlock. For exact command usage, the QinhItems docs are authoritative.

---

## 6. Picking up a weapon unlocks its skills

On by default: when a player obtains an item carrying `qinhskills:cast`, the skills on it are **permanently unlocked**; casting from a held / worn item is allowed even if the skill isn't unlocked. Requires QinhItems 1.58.0 or later.

See [Weapon Skill Auto-Unlock](../02-server-guide/weapon-skill-auto-unlock.md). If you want skills to be obtainable only through classes or quests, turn it off:

```yaml
# QS config.yml
unlock:
  item-skills:
    on-obtain: false
    on-use: false
```

---

## 7. Troubleshooting

| Symptom | Cause |
|---|---|
| Nothing happens on keypress and no message either | No node for that trigger key in the skill graph; a misspelled payload skill ID; or no such skill in QS at all |
| "skill not unlocked" message | `item-skills` is turned off, or the item isn't triggered from the main hand / armor slot |
| Log says `handler 注册失败` (handler registration failed) | More than one QinhCoreLib is installed; QS and QI aren't loading the same one |

Set `debug: true` in `config.yml` for a step-by-step trace; see [Protocol & Debugging](../04-developer/protocol-debugging.md).
