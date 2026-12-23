# QinhClassAPI

> 上一页：[加成 Booster](../03-party-progression/boosters.md)　·　下一页：[事件大全](events.md)

`com.qinhuai.clazz.api.QinhClassAPI` 是一个 Kotlin `object`（Java 里用 `QinhClassAPI.INSTANCE`）。在你的 `plugin.yml` 里把 `QinhClass` 写进 `depend` 或 `softdepend`。

```kotlin
import com.qinhuai.clazz.api.QinhClassAPI

if (QinhClassAPI.hasClass(player) && QinhClassAPI.getLevel(player) >= 30) {
    // ...
}
```

```java
// Java
int level = QinhClassAPI.INSTANCE.getLevel(player);
```

::: tip 提示
不想编译期依赖 QC？秦淮其他模块（QI / QF / QR）都是用反射按方法名调用 `QinhClassAPI.INSTANCE` 的，你也可以这样做，QC 不在时自动降级。
:::

---

## 一、职业与等级

| 方法 | 返回 | 说明 |
|---|---|---|
| `getClassId(player)` | `String?` | 当前职业 id，无职业为 null |
| `getClassDisplayName(player)` | `String?` | 当前职业显示名（原始配置文本，含 `&` 颜色码） |
| `hasClass(player)` | `Boolean` | 是否已有职业 |
| `isClass(player, classId)` | `Boolean` | 当前职业是否为指定 id（大小写不敏感） |
| `getLevel(player)` | `Int` | 当前职业等级（无职业返回 1） |
| `getExp(player)` | `Long` | 本级已攒经验 |
| `getExpForNextLevel(player)` | `Long` | 升到下一级所需（满级为 0） |
| `isMaxLevel(player)` | `Boolean` | 是否满级 |
| `selectClass(player, classId)` | `Boolean` | 让玩家选择 / 转职，**走完整规则**（要求、冷却、职业点、材料、换职惩罚），成功返回 true |
| `canSelectClass(player, classId)` | `Boolean` | 是否满足要求（权限 / 前置职业 / 条件；不含冷却与材料） |
| `requirementFailure(player, classId)` | `String?` | 满足返回 null，否则返回给玩家看的中文原因 |
| `getClassTokens(player)` / `giveClassTokens(player, amount)` | `Int` / — | 职业点读取 / 增减（可负，最低 0） |

---

## 二、经验

| 方法 | 说明 |
|---|---|
| `addExp(player, amount: Long)` | 直接加到当前职业，**不乘倍率、不分享**，会触发升级与奖励。返回是否升级 |
| `awardExp(player, amount: Double, applyMultiplier = true)` | 给经验。`applyMultiplier=true` 时乘全局倍率 × Booster × `additional_experience`；**参与组队分享**，触发 `PlayerExperienceGainEvent`（source=`api`）。返回实际入账经验 |
| `fireExp(player, trigger, matchKey, vars = emptyMap())` | 走 `exp.yml` 经验源管道（匹配 / 公式 / 条件 / 冷却 / 副职业轨道 / 倍率 / 分享）。最常用于 `trigger = "command"` |
| `takeExp(player, amount: Long)` | 扣经验，不够逐级下降。返回是否变化 |
| `giveLevels(player, levels: Int)` | 提升若干级（换算为等价经验走升级 / 奖励管线） |

`fireExp` 示例（配合 `exp.yml` 的 `command` 源）：

```yaml
# exp.yml
sources:
  dungeon_clear:
    trigger: command
    match: [dungeon_clear]
    amount: "300 + 50 * level"
```

```kotlin
QinhClassAPI.fireExp(player, "command", "dungeon_clear")
// 自定义变量：
QinhClassAPI.fireExp(player, "command", "boss_kill", mapOf("boss_level" to 40.0))
```

这样经验数值由服主在 `exp.yml` 里调，你的插件只负责"触发"。

---

## 三、技能（需 QinhSkills）

| 方法 | 说明 |
|---|---|
| `getSkillLevel(player, skillId)` | 技能在 QS 中的等级（由 QC 驱动） |
| `getSkillParam(player, skillId, key)` | QS 按当前等级解析出的某个数值（如 `damage`），字符串 |
| `getSkillParams(player, skillId)` | 全部解析数值 `Map<String, String>` |

---

## 四、属性点与专精

| 方法 | 说明 |
|---|---|
| `getAttributePoints(player)` | 可分配属性点 |
| `getAttributeInvested(player, attrId)` | 某主属性已投入点数 |
| `giveAttributePoints(player, amount)` | 增减属性点（记为奖励点） |
| `allocateAttribute(player, attrId, amount = 1)` | 代玩家加点，成功返回 null，否则中文原因 |
| `getSpecializationId(player)` | 当前职业的专精 id |
| `chooseSpecialization(player, specId)` | 选择专精，成功返回 null |

---

## 五、资源池

| 方法 | 说明 |
|---|---|
| `getResource(player, key)` | 当前值 |
| `getResourceMax(player, key)` | 上限 |
| `hasResource(player, key, amount)` | 当前值 ≥ amount |
| `spendResource(player, key, amount)` | 扣除，不足返回 false 不扣 |
| `giveResource(player, key, amount)` | 回复，自动封顶到上限 |

`key` 为资源池名（`mana`、`stamina` 或你自定义的池）。装了 QS 时读写的是 QS 中的值。

---

## 六、组队与副职业

| 方法 | 说明 |
|---|---|
| `isInParty(player)` | 是否在队伍中（按当前组队后端） |
| `partyMemberCount(player)` | 队伍人数（含离线成员） |
| `getProfessionLevel(player, professionId)` | 副职业等级（未练过为 1） |
| `getProfessionExp(player, professionId)` | 副职业本级经验 |
| `addProfessionExp(player, professionId, amount: Long)` | 直接加副职业经验（**不乘倍率**），返回是否升级 |

---

## 七、注意事项

- 所有方法都应在**主线程**调用。异步线程触发经验结算时，`additional_experience` 加成会被跳过并在控制台提示。
- 玩家对象必须在线。离线玩家的数据请用 `/qclass offline` 命令或直接读数据库（见 [数据存储](data-storage.md)）。
- 想拦截 / 修改经验、阻止转职，请监听 [事件](events.md)。
- 带默认参数的方法（`awardExp`、`fireExp`、`allocateAttribute`）没有生成 Java 重载，Java 调用时要把参数写全。
