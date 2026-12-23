> 上一页：[模块系统与扩展](module-system.md)　·　下一页：[多方块结构与放置追踪](structures-placed-blocks.md)

# ⚔️ 战斗事件与伤害 API

QCL 的原生属性后端自带一条完整的伤害管线（近战 / 弹射 / 横扫 / 技能 → 增伤 → 暴击 → 元素 → 减伤 → 最终伤害）。本页给开发者讲清楚：管线上有哪些**事件**可以监听或修改、怎么用 **DamageService** 正确地施加伤害、以及 1.4.0 新增的属性读写入口。

> 包名：`com.qinhuai.corelib.combat`（事件、DamageService）与 `com.qinhuai.corelib.attribute`（属性服务）。只有属性模块开启、并且实际后端是 `native` 时，下文的管线事件才会触发。

---

## 一、管线事件一览

| 事件 | 可取消 | 什么时候发 | 典型用途 |
|---|---|---|---|
| `QinhDamageEvent` | ✅ | 管线算好本次伤害的全部分量（`DamagePacket`）之后、写回 Bukkit 事件之前 | 追加 / 缩放伤害分量、按标签加成、整次取消 |
| `QinhMitigationEvent` | ✅ | `mitigations.yml` 的某条闪避 / 格挡 / 减伤**即将生效**时 | 否决某次闪避（取消后这条视为没触发，继续判定下一条） |
| `QinhAttackResolvedEvent` | ❌ | 最终伤害已写回 Bukkit 事件之后（最终伤害 > 0 才发） | 统计、HUD、成就、连击计数 |
| `QinhOnHitEvent` | ✅ | `on-hit-effects.yml` 的某条命中特效即将执行时 | 否决某个特效（取消后不进冷却、不跑脚本） |

执行顺序（一次近战命中）：管线计算 → `QinhDamageEvent` → 写回最终伤害 → `QinhAttackResolvedEvent` → 攻击方钩子（吸血等）→ 命中特效（`QinhOnHitEvent`）。

### QinhDamageEvent（1.3.0 起，1.4.0 增强）

```kotlin
@EventHandler
fun onQinhDamage(e: QinhDamageEvent) {
    val m = e.metadata
    if (m.hasTag("projectile")) e.scaleType(DamageType.PHYSICAL, 1.2)   // 弓箭物理 +20%
    e.scaleIfTagged("sweep", 0.8)                                        // 横扫整体 ×0.8
    e.addPacket(5.0, DamageType.TRUE, source = "my_plugin")             // 追加 5 点真伤
}
```

- `damage`：读写本次最终伤害（写入时按比例缩放全部分量）。
- `addPacket(value, damageType, element?, crit?, source?)`：追加一个伤害分量。
- `scaleAll` / `scaleType` / `scaleElement`：按全部 / 伤害类型 / 元素缩放。
- `tags` / `hasTag` / `scaleIfTagged`：命中标签，内置会打 `melee` / `projectile` / `sweep`。
- 取消事件 = 取消本次原版伤害。

### DamageMetadata / DamagePacket（1.4.0 新增部分）

`DamageMetadata` 字段：`attacker`、`victim`、`cause`、`damageType`、`baseDamage`、`projectile`、`crit`、`pvp`、`penetration`、`trace`（结算过程文字）、`tags`、`packets`。

1.4.0 新增：

| 成员 | 作用 |
|---|---|
| `DamagePacket.additive` / `scalar` | 每个分量的「加算系数」与「乘算系数」，`finalValue = value × (1 + additive) × scalar` |
| `metadata.addAdditive(type 或 元素id, amount)` | 给匹配分量叠加加算系数（多个加成之间相加，避免连乘膨胀） |
| `metadata.multiplyScalar(type 或 元素id, factor)` | 给匹配分量乘乘算系数 |
| `metadata.addTag(tag)` / `hasTag(tag)` | 自定义命中标签（统一小写） |
| `metadata.applyMinimumDamage(min)` / `minimumDamage` | 有分量时最终伤害的下限 |
| `metadata.clone()` | 深拷贝，方便做「预演」 |
| `metadata.damageOf(type)` / `damageOfElement(id)` / `elementPackets()` | 按类型 / 元素取最终值 |

### QinhMitigationEvent

字段：`victim`、`mitigationId`（`mitigations.yml` 条目名）、`kind`（`DODGE` / `BLOCK` / `REDUCE`）、`physical`、`bypass`（真实 + 元素部分，触发前的值）。

### QinhAttackResolvedEvent

字段：`metadata`、`finalDamage`；快捷属性 `attacker` / `victim` / `crit` / `pvp`、`hasTag()`、`damageOf()`。只读通知，修改 `metadata` 不会再影响本次伤害。

### QinhOnHitEvent

字段：`attacker`（Player）、`victim`（Entity）、`effectId`、`damage`。

---

## 二、DamageService — 正确地施加伤害（1.4.0）

技能、反伤、AOE 想对实体造成伤害时，推荐用 `DamageService.damage(...)` 而不是直接 `entity.damage()`：

```kotlin
DamageService.damage(
    target = victim,
    amount = 30.0,
    source = caster,          // 可空；有来源时按「被 caster 攻击」处理
    ignoreImmunity = true,    // 临时清零无敌帧，连续多段都能打进去（结束后恢复）
    knockback = false,        // 临时给目标 +100 击退抗性，结束后移除
    skill = true,             // 标记为技能伤害：管线按技能伤害结算，不当普攻
)
```

- 返回 `true` 表示成功施加；目标已死亡、金额非正数或非有限值时返回 `false`。
- 嵌套调用安全（无敌帧 / 击退抗性按深度计数恢复）。
- JS 脚本里对应 `qcl.damage(entity, amount)`（默认忽略无敌帧、带击退）与 `qcl.damageEx(entity, amount, ignoreImmunity, knockback, skill)`。

### FakeEventRegistry

如果你的插件会发「探测用」的假伤害事件（例如领地插件试探能否攻击），注册一个判定，让 QCL 管线跳过它：

```kotlin
val predicate: (EntityDamageEvent) -> Boolean = { it is MyProbeDamageEvent }
FakeEventRegistry.register(predicate)
// 卸载时
FakeEventRegistry.unregister(predicate)
```

QCL 本身已识别类名为 `FakeEntityDamageEvent` / `FakeEntityDamageByEntityEvent` 以及 `.fake` 包下 `Fake*` 开头的事件、以及伤害 ≤ 0 的事件。

### AttackHandlerRegistry（1.3.0）

让非原版 cause 的伤害也进入分量管线：实现 `AttackHandler`（`id`、`handles(event)`、`resolveAttacker(event)`、`isProjectile(event)`），用 `AttackHandlerRegistry.register(handler)` 注册。

---

## 三、属性服务（AttributeService）常用入口

| 方法 | 作用 |
|---|---|
| `apply(entity, source, entries)` / `remove(entity, source)` | 按来源写入 / 移除一组属性（父级会按权重展开到子级） |
| `applyWithMirrors(entity, source, entries)` | 1.4.0：native 下把「原版映射」属性同时以修饰符形式镜像，怪物属性映射用它 |
| `buff(entity, key, amount, source, durationTicks, op)` | 加一个（可限时）修饰，返回 id；`durationTicks = 0` 为永久 |
| `refreshBuff(...)` | 同来源同 key 先移除再加，适合「刷新持续时间」 |
| `removeModifier(entity, id)` / `removeModifierSource(entity, source)` | 移除修饰 |
| `total(entity, key)` / `totals(entity)` / `displayValue(entity, def)` | 读合计值 / 全部合计 / 面向显示的值（原版实例值、父级平均、减免有效值） |
| `bufferUpdates(entity) { ... }` | 1.4.0：块内多次写修饰只在结束时同步一次原版属性 |
| `statInstance(uuid, key)` | 1.4.0：单个属性的视图：`base()`、`modifiers()`、`total()`、`addModifier(...)`、`removeModifier(id)` |
| `isModuleEnabled()` | 1.4.0：`attribute.enabled` 为 false 时返回 false，此时所有调用安全空转 |

`AttributeRegistry` 新增：`isParentKey(key)`、`parentKeyOf(child)`、`childrenOf(parent)`、`reductionChildren()`、`expandKeyed(key, amount)`。

---

## 四、其它与战斗相关的 1.4.0 新入口

- `QinhHostLevelChangeEvent`（`com.qinhuai.corelib.event`）：宿主物品「等级」变化事件，字段 `player`、`item`（可改）、`source`、`key`、`oldLevel`、`newLevel`、`leveledUp`。供强化 / 宝石等插件互相通知。
- `PartyBridge`（`com.qinhuai.corelib.party`）：组队判定的单点注册 `PartyBridge.register(Provider { a, b -> ... })`，其它插件用 `PartyBridge.isSameParty(a, b)` 判断友军；没人注册时恒为 false。
- `DamageIndicators.showHeal(target, amount)`：弹一个治疗飘字（`triggers.heal` 样式）。QCL 自身不调用它，留给技能 / 职业插件用。

---

## 📖 继续阅读

- [减伤与命中特效](../02-server-guide/mitigations-on-hit-effects.md) — 这些事件背后的服主配置
- [BetterHud 弹窗](../03-external-plugins/betterhud-popups.md) — 用同一批事件驱动 HUD
- [生态扩展 API](ecosystem-extension-api.md)
