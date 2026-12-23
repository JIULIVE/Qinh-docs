# API Overview

> Previous: [Other Editors](../03-editor-gui/other-editors.md)　·　Next: [API Reference](api-reference.md)
> Related: [Events](events.md) · [Handler Development](handler-development.md) · [Ecosystem Integration](integration.md)

This page is for plugin developers: how to depend on QI, where the entry point is, how the API is grouped, and which conventions to follow when calling it. Full signatures for every method are in the [API Reference](api-reference.md).

---

## 1. Depending on QI

The QI runtime is already installed on the server. Your plugin only needs a **compile-time dependency** (`provided`) — don't shade QI into your own jar. QI hard-depends on **QinhCoreLib (QCL)**, and some API parameters / return types are CoreLib types (action handlers, attribute entries, attribute backends), so you will usually put QCL on the compile classpath too.

### Install to local Maven

```bash
mvn install:install-file -Dfile=QinhItems-1.0.0.jar -DgroupId=com.qinhuai -DartifactId=QinhItems -Dversion=1.0.0 -Dpackaging=jar
mvn install:install-file -Dfile=QinhCoreLib.jar -DgroupId=com.qinhuai -DartifactId=QinhCoreLib -Dversion=<QCL version> -Dpackaging=jar
```

### pom.xml

```xml
<dependency>
  <groupId>com.qinhuai</groupId>
  <artifactId>QinhItems</artifactId>
  <version>1.0.0</version>
  <scope>provided</scope>
</dependency>
<dependency>
  <groupId>com.qinhuai</groupId>
  <artifactId>QinhCoreLib</artifactId>
  <version><!-- same as the QCL on your server --></version>
  <scope>provided</scope>
</dependency>
```

### plugin.yml

```yaml
# QI is optional:
softdepend: [QinhItems]
# QI is required:
# depend: [QinhItems]
```

`softdepend` / `depend` makes sure QI is enabled before your plugin. For optional integration, check `Bukkit.getPluginManager().isPluginEnabled("QinhItems")` before calling.

---

## 2. Entry point: `QinhItemsAPI`

```
Package: com.qinhuai.items.api
Class:   QinhItemsAPI   (Kotlin object singleton)
API version constant: QinhItemsAPI.API_VERSION = 1
```

- **Kotlin** calls it directly: `QinhItemsAPI.isQinhItem(stack)`
- **Java** goes through `.INSTANCE`: `QinhItemsAPI.INSTANCE.isQinhItem(stack)`

### Two ways to integrate

| Approach | Good for | How |
|---|---|---|
| **Compile-time dependency** | Your plugin can't work without QI, or you load the related module only when QI is present | Add it as in section 1 and `import com.qinhuai.items.api.QinhItemsAPI` |
| **Reflection** | QI is optional and you don't want class-loading failures when it's missing | Use QI's class loader: `Class.forName("com.qinhuai.items.api.QinhItemsAPI", true, qi.javaClass.classLoader)`, read the static `INSTANCE` field, then call methods by name |

Qinh's own QinhForge / QinhStrengthen / QinhGems / QinhSkills / QinhRuins all use **reflection**, so they keep working without QI. See section 8 for a template.

---

## 3. Method groups (facades)

Methods on `QinhItemsAPI` are split into "root methods" and 6 facades:

| Group | Access | What it covers |
|---|---|---|
| Root methods | `QinhItemsAPI.xxx(...)` | Item identification, definitions, use restrictions, soulbinding, container-break protection, identification / broken state / durability, attribute contributions, skill ids, reforge preview, gem socket colors |
| Assembly | `QinhItemsAPI.assembly()` | Build items by id, rebuild, reforge, read/write layer patches, detect foreign plugin data |
| Variables | `QinhItemsAPI.variables()` | Read variables, trace their origin, runtime overrides, lock / unlock, refresh |
| Layers | `QinhItemsAPI.layers()` | Type-safe reads of values in layer patches |
| Bridges | `QinhItemsAPI.bridges()` | Provider snapshots, register Provider bridges / compile hooks |
| Actions | `QinhItemsAPI.actions()` | Register action handlers, look up action tables, manual dispatch, payload schemas |
| Combat | `QinhItemsAPI.combat()` | Combat module switch, attribute backend, refresh equipment attributes (= `QinhCombatAPI`) |

> Tip: the facade is `bridges()` (plural), not `bridge()`.

---

## 4. The most common tasks

### Build an item by id

```java
ItemStack item = QinhItemsAPI.INSTANCE.assembly().build("legendary_sword", 1);
// unknown id / cancelled by an event / material failed to resolve → null
```

To get the "unidentified" form directly: `QinhItemsAPI.INSTANCE.buildUnidentified("legendary_sword")`.

### Is it a QI item? Get its id and definition

```java
boolean isQi = QinhItemsAPI.INSTANCE.isQinhItem(stack);
String id = QinhItemsAPI.INSTANCE.getItemId(stack);                 // non-QI → null
QinhItemDefinition def = QinhItemsAPI.INSTANCE.getDefinition(stack); // definition deleted → null
```

### Check soulbinding before market / mail

```java
if (QinhItemsAPI.INSTANCE.isSoulbound(stack)) {
    UUID owner = QinhItemsAPI.INSTANCE.getSoulboundOwner(stack);
    // refuse the listing, or only allow mailing back to owner
}
```

### Write your system's data onto an item (enhance level, forge quality…)

Write it as a **layer patch** and let QI rebuild and render the lore — don't edit the lore yourself:

```kotlin
val pack = QinhLayerPatchPack(
    id = "forge", owner = "forge", priority = 15,
    variables = mapOf("forge_quality" to "3"),
)
val (updated, result) = QinhItemsAPI.assembly().applyLayerPatch(stack, pack)
if (result == LayerWriteResult.OK && updated != null) player.inventory.setItemInMainHand(updated)
```

Write domains, semantic red lines and other rules are in [Layers & Assembly](layers-assembly.md).

### Register an action handler

```kotlin
QinhItemsAPI.actions().registerHandler(object : QinhActionHandler {
    override val handlerId = "myplugin:hello"
    override fun dispatch(context: QinhActionContext): ActionDispatchResult {
        context.player.sendMessage("payload = ${context.payload}")
        return ActionDispatchResult.HANDLED
    }
})
```

Write `handler: myplugin:hello` in the item YAML to call it. See [Handler Development](handler-development.md).

### Listen to item events

```java
@EventHandler
public void onUseCheck(QinhItemUseCheckEvent e) { /* custom use restriction */ }
```

All events are listed in [Events](events.md).

---

## 5. Calling conventions (read this)

### Main thread only

QI reads and writes item PDC, fires Bukkit events and rebuilds items. From async contexts (database callbacks etc.), switch back with `Bukkit.getScheduler().runTask(...)` first.

### Null checks

For "not a QI item", "unknown id" or "definition deleted", read methods return `null` / empty collections / `false`, and write methods return `null` or a result carrying a failure code. **Always null-check.**

### "Mutate the input + return a new stack"

Many write methods (`applyLayerPatch`, `variables().set`, `setUnidentified`, `setBroken`, `repair`, `setDurability`, …) **first write data into the PDC of the ItemStack you pass in, then rebuild and return a new ItemStack**. The return value is the finished item with the new lore / look, so write it back:

```kotlin
val updated = QinhItemsAPI.setBroken(stack, false) ?: return
player.inventory.setItem(slot, updated)   // put it back into the inventory, not just a local variable
```

### Kotlin default parameters and Java

- Methods without `@JvmOverloads` (e.g. `assembly().build(id, amount)`, `variables().set(item, key, value, owner)`) must be called from Java with **all parameters**.
- Methods returning `Pair` are read in Java with `getFirst()` / `getSecond()`.
- `actions().registerPayloadSchema(id, block)` takes a Kotlin lambda with receiver, which is awkward from Java — register it from Kotlin if you can.

---

## 6. Three rules for writing data

1. **Only QI renders lore.** QinhForge / QinhStrengthen / QinhGems never edit a QI item's lore directly; they write data through QI's interfaces (layer patches, variables, bridged merging) and let QI rebuild. Your plugin should do the same — lore you edit directly is overwritten on the next rebuild (`/qi reload`, version update, `/qi update`).
2. **Write within a domain.** A layer patch `owner` must be in the layer domain (`forge` / `gem` / `strengthen` … or the `sys_` / `layer_` prefixes); a runtime override `owner` must be in the runtime domain (`qi_admin` / `qi_ui` / `admin` or the `buff_` / `temp_` / `ui_` prefixes).
3. **No combat-semantic keys.** Keys like `attack_damage`, `crit`, `health` are filtered out of layer patches by the semantic red line. To add stats, use dedicated channels such as attribute contributions or Providers.

Details: [Layers & Assembly](layers-assembly.md).

---

## 7. Choosing an integration route

| You want to… | Use | Page |
|---|---|---|
| Build items by id, identify item ownership | `assembly().build` / `isQinhItem` / `getItemId` | [API Reference](api-reference.md) |
| Reference a QI item with one string in config (shops, quests, drops) | CoreLib item source `qi:item_id` | [Ecosystem Integration](integration.md) |
| Store enhance level / forge quality / your own state on an item | Layer patch `applyLayerPatch` | [Layers & Assembly](layers-assembly.md) |
| Read third-party payloads on an item (`providers.xxx`) | `getProviders` / Provider bridges | [Providers & Bridges](providers-bridges.md) |
| Run your logic when an item triggers | Action handler | [Handler Development](handler-development.md) |
| Hook into generation / rebuild / reforge / use | Events | [Events](events.md) |
| Block breaking containers that hold bound items | `denyContainerBreak` | [Ecosystem Integration](integration.md) |
| Migrate from MMOItems, pack sections and affixes | Import / Export | [Import & Export](import-export.md) |

---

## 8. Reflection template

When QI is optional and you don't want a compile-time dependency, you can follow this (it's what Qinh's own plugins do):

```kotlin
object QiReflect {
    private var api: Any? = null
    private var cls: Class<*>? = null

    private fun init(): Boolean {
        if (api != null) return true
        val qi = Bukkit.getPluginManager().getPlugin("QinhItems")?.takeIf { it.isEnabled } ?: return false
        return runCatching {
            val c = Class.forName("com.qinhuai.items.api.QinhItemsAPI", true, qi.javaClass.classLoader)
            cls = c
            api = c.getField("INSTANCE").get(null)
        }.isSuccess
    }

    fun itemId(stack: ItemStack): String? {
        if (!init()) return null
        val m = cls!!.getMethod("getItemId", ItemStack::class.java)
        return m.invoke(api, stack) as? String
    }

    fun skillIds(stack: ItemStack): Set<String> {
        if (!init()) return emptySet()
        @Suppress("UNCHECKED_CAST")
        return runCatching {
            cls!!.getMethod("skillIdsOf", ItemStack::class.java).invoke(api, stack) as Set<String>
        }.getOrDefault(emptySet())   // fall back when the method doesn't exist instead of throwing
    }
}
```

> Tip: when `getMethod` can't find a method, fall back instead of throwing — that keeps your plugin compatible with different QI versions.

---

## Next steps

- [API Reference](api-reference.md) — every method signature and description
- [Events](events.md) — what you can listen to / intercept
- [Layers & Assembly](layers-assembly.md) — the right way to write data into QI
- [Ecosystem Integration](integration.md) — how QF / QSt / QG / QS / QR each integrate with QI
