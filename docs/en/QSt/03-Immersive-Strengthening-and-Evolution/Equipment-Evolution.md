# Equipment Evolution

Once equipment reaches a specified star level, it can be **evolved** into another item (with possible branch routes), carrying over the strengthening star level, stats, and gems to the new item.

> Previous: [Hammer Strikes](./Hammer-Strikes.md)　·　Next: [Evolution Altar](./Evolution-Altar.md)

::: warning Disabled by Default
Evolution is disabled by default. Set `evolution.enabled: true` in `config.yml` and run `/qst reload` to enable. When disabled, the interface, altar, and lobby entrance are unavailable.
:::

---

## I. Enabling

```yaml
evolution:
  enabled: true
  title: "<dark_purple>Equipment Evolution</dark_purple>"
  core-action: altar
```

---

## II. Evolution Route Configuration

Place in `evolution/*.yml`. One file = one evolution definition.

```yaml
display: "&5Iron Sword - Evolution"
recipe: iron_sword_str

applies_to:
  - "vanilla:iron_sword"

branches:
  sharp:
    display: "&bSharp - Frost Blade"
    target: "qinhitems:frost_blade"
    required_star: 5
    keep_star: true
    chance: 1.0
    icon: DIAMOND_SWORD
    cost: 5000.0
    materials:
      - item: "qinhitems:frost_core"
        amount: 1
      - item: "vanilla:diamond"
        amount: 8
```

---

## III. Checks During Evolution

- Item cannot be stackable, locked, QI assembly product, broken, or unappraised
- Must match defined `applies_to`
- Has branch permission
- Star level >= `required_star`
- Enough materials and gold

---

## IV. Gem Migration

- New equipment keeps its own socket count
- Old gems are re-placed by color; ones that don't fit are returned to inventory

---

## V. GUI Evolution

| Entry | Description |
|---|---|
| `/qst evolve` | Open evolution GUI |
| `/qst evolve-station bind` | Bind block as altar |
| Strengthening Lobby | Lists all evolution definitions |

