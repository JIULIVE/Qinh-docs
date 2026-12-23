# Station Binding & NPCs

> Previous: [Workshop Hub](workshop-hub.md)　·　Next: [Multiblock Furnaces](multiblock-furnaces.md)

The GUI route has three kinds of entry points: **commands**, **block binding** and **NPCs**. NPCs are **not made by QF** — QF only provides a command that can open a GUI for anyone, and the NPCs themselves are left to dedicated plugins such as Citizens and Typewriter.

---

## 1. `/qf open`: the universal entry point

```text
/qf open [target] [player]
```

| Target | Opens |
|---|---|
| Empty / `forge` / `锻造` / `锻造台` | The default forge station (`config.yml` → `default-station`) |
| `<station id>` | A specific forge station (any type) |
| `workshop` / `工坊` | The Qinhuai Workshop hub |
| `strengthen` / `强化` / `强化台` | The QSt Strengthen Hall (requires QSt) |
| `identify` / `鉴定` / `鉴定台` | Identify bench |
| `reforge` / `重铸` / `重铸台` | Reforge bench |
| `repair` / `修复` / `修复台` | Repair bench |
| `disassemble` / `拆解` / `拆解台` / `分解` / `分解台` | Disassemble bench |
| `assembly` / `assemble` / `组装` / `组装台` | Assembly station (requires `qinhforge.assemble`) |
| `reskin` / `换皮` / `换皮台` | Reskin workbench |

- `identify` / `reforge` / `repair` / `disassemble`: if stations of that type with recipes exist, the one **first in id order** is opened (when there are several, the player is told "which one was picked and which others exist"); if there are none at all, the generic workbench using the global config is opened. To open one specific station, just write its station id.
- **With `[player]`**: opens it for the given online player, requires `qinhforge.admin`. **The console can run it** — this is what you bind to NPCs.
- Without a player, only the player themself can run it, which requires `qinhforge.use`.

---

## 2. Block binding

```text
/qf bind <station id | workshop | assembly | reskin>     run while looking at a block (within 6 blocks)
/qf unbind                                               run while looking at a block; detects the binding type automatically
```

- Once bound, players **right-click** the block to open the matching GUI; **sneak + right-click doesn't open it**, so admins can break the block or place things.
- A block can only have one binding: binding it again automatically removes the old one.
- Requires `qinhforge.admin`. Data is stored in `blocks.yml`, `assembly-blocks.yml` and `reskin-blocks.yml`.
- Players need `qinhforge.use` (the assembly station needs `qinhforge.assemble`).

> 🖼️ **[Image placeholder]** A main-city blacksmith shop: a smithing table block, grindstone and cartography table bound as a forge station / repair bench / workshop respectively　·　suggested `assets/bind-blocks.png`

---

## 3. NPCs (Citizens / Typewriter)

QF **doesn't make its own NPCs**. Build your blacksmith with the NPC plugin you know, then bind a command to it.

### Citizens

```text
# run as the player (the player needs qinhforge.use)
/npc command add qf open workshop -p

# run as the console; Citizens replaces <p> with the clicking player
/npc command add qf open workshop <p>
```

Swap `workshop` for any target, for example:

| NPC | Command |
|---|---|
| Blacksmith (hub menu) | `qf open workshop <p>` |
| Forgemaster | `qf open default_forge <p>` |
| Repairer | `qf open repair <p>` |
| Appraiser | `qf open identify <p>` |
| Enhancer (QSt) | `qf open strengthen <p>` |

> For the exact Citizens command arguments (`-p`, `<p>`, left/right-click handling, etc.), the official Citizens documentation is authoritative.

### Typewriter / other NPC plugins

As long as it can "run a command as the console and fill in the player name", write:

```text
qf open <target> <player name placeholder>
```

---

## 4. QI item actions

QI items can carry actions that open QF GUIs (requires QI):

| Action | Argument | Effect |
|---|---|---|
| `forge:open` | Station id; or `workshop`; empty = default station | Opens a forge station / the workshop |
| `forge:assemble` | — | Opens the assembly station |

Good for items like a "portable forging manual" or "workshop teleport stone".
