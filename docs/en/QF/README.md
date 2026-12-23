# QinhForge (QF) Documentation

> **Qinhuai Forge** — an all-in-one workshop plugin for forging / reforging / repairing / disassembling / assembling / reskinning, built for Paper / Purpur **1.21.11+** and **Java 25+**.
>
> Current version: **1.0.0**　·　Alias: **/qf** (full name `/qinhforge`), workshop **/qinhworkshop** (`/gongfang`, `/qws`)　·　Hard dependency: **QinhCoreLib**

---

QinhForge (**QF** from here on) handles the half of the Qinhuai ecosystem that is about "**making things from materials**" and "**working on gear you already have**": forging new gear, rerolling random stats, restoring durability, identifying unknown items, breaking gear back down into materials, assembling parts into weapons, and changing gear appearance.

QF has **two gameplay routes that run side by side and never nest inside each other**:

- **GUI route** — a blacksmith NPC in your main city (command-bound through Citizens / Typewriter), bound blocks, `/qf open`, and the Qinhuai Workshop hub menu. Click buttons to forge, timed recipes go into a queue, and stones are used by dragging them onto gear right in the inventory.
- **Immersive route** — survival players **build a multiblock furnace** themselves from a blueprint, **place materials onto the anvil one by one**, and strike them with a **forge hammer** in rhythm. Furnace temperature, firing bonus and the stats forged in with every strike all show up live as popup text.

> 🖼️ **[Image placeholder]** A side-by-side image: on the left, the "Qinhuai Workshop" hub menu; on the right, a player raising a hammer at the anvil of an immersive furnace, with "+3 Attack Damage" floating above　·　suggested `assets/hero-forge-showcase.png`

---

## 📖 How to read these docs

| I am… | Start here | What you'll learn |
|---|---|---|
| 🆕 **New to QF** | [Getting Started → Overview](./01-入门/概览.md) → [Installation](./01-入门/安装.md) → [Quick Start](./01-入门/快速上手.md) | What QF is, how to install it, how to forge your first piece of gear |
| 🛠️ **Server owner / configurator** | [Server Guide](./02-服主指南/概览.md) | Stations & recipes, queue, blueprints, quality, reforge / repair / identify / disassemble, assembly, reskin |
| 🏙️ **Building a main-city blacksmith NPC** | [Station Binding & NPCs](./03-工坊与沉浸式/站点绑定与NPC.md) · [Workshop Hub](./03-工坊与沉浸式/工坊总菜单.md) | Bind NPCs with `/qf open <目标> [玩家]`, bind blocks with `/qf bind` |
| 🔨 **Building immersive forging** | [Two Routes Overview](./03-工坊与沉浸式/概览.md) → [Multiblock Furnaces](./03-工坊与沉浸式/多方块锻炉.md) → [Anvil & Forge Hammer](./03-工坊与沉浸式/锻砧与锻造锤.md) | Building the furnace, placing materials, strike rhythm, furnace temperature and firing bonus, strike stats |
| 🔗 **Using it with QI / QSt / QG** | [Ecosystem Integration](./02-服主指南/生态联动.md) | Writing the forge layer into QI, keeping strengthen stars, gem protection, assembling parts |
| 💻 **Plugin developer** | [Developer docs](./04-开发者/API.md) | `QinhForgeAPI`, events, placeholders, data storage |
| 📚 **Looking up commands / permissions / config** | [Reference](./05-参考/命令.md) | Command tree, permission nodes, every `config.yml` field |
| 🩺 **Something went wrong** | [Troubleshooting](./05-参考/诊断排错.md) · [FAQ](./05-参考/FAQ.md) | Common errors and how to track them down |

Not sure about a term (such as "station", "flexible recipe", "anvil", "firing bonus", "blueprint")? Check the [Glossary](./05-参考/术语表.md) any time.

---

## ✨ Key features at a glance

- **Stations + recipes** — one `stations/*.yml` file is one forge station; materials and outputs all use QCL item references (vanilla / QI / MI / CE / IA / Nexo…), with support for multiple outputs, chance-based by-products, effect-only recipes and station inheritance. See [Stations & Recipes](./02-服主指南/锻造站与配方.md).
- **Forge queue and batch forging** — timed recipes go into a queue and count down, even while the player is offline; use the `[次数 ±]` (count ±) buttons or Shift to forge many in a row. See [Forge GUI & Queue](./02-服主指南/锻造界面与队列.md).
- **Blueprints and forge level** — a blueprint can be stamped onto any item; forge level, XP curve, proficiency formula and anti-farm XP. See [Blueprints & Forge Level](./02-服主指南/图纸与锻造等级.md).
- **Quality and flexible recipes** — a score is calculated from the quality, amount and ratio of the materials put in, plus forge level and class level, which decides the quality tier and stat multiplier. See [Quality & Flexible Recipes](./02-服主指南/品质与柔性投料.md).
- **Reforge / repair / identify / disassemble** — each one can be set up as its own "recipe wall" workbench, or used directly on the main-hand item with `/qf hand`; reforge supports pity, failure chance and keeping strengthen stars. See [Reforge](./02-服主指南/重铸.md) and the related pages.
- **Use right in the inventory** — pick up a reforge stone / repair stone / disassembly hammer and click it onto gear to apply it (PDC tag or consumable bindings). See [Consumables](./02-服主指南/消耗品.md).
- **Assembly station** — assemble parts of QI modular weapons / take a whole weapon back apart, with a timed queue and part damage. See [Assembly Station](./02-服主指南/组装工作站.md).
- **Reskin** — change appearance in one click with a skin token, with bonus stats and potion effects, and it can be reverted. See [Reskin](./02-服主指南/换皮.md).
- **Qinhuai Workshop hub menu** — one GUI that navigates to forging / strengthening / gems / identify / reforge / repair / disassemble; while holding gear, the entries you can use light up automatically. See [Workshop Hub](./03-工坊与沉浸式/工坊总菜单.md).
- **Immersive forging** — multiblock furnace + anvil + forge hammer, rhythm judging, furnace temperature / firing bonus, strike stats popup text, owner and claim protection. See [Anvil & Forge Hammer](./03-工坊与沉浸式/锻砧与锻造锤.md).
- **Open API** — `QinhForgeAPI`, 8 events, PlaceholderAPI, QI actions `forge:open` / `forge:assemble`. See [Developer docs](./04-开发者/API.md).

---

## ⚠️ Requirements

| Item | Requirement |
|---|---|
| Server | Paper / Purpur **1.21.11+** |
| Java | **25+** |
| Hard dependency | **QinhCoreLib** (must be installed first, otherwise QF won't enable) |
| Optional soft dependencies | QinhItems, QinhStrengthen, QinhClass / MMOCore, MMOItems / MythicLib, Vault, PlaceholderAPI, QinhSkills, MythicMobs; QinhGems, CraftEngine / ItemsAdder / Nexo are detected automatically at runtime |

> QF itself **doesn't create items or NPCs**: materials and outputs are handled by whichever plugin owns those items (through QCL item references); gear lore rendering belongs to QinhItems, and QF only writes a `forge` data layer into QI items. See [Core Concepts](./01-入门/核心概念.md).

---

## 📌 Conventions in these docs

- Things like `qinhforge.use`, `immersive.strike-stats` and `QinhForgeAPI` are **permission nodes / config keys / code identifiers** — copy them exactly as written; they are **case-sensitive**.
- Paragraphs like `🖼️ [Image placeholder]` are **spots reserved for images you add later**, with a suggested file name noted (put them in the `assets/` directory).
- All YAML paths are relative to `plugins/QinhForge/` by default.
- Player-facing messages live in `lang/<language>/*.yml` (`zh_cn` and `en_US` are built in; the language follows QinhCoreLib's language setting).
