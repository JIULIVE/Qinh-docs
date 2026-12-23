# Blacksmith NPC & GUI Route

> Previous: [Evolution Altar](evolution-altar.md)　·　Next: [Developer → API](../04-developer/qinhstrengthenapi.md)

Put a blacksmith in the main city and players open the strengthen GUI with a single click — this is the most common form of the GUI route. **QSt doesn't create NPCs itself**: create the NPC with Citizens or Typewriter, then bind a command to it.

---

## 1. Commands you can bind

| To open | Command | Run as |
|---|---|---|
| Strengthening (holding gear → strengthen page; empty hand → hub) | `qst open` | **Player** |
| The strengthen page for a specific recipe | `qst open <recipeId>` | Player |
| A named station (different recipes, cost multiplier) | `qst open <stationId>` | Player |
| Evolution GUI | `qst evolve` | Player |
| Deconstruction station | `qst deconstruct` | Player (requires `qinhstrengthen.deconstruct`) |
| Star inheritance | `qst merge <recipeId>` | Player |
| Strengthen hub (**the console can open it for a given player**) | `qf open strengthen <player>` | Console (requires QinhForge) |

::: tip Why "player / console"
Commands like `/qst open` and `/qst evolve` must be run by **the player themselves** (they read the item in the player's hand); running them from the console does nothing. In your NPC plugin, choose "run as player".
If you'd rather have the console run it, with QinhForge installed you can use `qf open strengthen <playerName>`, which opens the QSt strengthen hub for that player.
:::

---

## 2. Citizens example

Add a click command that "runs as player" to the selected NPC (Citizens' `npc command add` subcommand; check the docs for your installed Citizens version for exact arguments):

```
/npc select
/npc command add qst open -p
```

Run by the console (requires QinhForge; `<p>` is Citizens' player-name placeholder):

```
/npc command add qf open strengthen <p>
```

Add an "evolution mentor" too:

```
/npc command add qst evolve -p
```

## 3. Typewriter

In a Typewriter interaction / dialogue entry, add a "run command" action: run `qst open` as the player, or run `qf open strengthen <player placeholder>` as the console.

---

## 4. Giving them different styles: named stations

Want the main-city blacksmith and a "master blacksmith" to have different recipe ranges and prices? Use named stations:

```yaml
stations:
  novice_smith:
    allowed-recipes: [ iron_sword_str, broadsword_str ]
    cost-multiplier: 1.0
    title: "<gray>Apprentice Blacksmith</gray>"
  master_smith:
    allowed-recipes: [ flame_saber_str, void_reaver_str ]
    cost-multiplier: 0.8
    title: "<gold>Master Blacksmith</gold>"
    permission: qinhstrengthen.station.master
```

Bind `qst open novice_smith` / `qst open master_smith` to the two NPCs respectively. A station doesn't need a `block` (it can be command-only).

---

## 5. Other GUI entries

- Admins can bind any block as a strengthen / evolution station: `/qst station bind [recipe]`, `/qst evolve-station bind`;
- The "Strengthen" button in the QinhForge workshop GUI opens the QSt strengthen hub;
- The QI item action `strengthen:open` (see [Stones & Items](../02-server-guide/stones-items.md)).

> Once more: the GUI route and the immersive route **never nest into each other**. The blacksmith NPC opens the GUI; a player-built strengthen station is used by striking with a hammer, and right-clicking its core only shows the guide by default. See [Two Routes Overview](two-routes-overview.md).
