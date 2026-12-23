> Previous: [Module System](module-system.md)　·　Next: [Structures & Placed Blocks](structures-placed-blocks.md)

# ⚔️ Combat Events & Damage API

QCL's native attribute backend ships a complete damage pipeline (melee / projectile / sweep / skill → damage bonuses → crit → elements → mitigation → final damage). This page explains which **events** on that pipeline you can listen to or modify, how to deal damage properly with **DamageService**, and the attribute read/write entry points added in 1.4.0.

> Packages: `com.qinhuai.corelib.combat` (events, DamageService) and `com.qinhuai.corelib.attribute` (attribute service). The pipeline events below only fire when the attribute module is on and the actual backend is `native`.

---

## 1. Pipeline events

| Event | Cancellable | When it fires | Typical use |
|---|---|---|---|
| `QinhDamageEvent` | ✅ | After the pipeline has computed every component (`DamagePacket`) of this hit, before writing back to the Bukkit event | Add / scale damage components, tag-based bonuses, cancel the whole hit |
| `QinhMitigationEvent` | ✅ | When a dodge / block / reduce entry from `mitigations.yml` is **about to take effect** | Veto a dodge (once cancelled the entry counts as not triggered and the next entry is checked) |
| `QinhAttackResolvedEvent` | ❌ | After the final damage has been written back to the Bukkit event (only when final damage > 0) | Stats, HUD, achievements, combo counters |
| `QinhOnHitEvent` | ✅ | When an on-hit effect from `on-hit-effects.yml` is about to run | Veto an effect (once cancelled it does not go on cooldown and the script does not run) |

Order for one melee hit: pipeline computation → `QinhDamageEvent` → final damage written back → `QinhAttackResolvedEvent` → attacker hooks (lifesteal etc.) → on-hit effects (`QinhOnHitEvent`).

### QinhDamageEvent (since 1.3.0, extended in 1.4.0)

```kotlin
@EventHandler
fun onQinhDamage(e: QinhDamageEvent) {
    val m = e.metadata
    if (m.hasTag("projectile")) e.scaleType(DamageType.PHYSICAL, 1.2)   // bow physical +20%
    e.scaleIfTagged("sweep", 0.8)                                        // whole sweep hit x0.8
    e.addPacket(5.0, DamageType.TRUE, source = "my_plugin")             // add 5 true damage
}
```

- `damage`: read/write the final damage of this hit (writing scales all components proportionally).
- `addPacket(value, damageType, element?, crit?, source?)`: add a damage component.
- `scaleAll` / `scaleType` / `scaleElement`: scale everything / by damage type / by element.
- `tags` / `hasTag` / `scaleIfTagged`: hit tags; the built-in pipeline sets `melee` / `projectile` / `sweep`.
- Cancelling the event cancels the vanilla damage of this hit.

### DamageMetadata / DamagePacket (1.4.0 additions)

`DamageMetadata` fields: `attacker`, `victim`, `cause`, `damageType`, `baseDamage`, `projectile`, `crit`, `pvp`, `penetration`, `trace` (text log of the resolution), `tags`, `packets`.

New in 1.4.0:

| Member | Purpose |
|---|---|
| `DamagePacket.additive` / `scalar` | Each component's additive and multiplicative factor: `finalValue = value × (1 + additive) × scalar` |
| `metadata.addAdditive(type or element id, amount)` | Add to the additive factor of matching components (several bonuses add up instead of compounding) |
| `metadata.multiplyScalar(type or element id, factor)` | Multiply the scalar of matching components |
| `metadata.addTag(tag)` / `hasTag(tag)` | Custom hit tags (always lowercased) |
| `metadata.applyMinimumDamage(min)` / `minimumDamage` | Floor for the final damage when there are components |
| `metadata.clone()` | Deep copy, handy for a "dry run" |
| `metadata.damageOf(type)` / `damageOfElement(id)` / `elementPackets()` | Final values by type / element |

### QinhMitigationEvent

Fields: `victim`, `mitigationId` (entry name in `mitigations.yml`), `kind` (`DODGE` / `BLOCK` / `REDUCE`), `physical`, `bypass` (true + element part, values before it triggers).

### QinhAttackResolvedEvent

Fields: `metadata`, `finalDamage`; shortcuts `attacker` / `victim` / `crit` / `pvp`, `hasTag()`, `damageOf()`. It is a read-only notification: changing `metadata` no longer affects this hit.

### QinhOnHitEvent

Fields: `attacker` (Player), `victim` (Entity), `effectId`, `damage`.

---

## 2. DamageService: dealing damage properly (1.4.0)

When a skill, thorns or an AOE needs to damage an entity, use `DamageService.damage(...)` instead of calling `entity.damage()` directly:

```kotlin
DamageService.damage(
    target = victim,
    amount = 30.0,
    source = caster,          // nullable; with a source the hit counts as "attacked by caster"
    ignoreImmunity = true,    // temporarily clears invulnerability ticks so multi-hit combos all land (restored afterwards)
    knockback = false,        // temporarily gives the target +100 knockback resistance, removed afterwards
    skill = true,             // mark as skill damage: the pipeline resolves it as skill damage, not a basic attack
)
```

- Returns `true` when the damage was applied; returns `false` if the target is already dead or the amount is not positive or not finite.
- Nested calls are safe (invulnerability ticks / knockback resistance are restored by depth counting).
- In JS scripts the equivalents are `qcl.damage(entity, amount)` (ignores invulnerability ticks by default, with knockback) and `qcl.damageEx(entity, amount, ignoreImmunity, knockback, skill)`.

### FakeEventRegistry

If your plugin fires "probe" damage events (for example a claims plugin testing whether an attack is allowed), register a predicate so the QCL pipeline skips them:

```kotlin
val predicate: (EntityDamageEvent) -> Boolean = { it is MyProbeDamageEvent }
FakeEventRegistry.register(predicate)
// on unload
FakeEventRegistry.unregister(predicate)
```

QCL already recognizes events whose class name is `FakeEntityDamageEvent` / `FakeEntityDamageByEntityEvent`, events starting with `Fake` in a `.fake` package, and events with damage ≤ 0.

### AttackHandlerRegistry (1.3.0)

Lets damage with a non-vanilla cause enter the component pipeline too. Implement `AttackHandler` (`id`, `handles(event)`, `resolveAttacker(event)`, `isProjectile(event)`) and register it with `AttackHandlerRegistry.register(handler)`.

---

## 3. Common AttributeService entry points

| Method | Purpose |
|---|---|
| `apply(entity, source, entries)` / `remove(entity, source)` | Write / remove a set of attributes for a source (parents are expanded to children by weight) |
| `applyWithMirrors(entity, source, entries)` | 1.4.0: under native, also mirrors "vanilla-mapped" attributes as modifiers; mob attribute mapping uses this |
| `buff(entity, key, amount, source, durationTicks, op)` | Add a (optionally timed) modifier and return its id; `durationTicks = 0` means permanent |
| `refreshBuff(...)` | Remove then re-add for the same source and key, useful for "refresh duration" |
| `removeModifier(entity, id)` / `removeModifierSource(entity, source)` | Remove modifiers |
| `total(entity, key)` / `totals(entity)` / `displayValue(entity, def)` | Read a total / all totals / the display value (vanilla instance value, parent average, effective reduction) |
| `bufferUpdates(entity) { ... }` | 1.4.0: several modifier writes in the block sync vanilla attributes only once at the end |
| `statInstance(uuid, key)` | 1.4.0: a view of one attribute: `base()`, `modifiers()`, `total()`, `addModifier(...)`, `removeModifier(id)` |
| `isModuleEnabled()` | 1.4.0: returns false when `attribute.enabled` is false; all calls then safely do nothing |

New in `AttributeRegistry`: `isParentKey(key)`, `parentKeyOf(child)`, `childrenOf(parent)`, `reductionChildren()`, `expandKeyed(key, amount)`.

---

## 4. Other combat-related entry points in 1.4.0

- `QinhHostLevelChangeEvent` (`com.qinhuai.corelib.event`): fired when the "level" of a host item changes. Fields: `player`, `item` (mutable), `source`, `key`, `oldLevel`, `newLevel`, `leveledUp`. Strengthening / gem plugins use it to notify each other.
- `PartyBridge` (`com.qinhuai.corelib.party`): a single registration point for party checks, `PartyBridge.register(Provider { a, b -> ... })`. Other plugins call `PartyBridge.isSameParty(a, b)` to detect allies; with no provider registered it always returns false.
- `DamageIndicators.showHeal(target, amount)`: shows a heal indicator (styled by `triggers.heal`). QCL never calls it itself; it is meant for skill / class plugins.

---

## 📖 Further reading

- [Mitigations & On-Hit Effects](../02-server-guide/mitigations-on-hit-effects.md): the server-owner config behind these events
- [BetterHud Popups](../03-external-plugins/betterhud-popups.md): driving the HUD from the same events
- [Ecosystem Extension API](ecosystem-extension-api.md)
