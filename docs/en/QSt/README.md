# QinhStrengthen (QSt) Official Documentation

> **The Qinhuai equipment strengthening engine** — a "grow the gear you already have" system built for Paper / Purpur **1.21.11+** and **Java 25+**: star upgrades, stat growth, experience mode, inheriting, deconstructing and evolution.
>
> Current version: **1.0.0**　·　Alias: **/qst** (full name `/qinhstrengthen`)　·　Hard dependency: **QinhCoreLib**

---

QinhStrengthen (hereafter **QSt**) does one thing: **it makes the gear players already hold stronger**. It doesn't create new items (that's QinhForge's job). Instead, it layers "strengthen star + stat growth" data on top of a piece of equipment: +1, +2 … +15, and each level randomly raises a few stats. A failure may drop a star, break the item or even destroy it. Players can also build up experience to gain stars, pass an old item's stars to a new one, deconstruct strengthened gear to get materials back, or, once the star requirement is met, **evolve** it into a brand-new piece of equipment.

Strengthening has **two routes that never nest inside each other**, and the server owner picks whichever fits the server's style:

- **GUI route** — a blacksmith NPC in town (Citizens / Typewriter bound to a command) or `/qst open` opens the strengthen GUI; drag the item in and click "Strengthen";
- **Immersive route** — survival players build a "strengthen station" multiblock, place the item on an anvil and hammer it out strike by strike with a **forge hammer**, with floating stat text on every strike.

Evolution works the same way: **GUI evolution** (`/qst evolve`, NPC) and the **evolution altar** (build an evolution station, perform a ritual) coexist, and the server owner can switch between them with one setting.

> 🖼️ **[Image placeholder]** A collage showcasing QSt: left "strengthen GUI +7 → +8", middle "forge hammer striking on a strengthen anvil, popup +3 Attack Damage", right "equipment floating and spinning above an evolution altar"　·　suggested `assets/hero-strengthen-showcase.png`

---

## 📖 How to read this documentation

The docs are organized by **reader role**. First figure out who you are, then start from the matching entry point:

| I am… | Start here | What you'll learn |
|---|---|---|
| 🆕 **New to QSt** | [Getting Started → Overview](./01-入门/概览.md) → [Installation](./01-入门/安装.md) → [Quick Start](./01-入门/快速上手.md) | What QSt is, how to install it, and how to strengthen a vanilla iron sword to +3 |
| 🛠️ **Server owner / configurator** | [Server Guide Overview](./02-服主指南/概览.md) | Recipe binding, success rates and failure penalties, stat growth, experience mode, pity, strengthen stones, GUIs… |
| ⚒️ **Want players to hammer their own gear** | [Immersive Strengthening & Evolution](./03-沉浸式强化与进化/概览.md) | Building a strengthen station, forge hammer rhythm, per-strike popups, evolution altar rituals |
| 🧙 **Want a blacksmith NPC** | [Blacksmith NPC & GUI Route](./03-沉浸式强化与进化/铁匠NPC与界面路线.md) | Binding `qst open` and `qf open strengthen` with Citizens / Typewriter |
| 💎 **Using QinhGems / QinhItems** | [Gems & Anvil Protection](./02-服主指南/宝石与铁砧保护.md) · [Display & Lore](./02-服主指南/显示与lore.md) | Gems are never lost, evolution carries gems over, strengthen stats are merged into QI's display |
| 💻 **Plugin developer** | [Developer → API](./04-开发者/API.md) | `QinhStrengthenAPI`, events, backend extensions, PAPI placeholders |
| 📚 **Looking up commands / config keys** | [Reference](./05-参考/命令.md) | Command tree, permissions, `config.yml`, recipe field reference |
| 🩺 **Strengthen station does nothing / errors** | [Troubleshooting](./05-参考/诊断排错.md) · [FAQ](./05-参考/FAQ.md) | Common pitfalls and the order to check things in |

Not sure about a term (such as "recipe / profile", "star", "stat entry (token)", "native engine" or "safe star")? Check the [Glossary](./05-参考/术语表.md) any time.

---

## ✨ Core features at a glance

- **One recipe per item** — bind by naming a recipe in an item variable or via `applies_to`, and the strengthen station automatically works out "which strengthen profile this item should use"; strengthen parameters built into QI / MI items can be used directly too. See [Recipe Binding & Profiles](./02-服主指南/配方归属与档案.md).
- **Library-agnostic native engine** — strengthen data is stored in the item's own PDC, and stats all go through the QinhCoreLib attribute pipeline; vanilla, QI, MI, NI and CE items can all be strengthened, and QSt works even on its own. See [Core Concepts](./01-入门/核心概念.md).
- **Stars and success rate** — base rate + per-level decay, per-level success rate tables, tier brackets, formulas (PAPI placeholders allowed), min/max clamping. See [Recipe Basics](./02-服主指南/强化配方基础.md).
- **Failure penalties** — no penalty / drop stars (fixed or random within a range) / destroy / broken instead of destroyed, safe stars, protection materials, level loss on death, downgrade when durability hits zero. See [Failure Penalties](./02-服主指南/失败惩罚.md).
- **Stat growth** — N stat entries are randomly strengthened per level; linear / curve / compound growth, random ranges, Gaussian distribution, tier brackets, three shapes `flat` / `percent` / `multiply`, and randomly granting new stats on level-up. See [Stat Growth](./02-服主指南/词条成长.md).
- **Experience mode** — successes build up experience and a full bar gains a star; failures can grant experience too; VIP / event multipliers. See [Experience Mode](./02-服主指南/经验强化.md).
- **Pity and bonuses** — hard pity, success rate that stacks up on failures, luck stat, item success rate, a dedicated success stone slot, boost materials. See [Pity & Success Bonuses](./02-服主指南/保底与成功率加成.md).
- **Strengthen stones and items** — pick up a stone on the cursor and click the gear to strengthen it; infuse stones / convert stones open dedicated GUIs. See [Stones & Items](./02-服主指南/强化石与道具.md).
- **Infuse · Convert · Inherit · Deconstruct** — give a specific stat entry +1, swap a stat entry for a different stat, pass an old item's stars to a new item, deconstruct to refund materials. See [Infuse, Convert & Inherit](./02-服主指南/注魂转化与传承.md) and [Deconstruct](./02-服主指南/分解.md).
- **Immersive strengthening** — build a strengthen station, put the gear on the anvil, strike with the forge hammer in rhythm; perfect rhythm adds success rate, and every strike pops up the stats being "forged in". See [Hammer Strikes](./03-沉浸式强化与进化/锻造锤敲击.md).
- **Equipment evolution** — once the star requirement is met, consume materials to evolve into new gear (multiple branches), carrying over stars / stats / gems; via GUI or altar. See [Equipment Evolution](./03-沉浸式强化与进化/装备进化.md).
- **In-game recipe editor** — `/qst edit <recipe>` lets you edit values, materials and stat pools graphically and write them back to the file in one click. See [Strengthen GUI](./02-服主指南/强化界面.md).
- **Developer-friendly** — `QinhStrengthenAPI`, 4 events, registerable custom backends, PlaceholderAPI. See [Developer → API](./04-开发者/API.md).

---

## 🗺️ Full table of contents

See the **left sidebar** for full chapter navigation, or read chapter by chapter starting from [Getting Started → Overview](./01-入门/概览.md).

---

## ⚠️ Requirements

| Item | Requirement |
|---|---|
| Server | Paper / Purpur **1.21.11+** |
| Java | **25+** |
| Hard dependency | **QinhCoreLib** (must be installed first, otherwise QSt disables itself) |
| Optional soft dependencies | QinhItems, MMOItems / MythicLib, NeigeItems, AttributePlus, PlaceholderAPI, Vault, Legendinlay; it also integrates with QinhGems, QinhForge and QinhClass |

> If a soft dependency is missing, only the matching feature degrades and the plugin still starts normally. The minimal combo "QinhCoreLib + QinhStrengthen" is enough to strengthen vanilla gear. See [Installation](./01-入门/安装.md).

---

## 📌 Documentation conventions

- Things like `applies_to`, `immersive.core-action` and `QinhStrengthenAPI` are **config keys / code identifiers**. Copy them exactly as written; they are **case-sensitive**.
- Paragraphs like `🖼️ [Image placeholder]` are **spots reserved for images you add later**, with a suggested file name (put it in the `assets/` directory).
- Comments in code blocks are **notes / explanations**; keep the key names in English when you actually write YAML.
- All YAML paths are relative to `plugins/QinhStrengthen/` by default.
- For features that are "off by default", the docs always say **how to turn them on**. If you can't see a feature on a freshly installed test server, it's most likely off by default.
