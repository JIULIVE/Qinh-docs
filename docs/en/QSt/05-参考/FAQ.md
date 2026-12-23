# FAQ

> In: [Reference](index.md)　·　Related: [Troubleshooting](troubleshooting.md) · [Glossary](glossary.md)　·　Back: [Home](../index.md)

---

### Does QSt have to be used with QinhItems?

No. QSt only has a hard dependency on QinhCoreLib. The native engine writes strengthening data into the item's PDC and applies stats through QCL, so vanilla items, MMOItems, NeigeItems, CraftEngine and other items can all be strengthened directly. Installing QI adds some extra integration (strengthening profiles built into items, the `strengthen:open` action, lore merging).

### GUI strengthening or immersive strengthening — which should I pick?

The two routes **coexist and follow exactly the same rules** (the same recipes, success rates, materials and failure penalties); only the way you operate them differs: the GUI route is clicking buttons, the immersive route is building a strengthen station and striking with a hammer. You can enable both and let players choose. See [Two Routes Overview](../03-immersive-evolution/two-routes-overview.md).

### How do I make a blacksmith NPC?

QSt doesn't create NPCs itself. Create an NPC with Citizens or Typewriter and bind the command `qst open` (run as the player); if it needs to run from the console, use QinhForge's `qf open strengthen <player>`. See [Blacksmith NPC & GUI Route](../03-immersive-evolution/blacksmith-npc-gui-route.md).

### Where are the strengthened stats stored? Will other plugins wipe them?

They are stored in the item's PDC (`qinhstrengthen:op.<recipe>`), and QSt pushes them per equipment slot into the QCL attribute pipeline without changing vanilla attribute modifiers. Reforging, renaming and similar operations won't lose them as long as the PDC is kept; QinhForge reforging moves the strengthening data over to the product by default.

### Can one piece of equipment use several recipes at once?

Yes. Each recipe's data is stored separately (`op.<recipe>`), and stats are added up per stat entry. A common combo is one `level_up` strengthen plus one `infuse` infusion.

### Where do I change the format of strengthening lore?

- QI items: strengthening lore is **rendered by QI**; change it in the `strengthen-lore` section of QI's `display.yml` (for example whether `percent` / `multiply` stat entries are shown as a suffix or folded into the number);
- Other items: QSt rewrites the numbers in stat lines in place; the name suffix, line-end deltas and the summary line are changed in the `display` section of QSt's `config.yml`.

See [Display & Lore](../02-server-guide/display-lore.md).

### Which features are off by default? How do I turn them on?

| Feature | How to enable |
|---|---|
| Hard pity | `pity.enabled: true` |
| Item success rate | `item-success-rate.enabled: true` |
| Dedicated success stone slot | `success-stone.enabled: true` |
| Double confirmation | `confirm.enabled: true` |
| Operation log | `logging.enabled: true` |
| Strengthen animation | `gui.animation.enabled: true` |
| Broken instead of destroyed | `fail.broken-instead-of-destroy: true` |
| Requirement check event | `requirement-check: true` |
| Equipment evolution | `evolution.enabled: true` |
| Unbound recipes apply to all items | `recipes.allow-unbound: true` |
| Lore summary line / line-end deltas | `display.show-delta: true` / `display.stat-changes: true` |
| Experience progress written on the item | `strengthen-xp.display.on-item: true` |
| Deconstruct | Add a `deconstruct:` section to the recipe with `enabled: true` |
| Randomly grant new stats | Recipe `give_random_stats.enabled: true` |

Run `/qst reload` after making all the changes.

### Can a failed strengthen make the equipment disappear?

It depends on the recipe: `fail_mode: keep` only loses the materials; `downgrade` drops stars; `destroy` destroys the item. For "high risk without actually deleting the equipment", turn on `fail.broken-instead-of-destroy: true`, which turns destruction into the broken state (repairable). See [Failure Penalties](../02-server-guide/failure-penalties.md).

### What happens when players take strengthened equipment to a vanilla anvil?

By default renaming, enchanting and repairing durability are allowed (the vanilla anvil keeps the left-hand item's data); using strengthened equipment as the right-hand material, or a result that would lose strengthening data, is blocked. See [Gems & Anvil Protection](../02-server-guide/gems-anvil-protection.md).

### Does the strengthen star level survive evolution?

That is decided by the evolution branch's `keep_star`. Socketed gems, when QinhGems supports it, are re-socketed into the new equipment by color, and any that don't fit are returned to the inventory. See [Equipment Evolution](../03-immersive-evolution/equipment-evolution.md).

### Can the evolution altar and the evolution GUI be used at the same time?

Yes. `evolution.core-action` only decides what "right-clicking the evolution station core" does (`altar` altar ritual / `gui` open the GUI); `/qst evolve`, bound evolution blocks and NPCs always open the GUI.

### Where is identification?

It has moved to QinhForge: `/qf identify` or the identify entry on the forge station. QSt only blocks unidentified items.

### How do I give VIPs double strengthening experience?

Configure permission → multiplier under `strengthen-xp.multiplier.permissions`, then give the VIP group that permission; for server-wide events use `/qst xp multiplier 2.0`. See [Experience Mode](../02-server-guide/experience-mode.md).

### Do I need to restart after changing recipes?

No, `/qst reload` is enough. Recipes, evolution routes, GUIs, language and structure blueprints are all reloaded.

### Can I show the star level with PlaceholderAPI?

Yes, `%qinhstrengthen_held_star%` and others, see [PlaceholderAPI Placeholders](../04-developer/placeholderapi-placeholders.md).
