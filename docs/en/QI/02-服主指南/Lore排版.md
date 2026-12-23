# Lore Layout & Rendering

> Previous: [Quality Tiers & Naming](quality-display.md)　·　Next: [Attributes & Numbers](attributes-numbers.md)
>
> Related: [Item Definition](item-definition.md) · [Gem Sockets](gem-sockets.md) · [Item Updates & Refresh](item-updates.md) · [Placeholders](../05-reference/placeholders.md)

---

You don't write a QI item's lore line by line. QI **assembles it automatically from a layout table**: tier, enchantments, type, attributes, affixes, skill descriptions, gem sockets, set, description, requirements… Where each block comes from, in what order, and whether it shows at all is controlled by `config/lore-layout.yml`.

::: info Ecosystem rule: QI is the only owner of lore rendering
In the Qinh ecosystem, **item lore is drawn only by QI**. Other modules never edit lore directly; they write data through QI's interfaces, and QI re-renders:

- **QinhStrengthen (strengthening)**: attributes added by strengthening are read through QI's strengthen bridge and **merged into QI's attribute lines** (see §7);
- **QinhGems (gems)**: in `merged` mode, gem attributes are likewise **merged into the attribute lines** (see §8);
- **QinhForge (forging / reforging)**: tiers and reroll results are written into QI's variables / layer data, then QI is asked to refresh.

So to change how lore looks, editing QI's config is all you need.
:::

---

## 1. When lore is re-rendered

Lore is regenerated when:

- the item is first handed out (`/qi give`, drops, shops…);
- after `/qi reload`, QI items on online players are hot-refreshed automatically;
- you refresh manually with `/qi refresh ...`;
- another module (strengthen, gems, forge) changes data and asks QI to rebuild;
- [auto-update](item-updates.md) is enabled and its rules fire (off by default);
- items with PAPI placeholders are refreshed periodically by `lore-placeholders` (see §5).

After editing `lore-layout.yml`, run `/qi reload` and items in online players' hands switch to the new layout immediately.

---

## 2. `lore-layout.yml`: the layout table

`layout` is a top-to-bottom list of lines. Each entry can be:

- **`{anchor}`**: expands into that block's lines; if the block is empty it expands to 0 lines, leaving no blank line;
- **plain text**: output as one line, supporting MiniMessage, `&` codes, `{variables}` and `#attribute#`;
- **`{blank}`**: outputs an empty line.

Remove an anchor from `layout` and that block never shows.

```yaml
# config/lore-layout.yml (shipped layout)
layout:
  - "{tier}"
  - "{enchantments}"
  - "{item_type}"
  - "{attributes}"
  - "{mode}"
  - "{separator}"
  - "{affixes}"
  - "{gem_state}"
  - "{actions}"
  - "{sockets}"
  - "{set}"
  - "{description}"
  - "{restrictions}"
  - "{scaling}"
  - "{soulbound}"
  - "{parts}"
  - "{durability}"
```

### Available anchors

| Anchor | Content | Source |
|---|---|---|
| `{tier}` | Tier name | Item `tier` → `name` in `types/item_tiers.yml` |
| `{enchantments}` | Enchantment lines (e.g. "Sharpness V", in the client's language) | Enchantments on the item |
| `{item_type}` | "Item type: Weapon" | The type's `display_name`; template in `lines.item-type` |
| `{attributes}` | Attribute lines (attack damage, crit rate…) | `providers.ap` + gem merged + strengthen merge |
| `{mode}` | Current mode line + that mode's extra lore | The item's `modes` |
| `{separator}` | Separator line | Automatic (see below) |
| `{affixes}` | Lines produced by affixes / sections | `sections` / `affixes` |
| `{gem_state}` | Gem state line | Reserved block; usually empty in this version |
| `{actions}` | Skill / action description lines | `actions.lore` or each trigger's `lore` |
| `{sockets}` | Gem socket lines (empty / socketed / broken) | `gem-sockets`, gem plugins |
| `{set}` | Set lines (incl. pieces currently active) | `sets/` |
| `{description}` | Item description | The item's own `lore` |
| `{restrictions}` | Requirement lines (✔ / ✘) | `options.restrictions` |
| `{scaling}` | Weapon scaling / attribute requirements / two-handed note | Weapon specs |
| `{soulbound}` | Soulbound owner line | Item instance |
| `{parts}` | Assembled-weapon part details (part durability, weapon level, part skills) | Assembled weapons |
| `{durability}` | Soft durability line | Soft durability (must be enabled) |
| `{blank}` | An empty line | — |

If an unknown `{xxx}` sits on a line of its own, QI warns in the console and outputs it as plain text (resolved as a variable) — so a lone `{my_var}` line can be used to show a variable's value.

### The separator `{separator}`

The separator appears only when both hold: **something has already been output above it**, and **some block listed in `separator-triggers` below it has content**. The default trigger blocks are `affixes`, `gem_state`, `actions` and `sockets`. The separator style is fixed; for a different style, remove `{separator}` and write your own plain-text line.

### Line templates `lines`

```yaml
lines:
  item-type: "<gray>物品类型：</gray><white>{value}</white>"   # {value} = type display name
  gem-state: "<gray>▪ </gray><dark_gray>{value}</dark_gray>"
  action: "<yellow>▸ </yellow>{value}"                        # {value} = action description text
  mode: "<gray>当前模式：</gray>{value}"                       # {value} = mode name
  separator-triggers:                                         # blocks that trigger the separator
    - affixes
    - gem_state
    - actions
    - sockets
```

(The shipped templates are Chinese: 物品类型 = "Item type", 当前模式 = "Current mode". Translate them freely.)

::: warning Two hard rules (they keep gems from being wiped)
1. **Don't remove `{sockets}`**. Legendinlay / MagicGem gems are those very lines in the socket block; if the socket block isn't rendered, gems players have socketed are wiped on the next rebuild. QI warns in the console when a layout lacks `{sockets}`.
2. **Don't put `{parts}` / `{durability}` right above `{sockets}`** (within 3 lines above it). On rebuild QI locates the old gem lines using the few lines above `{sockets}`, and these two blocks vary in length, which breaks the lookup. Placing them below `{sockets}` or further away is fine.
:::

---

## 3. Per-type and named layouts

On one server you usually want weapons and materials to look different. `lore-layout.yml` supports three levels of layout, from highest to lowest priority:

1. **Named layout**: the item sets `lore-format: <name>` and uses `formats.<name>`;
2. **Per-type layout**: `per-type.<type id>`;
3. **Global layout**: `layout`.

```yaml
per-type:
  material:                 # materials only show tier, type and description
    - "{tier}"
    - "{item_type}"
    - "{description}"
  weapon:
    - "{tier}"
    - "{item_type}"
    - "{attributes}"
    - "{separator}"
    - "{sockets}"
    - "{blank}"
    - "<gray>—— Forged in Qinhuai ——</gray>"
    - "{description}"
    - "{restrictions}"

formats:
  showcase:
    - "{tier}"
    - "{blank}"
    - "<gray>This blade deals </gray>#attack_damage#"
    - "{blank}"
    - "{attributes}"
    - "{sockets}"
    - "{description}"
```

```yaml
# items/weapon.yml
showcase_blade:
  material: netherite_sword
  lore-format: showcase
```

- `per-type` **matches the type id exactly** and does not walk up to parent types: a layout for `weapon` doesn't apply to `sword` or `katana`.
- If `lore-format` names a layout that doesn't exist, QI falls back to the type's default layout and warns once in the console.

---

## 4. Three placeholder layers: when each is resolved

Free-text lines in lore and layouts accept three kinds of placeholders. They are **evaluated at different times**, which decides which one you should use.

### Layer 1: attribute anchors `#attribute#`

Writing `#attack_damage#` in the item's `lore` description or a free-text layout line **places the "attack damage" line here** (with its own rendering rules) instead of inside the `{attributes}` block:

```yaml
lore:
  - "<gray>This blade deals </gray>#attack_damage#"
```

- An attribute used by an anchor is automatically **removed** from `{attributes}`, so it doesn't appear twice;
- if the item **doesn't have** that attribute → the whole line is dropped (no half sentences);
- an attribute name that doesn't exist at all → output literally as plain text. MiniMessage colors like `<#ff0000>` are unaffected;
- the anchor name must match the key in `providers.ap` (case-insensitive).

### Layer 2: build-time variables `{xxx}`

Evaluated **at the moment the item is generated / rebuilt**, then baked into the lore text:

| Form | Meaning |
|---|---|
| `{variable}` | A variable from the item's own `variables` (incl. rolled results, `item_level`, etc.) |
| `{tier_name}` | Tier display name |
| `{tier_color}` | Raw text of the tier's `item-glow.color` |
| `{type_name}` | Type display name |

Once fixed, the value doesn't change unless the item is rebuilt. Variable names may only contain letters, digits, `_` and `-`; variables that can't be found stay as literal `{xxx}`. Variable syntax: [Variables](variables.md).

### Layer 3: PAPI placeholders `%xxx%`

**Deliberately not baked at build time**; instead they are computed **for the viewer** when shown to a player. Good for values that vary by player / time: your own money, kill count, class level, remaining cooldown… The upside is that changed values need no rebuild; the cost is that different players see different text — **don't use them for numbers that affect gameplay calculations**. Requires PlaceholderAPI; without it the raw text is shown.

---

## 5. PAPI dynamic refresh: `lore-placeholders`

```yaml
# config/display.yml
lore-placeholders:
  enabled: true        # on by default
  refresh-ticks: 40    # refresh interval (ticks), range 10–600, default 40 (2 s)
```

When enabled, QI periodically refreshes QI items in each online player's **36 inventory slots + armor + off hand**, provided that:

- the item definition's `display_name` / `item_name` / `lore` / action descriptions contain `%`, or some variable's expression depends on the viewer (contains `%`, `<papi::`, `<placeholder::` or `<script::`);
- the item is identified.

Lore that hasn't changed isn't rewritten (no flicker); items without placeholders cost nothing. If neither PlaceholderAPI nor QinhCoreLib's script engine is available, the refresh task doesn't start.

::: tip Note
- Resolved text is temporarily written into the item in the player's inventory; after trading / dropping, the next rebuild restores the placeholder template. This is inherent to dynamic lore.
- Only `%` **in the item definition** triggers periodic refresh. `%xxx%` in free-text lines of `lore-layout.yml` is resolved only once at rebuild.
:::

---

## 6. How attribute lines are shown

Each line in the `{attributes}` block is generated from an attribute key and value:

- **Display name, icon and unit** come from QinhCoreLib's attribute language files (`display_name` / `prefix` / `suffix` under `lang/`). Rename attributes or add resource-pack icons there; see [Attribute System](../../QCL/02-server-guide/attribute-system.md). Attributes with language entries show as "`icon` Name: +value`unit`"; if the unit contains `%`, the value is multiplied by 100 automatically.
- Attributes without language entries use the default style "Name + value"; when the key contains `rate` / `chance` / `penetration` and the value is between 0 and 1, it is shown as a percentage.
- Positive values get `+`, negative get `-`; one decimal place.

### Range and roll separators

```yaml
# config/display.yml
display:
  range-separator: " - "   # separator for "range damage" on finished items
  roll-separator: " ⎓ "    # marker for "will be rolled" in previews
```

| Written in the definition | Finished item shows | Preview shows (unidentified / reforge preview) |
|---|---|---|
| `10-15` (rollable scalar) | One rolled number, e.g. `13.7` | `10 ⎓ 15` |
| `10~15` (fixed range) | `10 - 15` | `10 - 15` |
| `10-12.5 ~ 15-17.5` (rollable range) | Each end rolled once, e.g. `11.5 - 16.8` | `10 ⎓ 12.5 - 15 ⎓ 17.5` |

Storage always uses the compact `~`; these settings only change the **displayed** symbols. Both separators accept any string (including MiniMessage tags). The arrow in the reforge preview "current value → new range" belongs to the forge GUI; change it in QinhForge's config.

> `attribute-mapping` in `config/display.yml` is not "attribute display names"; it decides which attribute names `base_values` and imported attributes use when written into `ap`. See [Attributes & Numbers](attributes-numbers.md).

---

## 7. Merged strengthen lines: `strengthen-lore`

With QinhStrengthen installed, attributes added to QI items by strengthening are **merged into QI's attribute lines** rather than added as a separate batch of lines:

- **Flat entries**: added directly to the matching attribute line. An item with "Attack Damage: +28" strengthened by +10 → "Attack Damage: +38". Attributes the item didn't have get a new line.
- **Relative (percentage) / multiply entries**: shown according to `ratio-display`.

```yaml
# config/display.yml
strengthen-lore:
  ratio-display: suffix        # suffix (default) | fold
  # {value} = percentage text (e.g. +10%) / multiplier (e.g. 1.2)
  relative-format: " <gray>(</gray><aqua>{value}</aqua><gray>)</gray>"
  multiply-format: " <gray>(</gray><light_purple>×{value}</light_purple><gray>)</gray>"
```

| Mode | Effect |
|---|---|
| `suffix` (default) | Suffixes on the same line: "Attack Damage: +45.8 (+10%) (×1.2)" |
| `fold` | Folded into the value: (base + flat) × (1 + percentage) × multiplier, e.g. "Attack Damage: +60.5" |

- If the item doesn't have the attribute and only percentage / multiply entries exist, both modes show it on its own line, e.g. "Lifesteal: +5%".
- In combat, percentage / multiply entries apply to the **player's total attributes**; `fold` is only an estimate based on this item's own values.
- Requires a QinhStrengthen version that supports this interface; older versions fall back to their own display.

How to configure strengthening itself: [QinhStrengthen](../../QSt/index.md).

---

## 8. Merged gem attributes: `merged` mode

Gems work the same way. `gem.stats-display` in `config/gems.yml` has two options:

- `socket-line` (default): gem attributes are shown separately under the socket line;
- `merged`: the gem's flat attributes are added directly to the item's own attribute lines ("Attack Damage: +28" with a +40 attack gem → "Attack Damage: +68", reverting automatically when removed), and the socket line no longer repeats them.

See [Gem Sockets](gem-sockets.md).

---

## 9. Details of other blocks

- **Enchantment lines**: QI shows enchantment names via client translation (following each player's language) + Roman-numeral levels, and hides the vanilla enchantment tooltip. When it detects plugins that draw their own enchantment lore — EcoEnchants, ExcellentEnchants, AdvancedEnchantments, Enchants, EnchantmentSolution, Zenchantments — QI steps aside: it draws no enchantment lines and doesn't hide vanilla enchantments. To show no enchantments at all, remove `{enchantments}` from the layout.
- **Requirement lines**: evaluated **per viewer** — met shows green "✔ Requirement: Level 20", unmet shows red "✘", undeterminable (e.g. the class plugin isn't installed) shows gray "⚠". Players with the `qinhitems.bypass.restriction` permission always see ✔.
- **Set lines**: show how many pieces the viewer currently has active.
- **Durability line**: only for soft-durability items, controlled by `soft-durability.show-lore` in `config/durability.yml`.

> 🖼️ **[Image placeholder]** The lore of a complete weapon, with the tier / attributes / affixes / sockets / description / restrictions blocks marked by color · suggested `assets/lore-anatomy.png`

---

## 10. A complete custom layout

```yaml
# config/lore-layout.yml
layout:
  - "{tier}"
  - "{item_type}"
  - "{blank}"
  - "<gray>「 Attributes 」</gray>"
  - "{attributes}"
  - "{mode}"
  - "{separator}"
  - "{affixes}"
  - "{actions}"
  - "{sockets}"
  - "{set}"
  - "{blank}"
  - "{description}"
  - "{restrictions}"
  - "{scaling}"
  - "{soulbound}"
  - "{parts}"
  - "{durability}"
  - "<dark_gray>Tier: {tier_name}　Type: {type_name}</dark_gray>"
```

This layout drops the enchantment lines, adds a small heading above the attributes, and prints a gray footer line using tokens. `/qi reload` applies it immediately.

---

## Next steps

- How to write attribute values and make them apply → [Attributes & Numbers](attributes-numbers.md)
- Variables and random numbers → [Variables](variables.md)
- Gem sockets and merged mode → [Gem Sockets](gem-sockets.md)
- When items get rebuilt → [Item Updates & Refresh](item-updates.md)
