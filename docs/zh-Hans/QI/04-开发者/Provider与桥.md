# Provider 与桥

> 上一页：[动作处理器开发](handler-development.md)　·　下一页：[层与装配管线](layers-assembly.md)
> 相关：[属性与数值](../02-server-guide/attributes-numbers.md) · [宝石孔](../02-server-guide/gem-sockets.md) · [生态集成](integration.md)

**Provider** 是挂在物品定义上的「外部系统载荷」，**桥（Bridge）** 是负责读懂某种载荷的适配器。这套机制让 QI 物品可以携带任意第三方系统的数据（属性插件、宝石插件、你自己的插件），而 QI 本身不必理解这些数据的含义。

本页讲：载荷的数据模型与 YAML 写法、内置 provider、桥接口、编译钩子、零修改沙箱、外部物品解析器。

---

## 1. 数据模型：QinhProviderRef

```kotlin
data class QinhProviderRef(val payload: Map<String, String>) {   // com.qinhuai.items.provider
    fun primary(): String      // 依次取 value → raw → data → payload → 第一个值
    companion object {
        val ALLOWED_CARRIER_KEYS = setOf("value", "raw", "data", "payload")
        fun ofSingle(carrier: String, content: String): QinhProviderRef
        fun downgradeSemanticMap(semantic: Map<String, String>): QinhProviderRef
    }
}
```

要点：

- 载荷对 QI 来说是**不透明字符串**。键（provider id）一般是系统名：`ap`、`perm_effects`、`legendinlay`、`magicgem`，或者你插件的 id。
- 每个 provider 只能用**载体键**（`value` / `raw` / `data` / `payload`）承载内容，构造时会校验，非载体键直接抛异常。
- 读的时候一般用 `primary()`。

---

## 2. YAML 写法

provider 写在物品定义的 `providers:` 段（也认 `capabilities.integrations` 与 `capabilities.providers` 两个旧路径），id 会被转成小写。

```yaml
my_sword:
  material: IRON_SWORD
  providers:
    # 写法 1：直接一个字符串 → 载体键 value
    ap: '{"attack_damage":18,"crit_rate":0.05}'

    # 写法 2：子段 + 载体键
    myplugin:
      value: 'tier=3;element=fire'

    # 写法 3：子段 + 语义键 → 自动打包成 value 字符串（控制台会警告）
    legendinlay:
      set: sword_set
      slot: enhanced_1

    # 写法 4：数字 / 布尔 → 载体键 raw
    myflag: true
```

| 节点形态 | 结果 |
|---|---|
| 字符串 | `{value: 原文}` |
| 子段，只有载体键 | 原样保留 |
| 子段，只有语义键（如 `set` / `slot`） | 打包成 `value: "set=sword_set;slot=enhanced_1"`，并警告 |
| 子段，载体键与语义键混用 | 语义键拼到 `value` 末尾（`;` 分隔），并警告 |
| 数字 / 布尔 | `{raw: "true"}` |

### 合并顺序

模板编译时，providers 按「碎片（fragments，按列出顺序）→ `override.providers` → 物品自身」合并，**同一个 provider id 后者整体替换前者**（不做字段级合并）。碎片与模板见 [碎片与模板](../02-server-guide/fragments-templates.md)。

### providers 不可改

providers 属于物品**定义**，不属于单件物品的实例数据：

- 层补丁的 `variables` / `meta` 里出现键 `providers` 时，`applyLayerPatch` 返回 `PROVIDER_PATCH_FORBIDDEN`。
- 想让某件物品「多一点属性」，请用属性贡献 `setAttributeContribution`，或用变量 / 层补丁驱动模板里的占位符。

---

## 3. QI 自己读的 provider

| provider id | 谁在读 | 作用 |
|---|---|---|
| `ap` | 战斗层（装备属性）、lore 属性行、重铸预览 | 物品属性。键是 QI 的属性 id（如 `attack_damage`），值可写数字、区间、变量占位符。物品的 `base_*` 基础值也会在编译时并入这里。见 [属性与数值](../02-server-guide/attributes-numbers.md)。 |
| `perm_effects` | 永久药水效果同步 | 装备时给予的永久药水效果，如 `{"SPEED":1}`。 |
| `legendinlay` | 宝石孔（Legendinlay 后端） | 套装 / 槽位 / 孔位等元数据。 |
| `magicgem` | 宝石孔（MagicGem 后端） | 同上，格式与 `legendinlay` 相同。 |

其他 id QI 不解释，原样存着，由对应插件通过 `QinhItemsAPI.getProviders(item)` 自取。

---

## 4. ProviderSnapshot

桥解析时拿到的是 providers 的不可变快照：

```kotlin
data class ProviderSnapshot(           // com.qinhuai.items.bridge
    val itemId: String,
    val contentHash: String,           // 定义内容哈希
    val configVersion: Int,            // 定义版本
    val providers: Map<String, QinhProviderRef>,
) {
    fun provider(id: String): QinhProviderRef?
    companion object { fun fromDefinition(definition: QinhItemDefinition): ProviderSnapshot }
}
```

```kotlin
val snap = QinhItemsAPI.bridges().providerSnapshot(item)   // 非 QI 物品 → null
```

动作处理器拿到的 `QinhActionContext.providerSnapshot` 也是它（类型声明为 `Any?`，需要自己强转）。

---

## 5. Provider 桥：QinhProviderBridge

```kotlin
interface QinhProviderBridge {                  // com.qinhuai.items.bridge
    val providerId: String                      // 负责哪个 provider id
    fun isAvailable(): Boolean                  // 对应外部插件是否可用
    fun parse(snapshot: ProviderSnapshot): BridgeParseResult?
}

data class BridgeParseResult(
    val providerId: String,
    val externalReference: String? = null,               // 一般放原始载荷
    val displayHints: Map<String, String> = emptyMap(),  // 解析出的提示键值
)
```

桥的职责是**读 + 翻译 + 观察**：把不透明载荷翻译成键值提示，供调试面板、你的 GUI、占位符等使用。`parse` 应该是纯读取。

### 内置桥

| providerId | 实现 | 说明 |
|---|---|---|
| `ap` | `ApProviderBridgeDemo` | 只读适配器：把 `ap` 载荷拆成 `ap.<键>` 提示，附带 AttributePlus 是否在场。总是注册。 |
| `legendinlay` | `LegendinlayProviderBridge` | 解析套装 / 槽位 / 件数 / 孔位，提示键 `li.set` / `li.slot` / `li.piece` / `li.sockets` / `li.socket_line_count`。 |
| `magicgem` | `MagicGemProviderBridge` | 与上面同一种解析格式，提示键 `mg.set` / `mg.slot` / `mg.sockets` / `mg.socket_line_count`。 |

### 写一个桥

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

// onEnable 里注册
QinhItemsAPI.bridges().registerProviderBridge(MyBridge)

// 用的时候
val snap = QinhItemsAPI.bridges().providerSnapshot(item) ?: return
val parsed = QinhItemsAPI.bridges().parseProviders(snap)["myplugin"]
val tier = parsed?.displayHints?.get("my.tier")
```

---

## 6. 编译钩子：QinhBridgeHook

```kotlin
interface QinhBridgeHook {                     // com.qinhuai.items.bridge
    fun onItemCompiled(event: QinhItemCompiledEvent)
}

QinhItemsAPI.bridges().registerBridgeHook("myplugin-observer", hook)  // 同 id 覆盖
```

每次物品编译（生成或重建，未鉴定物品除外）在变量层完成后，QI 先抛 `QinhItemCompiledEvent`，再依次调用所有钩子。单个钩子抛异常只会被记录，不影响其他钩子与装配。

钩子与监听事件的区别：钩子不经过 Bukkit 事件总线、注册更轻、有固定 id 可覆盖。QI 内置一个只读观察钩子 `qi_bridge_observer_demo`，记录最近一次编译的变量数、冲突数与 provider 列表。

`QinhItemCompiledEvent` 的字段见 [事件大全](events.md)。

---

## 7. 零修改沙箱

编译期间（变量层抛编译事件、调用钩子的那一段），QI 打开 `QinhBridgeSandbox.compiling` 标记。这期间调用以下写方法会**直接抛出 `IllegalStateException`**（信息形如 `Bridge zero-mutation: '...' rejected during compile`）：

- `assembly().applyLayerPatch`
- `variables().set` / `setAll` / `lock`
- `assembly().reforge`

原因：编译途中再改物品会递归触发重建、数据错乱。桥与钩子里只做读取；真要改，记下来，等编译结束后（例如下一 tick）再改。

---

## 8. 外部物品解析器（预留）

```kotlin
interface QinhExternalItemResolver {           // com.qinhuai.items.bridge
    val prefix: String
    fun resolve(reference: String): ItemStack?
}
QinhIntegrationRegistry.registerExternalResolver(resolver)
```

接口与注册表已经存在，`/qi diagnose` 会列出已注册的解析器，但当前版本 QI 解析物品 `material` 时**并不调用**它们。物品材质引用外部物品（`ce:xxx`、`nexo:xxx`、`mi-SWORD-xxx` 等）统一走 QinhCoreLib 的物品源引用，见 [物品源引用](../../QCL/02-server-guide/item-source-references.md)。想让你的物品库能被 `material` 引用，请向 CoreLib 注册物品源，而不是实现此接口。

---

## 9. integrations/bridges.yml

数据目录下的 `integrations/bridges.yml` 是一份**说明文件**：解释 providers 的透传原则，并留有一个 `azureflow.enabled` 示例开关。当前版本 QI 代码不读取这个文件里的开关，改它不会影响任何桥的注册。各宝石桥的开关在 `config/gems.yml`（`legendinlay.enabled`、`magicgem.enabled`）。

---

## 10. 注册时机

- 在你插件的 `onEnable` 里注册桥、钩子、处理器即可（`softdepend: [QinhItems]` 保证 QI 先启用）。
- QI 只会在**自己**启用时清空集成注册表、重新注册内置项；`/qi reload` 不会清掉你的注册。
- 如果 QI 被热重载（插件管理器卸载再加载），你需要重新注册。

---

## 下一步

- [层与装配管线](layers-assembly.md) — 层补丁、写域、变量优先级
- [生态集成](integration.md) — 宝石 / 强化 / 技能插件怎么通过 QI 写数据
- [事件大全](events.md)
