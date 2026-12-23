# Display & Lore

> Previous: [Actions & Logging](actions-logging.md)　·　Next: [Gems & Anvil Protection](gems-anvil-protection.md)

How an item "looks" different after strengthening: the `+N` name suffix, lore values, trailing increments, the summary line, the experience line. Core principle: **QSt only writes data; lore for QI items is rendered entirely by QinhItems**.

---

## 1. `display` settings

```yaml
display:
  enabled: true                                  # master display switch (off = keep data only)
  name-suffix: " <gray>+<yellow>{level}"         # name suffix, {level} = strengthen level
  show-delta: false                              # append a "strengthen bonus" summary line at the end of lore
  delta-line-prefix: "<dark_gray>强化加成: "       # shipped default; means "Strengthen bonus: "
  stat-changes: false                            # mark the strengthen contribution at the end of each attribute line
  stat-change-suffix: " <dark_gray>(<green>{delta}</green>)"
  stat-changes-chat: true                        # after a successful strengthen, list in chat what went up this time
```

| Key | Default | Effect |
|---|---|---|
| `name-suffix` | ` +N` | Adds the strengthen level after the name; removed at +0. **Only applies to items with a custom name** (unnamed vanilla items don't get it) |
| `show-delta` | Off | One full line at the end of lore, e.g. `Strengthen bonus: Attack +10, Crit Rate +5%, Health ×1.2` (the prefix comes from `delta-line-prefix`). Rewritten every time; doesn't stack |
| `stat-changes` | Off | Appends the increment to each attribute line: `Attack: 14 (+4)`. Lines carry a hidden marker; the old suffix is stripped before the new one is added, so it never piles up as `(+4)(+8)`; after turning it off, it's cleared automatically on the next strengthen |
| `stat-change-suffix` | | `{delta}` already includes its `+` / `-` sign; **don't add your own `+`**, or you'll get `(++4)` |
| `stat-changes-chat` | On | Lists "old value → new value" in chat; percentage entries show as `15%→20%`; native engine only |

### Number format

- Trailing increments and the summary line keep **one decimal place**, with trailing zeros removed: `+4`, `+2.5`;
- Entries whose name contains `rate` / `chance` / `penetration` (crit rate, penetration, etc.) and whose value is ≤ 1 are shown as percentages: `+5%`;
- In the summary line, `percent` entries show as `+20%` and `multiply` entries as `×1.4`.

> When an item carries several sets of strengthen data, **all recipes are summed and rendered once**: the name suffix uses the highest star, and attributes with the same name are added together.

---

## 2. QI items: merged display handled by QI

When QinhItems is installed and its version supports it (QI provides the "merge strengthen entries" capability), the attribute lore of QI items is **rendered entirely by QI**:

- QI merges "item base value + gems + strengthening" into a single line; attributes the item didn't originally have (e.g. "Health" randomly granted by strengthening) get **a new line**;
- `flat` entries are added straight into the value; `percent` / `multiply` entries are shown according to QI's config;
- QSt only appends on top of QI's rendered result: the `+N` in the name, the experience line (if enabled), and the optional trailing increment / summary line.

QI's settings are in `plugins/QinhItems/config/display.yml`:

```yaml
strengthen-lore:
  ratio-display: suffix      # suffix (default) | fold
  relative-format: " <gray>(</gray><aqua>{value}</aqua><gray>)</gray>"
  multiply-format: " <gray>(</gray><light_purple>×{value}</light_purple><gray>)</gray>"
```

| `ratio-display` | Display |
|---|---|
| `suffix` | Suffixes on the same line: `Attack: +45.8 (+10%) (×1.2)` |
| `fold` | Folded into the value: `(base + flat) × (1 + percent) × multiplier`, e.g. `Attack: +60.5` |

When the item didn't originally have the attribute and it only has a percent / multiply part, both modes show it on its own line, e.g. `Lifesteal: +5%`. `fold` is only an estimate based on this item's own values; in combat, percent / multiply apply to the player's total attributes. See the [QinhItems docs](../../QI/index.md) for details.

> QI **assembled products** can't be strengthened directly (strengthen the parts, then assemble), so nothing is counted twice.

---

## 3. Non-QI items: numbers rewritten in place

For vanilla, MI, NI, CE and other items, QSt **rewrites the numbers in existing attribute lines of the lore in place**: the original format and colors are strictly preserved; only the value changes, and no lines are added.

- Matching rule: the recipe entry's `display` must **exactly match** the attribute name in the item's lore for that line to be found;
- Range notation (`10 - 15`) is shifted as a whole; a leading `+` is kept; decimals are kept if the original had them;
- Before the first rewrite, the original value is saved as a baseline, and all later calculations are based on it, so it never drifts; when an entry is cleared, the original value is restored automatically;
- If the item has no matching lore line → the value still takes effect, it just isn't visible in lore; in that case you can enable `show-delta`.

---

## 4. Experience line

Experience-mode recipes **don't write experience onto the item** by default (it's only shown in the strengthen GUI preview); to write it, enable `strengthen-xp.display.on-item: true`. See [Experience Mode](experience-mode.md) for details.

---

## 5. Common issues

- **No `+N` on the name**: the item has no custom name (unnamed vanilla item), or `display.enabled: false`.
- **Lore numbers don't change**: on a non-QI item, the entry's `display` doesn't match the attribute name in the lore line; or the token is `percent` / `multiply` (only `flat` rewrites numbers).
- **Attributes added by strengthening don't show on a QI item**: the QI version is too old and doesn't support merging strengthen entries, so QSt falls back to "only rewrite existing numbers" mode, and entries without a matching line aren't visible. Just update QI.
