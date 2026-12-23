# API

> 上一页：[对接其他物品插件](../03-integration/other-item-plugins.md)　·　下一页：[事件](events.md)

QS 的公开 API 是一个单例对象 `com.qinhuai.skills.api.QinhSkillsAPI`。所有方法都应在**主线程**调用。

---

## 一、引入依赖

QS 1.0.0 没有发布到公共 Maven 仓库。把 `QinhSkills-1.0.0.jar` 作为 `compileOnly` / `provided` 依赖引入，并在你的 `plugin.yml` 中声明：

```yaml
softdepend: [QinhSkills]     # 或 depend
```

Kotlin 直接调用；Java 通过 `INSTANCE` 调用：

```kotlin
QinhSkillsAPI.castDetailed(player, "fire_wave")
```

```java
QinhSkillsAPI.INSTANCE.castDetailed(player, "fire_wave");
```

> 提示：不想产生编译期依赖时，可以像 QinhClass 那样用反射调用（`Class.forName("com.qinhuai.skills.api.QinhSkillsAPI")` 再取 `INSTANCE`）。

下文参数里的 `skillIdOrPayload` 可以是技能 id，也可以是 QinhItems 风格的 payload（如 JSON `{"skill":"fire_wave"}`）。

---

## 二、施法

| 方法 | 返回 | 说明 |
|---|---|---|
| `castDetailed(player, payload)` | `CastResult` | 施放并返回结果码 |
| `castDetailed(player, payload, params)` | `CastResult` | 同上，附带额外参数（`Map<String, String>`），作为 MM 变量传入，覆盖同名技能参数 |
| `cast(player, payload)` | `Boolean` | 仅 `SUCCESS` 为 `true`（开始吟唱 `CHANNELING` 返回 `false`） |
| `cast(player, payload, params)` | `Boolean` | 同上，附带参数 |
| `castSkill(player, skillId)` | `CastResult` | 等同 `castDetailed(player, skillId)` |

```kotlin
when (QinhSkillsAPI.castDetailed(player, "fire_wave", mapOf("damage" to "40"))) {
    CastResult.SUCCESS, CastResult.CHANNELING -> { /* 放出 / 开始读条 */ }
    CastResult.ON_COOLDOWN -> { /* 冷却中，玩家已收到提示 */ }
    else -> {}
}
```

API 施法属于**直放**：不看触发键、不看状态，直接使用技能图入口节点；解锁、冷却、消耗等门控照常。结果码含义见 [结果码 CastResult](../05-reference/castresult-codes.md)。

---

## 三、技能定义查询

| 方法 | 返回 | 说明 |
|---|---|---|
| `resolvePayloadSkillId(payload)` | `String?` | 从 payload 解析出技能 id（小写） |
| `hasSkillDefinition(id)` | `Boolean` | QS 是否有这个技能的定义文件 |
| `isPassive(id)` | `Boolean` | 是否为被动技能（顶层 `type: passive`） |
| `getSkillMaxLevel(id)` | `Int` | 最高等级；未定义返回 0 |
| `getSkillTags(id)` | `Set<String>` | 标签 |
| `isSkillHidden(id)` | `Boolean` | `hidden` 标记 |
| `getSkillRequires(id)` | `Map<String, Int>` | 前置技能 → 最低等级 |
| `getSkillConflicts(id)` | `Set<String>` | 装备期互斥技能 |

---

## 四、玩家档案

| 方法 | 说明 |
|---|---|
| `isUnlocked(player, id)` | 是否已解锁 |
| `unlock(player, id)` / `lock(player, id)` | 解锁 / 锁定（不校验技能是否存在） |
| `getSkillLevel(player, id)` | 技能等级（未设置时为 1） |
| `setLevel(player, id, level)` | 设置等级（最小 1；施放时会再夹到 `max_level` 以内） |
| `setSlot(player, slot, id)` | 设置技能槽，`id` 传 `null` 清空 |
| `meetsSkillRequires(player, id)` | 是否满足全部前置 |
| `unmetSkillRequires(player, id)` | 未满足的前置（技能 → 所需等级） |
| `getResolvedParams(player, id)` | 该玩家当前等级下解析后的全部参数（含表达式、档案变量、改值器） |
| `getResolvedParam(player, id, key)` | 单个参数 |

---

## 五、资源

| 方法 | 说明 |
|---|---|
| `getResource(player, key)` | 资源当前值 |
| `getResources(player)` | 全部资源快照 |
| `setResource(player, key, amount)` | 写入当前值；已设置上限时自动夹在 0 ~ 上限 |
| `setResourceMax(player, key, max)` | 设置上限，`max ≤ 0` 清除上限；当前值会被收进新上限 |
| `getResourceMax(player, key)` | 上限（0 = 未设置） |

> 提示：上限只存在内存，不会保存到数据库，需要由负责资源的插件（如 QinhClass）在玩家登录后推送。`setResource` 不会立即触发保存，玩家下线或下一次定时保存时一起写入。

---

## 六、冷却

| 方法 | 返回 | 说明 |
|---|---|---|
| `clearCooldowns(player)` | — | 清空全部冷却、冷却组、GCD 与充能 |
| `reduceCooldownRemaining(player, id, pct)` | `Long` | 按剩余冷却的百分比（0~1）削减，返回实际减少的毫秒数 |
| `reduceCooldownFlat(player, id, ms)` | `Long` | 按固定毫秒削减 |

削减会同时作用于技能的冷却组；对充能技能作用于「下一层」的恢复时间。冷却就绪提示会随之重新计时。

---

## 七、技能改值器

| 方法 | 说明 |
|---|---|
| `addSkillModifier(player, source, selector, param, op, value)` | 添加修正；同一 `source + selector + param` 会覆盖旧值 |
| `removeSkillModifierSource(player, source)` | 移除该来源的全部修正，返回是否有移除 |
| `removeSkillModifierSource(uuid, source)` | 同上（玩家可离线） |

- `selector`：`all`、技能 id、组名（`combo_group` / `cooldown.group` / 冲突组）、`category:<分类>`、`tag:<标签>`；
- `param`：`cooldown`、`cost`、`<资源名>_cost`，或任意数字参数名；
- `op`：`flat`（默认）、`pct` / `%`、`mult` / `x` / `*`；
- 计算：(基础 + flat 合计) × (1 + pct 合计) × 各 (1 + mult) 连乘。

```kotlin
// 天赋：所有 combat 分类技能冷却 -15%，伤害参数 +20%
QinhSkillsAPI.addSkillModifier(player, "talent:fury", "category:combat", "cooldown", "pct", -0.15)
QinhSkillsAPI.addSkillModifier(player, "talent:fury", "category:combat", "damage", "pct", 0.20)
// 取消天赋
QinhSkillsAPI.removeSkillModifierSource(player, "talent:fury")
```

改值器只存在内存，玩家下线时清除，需要你的插件在玩家登录后重新添加。

---

## 八、封锁（沉默）

| 方法 | 说明 |
|---|---|
| `silence(player, durationMs)` | 封锁玩家全部技能一段时间：立即打断吟唱 / 前摇，强制关闭所有开关技能 |
| `isSilenced(player)` | 是否处于封锁中 |
| `unsilence(player)` | 立即解除 |

封锁期间任何来源的施放都返回 `SILENCED`，玩家收到「技能被封锁，无法施放」。命令版本见 [命令](../05-reference/commands.md) 的 `/qs silence`。

---

## 九、不要做的事

- 不要直接调用 QS 内部的施法服务类，绕过事件会跳过技能图与状态机；
- 不要在异步线程调用 API；
- 不要依赖 `com.qinhuai.skills.api` 以外的包，内部类随时可能变化。
