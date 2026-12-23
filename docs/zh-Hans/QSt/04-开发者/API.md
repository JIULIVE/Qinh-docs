# QinhStrengthenAPI

> 所属：[开发者](index.md)　·　同组：[事件](events.md) · [自定义成长后端](custom-backends.md) · [生态联动](ecosystem-integration.md) · [占位符](placeholderapi-placeholders.md) · [数据存储](data-storage.md)
> 返回：[核心概念](../01-getting-started/core-concepts.md)

本页给插件开发者：怎样依赖 QSt、入口在哪、对外提供哪些方法。QSt 的对外门面是单例 `QinhStrengthenAPI`，覆盖「查配方 / 预览 / 强化 / 打开各类界面 / 读写物品上的强化数据」。术语见 [核心概念](../01-getting-started/core-concepts.md)。

---

## 1. 依赖 QSt

QSt 运行时已经装在服务器上，你只需要**编译期依赖**（`provided`），不要打包进自己的 jar。QSt 硬依赖 **QinhCoreLib（QCL）**，部分事件（`QinhHostLevelChangeEvent`）来自 CoreLib。

### 安装到本地 Maven

```bash
mvn install:install-file -Dfile=QinhStrengthen-1.0.0.jar -DgroupId=com.qinhuai -DartifactId=QinhStrengthen -Dversion=1.0.0 -Dpackaging=jar
```

### pom.xml

```xml
<dependency>
  <groupId>com.qinhuai</groupId>
  <artifactId>QinhStrengthen</artifactId>
  <version>1.0.0</version>
  <scope>provided</scope>
</dependency>
```

> 若编译报 `com.qinhuai.corelib.*` 缺失，把 **QinhCoreLib** 也 install-file 并以 `provided` 引用。

### plugin.yml

```yaml
softdepend: [QinhStrengthen]
```

用 `softdepend` 保证 QSt 先加载；调用前可用 `Bukkit.getPluginManager().getPlugin("QinhStrengthen")` 判断是否在场。

---

## 2. 入口

```
包名：com.qinhuai.strengthen.api
类名：QinhStrengthenAPI   （Kotlin object 单例）
```

- **Kotlin** 直接调用：`QinhStrengthenAPI.recipes()`
- **Java** 带 `.INSTANCE`：`QinhStrengthenAPI.INSTANCE.recipes()`

> ⚠️ 方法没有加 `@JvmOverloads`。Kotlin 里带默认值的参数（如 `openGui` 的 `recipeId`），Java 调用时**必须全部传齐**。

---

## 3. 配方与后端

| 方法 | 返回 | 说明 |
|---|---|---|
| `registerRecipe(recipe: StrengthenRecipe)` | — | 用代码注册一条配方。id 不区分大小写；`/qst reload` 后仍保留（重载会把代码注册的配方重新叠加回去，同 id 覆盖文件里的配方） |
| `registerBackend(backend: StrengthenBackend)` | — | 注册自定义成长后端，见 [自定义成长后端](custom-backends.md) |
| `backends()` | `List<StrengthenBackend>` | 当前**可用**的后端（`isAvailable()` 为真） |
| `recipe(id)` | `StrengthenRecipe?` | 按 id 取配方 |
| `recipes()` | `Collection<StrengthenRecipe>` | 全部已加载配方 |
| `profileFor(item)` | `StrengthenRecipe?` | 这件物品**实际使用**的配方档案（按 [配方归属](../02-server-guide/recipe-binding-profiles.md) 规则解析，并已合并物品库自带的强化参数）；不能强化返回 `null` |
| `maxStar(item, recipeId = "")` | `Int` | 配方的星级上限；`recipeId` 留空时按档案 → `default-recipe` 解析，都没有返回 0 |

`StrengthenRecipe` 是 `com.qinhuai.strengthen.model` 包里的数据类，字段与配方 YAML 一一对应（`maxStar`、`baseSuccessRate`、`materials`……），除 `id` 和 `display` 外都有默认值。

---

## 4. 预览与执行

| 方法 | 返回 | 说明 |
|---|---|---|
| `preview(player, item, recipeId)` | `StrengthenPreview` | 只读预览，不扣任何东西 |
| `strengthen(player, item, recipeId)` | `StrengthenResult` | 执行一次强化：按配方从玩家背包扣材料 / 金币，判定成败，走失败惩罚、保底、事件、动作 |
| `deconstruct(player, item, recipeId)` | `StrengthenResult` | 分解；配方没开 `deconstruct` 返回 `DECONSTRUCT_DISABLED` |
| `inherit(player, target, source, recipeId)` | `StrengthenResult` | 传承：把 `source` 的强化转给 `target`（配方须是 `operation: inherit`） |

### `StrengthenPreview` 主要字段

| 字段 | 含义 |
|---|---|
| `recipeId` / `currentStar` / `nextStar` / `maxStar` | 配方、当前星、下一星、上限 |
| `successRate` | 本次成功率（0~1，已含加成与保底） |
| `cost` | 本次金币花费 |
| `canAttempt` / `reason` | 能否强化；不能时的原因代码（如 `recipe_not_found`、`broken_item`、`assembled_product`） |
| `safe` / `destroyOnFail` / `failDropStar` | 失败是否安全、是否摧毁、掉几星 |
| `protectionAvailable` / `boostBonus` | 保护材料是否齐备、增幅材料加了多少成功率 |
| `conditionLines` / `unmetConditions` | 条件展示行、未满足的条件 |

### `StrengthenResult` 主要字段

| 字段 | 含义 |
|---|---|
| `code` | 结果码，`OK` 表示流程走完（**不代表成功**，成败看 `success`） |
| `success` | 本次是否成功 |
| `previousStar` / `newStar` | 前后星级 |
| `item` | 结果物品。**调用方负责把它写回玩家背包**；物品被摧毁时为 `null` |
| `failOutcome` | `NONE` / `DROP_STAR`（掉星）/ `PROTECTED`（保护材料挡下）/ `DESTROYED`（摧毁）/ `BROKEN`（破损） |
| `rate` | 实际使用的成功率 |
| `xpMode` / `xpGained` / `xpInto` / `xpReq` | 经验强化相关 |
| `gemCount` | 涉及的宝石数（宝石拦截时） |
| `unmetConditions` | 未满足的条件 |

常见 `code`：`OK`、`NO_BACKEND`、`UNSUPPORTED_ITEM`、`RECIPE_NOT_FOUND`、`MAX_STAR`、`NO_MATERIALS`、`NO_MONEY`、`STACKED`（物品叠了多个）、`CANCELLED`（事件被取消）、`REQUIREMENT`（需求检查拦截）、`LOCKED`、`ASSEMBLED_PRODUCT`、`BROKEN_ITEM`、`NOT_UNIDENTIFIED`（未鉴定）、`ON_COOLDOWN`、`DAILY_LIMIT`、`GEMS_MOUNTED`、`GEMS_ON_TARGET`、`CONDITION`、`DECONSTRUCT_DISABLED`、`NOTHING_TO_DECONSTRUCT`。`QI_UNAVAILABLE` / `NOT_QI_ITEM` 已废弃（改名为 `NO_BACKEND` / `UNSUPPORTED_ITEM`）。

```kotlin
val hand = player.inventory.itemInMainHand
val recipe = QinhStrengthenAPI.profileFor(hand) ?: return
val result = QinhStrengthenAPI.strengthen(player, hand, recipe.id)
if (result.code == StrengthenResultCode.OK) {
    player.inventory.setItemInMainHand(result.item)   // 摧毁时 item 为 null → 清空主手
}
```

---

## 5. 打开界面

| 方法 | 返回 | 说明 |
|---|---|---|
| `openGui(player, recipeId = "", item = null)` | — | 打开强化界面；`recipeId` 留空按物品档案 → `default-recipe` 解析 |
| `openGuiAuto(player, item)` | — | 按物品自动识别配方打开强化界面 |
| `openAnvil(player, item = null)` | — | 同上（历史名称，等价 `openGuiAuto`） |
| `openInfuse(player, recipeId, item)` | `Boolean` | 打开注魂界面；会从玩家背包**取走一件**匹配的 `item` 放进界面，打开失败会还给玩家 |
| `openConvert(player, recipeId, item)` | `Boolean` | 打开转化界面，规则同上 |
| `openMerge(player, recipeId)` | `Boolean` | 打开传承界面 |
| `openEvolution(player, item = null)` | `Boolean` | 打开进化界面（需 `evolution.enabled: true`） |
| `openDeconstruct(player, recipeId = null, item = null)` | `Boolean` | 打开分解界面 |

> 想让 NPC / 菜单打开强化**大厅**，直接执行命令 `qst open`（空手时进大厅）更省事，见 [铁匠 NPC 与界面路线](../03-immersive-evolution/blacksmith-npc-gui-route.md)。

---

## 6. 物品上的强化数据

| 方法 | 返回 | 说明 |
|---|---|---|
| `strengthenLevel(item)` | `Int` | 物品上原生引擎记录的**最高**强化等级（多配方取最大），没有为 0 |
| `strengthenTotals(item)` | `Map<String, Double>` | 各词条 token 的强化累计加成（所有配方相加） |
| `strengthenLoreTotals(item)` | `Map<String, Double>` | 供 lore 显示用的合计，只含 `flat` 词条 |
| `strengthenLoreParts(item)` | `Map<String, List<Double>>` | 供 lore 显示用的分项：每个 token 一个 `[flat, percent, multiply]` 三项列表（QI 渲染强化 lore 时读它） |
| `hasStrengthenData(item)` | `Boolean` | 物品是否带有效强化数据（等级 > 0 或有词条） |
| `transferStrengthenData(source, target)` | `ItemStack` | 把 `source` 的强化数据（含保底进度）复制到 `target` 的副本上并返回 |
| `isBroken(item)` | `Boolean` | 是否处于破损态 |
| `setBroken(item, broken)` | `ItemStack` | 设置破损态；`fail.broken-propagate-library: true` 且是 QI 物品时同步到 QI 的破损系统 |
| `repair(item)` | `ItemStack` | 修复破损，等价 `setBroken(item, false)` |

> 原生引擎的数据都在物品 PDC 上，格式见 [数据存储](data-storage.md)。走 `qinhitems` / `mmoitems` 后端的配方，星级存在对应物品库里，`strengthenLevel` 读不到。

---

## 7. 强化石与操作道具

| 方法 | 返回 | 说明 |
|---|---|---|
| `markStone(item, recipeId, success = 1.0, uses = 0)` | `ItemStack` | 把物品标记成某配方的强化石；`success` 是成功率倍率，`uses > 1` 为多次数石头 |
| `isStone(item)` / `stoneRecipe(item)` / `stoneUses(item)` | — | 是否强化石、绑定的配方、剩余充能 |
| `markOperationItem(item, recipeId)` | `ItemStack` | 标记成操作道具：玩家拿它在背包里点装备，打开该配方的注魂 / 转化界面（配方须是 `infuse` / `convert`） |
| `operationRecipe(item)` | `String?` | 读操作道具绑定的配方 |
| `setOperationLocked(item, locked)` / `isOperationLocked(item)` | — | 锁定物品：被锁的物品不能强化、注魂、转化、传承、分解、进化（返回 `LOCKED`） |

用法见 [强化石与道具](../02-server-guide/stones-items.md)。

---

## 8. 物品级成功率

| 方法 | 返回 | 说明 |
|---|---|---|
| `setItemSuccessRate(item, multiplier)` | `ItemStack` | 给单件物品写入成功率倍率（夹紧在 0~5） |
| `itemSuccessRate(item)` | `Double?` | 读倍率；没写过返回 `null` |
| `clearItemSuccessRate(item)` | `ItemStack` | 清除 |

> 只有 `config.yml` 的 `item-success-rate.enabled: true` 时这个倍率才参与计算（默认关）。见 [保底与成功率加成](../02-server-guide/pity-success-bonuses.md)。

---

## 9. 经验强化

| 方法 | 返回 | 说明 |
|---|---|---|
| `strengthenXp(item)` | `Long` | 当前已攒经验 |
| `strengthenXpRequirement(item)` | `Long` | 升下一星所需经验 |
| `strengthenXpPercent(item)` | `Double` | 进度百分比（0~100） |
| `setStrengthenXp(item, xp, recipeId = null)` | `ItemStack` | 写入经验（小于 0 按 0） |
| `strengthenXpMultiplier(player)` | `Double` | 该玩家的实际经验倍率（基础 × 权限最大值 × 全服临时倍率） |
| `setStrengthenXpMultiplier(value)` | — | 设置全服临时倍率，等价 `/qst xp multiplier`；重载 / 重启复位 1.0 |

见 [经验强化](../02-server-guide/experience-mode.md)。

---

## 10. 保底进度

| 方法 | 返回 | 说明 |
|---|---|---|
| `strengthenPity(item, recipeId)` | `Int` | 该配方的连续失败计数 |
| `allStrengthenPity(item)` | `Map<String, Int>` | 所有配方的失败计数 |
| `setStrengthenPity(item, recipeId, count)` | `ItemStack` | 写入计数 |
| `restoreStrengthenPity(item, counts)` | `ItemStack` | 批量写回（常用于「换物品后保留保底进度」） |
| `strengthenPityThreshold(item, recipeId)` | `Int` | 硬保底阈值 |
| `strengthenPityRemaining(item, recipeId)` | `Int` | 距离硬保底还差几次 |

见 [保底与成功率加成](../02-server-guide/pity-success-bonuses.md)。

---

## 下一步

- 监听强化结果 → [事件](events.md)
- 让你自己的物品库接入强化 → [自定义成长后端](custom-backends.md)
