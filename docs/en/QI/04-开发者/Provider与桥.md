# Providers & Bridges

> Previous: [Handler Development](handler-development.md)　·　Next: [Layers & Assembly](layers-assembly.md)
> Related: [Attributes & Values](../02-server-guide/attributes-numbers.md) · [Gem Sockets](../02-server-guide/gem-sockets.md) · [Ecosystem Integration](integration.md)

A **provider** is an "external-system payload" attached to an item definition; a **bridge** is an adapter that knows how to read one kind of payload. Together they let QI items carry data for any third-party system (attribute plugins, gem plugins, your own plugin) without QI itself having to understand what the data means.

This page covers: the payload data model and YAML forms, built-in providers, the bridge interface, compile hooks, the zero-mutation sandbox, and external item resolvers.

---

## 1. Data model: QinhProviderRef

```kotlin
data class QinhProviderRef(val payload: Map<String, String>) {   // com.qinhuai.items.provider
    fun primary(): String      // takes value → raw → data → payload → first value, in that order
    companion object {
        val ALLOWED_CARRIER_KEYS = setOf("value", "raw", "data", "payload")
        fun ofSingle(carrier: String, content: String): QinhProviderRef
        fun downgradeSemanticMap(semantic: Map<String, String>): QinhProviderRef
    }
}
```

Key points:

- To QI the payload is an **opaque string**. The key (provider id) is usually a system name: `ap`, `perm_effects`, `legendinlay`, `magicgem`, or your plugin's id.
- Each provider may only carry content under **carrier keys** (`value` / `raw` / `data` / `payload`). This is validated on construction; non-carrier keys throw.
- When reading, you normally use `primary()`.

---

## 2. YAML forms

Providers go in the item definition's `providers:` section (the two legacy paths `capabilities.integrations` and `capabilities.providers` are also accepted); ids are lower-cased.

```yaml
my_sword:
  material: IRON_SWORD
  providers:
    # Form 1: a plain string → carrier key value
    ap: '{"attack_damage":18,"crit_rate":0.05}'

    # Form 2: sub-section + carrier key
    myplugin:
      value: 'tier=3;element=fire'

    # Form 3: sub-section + semantic keys → packed into a value string automatically (console warns)
    legendinlay:
      set: sword_set
      slot: enhanced_1

    # Form 4: number / boolean → carrier key raw
    myflag: true
```

| Node shape | Result |
|---|---|
| String | `{value: <text>}` |
| Sub-section with carrier keys only | Kept as-is |
| Sub-section with semantic keys only (e.g. `set` / `slot`) | Packed into `value: "set=sword_set;slot=enhanced_1"`, with a warning |
| Sub-section mixing carrier and semantic keys | Semantic keys appended to the end of `value` (`;`-separated), with a warning |
| Number / boolean | `{raw: "true"}` |

### Merge order

When a template is compiled, providers are merged in the order "fragments (in listed order) → `override.providers` → the item itself"; **for the same provider id, the later one replaces the earlier one entirely** (no field-level merge). Fragments and templates: [Fragments & Templates](../02-server-guide/fragments-templates.md).

### Providers are immutable

Providers belong to the item **definition**, not to a single item's instance data:

- If the key `providers` appears in a layer patch's `variables` / `meta`, `applyLayerPatch` returns `PROVIDER_PATCH_FORBIDDEN`.
- To give one particular item "a few more stats", use attribute contributions (`setAttributeContribution`), or drive placeholders in the template with variables / layer patches.

---

## 3. Providers QI reads itself

| provider id | Read by | Purpose |
|---|---|---|
| `ap` | Combat layer (equipment stats), lore attribute lines, reforge preview | Item stats. Keys are QI attribute ids (e.g. `attack_damage`); values can be numbers, ranges or variable placeholders. The item's `base_*` base values are also merged in here at compile time. See [Attributes & Values](../02-server-guide/attributes-numbers.md). |
| `perm_effects` | Permanent potion effect sync | Permanent potion effects granted while equipped, e.g. `{"SPEED":1}`. |
| `legendinlay` | Gem sockets (Legendinlay backend) | Set / slot / socket metadata. |
| `magicgem` | Gem sockets (MagicGem backend) | Same as above, same format as `legendinlay`. |

QI doesn't interpret any other id; it stores them as-is, and the corresponding plugin fetches them itself via `QinhItemsAPI.getProviders(item)`.

---

## 4. ProviderSnapshot

Bridges receive an immutable snapshot of the providers:

```kotlin
data class ProviderSnapshot(           // com.qinhuai.items.bridge
    val itemId: String,
    val contentHash: String,           // definition content hash
    val configVersion: Int,            // definition version
    val providers: Map<String, QinhProviderRef>,
) {
    fun provider(id: String): QinhProviderRef?
    companion object { fun fromDefinition(definition: QinhItemDefinition): ProviderSnapshot }
}
```

```kotlin
val snap = QinhItemsAPI.bridges().providerSnapshot(item)   // non-QI item → null
```

`QinhActionContext.providerSnapshot` given to action handlers is this as well (declared as `Any?`, so cast it yourself).

---

## 5. Provider bridges: QinhProviderBridge

```kotlin
interface QinhProviderBridge {                  // com.qinhuai.items.bridge
    val providerId: String                      // which provider id it handles
    fun isAvailable(): Boolean                  // whether the corresponding external plugin is available
    fun parse(snapshot: ProviderSnapshot): BridgeParseResult?
}

data class BridgeParseResult(
    val providerId: String,
    val externalReference: String? = null,               // usually the raw payload
    val displayHints: Map<String, String> = emptyMap(),  // parsed hint key-values
)
```

A bridge's job is **read + translate + observe**: turn an opaque payload into key-value hints for debug panels, your GUIs, placeholders and so on. `parse` should be a pure read.

### Built-in bridges

| providerId | Implementation | Notes |
|---|---|---|
| `ap` | `ApProviderBridgeDemo` | Read-only adapter: splits the `ap` payload into `ap.<key>` hints and notes whether AttributePlus is present. Always registered. |
| `legendinlay` | `LegendinlayProviderBridge` | Parses set / slot / piece count / sockets; hint keys `li.set` / `li.slot` / `li.piece` / `li.sockets` / `li.socket_line_count`. |
| `magicgem` | `MagicGemProviderBridge` | Same parse format as above; hint keys `mg.set` / `mg.slot` / `mg.sockets` / `mg.socket_line_count`. |

### Writing a bridge

```kotlin
object MyBridge : QinhProviderBridge {
    override val providerId = "myplugin"
    override fun isAvailable() = Bukkit.getPluginManager().isPluginEnabled("MyPlugin")
    override fun parse(snapshot: ProviderSnapshot): BridgeParseResult? {
        val blob = snapshot.provider("myplugin")?.primary() ?: return null
        val hints = blob.split(';').mapNotNull {
            val i = it.indexOf('=')
            if (i <= 0) null else ("my." + it.substring(0, i).trim()) to it.substring(i + 1).trim()
        }.toMap()
        return BridgeParseResult(providerId, blob, hints)
    }
}

// register in onEnable
QinhItemsAPI.bridges().registerProviderBridge(MyBridge)

// when using it
val snap = QinhItemsAPI.bridges().providerSnapshot(item) ?: return
val parsed = QinhItemsAPI.bridges().parseProviders(snap)["myplugin"]
val tier = parsed?.displayHints?.get("my.tier")
```

---

## 6. Compile hooks: QinhBridgeHook

```kotlin
interface QinhBridgeHook {                     // com.qinhuai.items.bridge
    fun onItemCompiled(event: QinhItemCompiledEvent)
}

QinhItemsAPI.bridges().registerBridgeHook("myplugin-observer", hook)  // same id overwrites
```

On every item compile (generation or rebuild, unidentified items excluded), after the variables layer finishes, QI first fires `QinhItemCompiledEvent` and then calls every hook in turn. An exception from one hook is only logged and doesn't affect other hooks or the assembly.

Hooks vs. event listeners: hooks don't go through the Bukkit event bus, are lighter to register, and have a fixed id that can be overwritten. QI ships one read-only observer hook, `qi_bridge_observer_demo`, which records the variable count, conflict count and provider list of the latest compile.

Fields of `QinhItemCompiledEvent`: see [Events](events.md).

---

## 7. Zero-mutation sandbox

During compilation (the stretch where the variables layer fires the compile event and calls hooks), QI sets the `QinhBridgeSandbox.compiling` flag. Calling any of the following write methods during that time **throws `IllegalStateException` immediately** (message like `Bridge zero-mutation: '...' rejected during compile`):

- `assembly().applyLayerPatch`
- `variables().set` / `setAll` / `lock`
- `assembly().reforge`

Reason: changing the item mid-compile would trigger a recursive rebuild and corrupt data. Only read inside bridges and hooks; if you really need to change something, note it down and do it after compilation finishes (e.g. on the next tick).

---

## 8. External item resolvers (reserved)

```kotlin
interface QinhExternalItemResolver {           // com.qinhuai.items.bridge
    val prefix: String
    fun resolve(reference: String): ItemStack?
}
QinhIntegrationRegistry.registerExternalResolver(resolver)
```

The interface and the registry exist, and `/qi diagnose` lists registered resolvers, but in the current version QI does **not** call them when resolving an item's `material`. Item materials that reference external items (`ce:xxx`, `nexo:xxx`, `mi-SWORD-xxx`, etc.) all go through QinhCoreLib item source references — see [Item Source References](../../QCL/02-server-guide/item-source-references.md). If you want your item library to be referenceable from `material`, register an item source with CoreLib instead of implementing this interface.

---

## 9. integrations/bridges.yml

`integrations/bridges.yml` in the data folder is an **explanatory file**: it describes the pass-through principle of providers and contains an example `azureflow.enabled` switch. The current QI code doesn't read any switch in this file; changing it doesn't affect bridge registration. The switches for the gem bridges live in `config/gems.yml` (`legendinlay.enabled`, `magicgem.enabled`).

---

## 10. Registration timing

- Register bridges, hooks and handlers in your plugin's `onEnable` (`softdepend: [QinhItems]` makes sure QI enables first).
- QI only clears the integration registry and re-registers its built-ins when **it itself** enables; `/qi reload` does not wipe your registrations.
- If QI is hot-reloaded (unloaded and reloaded by a plugin manager), you need to register again.

---

## Next steps

- [Layers & Assembly](layers-assembly.md) — layer patches, write domains, variable precedence
- [Ecosystem Integration](integration.md) — how gem / enhancement / skill plugins write data through QI
- [Events](events.md)
