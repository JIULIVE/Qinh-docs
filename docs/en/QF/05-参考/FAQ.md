# FAQ

> Previous: [Troubleshooting](troubleshooting.md)　·　Next: [Glossary](glossary.md)

---

## Scope and routes

**Q: What's the difference between QF and QinhStrengthen?**
A: QF handles "**making things from materials**" and "**working on gear**" (reforge, repair, identify, disassemble, assembly, reskin); QSt handles the "**+N**" (enhancement star level and success rate). The typical loop: forge a base item with QF → enhance it with QSt → socket gems with QG. QF keeps the QSt star level when reforging. See [Overview](../01-getting-started/overview.md).

**Q: Do I have to choose between GUI forging and immersive forging?**
A: No. The two routes coexist without nesting into each other, and they read the same set of recipes. Give the main city a blacksmith NPC, and let players build their own furnaces in the survival world. See [Two Routes Overview](../03-workshop-immersive/two-routes-overview.md).

**Q: Can QF create blacksmith NPCs itself?**
A: No, and there are no plans to. Create the NPC with Citizens / Typewriter and bind a command like `qf open workshop <p>` to it. See [Station Binding & NPCs](../03-workshop-immersive/station-binding-npcs.md).

**Q: Why can't I just click a button to forge after right-clicking the furnace core?**
A: That's intentional — otherwise building a furnace would be pointless. By default the core opens the read-only forge guide. If you really want a button GUI, set `immersive.core-action: classic` or enable `immersive.guide.classic-button`.

**Q: Does it work without QinhItems?**
A: Yes. Just use references like `vanilla:` / `mmoitems:` for materials and outputs. Only the features that depend on QI are unavailable: the assembly station, QI identify / reforge, and the `forge:open` action.

---

## Recipes and forging

**Q: What's the difference between `output.amount: 4` and batch forging 4 times?**
A: The former produces 4 items in one forge and only charges one set of materials; the latter is 4 complete forges and charges 4 sets. The two can be combined. See [Stations & Recipes](../02-server-guide/stations-recipes.md).

**Q: Is `chance: 1` 1%?**
A: **No**, it's 100%. Numbers greater than 1 are read as percentages, and 1 is exactly "guaranteed". For 1%, write `0.01` or `"1%"`. Note that `chance` in the global disassemble table only accepts decimals from 0 to 1.

**Q: What happens if a player logs off during a timed forge?**
A: The queue runs on real time, so it keeps going while they're offline. When they log back in they're told "You have N forging job(s) complete", and they collect them at the forge station.

**Q: How do I remove the default identify / repair station?**
A: Default station files are re-extracted on reload if deleted. Just empty its `recipes:` (a station with no recipes won't be picked by type-based entries like `/qf open identify`, and the workshop also decides its entries based on "stations that have recipes").

**Q: Can one recipe have both a "one-time blueprint" and a "permanent blueprint"?**
A: Yes. Use `blueprint_once:<recipe>` for drops and `blueprint_keep:<recipe>` for shop sales; they don't affect each other.

---

## Quality and immersive

**Q: My material is clearly of a rare quality, so why is the quality score 0?**
A: The keys in `quality-scores` must be spelled exactly like the quality field values in the item library; QI items read the variable set by `quality-variable` (default is `rarity`; to use QI's `tier` you must explicitly write `quality-variable: tier`). See [Quality & Flexible Recipes](../02-server-guide/quality-flexible-recipes.md).

**Q: Is immersive forging stronger than GUI forging?**
A: For the same recipe, immersive forging additionally has furnace heat (adds to the quality score), the flame multiplier (multiplies stats), the strike rhythm bonus, and the extra bonus from perfect strikes in strike stats. These only matter for recipes that have `quality` + `generate`.

**Q: What are the 1.2k and 3.5w in the popup text? Can I switch them to Chinese units?**
A: They're QCL's number unit abbreviations, shared across the whole ecosystem. Change them to "万 / 亿" in QinhCoreLib's `config.yml` → `number-units.tiers`.

**Q: Does the forge hammer have to be a QI item?**
A: No. By default any vanilla mace counts as a hammer; you can also list CraftEngine items in `immersive.hammer.items`. If you only want QI hammers to count, write `items: []`.

**Q: Can other people take the materials I placed on an anvil?**
A: No. The first person to place materials becomes that anvil's owner; anyone else trying to take materials or strike is refused (except admins). Likewise, only the builder can dismantle a furnace.

**Q: Are the materials on an anvil lost when the server restarts?**
A: No. Items on the anvil top are saved together with the furnace and restored exactly after a restart. Progress partway through striking is not saved.

---

## Reforge / Repair / Disassemble

**Q: Why does reforging at the workbench say "This item has no bound reforge recipe", but a reforge stone works?**
A: Generic reforge (`/qf hand reforge`, the generic GUI when there is no reforge station, the anvil) only accepts `reforge.applies-to`; a reforge stone carries its own operation and isn't subject to this restriction. Reforge stations match by the recipe's `input:`.

**Q: Will reforging wipe my enhancement stars or gems?**
A: No. `protect-strengthen: true` (default) carries the star level over; with QG installed, gem sockets and socketed gems are carried over too.

**Q: Will disassembling eat my gems?**
A: The default is `gems.on-destroy: refuse`, which won't let you disassemble items with gems; switch to `salvage` to automatically retrieve the gems before disassembling. In no case are gems silently destroyed (unless you set `ignore`).

**Q: Disassembly gave nothing but still took my gear?**
A: Yes. As long as a disassemble recipe matched, the item is consumed even if none of the chance-based outputs hit — this stops players from rerolling for rare outputs over and over. Items that don't match at all are not consumed.
