# QinhSkills (QS) Official Documentation

> **The Qinhuai skill runtime** — a "skill brain" built for Paper / Purpur **1.21.11+** and **Java 25+**.
>
> Current version: **1.0.0**　·　Alias: **/qs** (`/qskills`, `/qskill`)　·　Hard dependency: **QinhCoreLib**

---

QinhSkills (hereafter **QS**) is the **skill engine** of the Qinhuai RPG ecosystem. It does exactly one thing: **given this action the player just took, can a skill fire, which one, and what gates must it pass first** — unlocking, cooldowns, charges, global cooldown, resource cost, cast conditions, automatic targeting, combos, channeling, toggles, passive triggers. QS decides all of it.

QS **deliberately draws no particles, deals no damage, and moves nothing**. What a skill actually looks like is handed to **MythicMobs (MM)**; damage numbers are settled by the **QinhCoreLib attribute system** (or another attribute plugin such as AttributePlus). For small skills that only need a message, a sound, or a self-buff, you can use QS's built-in **inline actions** and never write a single line of MM config.

> The division of labor in one sentence: **the item handles "pressed", QS handles "can it fire", MythicMobs handles "what it looks like", and the attribute system handles "how much it hits for".**

> 🖼️ **[Image placeholder]** A sequence of screenshots showing a skill cast (right-click weapon → action bar prompt → MM fire effect)　·　suggested `assets/hero-skill-cast.png`

---

## 📖 How to read this documentation

The docs are organized by **reader role**. First decide who you are, then enter from the matching entry point:

| I am… | Start here | What you'll learn |
|---|---|---|
| 🆕 **New to QS** | [Overview](01-getting-started/overview.md) → [Installation](01-getting-started/installation.md) → [5-Minute Quick Start](01-getting-started/quick-start.md) | What QS is, how to install it, and how to cast your first skill |
| 🧠 **Want to know what a cast actually goes through** | [Core Concepts](01-getting-started/core-concepts.md) · [Cast Pipeline](02-server-guide/cast-pipeline.md) | Input → skill graph → gates → execution → post-processing |
| 🛠️ **Server owner / skill author** | [Skill File Structure](02-server-guide/skill-file-structure.md) → [Skill Definition Fields](02-server-guide/skill-definition-fields.md) | Writing skills in YAML: triggers, targeting, cooldowns, costs, conditions… |
| 🎬 **Want combos / charging / toggles / passives** | [Graph & Combos](02-server-guide/graph-combos.md) · [Cast Modes & Channeling](02-server-guide/cast-modes-channeling.md) · [Passive Skills](02-server-guide/passive-skills.md) | Each advanced mechanic, one page at a time |
| 🔓 **Managing which skills players have** | [Unlocking & Profiles](02-server-guide/unlocking-profiles.md) · [Weapon Skill Auto-Unlock](02-server-guide/weapon-skill-auto-unlock.md) | Unlock / lock / levels / slots, and learning a skill just by picking up the weapon |
| 🔌 **Hooking skills into items / classes** | [Integration Overview](03-integration/integration-overview.md) | QinhItems native actions, MythicMobs, QinhClass, command bridges |
| 💻 **Plugin developer** | [API](04-developer/api.md) · [Events](04-developer/events.md) | `QinhSkillsAPI`, cast events, placeholders, data storage |
| 📚 **Looking up a command / config key / error** | [Commands](05-reference/commands.md) · [Config File](05-reference/config-file.md) · [Troubleshooting](05-reference/troubleshooting.md) | Command tree, every key in `config.yml`, result codes, FAQ |

Whenever you hit a term you don't know (such as "skill graph", "gate", "combo window", "direct cast"), check the [Glossary](05-reference/glossary.md).

---

## ✨ Feature overview

- **One unified cast pipeline** — item keypresses, commands, the API, key slots, and passive events all feed the same pipeline: normalize input → state machine → skill graph → execution plan → gates → execute → post-process. See [Cast Pipeline](02-server-guide/cast-pipeline.md).
- **Gates** — unlocking, cooldown / charges, cooldown groups, global cooldown (GCD), resources, health / food / item costs, conflict groups, declarative cast conditions. Each is checked in turn; any failure aborts the cast and tells the player why. See [Cooldown, Charges, GCD & Conflicts](02-server-guide/cooldown-charges-gcd-conflicts.md) and [Cost, Conditions & Variables](02-server-guide/cost-conditions-variables.md).
- **Automatic targeting** — `LOOK / NEAREST / FARTHEST / LOWEST_HP / HIGHEST_HP / RANDOM / AREA`, with range, cone angle, line-of-sight, entity type, and count limits. The chosen target is passed to MM as `@Target`. See [Targeting](02-server-guide/targeting.md).
- **Skill graph & combos** — every skill gets a graph: which keypress, in which state, goes to which node; `combos` define input sequences like "right → right → left" that fire a finisher. See [Graph & Combos](02-server-guide/graph-combos.md).
- **Three cast modes plus a wind-up** — `instant` / `channel` (progress bar, drains while casting) / `toggle` (keeps ticking cost), plus an interruptible `cast_delay_ticks` wind-up. See [Cast Modes & Channeling](02-server-guide/cast-modes-channeling.md).
- **22 passive triggers** — damaged, attack, kill, low health, periodic, shoot bow, projectile hit, enter / leave combat, equip / unequip, break block, place block, eat… each with probability, throttling, and re-entrancy protection. See [Passive Skills](02-server-guide/passive-skills.md).
- **Skill profiles** — each player's unlocks, levels, skill slots, resources, cooldowns, charges, and variables live in the QinhCoreLib database (SQLite / MySQL). See [Unlocking & Profiles](02-server-guide/unlocking-profiles.md).
- **Weapon skills unlock on pickup** — pick up a QinhItems item that carries skills (including part skills on assembled weapons) and you learn them permanently; a main-hand cast is allowed through even if the skill isn't unlocked yet. See [Weapon Skill Auto-Unlock](02-server-guide/weapon-skill-auto-unlock.md).
- **Inline actions** — messages, action bar, titles, sounds, potions, temporary attribute buffs, commands, variable writes, chained skills, delays, conditionals, weighted random, chat input capture. Simple skills need no MM at all. See [Inline Actions](02-server-guide/inline-actions.md).
- **MythicMobs execution bridge** — QS auto-generates a placeholder MM skill for every skill so you can verify the chain out of the box; **if you define an MM skill with the same name, yours is used and never overwritten**. Skill parameters, attribute snapshots, and targets are all injected into MM. See [MythicMobs Integration](03-integration/mythicmobs-integration.md).
- **Observable** — `/qs list`, `/qs info`, `/qs protocol`, a full-chain trace under `debug`, and built-in `/qs test` self-checks; PlaceholderAPI exposes cooldowns / charges / resources / channeling progress to HUDs. See [Placeholders](04-developer/placeholders.md) and [Troubleshooting](05-reference/troubleshooting.md).

---

## 🗺️ Full table of contents

For complete chapter navigation see the **sidebar on the left**, or start reading chapter by chapter from [Getting Started → Overview](01-getting-started/overview.md).

---

## ⚠️ Requirements

| Item | Requirement |
|---|---|
| Server | Paper / Purpur **1.21.11+** |
| Java | **25+** |
| Hard dependency | **QinhCoreLib** (must be installed first, otherwise QS stays disabled) |
| Optional soft dependencies | **MythicMobs** (skill presentation), **QinhItems** (item triggers, weapon skill unlock), **PlaceholderAPI** (placeholders), **AttributePlus** (damage numbers, optional) |

> You can start without MythicMobs: gates are still evaluated, but any skill that needs MM to execute will end in a "skill cast failed" result — only pure inline-action skills can fire. With MM installed, QS generates placeholder skills automatically; when `[QinhSkills] <skill name>` shows in chat on a trigger, the chain is working. See [Installation](01-getting-started/installation.md).

---

## 📌 Documentation conventions

- Values like `qinhskills:cast`, `target.mode`, `RIGHT_CLICK`, `QinhSkillsAPI` are **code identifiers / config keys / enum values**. Copy them verbatim — they are **case-sensitive** (enum values are read case-insensitively, but uppercase is recommended).
- Paragraphs marked `🖼️ [Image placeholder]` are **slots left for you to add a screenshot later**, with a suggested filename (drop it in `assets/`).
- Chinese text inside code blocks is **comments / explanation**; what you actually write into YAML keeps English keys.
- Skill files live in `plugins/QinhSkills/skills/<category>/`, skill graphs in `plugins/QinhSkills/graphs/<category>/`, and MM skills in `plugins/MythicMobs/skills/`.
- Time units: keys ending in `_ms` are **milliseconds**, `_ticks` are **game ticks** (20 ticks = 1 second), and `_seconds` are seconds.
