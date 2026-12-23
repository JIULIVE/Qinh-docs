# QinhGemsAPI

> 上一页：[总览界面与教程](../03-veins/overview-gui-tutorial.md)　·　下一页：[事件](events.md)

`com.qinhuai.gems.api.QinhGemsAPI` 是 QG 对外的稳定入口（Kotlin `object`，`API_VERSION = 1`）。在 `plugin.yml` 里把 `QinhGems` 写进 `depend` 或 `softdepend`。

```kotlin
import com.qinhuai.gems.api.QinhGemsAPI

if (QinhGemsAPI.isGem(item)) {
    val id = QinhGemsAPI.getGemId(item)
    val stats = QinhGemsAPI.getGemStats(item)   // Map<属性名, 数值>
}
```

Java 里通过 `QinhGemsAPI.INSTANCE.xxx(...)` 调用。

---

## 一、宝石识别与读取

| 方法 | 返回 | 说明 |
|---|---|---|
| `isGem(item)` | `Boolean` | 是不是宝石 |
| `getGemId(item)` | `String?` | 宝石定义 id |
| `getGemUuid(item)` | `String?` | 实例 UUID |
| `getGemLevel(item)` | `Int` | 当前等级（非宝石为 0） |
| `getGemColor(item)` | `String?` | 颜色 |
| `getGemStats(item)` | `Map<String, Double>` | 实例的实际属性 |
| `getGemInstance(item)` | `GemInstance?` | 完整实例（id / uuid / level / color / stats / veinData） |
| `getDefinition(gemId)` | `GemDefinition?` | 宝石定义 |
| `allGemIds()` | `Set<String>` | 所有宝石 id |
| `socketColors()` | `Map<String, String>` | 颜色 key → 显示名 |

## 二、发放

| 方法 | 说明 |
|---|---|
| `createGem(gemId, player?, amount = 1)` | 生成一颗（或一叠可堆叠的）宝石，会摇随机属性、抽纹 |
| `createGems(gemId, player?, amount = 1)` | 生成多颗，不可堆叠时逐颗独立 |
| `rollStatsForLevel(gemId, level)` | 按定义摇一组指定等级的属性 |
| `applyLevel(item, newLevel)` | 直接把宝石改到某等级（按公式重算属性） |

## 三、镶嵌 / 拆卸 / 孔位

| 方法 | 说明 |
|---|---|
| `socket(player, target, gemItem, protectionItem?)` | 走完整镶嵌流程（含检查、成功率、事件、扣费），返回 `SocketResult` |
| `unsocket(player, target, gemUuid, extractorItem?)` | 拆一颗，返回 `UnsocketResult` |
| `addSocket(target, color)` | 给物品加一个孔（`""` = 万能孔） |
| `getSocketData(target)` / `hasSocketData(target)` | 读孔位数据（`SocketData`：`sockets` + `mounted`） |
| `getMountedGems(target)` / `hasMountedGems(target)` | 已镶宝石列表 / 是否有 |
| `mountedStatLines(target, gemUuid)` | 某颗已镶宝石的属性显示行 |
| `mountedStatTotals(target)` / `mountedStatTotals(target, player)` | 宿主上所有宝石属性合计（带 player 时计入缩放等） |
| `getGemSocketRate(gemItem)` / `setGemSocketRate(gemItem, rate)` | 读 / 写这颗宝石实例自带的镶嵌成功率（优先级最高） |
| `transferSocketData(from, to[, enchantsPreserved])` | 把孔位数据原样复制到另一件物品（含灵魂绑定主人） |
| `remountGemsTo(player, from, to[, enchantsPreserved])` | 装备进化时搬运宝石（规则见 [镶嵌与拆卸](../02-server-guide/socketing-unsocketing.md)）；`canRemount()` 恒为 `true` |
| `salvageGems(player, target)` | 不走概率，把宿主上所有宝石取出成物品返回（扩孔石开的孔一并移除） |
| `salvageGemsTo(player, target)` | 同上并直接放进玩家背包 |
| `stripGemEnchants(target)` / `reapplyGemEnchants(target)` | 剥离 / 重新应用附魔宝石加的附魔 |
| `refreshAttributes(player)` | 立即重算玩家的宝石属性 |
| `refreshItemDisplay(item)` | 刷新宿主的孔位说明 |

## 四、强化 / 合成 / 重铸 / 分解

| 方法 | 说明 |
|---|---|
| `strengthenGem(player, item)` | 强化一次，返回 `GemStrengthenResult` |
| `gemXp(item)` / `gemXpRequirement(item)` / `gemXpPercent(item)` / `gemXpDelegated(item)` | 强化经验进度；`Delegated` = 是否由 QSt 接管 |
| `gemPityThreshold(item)` / `gemPityRemaining(item)` / `gemPityDelegated(item)` | 强化保底 |
| `maxLevelOfGem(item)` | 等级上限 |
| `combineGem(player, gemSlot)` | 以背包某格的宝石为主料合成 |
| `combineResultId(gemId)` | 这颗合成会得到哪个 id |
| `reforgeGem(player, item)` / `reforgePreviewRows(item)` | 重铸 / 重铸预览行 |
| `gemInvestedXp(item)` | 这颗的强化投入（经验） |
| `decomposeGem(player, item)` | 分解 |
| `xpScrollValue(item)` / `giveXpScrolls(player, xp)` | 经验卷面值 / 按面额发卷 |

## 五、共鸣

| 方法 | 说明 |
|---|---|
| `activeResonance(player)` | 当前生效的共鸣（`ActiveResonance`：套装 / 档位 / 件数） |

## 六、纹脉

| 方法 | 返回 | 说明 |
|---|---|---|
| `veinsEnabled()` | `Boolean` | 纹脉开着且至少定义了一条纹 |
| `allVeinIds()` | `Set<String>` | 所有纹 id |
| `gemVeinPoints(item)` | `Map<String, Int>` | 这颗宝石（或璞玉）身上的纹点数 |
| `isJade(item)` | `Boolean` | 是不是璞玉 |
| `jadeCarveRate(item)` | `Double` | 璞玉下一格成功率 |
| `veinPoints(player)` | `Map<String, Int>` | 玩家每条纹的三边合计点数 |
| `veinStage(player, veinId)` | `Int` | 这条纹当前生效阶位（未点亮或条件不满足为 0） |
| `activeVeinIds(player)` | `List<String>` | 已点亮的纹 |

## 七、扩展注册

| 方法 | 说明 |
|---|---|
| `registerStrengthenProvider` / `unregisterStrengthenProvider` | 接管强化 |
| `registerCombineProvider` / `unregisterCombineProvider` | 接管合成 |
| `registerResonanceProvider` / `unregisterResonanceProvider` | 接管共鸣属性的结算 |
| `registerAccessoryScanner(scanner)` / `unregisterAccessoryScanner(id)` | 注册饰品槽扫描器 |

详见 [扩展接口](providers-extensions.md)。

---

## 物品源

QG 向 QinhCoreLib 注册了物品源 `qgem:<宝石id>`（别名 `qg:`）。其它插件通过 QCL 的 `ItemManagerAPI` 解析这个引用即可拿到一颗新发放的宝石，不需要直接依赖 QG。
