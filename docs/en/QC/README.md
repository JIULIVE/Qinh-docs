# QinhClass (QC) Official Documentation

> **Qinh RPG class progression core** — a class / level / EXP / point allocation / skill tree system built for Paper / Purpur **1.21.11+** and **Java 25+**.
>
> Current version: **1.0.0**　·　Aliases: **/qc**, **/qclass**, **/qinhclass**　·　Hard dependency: **QinhCoreLib**

---

QinhClass (**QC** below) is the **player class layer** of the Qinh ecosystem: players pick a class (Warrior / Mage / Ranger...) and earn EXP to level up by killing mobs, mining, fishing, crafting and so on. Each level grants attribute points, skill points and tree points that players spend as they see fit. Class level in turn drives skill unlocks and skill levels in QinhSkills, drives mana / stamina caps and regeneration, and feeds all class stats into the QinhCoreLib attribute engine.

QC **handles progression only — it does not calculate damage**. It hands numbers to the QinhCoreLib attribute pipeline for resolution, hands skills to QinhSkills for casting, and hands "which class can use which gear" to QinhItems — each module minds its own business.

> 🖼️ **[Image placeholder]** In-game screenshot showing the QC class menu / level-up title / skill tree screen　·　suggested `assets/hero-class-menu.png`

---

## 📖 How to read these docs

The docs are organized by **reader role**. Figure out who you are, then start from the matching entry point:

| I am... | Start here | What you'll learn |
|---|---|---|
| 🆕 **New to QC** | [Getting Started → Overview](01-getting-started/overview.md) → [Installation](01-getting-started/installation.md) → [Quick Start](01-getting-started/quick-start.md) | What QC is, how to install it, how to get players into their first class and leveling up |
| 🛠️ **Server owner / configurator** | [Server Guide](02-server-guide/server-guide-overview.md) | Class definitions, EXP sources, anti-farm, point allocation, skill slots, skill trees, specializations, class change, respec, rewards, GUI |
| 👥 **Want parties / life professions / event boosters** | [Party & EXP Sharing](03-party-progression/party-exp-sharing.md) · [Professions](03-party-progression/professions.md) · [Boosters](03-party-progression/boosters.md) | Party EXP split, anti-AFK leeching, miner / fisher tracks, server-wide double EXP |
| 🔗 **Integrating with QS / QI / QG etc.** | [Ecosystem Integration](04-developer/ecosystem-integration.md) | Class skills, class gear restrictions, class vein conditions, forging / strengthening reading class level |
| 💻 **Plugin developer** | [API](04-developer/api.md) | `QinhClassAPI`, events, PlaceholderAPI placeholders, data tables |
| 📚 **Looking up commands / permissions / config keys** | [Reference](05-reference/commands.md) | `/qclass` `/qparty` `/qbooster` command trees, permissions, all config files |
| 🩺 **Players not gaining EXP / can't select a class** | [Troubleshooting](05-reference/troubleshooting.md) · [FAQ](05-reference/faq.md) | Common pitfalls and the order to check things |

Unsure about a term (e.g. "class tokens", "respec tokens", "specialization", "tree points", "profession")? Check the [Glossary](05-reference/glossary.md) anytime.

---

## ✨ Key features at a glance

- **Multiple classes, progress stored separately** — each class keeps its own level / EXP / point allocation; switching classes doesn't wipe anything, and you pick up where you left off when you switch back. See [Class Definitions](02-server-guide/class-definitions.md).
- **Event-driven EXP system** — killing mobs, mining, fishing, crafting, smelting, breeding, taming, advancements, enchanting, eating, dealing / taking damage... 13 triggers; each EXP source can use a formula, be restricted by class, and have conditions and cooldowns. See [Experience & Levels](02-server-guide/experience-levels.md).
- **Anti-farm** — spawner mobs, player-placed blocks (including cobblestone generators / piston-pushed blocks), and reversible crafts (iron ingot ↔ iron block) give no EXP by default. See [Anti-Farm](02-server-guide/anti-farm.md).
- **Primary stat allocation** — Strength / Constitution / Intellect / Agility / Luck; each point is fed into the QinhCoreLib attribute pipeline via a formula. See [Attribute Points](02-server-guide/attribute-points.md).
- **QinhSkills skill management** — skills auto-unlock by class level and skill levels are driven by it; skill slots can be generic / active / passive and can be hard-bound and locked; skill points for player-chosen upgrades; tag-based equip limits. See [Skills & Slots](02-server-guide/skills-slots.md).
- **Skill trees (talent trees)** — coordinate-laid-out GUI talent trees with hard / soft / mutually exclusive prerequisites, specialization branch roots, automatic adjacency connectors, and point-investment rewards. See [Skill Trees](02-server-guide/skill-trees.md).
- **Specializations** — pick-one-of-two stat builds within the same class (Guardian / Berserk Blade). See [Specializations](02-server-guide/specializations.md).
- **Mana / stamina resource pools** — QC handles caps and regeneration (stat-driven, out-of-combat regen, faster regen based on missing proportion); cost deduction is handled by QS. See [Resource Pools](02-server-guide/resource-pools.md).
- **Class change system** — tiers, prerequisite classes, permissions, PAPI conditions, class change materials, switch cost and penalties, class change cooldown, hard class token limits, default class. See [Class Change](02-server-guide/class-change.md).
- **Respec** — four kinds of reset (attributes / skills / skill tree / specialization), each with its own configurable cost, payable with respec tokens. See [Respec](02-server-guide/respec.md).
- **Level-up rewards + probability pity pool** — per-level / milestone / periodic rewards, with hard pity and geometric soft pity. See [Level-Up Rewards](02-server-guide/level-up-rewards.md).
- **Level-up effects** — titles, sounds, particles; can attach ModelEngine / BetterModel skeletal models. See [Level-Up Effects](02-server-guide/level-up-effects.md).
- **Party** — built-in `/qparty` or take over parties from Parties / mcMMO / Heroes; EXP sharing, anti-AFK leeching, party stat buffs. See [Party & EXP Sharing](03-party-progression/party-exp-sharing.md).
- **Professions** — account-level life tracks such as Miner / Fisher / Farmer. See [Professions](03-party-progression/professions.md).
- **Boosters** — timed EXP multipliers / regen multipliers / stats / command rewards, automatically restored after restart. See [Boosters](03-party-progression/boosters.md).
- **Customizable GUI** — main menu, class selection, skills, attributes, specializations and professions screens are all yml, running on the QinhCoreLib GUI framework. See [Class GUI](02-server-guide/class-gui.md).
- **API + events + placeholders** — `QinhClassAPI`, 7 events, thirty-plus `%qinhclass_...%` placeholders (plus dynamically composed prefixes per skill / profession / resource pool), and level leaderboards. See the [Developer docs](04-developer/api.md).

---

## 🗺️ Full table of contents

See the **left sidebar** for full chapter navigation, or start reading chapter by chapter from [Getting Started → Overview](01-getting-started/overview.md).

---

## ⚠️ Requirements

| Item | Requirement |
|---|---|
| Server | Paper / Purpur **1.21.11+** |
| Java | **25+** |
| Hard dependency | **QinhCoreLib** (must be installed first, otherwise QC will not enable; player data is stored in QCL's database) |
| Optional soft dependencies | QinhSkills, QinhItems, PlaceholderAPI, MythicMobs, ModelEngine, BetterModel, AttributePlus; optional party backends: Parties / mcMMO / Heroes |

> Without QinhSkills, classes / EXP / point allocation / resource pools work as usual, but "skill-side" features such as skill unlocks, skill slots and skill point allocation are unavailable; mana / stamina are stored by QC itself. See [Installation](01-getting-started/installation.md).

---

## 📌 Documentation conventions

- Things like `default-class`, `QinhClassAPI`, `%qinhclass_level%` are **code identifiers / config keys** — copy them exactly as written; they are **case-sensitive**.
- Paragraphs like `🖼️ [Image placeholder]` are **spots reserved for images to be added later**, with a suggested filename (place it in the `assets/` directory).
- Natural-language text in code blocks is **comments / explanation**; keep key names in English when writing actual YAML.
- All YAML paths are relative to `plugins/QinhClass/` by default.
- Every feature described as "disabled by default" comes with instructions for enabling it; not seeing them on a test server with default config is normal.
