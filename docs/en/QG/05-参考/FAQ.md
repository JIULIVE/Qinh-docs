# FAQ

> Previous: [Troubleshooting](troubleshooting.md)　·　Next: [Glossary](glossary.md)

---

## Installation & dependencies

**Q: Does it work with only QinhCoreLib installed?**

Yes. Socketing, unsocketing, strengthening, combining, reforging, resonance, veins and carving all have native QG implementations. Once QinhItems / QinhStrengthen / QinhForge are installed, sockets, strengthening and reforging are automatically handed over to them for a more complete experience. The one thing to watch: the default drill references a QI item, so without QI you need to change `socket.drill.references`.

**Q: Who renders the gem description (lore)?**

QG handles the socket block ("which sockets the gear has and what is socketed", `socket.host-lore`) and the gem's own description. The overall layout of the gear's description (stat summary, rarity, stars, etc.) belongs to QinhItems.

---

## Sockets & colors

**Q: Drills open sockets with random colors, and my red gem won't fit?**

This is the old socket color system: with `socket.drill.color: random`, drills open sockets of random colors (red / blue / green…), and colored gems such as the Blazing Gem (red) and Flowing Gem (blue) can only go into a socket of the same color or a wildcard socket. There are three ways to lift the color restriction:

- Set `socket.drill.color` to empty or `uncolored`, so every opened socket is a wildcard socket;
- Write `color: ""` on the gem, making it an uncolored gem that fits any socket (the example vein gems do this);
- Run both systems side by side: colored gems use the "match the colors" gameplay, vein gems fit any socket.

See [Sockets & Colors](../02-server-guide/sockets-colors.md).

**Q: Does the socket remain after a gem is removed?**

Yes. Sockets belong to the gear; removing a gem only empties it. The only exception is sockets granted by a socket-granting gem (`grant-sockets`): when that gem is removed, the sockets it granted disappear with it.

**Q: Can sockets break?**

Not by default. Broken sockets and repair are both off by default; see [Socketing & Unsocketing](../02-server-guide/socketing-unsocketing.md) for how to enable them.

---

## Numbers

**Q: My gem has `attack_damage: { base: 5, per: 2 }`; why does it give +7 when socketed?**

A gem is born at level 1, and value = `base + per × level`, so level 1 already includes one `per`. See [Gem Stats & Scaling](../02-server-guide/gem-stats-scaling.md).

**Q: Do gem stats grow as the gear is strengthened?**

Not by default. Turn on `scaling.enabled` in `config.yml`; see [Gem Stats & Scaling](../02-server-guide/gem-stats-scaling.md).

**Q: How many gems of the same kind can one piece of gear hold?**

It depends on the gem definition's `max` / `max-group`, plus `restrict` item group limits; see [Item Groups & Restrictions](../02-server-guide/item-groups-restrictions.md).

---

## Veins

**Q: Do veins need to be enabled separately?**

They're on by default (`veins.enabled: true`). But only gems with a `veins:` section carry veins, such as the example vein gems and raw jade. Ordinary gems are unaffected.

**Q: Can veins be rerolled?**

No. They're rolled at the moment the gem is created and never change; combining inherits the veins of the first input, and reforging only changes stats, not veins. If you want better veins, farm another gem.

**Q: If two gems both have the same vein, does it stack?**

Yes. The points of the same vein on all equipped gems, the points allocated via focus, and the points struck out of raw jade are all added together, and then `stage-points` decides which stage lights up. But **only the highest stage applies**; stages don't stack with each other.

**Q: Does carving cost money?**

Free by default (`veins.jade.cost.amount: 0`). Change it here to charge for it; see [Raw Jade & Carving](../03-veins/raw-jade-carving.md).

**Q: Can murky veins drain a player's health to 0?**

No. Negative attributes from murky veins are protected by the attribute floors in QinhCoreLib 1.4.0+: health no lower than 10, movement speed no lower than 0.05. You can change these in QCL's `attributes.yml`; setting 0 = no floor. The floor only applies to QCL's own attribute modifiers — potion effects are not affected — and it never raises a player above their original base value. See [Murky Veins & Floors](../03-veins/murky-veins-floors.md).

**Q: What happens to class veins without a class plugin?**

Without PlaceholderAPI, conditions always pass; with PlaceholderAPI installed but no class plugin, a class vein's `==` condition fails, so the vein never lights up. See [Class Veins](../03-veins/class-veins.md).

---

## NPCs & GUIs

**Q: How do I make a "Gemsmith" NPC?**

QG doesn't make NPCs itself. Use Citizens or Typewriter to bind commands to the NPC that **run as the player**, such as `/qgem socket`, `/qgem carve`, `/qgem veins`. Players need the `qinhgems.use` permission (everyone has it by default); see [Permissions](permissions.md).

**Q: Can players do everything in their inventory without GUIs?**

Yes. With `socket.mode` / `unsocket.mode` set to `both` (default) or `cursor`, clicking gear with a gem on the cursor sockets it, and clicking gear with an extractor on the cursor unsockets; drills and XP scrolls also support cursor clicks. The immersive route and the GUI route can coexist.

**Q: Can the console open a GUI for a player?**

No. The `/qgem open` family can only be run by the player themselves. For NPC bindings, run the command as the player.
