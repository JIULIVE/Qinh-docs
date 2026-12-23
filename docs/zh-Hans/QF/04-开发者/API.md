# QinhForgeAPI

> 上一页：[锻造图谱](../03-workshop-immersive/forge-guide.md)　·　下一页：[事件大全](events.md)

本页给插件开发者：如何依赖 QF、对外提供哪些方法。QF 的对外门面是 Kotlin 单例 `com.qinhuai.forge.api.QinhForgeAPI`（Java 里用 `QinhForgeAPI.INSTANCE.xxx()`）。

---

## 1. 依赖 QF

QF 运行时已装在服务器，你只需**编译期依赖**（`provided`），别打包进自己的 jar：

```xml
<dependency>
    <groupId>com.qinhuai</groupId>
    <artifactId>QinhForge</artifactId>
    <version>1.0.0</version>
    <scope>provided</scope>
</dependency>
```

`plugin.yml` 里写 `softdepend: [QinhForge]`（或 `depend`）。QF 硬依赖 QinhCoreLib，部分签名会出现 CoreLib 的类型。

---

## 2. 站点与配方

| 方法 | 说明 |
|---|---|
| `station(id): ForgeStation?` | 取一座站点 |
| `stations(): Collection<ForgeStation>` | 全部站点 |
| `registerStation(station)` | 用代码注册一座站点（重载后仍保留） |
| `registerRecipe(stationId, recipe)` | 往某站点追加一条配方（重载后仍保留） |

## 3. 打开界面与锻造

| 方法 | 说明 |
|---|---|
| `openStation(player, stationId)` | 打开站点界面（锻造台或配方墙，按站点 type） |
| `openInvest(player, stationId, recipeId)` | 打开柔性投料台 |
| `craft(player, stationId, recipeId): ForgeResult` | 不开界面锻造一次（走完整校验，耗时配方会入队） |
| `craftBatch(player, stationId, recipeId, times): BatchResult` | 批量锻造；`BatchResult(crafted, queued, last)`，`any()` = 至少成功一次 |

`ForgeResult.code` 取值：`OK` `QUEUED` `STATION_NOT_FOUND` `RECIPE_NOT_FOUND` `NO_MATERIALS` `NO_MONEY` `NO_PERMISSION` `CONDITION_NOT_MET` `OUTPUT_FAILED` `INVENTORY_FULL` `QUEUE_FULL` `LOCKED_LEVEL` `NOT_LEARNED` `NO_FUEL` `ON_COOLDOWN` `DAILY_LIMIT` `MODULE_DISABLED`。另有 `outputs`（产物列表）、`unmetConditions`、`tier`（抽中的品质档）、`message`。

## 4. 对物品动手

| 方法 | 说明 |
|---|---|
| `reforge(player, item)` | 按全局 `reforge` 配置重铸（扣材料金币、受 `applies-to` 约束） |
| `repair(player, item)` | 按全局 `repair` 配置修复 |
| `disassemble(player, item)` | 按全局拆解表拆解 |
| `setOperationLocked(item, locked)` / `isOperationLocked(item)` | 锁定物品：锁定后禁止重铸、拆解、回收（也被 QSt 识别为禁止强化）。适合任务装备、绑定装备 |

返回值是各服务的 `Result`，含 `code`、新的 `item` 等字段。

## 5. 消耗品

| 方法 | 说明 |
|---|---|
| `markReforgeConsumable(item, ref = "all")` | 把物品标记为重铸石 |
| `markRepairConsumable(item, power, ref = "all")` | 标记为修复石（修复力 power） |
| `markDisassembleConsumable(item, ref = "all")` | 标记为拆解锤 |
| `isConsumable(item)` / `consumableType(item)` | 判断 / 读取类型（`REFORGE` / `REPAIR` / `DISASSEMBLE`） |

## 6. 图纸与成长

| 方法 | 说明 |
|---|---|
| `markBlueprint(item, recipeId)` | 把物品盖章成图纸 |
| `blueprintRecipe(item): String?` | 读图纸对应的配方 id |
| `hasLearned(player, recipeId)` / `learn(player, recipeId)` | 查询 / 学会 |
| `forgeLevel(player)` / `forgeXp(player)` / `addForgeXp(player, amount)` | 锻造等级与经验 |
| `craftCount(player)` | 累计锻造次数 |
| `queueSize(player)` / `queueReadyCount(player)` | 队列条数 / 已完成条数 |

---

## 7. 换皮 API：`QinhForgeSkinAPI`

`com.qinhuai.forge.skin.QinhForgeSkinAPI`：

| 方法 | 说明 |
|---|---|
| `registerSkin(def)` | 代码注册皮肤 |
| `getSkin(id)` / `allSkins()` / `visibleSkins()` | 查询皮肤 |
| `isSkinned(item)` / `appliedSkinId(item)` | 物品是否已换皮 / 套的哪款 |
| `applySkin(item, id)` / `applySkin(item, def)` | 应用皮肤，返回新物品 |
| `revertSkin(item)` | 还原 |
| `refresh(player)` | 立即重扫该玩家装备的皮肤加成 |

---

## 8. 自定义重铸后端

实现 `com.qinhuai.forge.backend.ReforgeBackend`（`id`、`isAvailable()`、`supports(item)`、`supportsForceMax()`、`reforge(...)`），用 `ReforgeBackendRegistry.register(backend)` 注册，然后在 `config.yml` 的 `reforge.backends.prefer-order` 里加上你的 `id` 决定优先级。

---

## 9. QI 动作处理器

装了 QinhItems 时，QF 注册两个 QI 动作：`forge:open`（参数 = 站点 id / `workshop`）与 `forge:assemble`。见 [站点绑定与 NPC](../03-workshop-immersive/station-binding-npcs.md)。

## 10. 示例

```kotlin
// 任务奖励：直接给玩家锻一把剑（走完整校验与扣料）
val result = QinhForgeAPI.craft(player, "default_forge", "quenched_sword")
if (result.code == ForgeResultCode.OK) {
    player.sendMessage("锻造成功，品质：${result.tier?.id ?: "无"}")
}

// 把任务装备锁住，防止被重铸 / 拆解
QinhForgeAPI.setOperationLocked(questSword, true)
```
