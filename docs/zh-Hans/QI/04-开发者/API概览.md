# API 概览与接入

> 上一页：[其他子编辑器](../03-editor-gui/other-editors.md)　·　下一页：[API 完整参考](api-reference.md)
> 相关：[事件大全](events.md) · [动作处理器开发](handler-development.md) · [生态集成](integration.md)

本页给插件开发者：如何依赖 QI、入口在哪、API 怎么分组、调用时有哪些约定。每个方法的完整签名见 [API 完整参考](api-reference.md)。

---

## 1. 依赖 QI

QI 运行时已经装在服务器上，你的插件只需要**编译期依赖**（`provided`），不要把 QI 打进自己的 jar。QI 硬依赖 **QinhCoreLib（QCL）**，部分 API 的参数 / 返回值是 CoreLib 类型（动作处理器、属性条目、属性后端），所以通常要把 QCL 一起加进编译路径。

### 安装到本地 Maven

```bash
mvn install:install-file -Dfile=QinhItems-1.0.0.jar -DgroupId=com.qinhuai -DartifactId=QinhItems -Dversion=1.0.0 -Dpackaging=jar
mvn install:install-file -Dfile=QinhCoreLib.jar -DgroupId=com.qinhuai -DartifactId=QinhCoreLib -Dversion=<QCL版本> -Dpackaging=jar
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
  <version><!-- 与服务器上的 QCL 一致 --></version>
  <scope>provided</scope>
</dependency>
```

### plugin.yml

```yaml
# QI 是可选功能：
softdepend: [QinhItems]
# QI 是必需功能：
# depend: [QinhItems]
```

用 `softdepend` / `depend` 保证 QI 先于你的插件启用。可选接入时，调用前用 `Bukkit.getPluginManager().isPluginEnabled("QinhItems")` 判活。

---

## 2. 入口：`QinhItemsAPI`

```
包名：com.qinhuai.items.api
类名：QinhItemsAPI   （Kotlin object 单例）
API 版本常量：QinhItemsAPI.API_VERSION = 1
```

- **Kotlin** 直接调用：`QinhItemsAPI.isQinhItem(stack)`
- **Java** 带 `.INSTANCE`：`QinhItemsAPI.INSTANCE.isQinhItem(stack)`

### 两种接入方式

| 方式 | 适合 | 做法 |
|---|---|---|
| **编译期依赖** | 你的插件离不开 QI，或只在 QI 存在时加载对应模块 | 按第 1 节引入，直接 `import com.qinhuai.items.api.QinhItemsAPI` |
| **反射** | QI 是可选的，不想在 QI 缺席时类加载失败 | 用 QI 插件的类加载器 `Class.forName("com.qinhuai.items.api.QinhItemsAPI", true, qi.javaClass.classLoader)`，取静态字段 `INSTANCE` 后按方法名调用 |

秦淮自家的 QinhForge / QinhStrengthen / QinhGems / QinhSkills / QinhRuins 都走**反射**，这样没装 QI 时它们照常运行。反射模板见第 8 节。

---

## 3. 方法分组（门面）

`QinhItemsAPI` 上的方法分成「根方法」和 6 个门面（facade）：

| 分组 | 取法 | 管什么 |
|---|---|---|
| 根方法 | `QinhItemsAPI.xxx(...)` | 识别物品、取定义、使用限制、灵魂绑定、容器破坏拦截、鉴定 / 损坏 / 耐久、属性贡献、技能 id、重铸预览、宝石孔颜色 |
| 装配 | `QinhItemsAPI.assembly()` | 按 id 造物品、重建、重铸、读写层补丁、检测外部插件数据 |
| 变量 | `QinhItemsAPI.variables()` | 读变量、溯源、运行时覆盖、加锁 / 解锁、刷新 |
| 层 | `QinhItemsAPI.layers()` | 类型安全地读层补丁里的值 |
| 桥 | `QinhItemsAPI.bridges()` | Provider 快照、注册 Provider 桥 / 编译钩子 |
| 动作 | `QinhItemsAPI.actions()` | 注册动作处理器、查动作表、手动派发、载荷 schema |
| 战斗 | `QinhItemsAPI.combat()` | 战斗模块开关、属性后端、刷新装备属性（= `QinhCombatAPI`） |

> 提示：门面名是 `bridges()`（复数），不是 `bridge()`。

---

## 4. 最常用的几件事

### 按 id 造一个物品

```java
ItemStack item = QinhItemsAPI.INSTANCE.assembly().build("legendary_sword", 1);
// id 不存在 / 被事件取消 / 材质解析失败 → null
```

想直接要「未鉴定」形态：`QinhItemsAPI.INSTANCE.buildUnidentified("legendary_sword")`。

### 判断是不是 QI 物品、取 id 和定义

```java
boolean isQi = QinhItemsAPI.INSTANCE.isQinhItem(stack);
String id = QinhItemsAPI.INSTANCE.getItemId(stack);                 // 非 QI → null
QinhItemDefinition def = QinhItemsAPI.INSTANCE.getDefinition(stack); // 定义已被删除 → null
```

### 市场 / 邮件前检查灵魂绑定

```java
if (QinhItemsAPI.INSTANCE.isSoulbound(stack)) {
    UUID owner = QinhItemsAPI.INSTANCE.getSoulboundOwner(stack);
    // 拒绝上架，或只允许寄回给 owner
}
```

### 给物品写入你的系统数据（强化等级、锻造品质……）

写成一个**层补丁**，交给 QI 重建并渲染 lore，不要自己改 lore：

```kotlin
val pack = QinhLayerPatchPack(
    id = "forge", owner = "forge", priority = 15,
    variables = mapOf("forge_quality" to "3"),
)
val (updated, result) = QinhItemsAPI.assembly().applyLayerPatch(stack, pack)
if (result == LayerWriteResult.OK && updated != null) player.inventory.setItemInMainHand(updated)
```

写域、语义红线等规则见 [层与装配](layers-assembly.md)。

### 注册一个动作处理器

```kotlin
QinhItemsAPI.actions().registerHandler(object : QinhActionHandler {
    override val handlerId = "myplugin:hello"
    override fun dispatch(context: QinhActionContext): ActionDispatchResult {
        context.player.sendMessage("payload = ${context.payload}")
        return ActionDispatchResult.HANDLED
    }
})
```

物品 YAML 里写 `handler: myplugin:hello` 即可调用。详见 [动作处理器开发](handler-development.md)。

### 监听物品事件

```java
@EventHandler
public void onUseCheck(QinhItemUseCheckEvent e) { /* 自定义使用限制 */ }
```

全部事件见 [事件大全](events.md)。

---

## 5. 调用约定（务必看）

### 必须在主线程

QI 的读写会访问物品 PDC、触发 Bukkit 事件、重建物品。异步语境（数据库回调等）请先 `Bukkit.getScheduler().runTask(...)` 切回主线程。

### 判空

「不是 QI 物品」「id 不存在」「定义已删除」时，读方法返回 `null` / 空集合 / `false`，写方法返回 `null` 或带失败码的结果，**一律先判空**。

### 「改原件 + 返回新件」

很多写方法（`applyLayerPatch`、`variables().set`、`setUnidentified`、`setBroken`、`repair`、`setDurability` 等）会**先把数据写进你传入的那个 ItemStack 的 PDC，再重建出一个新的 ItemStack 返回**。返回值才是带新 lore / 新外观的成品，所以要写回去：

```kotlin
val updated = QinhItemsAPI.setBroken(stack, false) ?: return
player.inventory.setItem(slot, updated)   // 写回背包，别只改局部变量
```

### Kotlin 默认参数与 Java

- 没有 `@JvmOverloads` 的方法（如 `assembly().build(id, amount)`、`variables().set(item, key, value, owner)`），Java 侧必须**传全部参数**。
- 返回 `Pair` 的方法，Java 里用 `getFirst()` / `getSecond()` 取值。
- `actions().registerPayloadSchema(id, block)` 的参数是带接收者的 Kotlin lambda，Java 调用很别扭，建议在 Kotlin 侧注册。

---

## 6. 写数据的三条规矩

1. **lore 只归 QI 渲染**。QinhForge / QinhStrengthen / QinhGems 都不直接改 QI 物品的 lore，而是通过 QI 的接口写数据（层补丁、变量、桥接合并），由 QI 统一重建。你的插件也应如此——直接改 lore，下一次重建（`/qi reload`、版本更新、`/qi update`）就会被覆盖。
2. **按写域写**。层补丁的 `owner` 必须属于层域（`forge` / `gem` / `strengthen` … 或 `sys_` / `layer_` 前缀），运行时覆盖的 `owner` 必须属于运行时域（`qi_admin` / `qi_ui` / `admin` 或 `buff_` / `temp_` / `ui_` 前缀）。
3. **不写战斗语义键**。层补丁里 `attack_damage`、`crit`、`health` 这类键会被语义红线过滤掉。要加属性请走属性贡献、Provider 等专门通道。

详见 [层与装配](layers-assembly.md)。

---

## 7. 接入路线选择

| 你想… | 用 | 章节 |
|---|---|---|
| 按 id 造物品、识别物品归属 | `assembly().build` / `isQinhItem` / `getItemId` | [API 完整参考](api-reference.md) |
| 在配置里用一行字符串引用 QI 物品（商店、任务、掉落） | CoreLib 物品源 `qi:物品id` | [生态集成](integration.md) |
| 给物品写强化等级 / 锻造品质 / 自家状态 | 层补丁 `applyLayerPatch` | [层与装配](layers-assembly.md) |
| 读物品上的第三方载荷（`providers.xxx`） | `getProviders` / Provider 桥 | [Provider 与桥](providers-bridges.md) |
| 物品触发后执行你的逻辑 | 动作处理器 | [动作处理器开发](handler-development.md) |
| 在生成 / 重建 / 重铸 / 使用时插一手 | 事件 | [事件大全](events.md) |
| 拦截破坏装有绑定物品的容器 | `denyContainerBreak` | [生态集成](integration.md) |
| 从 MMOItems 迁移、打包段与词缀 | 导入 / 导出 | [导入 / 导出](import-export.md) |

---

## 8. 反射接入模板

QI 可选、又不想编译期依赖时，可以照下面写（秦淮自家插件就是这么做的）：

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
        }.getOrDefault(emptySet())   // 方法不存在时回退，而不是抛错
    }
}
```

> 提示：`getMethod` 找不到方法时要回退而不是抛错，这样你的插件能兼容不同版本的 QI。

---

## 下一步

- [API 完整参考](api-reference.md) — 全部方法签名与说明
- [事件大全](events.md) — 可监听 / 可拦截的时机
- [层与装配](layers-assembly.md) — 把数据写给 QI 的正确姿势
- [生态集成](integration.md) — QF / QSt / QG / QS / QR 各自怎么对接 QI
