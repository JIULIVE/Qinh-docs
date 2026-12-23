# QinhGems (QG) Official Documentation

> **Qinhuai gem middleware + Veins gameplay** — a "source-agnostic" gem socketing / strengthening / combining / reforging system built for Paper / Purpur **1.21.11+** and **Java 25+**, plus a standalone "Veins" build-crafting gameplay layer.
>
> Current version: **1.0.0**　·　Alias: **/qgem** (**/qg**, **/gems**)　·　Hard dependency: **QinhCoreLib**

---

QinhGems (hereafter **QG**) lets gear **get sockets, hold gems, and gain stats**. It **does not create items itself**: the gem item can be any item from QinhItems / MMOItems / NeigeItems / CraftEngine / Nexo / ItemsAdder, or even a piece of vanilla redstone — QG only decides "which item counts as a gem, and what it adds once socketed".

On top of that, QG has a standalone build-crafting gameplay layer called **Veins**: each gem carries randomly engraved "veins". The veins on all your equipped gems + the "focus" points you allocate yourself + the "raw jade" you strike out by hand add their points together, and reaching 5 / 10 / 15 points lights up stage 1 / 2 / 3 of a vein's effect. Building gear goes from "stacking numbers" to "spending points carefully".

> 🖼️ **[Image placeholder]** An in-game screenshot showcasing QG (socketing station + veins overview GUI + carving table)　·　suggested `assets/hero-gems-showcase.png`

---

## 📖 How to read this documentation

The docs are organized by **reader role**. First decide who you are, then enter from the matching entry point:

| I am… | Start here | What you'll learn |
|---|---|---|
| 🆕 **New to QG** | [Getting Started → Overview](01-getting-started/overview.md) → [Installation](01-getting-started/installation.md) → [5-Minute Quick Start](01-getting-started/quick-start.md) | What QG is, how to install it, and how to get your first gem socketed into gear |
| 🛠️ **Server owner / configurator** | [Server Guide](02-server-guide/server-guide-overview.md) | Gem definitions, sockets and socket colors, socketing and unsocketing, pity, strengthening / combining / reforging, resonance, soulbind… |
| 💠 **Want to play Veins** | [Veins](03-veins/veins-overview.md) | Innate vein roll tables, lighting up stages, focus and vein codex, raw jade and carving, murky veins and floors, class veins |
| 🔌 **Gem items come from another plugin** | [External Item Sources](02-server-guide/external-item-sources.md) | `mi:` / `qi:` / `ni:` and other references, `stat-source`, `render-lore`, the `qgem:` item source |
| 💻 **Plugin developer** | [Developer Documentation](04-developer/api.md) | `QinhGemsAPI`, events, Providers, accessory slot scanners, placeholders |
| 📚 **Look up commands / config keys / placeholders** | [Reference Manual](05-reference/commands.md) | Commands, permissions, the full `config.yml` table, resource files |
| 🩺 **Can't socket / not taking effect / errors** | [Troubleshooting](05-reference/troubleshooting.md) · [FAQ](05-reference/faq.md) | Common pitfalls and the order to check things in |

If you're unsure about a term (such as "host", "socket color", "innate veins", "focus", "raw jade"), check the [Glossary](05-reference/glossary.md) at any time.

---

## ✨ Core features at a glance

- **Source-agnostic gem recognition** — Gem items can come from any item plugin or from vanilla; QG recognizes them by item identity. Vanilla items are stamped with a marker by QG when issued, so it's not the case that "every piece of redstone is a gem". See [External Item Sources](02-server-guide/external-item-sources.md).
- **Sockets and socket colors** — Sockets come from QinhItems presets, drills, socket-granting gems, or admin commands; sockets can have colors (red / blue / …) and the gem color has to match, while "uncolored" gems and "wildcard" sockets don't care about color. See [Sockets & Colors](02-server-guide/sockets-colors.md).
- **Socketing / unsocketing** — Socket through the GUI or by "clicking twice" with the cursor; tiered extractors, random blind unsocketing, broken sockets and repair, and an all-in-one station. See [Socketing & Unsocketing](02-server-guide/socketing-unsocketing.md).
- **Success rate system** — Gems carry their own success rate, success rates can be read from lore, pity curves (per gem / shared per group), member and level bonuses, and tiered protection charms. See [Rates, Pity & Protection](02-server-guide/rates-pity-protection.md).
- **Strengthening / combining / reforging** — Built-in simplified versions, automatically taken over when QinhStrengthen / QinhForge is installed; XP mode, XP scrolls, and decompose refunds. See [Strengthening & XP Scrolls](02-server-guide/strengthening-xp-scrolls.md) · [Combining & Reforging](02-server-guide/combining-reforging.md).
- **Random stats and scaling** — `roll-min / roll-max` random stats, stats that vary by socket color, and scaling with the gear's strengthen level (scaling, off by default). See [Gem Stats & Scaling](02-server-guide/gem-stats-scaling.md).
- **Resonance sets** — Collect several gems of the same set across all your equipped gear for an extra tier of set stats. See [Resonance Sets](02-server-guide/resonance-sets.md).
- **Soulbind** — Once a soulbound gem is socketed, the gear belongs to whoever socketed it: others can't pick it up, can't move it, and it doesn't take effect even if they wear it. See [Soulbind](02-server-guide/soulbind.md).
- **Trigger effects** — Four triggers (on hit / when hit / right-click / aura), with potions, commands, action prefixes, and QinhSkills skills. See [Triggers & Actions](02-server-guide/triggers-actions.md).
- **Veins gameplay** — Innate veins rolled randomly and then locked in, free respec of focus, vein codex 3-3 → 6-6 → 9-9, facet-by-facet carving of raw jade, murky vein costs and floors, class veins, and an in-game tutorial book. See [Veins](03-veins/veins-overview.md).
- **Fully transparent** — Success rate breakdown preview, the veins overview spells out where each vein's points come from, and dozens of PlaceholderAPI variables. See [Placeholders](04-developer/placeholders.md).

---

## 🗺️ Full table of contents

See the **left sidebar** for full chapter navigation, or start reading chapter by chapter from [Getting Started → Overview](01-getting-started/overview.md).

---

## ⚠️ Runtime requirements

| Item | Requirement |
|---|---|
| Server | Paper / Purpur **1.21.11+** |
| Java | **25+** |
| Hard dependency | **QinhCoreLib** (must be installed first, otherwise QG won't enable; murky vein floors require QinhCoreLib **1.4.0+**) |
| Optional soft dependencies | QinhItems, QinhStrengthen, QinhForge, QinhSkills, MMOItems, NeigeItems, CraftEngine, Nexo, ItemsAdder, PlaceholderAPI, Vault |

> QG works even with no soft dependencies installed: sockets, strengthening, combining, and reforging all have built-in simplified versions. Installing QinhItems (preset sockets) / QinhStrengthen (strengthening) / QinhForge (reforging) hooks them up automatically with no configuration needed. See [Installation](01-getting-started/installation.md).

---

## 📌 Documentation conventions

- Tokens of the form `veins.focus.caps`, `stat-source`, `qgem:example_ruby` are **config keys / code identifiers** — copy them verbatim, **they are case-sensitive**.
- Paragraphs of the form `🖼️ [Image placeholder]` are **spots reserved for you to add images later**, already annotated with a suggested filename (put it in the `assets/` directory).
- Chinese text inside code blocks is **comments / explanation**; keep the key names in English for what actually gets written into YAML.
- All YAML paths are by default relative to `plugins/QinhGems/`.
- Player-facing text lives in `lang/<language>/messages.yml` (built-in `zh_cn` and `en_US`); the language follows QinhCoreLib's setting.
