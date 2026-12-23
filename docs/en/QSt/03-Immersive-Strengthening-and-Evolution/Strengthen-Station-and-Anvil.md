# Strengthen Station & Anvil

> Previous: [Two Routes Overview](./Overview.md)　·　Next: [Hammer Strikes](./Hammer-Strikes.md)

The Strengthen Station is a **multiblock structure** (using the same QinhCoreLib multiblock engine as QinhForge's blast furnace). Once built and activated, the **anvil** inside the structure becomes the "Strengthen Anvil": you place equipment on it and strike with a hammer.

---

## I. Default Blueprint

`strengthen-structures/default_strengthen.yml`:

```yaml
id: default_strengthen
display: "&bDun魂 Strengthen Station"

legend:                 # character → block (vanilla, or ce:/ia:/nexo: custom)
  S: SMOOTH_STONE
  I: IRON_BLOCK
  A: ANVIL
  C: LODESTONE

core: C                 # core block character, unique in the whole structure

layers:                 # from bottom to top, each layer is several rows
  - - "SSS"             # Layer 0: 3×3 smooth stone base, center iron block
    - "SIS"
    - "SSS"
  - - " C "             # Layer 1: center anvil (strengthen anvil), one block behind is the core lodestone
    - " A "
    - "   "

ports:
  A: anvil              # blocks marked with this character are "Strengthen Anvils"

activate-seconds: 3     # how many seconds after right-clicking core until activation; 0 = active immediately on成型
activate-sound: BLOCK_ANVIL_USE
```

- `ports: { A: anvil }` is key: **only blocks marked with the `anvil` port are strengthen anvils**. Old blueprints (lodestone pressing on the anvil, no ports) still work, just without a strengthen anvil;
- The anvil must have air **above it**, so equipment placed on it displays properly;
- The station doesn't need a fuel port; don't write `fuel-port`;
- You can place multiple blueprints in `strengthen-structures/` to create different station designs.

---

## II. Building & Activation

1. Build the structure according to the blueprint;
2. **Right-click the core** (lodestone) → structure forms, activates after `activate-seconds`;
3. When the structure is incomplete, right-clicking the core makes QinhCoreLib list missing blocks with their coordinates and particle markers;
4. Removing a block from the structure → structure deactivates, and equipment on the anvil drops in place.

Built stations and equipment on anvils are saved in `strengthen-structures.yml`, **restoring automatically after restart** (display entities regenerate).

---

## III. Building / Usage Requirements

Add to the blueprint:

```yaml
build-requires:          # who can build (checked on成型 / activation)
  - "permission:qinhstrengthen.station.build"
  - { type: papi, value: "%qinhclass_level% >= 10", display: "§7Class Level ≥ 10" }
use-requires:            # who can use (checked on right-clicking core / anvil)
  - "level:20"
```

Each requirement can be a `"type:value"` string or `{ type, value, display }`. Types match those in recipe `conditions`: `permission`, `level`, `world`, `food`, `money`, `item`, `papi` (for class / class level, use `papi`). See [Conditions & Limits](../02-Server-Guide/Conditions-and-Limits.md).

If requirements aren't met, the player sees "You cannot build / use this station" with reasons listed.

---

## IV. Right-click Core: Strengthening Guide

When `immersive.core-action: guide` (default), right-clicking an activated core opens a read-only **"⚒ Strengthening Guide"**:

| Slot | Content |
|---|---|
| How to Strengthen | 5-step tutorial: hold equipment, right-click anvil → left-click with hammer to strike → perfect rhythm adds success rate → materials deducted from inventory → empty hand right-click to retrieve |
| Equipment on Anvil | All equipment on anvils of this station, with星级, success rate, and placer |
| Hammer | Which items can serve as hammers (icon shows first parseable item from `hammer.items`, including custom models), and durability cost per use |

The guide bottom hints "Want GUI strengthening? Find the blacksmith in the main city." Set `core-action: gui` to open the strengthening GUI directly on core right-click (hold equipment for strengthen page, empty hand for lobby). When `immersive.enabled: false`, right-clicking core also opens GUI directly, and anvils are unavailable.

🖼️ **[Image placeholder]** Strengthening Guide GUI: tutorial book, anvil status, hammer icon　·　Suggested `assets/immersive-guide.png`

---

## V. Anvil Interactions

| Action | Effect |
|---|---|
| Hold **strenthenable equipment** and right-click anvil | Place it (1 item per anvil); see physical item flat on anvil surface + floating text |
| Hold **hammer** and left-click anvil | Strike once (see [Hammer Strikes](./Hammer-Strikes.md)) |
| Hold hammer and right-click anvil | See details in chat (星级, success rate, progress) |
| **Empty hand** right-click anvil | Retrieve equipment |

Floating text shows: `+3 → +4`, success rate, strike progress (or "N strikes done · outcome depends on your rhythm"), and operation hints. At max level: "Already maxed". No matching recipe: "No strengthening recipe".

```yaml
immersive:
  enabled: true
  hologram: true         # floating text above anvil
  display-scale: 0.5     # equipment display scale on anvil (0.1~1.5)
  sounds:                # "sound;volume;pitch", "none" to disable
    place: "ENTITY_ITEM_FRAME_ADD_ITEM;1;0.9"
    take: "ENTITY_ITEM_FRAME_REMOVE_ITEM;1;1"
    hit: "BLOCK_ANVIL_USE;0.7;1.0"
    perfect: "BLOCK_NOTE_BLOCK_BELL;0.6;1.7"
    miss: "BLOCK_STONE_HIT;1;0.6"
```

Success/fail/destroy sounds use the recipe's `success-sound` / `fail-sound` / `destroy-sound`.

---

## VI. Ownership & Land Protection

- Equipment on anvils can **only be retrieved or struck by the placer** (except players with `qinhstrengthen.admin`); others see a message with the placer's name;
- When land protection plugins deny interaction (e.g. in another player's claimed area), anvils and cores don't respond;
- Left-clicking an anvil with a hammer doesn't destroy the anvil.

---

## VII. Differences from GUI Route

The anvil uses the same strengthening logic: materials and gold **deducted from inventory**, conditions / cooldowns / daily limits apply normally, breaking / downgrade works normally, and successful equipment **stays on the anvil** to be upgraded further. The only extras are **perfect rhythm bonus** and **hammer durability cost**.
