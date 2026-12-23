# Hammer Strikes

After equipment is placed on the strengthen anvil, left-click it with a **hammer**. After enough strikes, success or failure is revealed; better rhythm means higher success rate; each strike displays the "forged" stat in a popup.

---

## I. What Counts as a Hammer

| Source | Force |
|---|---|
| Items with PDC tag `qinhforge:hammer` (QinhItems comes with "Forge Hammer" `forge_hammer` force 1, "Master Forge Hammer" `master_forge_hammer` force 2) | Tagged value |
| Items listed in `immersive.hammer.items` | 1 |

```yaml
immersive:
  hammer:
    items:
      - "vanilla:mace"               # Default: vanilla mace also counts as hammer
      # - "craftengine:qinhuai:forge_hammer"   # Custom model hammer
    durability-per-strengthen: 1     # How much durability to deduct per completed strengthen
```

- The `qinhforge:hammer` tag is **recognized by both QinhForge and QSt**; one hammer works in both;
- To only recognize QI hammers: write `items: []`;
- For custom model hammers: write CraftEngine items `craftengine:namespace:item_id` in `items`, or add `resource_pack.model` to QI hammer for CE model; the hammer icon in the guide shows the first parseable item from `items`;
- **Force**: progress per strike = force. A force-2 hammer advances twice as fast.

---

## II. How Many Strikes

**Random strikes (default)**: Each strengthen requires a random number of strikes between `[min, max]`—you might finish on the first strike, or you might strike up to the 10th. Success or failure is revealed on the final strike; overall success rate follows the recipe.

```yaml
immersive:
  random-hits:
    enabled: true
    min: 1
    max: 10
```

A single recipe can override with `anvil_min_hits` / `anvil_max_hits` (writing either, even with global disabled, activates random for that recipe).

**Fixed strikes**: When `random-hits.enabled: false`:

```
strikes = base-hits + current星级 × hits-per-star   (capped at max-hits)
```

```yaml
immersive:
  base-hits: 4
  hits-per-star: 0.5
  max-hits: 20
```

With fixed strikes, floating text shows progress bar `■■■■□□ 4/6`; with random strikes, it shows "N strikes done".

---

## III. Rhythm Judgment

```yaml
immersive:
  rhythm:
    min-interval-ms: 250          # interval faster than this = missed (hints "Too fast!")
    perfect-min-ms: 450           # interval between 450-1000 ms = perfect strike
    perfect-max-ms: 1000
    perfect-success-bonus: 0.1    # success rate × (1 + 0.1) when all strikes are perfect, prorated by perfect rate
  idle-reset-seconds: 60          # clear progress if stopped for this many seconds (0 = no clear)
```

- The first strike has no "interval", so it's not counted for perfect rate; perfect rate = perfect strikes / (total strikes − 1);
- Final success rate = recipe success rate × `(1 + perfect rate × perfect-success-bonus)` (still bounded by recipe limits);
- Perfect strikes have extra particles and sound; at the end, chat shows "Rhythm perfect rate: 80%, success rate bonus +8%".

---

## IV. Per-Strike Stat Popups

Each strike shows the stats "forged" this time above the anvil (sometimes one stat, sometimes several):

```
+1 Attack Damage
+0.01 Physical Crit Rate, +2 Attack Damage
```

```yaml
immersive:
  strike-stats:
    enabled: true
    pick-chance: 0.5      # probability each stat is revealed per strike (at least one revealed)
    popup: true           # floating text above anvil
    popup-ticks: 60       # how long popup lasts (ticks)
    popup-rise: 0.8       # how high popup rises (blocks)
```

- On the first strike, QSt **pre-rolls** all resulting stats for this upgrade, then splits the total increment into several parts, revealing them per strike; the last strike reveals the remainder;
- **Success** → all revealed stats attach to the equipment (exactly matching pre-rolled results); **Fail** → hints "Stats forged in failed"；
- Integer increments (like `+1`, `+3`) are also split per strike; decimal increments show up to two decimal places;
- Action bar shows progress and per-strike increment;
- Only **vanilla engine, direct strengthen** recipes have popups (xp mode, growth-backend recipes don't).

After successful strengthen, the equipment's stat change line at the end (with `display.stat-changes` enabled) shows **one decimal place**, e.g. `Attack Damage: 14.5 (+2.5)`. See [Display & Lore](../02-Server-Guide/Display-and-Lore.md).

🖼️ **[Image placeholder]** Strike moment: sparks particles + green popup "+2 Attack Damage" rising　·　Suggested `assets/immersive-strike-popup.png`

---

## V. Complete Strengthening Process

```
Pre-strike checks: cooldown / daily limit / materials / gold / conditions → if fail, prompt directly, no strikes
Each strike: too fast → miss; otherwise progress += force, record perfect, popup reveals stat
Strikes complete →结算 strengthen (success rate × rhythm bonus) → deduct materials & gold → deduct hammer durability
  Success: equipment stays on anvil (can continue to next level)
  Fail: downgrade / protection结算 normally, equipment stays on anvil
  Destroy: equipment disappears
```

After结算, progress resets, and the next strengthen rolls new strike count.
