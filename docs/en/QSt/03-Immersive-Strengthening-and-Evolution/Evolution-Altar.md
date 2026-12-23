# Evolution Altar

The Evolution Altar is a multiblock structure similar to the Strengthen Station.

---

## I. Structure

```yaml
id: evolution_altar
display: "&dEquipment Evolution Altar"

legend:
  S: SMOOTH_STONE
  I: IRON_BLOCK
  A: ENDER_CHEST
  C: LODESTONE

core: C

layers:
  - - "SSS"
    - "SIS"
    - "SSS"
  - - " C "
    - " A "
    - "   "

ports:
  A: altar

activate-seconds: 3
activate-sound: BLOCK_ENDER_CHEST_OPEN
```

---

## II. Usage

Right-click the core to open the Evolution GUI.

---

## III. Evolution Block Binding

Admins can bind a block as an evolution station:
```
/qst evolve-station bind
/qst evolve-station unbind
```
