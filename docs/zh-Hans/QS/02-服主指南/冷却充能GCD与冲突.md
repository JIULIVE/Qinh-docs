# 冷却 / 充能 / GCD / 冲突

> 上一页：[目标与索敌](targeting.md)　·　下一页：[施法模式与吟唱](cast-modes-channeling.md)

QS 有四种「暂时放不出」的限制，在施法闸门里按这个顺序检查：

1. **技能自身冷却 / 充能**——这个技能刚放过；
2. **冷却组**——同组的技能刚放过；
3. **全局冷却（GCD）**——任何技能刚放过且触发了 GCD；
4. **冲突组**——同冲突组的**其它**技能刚放过（窗口很短）。

前三种失败都返回「技能冷却中」，冲突返回「技能冲突」。四种限制都**只在施放成功后才生效**；施放失败（例如 MM 执行失败）不会进冷却。

---

## 一、技能冷却

```yaml
# 写法 A：扁平（任何技能都可用）
cooldown_ms: 3000

# 写法 B：嵌套（生态层有效时才读，见下方警告）
cooldown:
  base: 3000
```

- 单位是**毫秒**；`0` = 无冷却。
- 按等级不同冷却：写在 `levels.<N>.cooldown_ms`。

```yaml
cooldown_ms: 3000
levels:
  1: { cooldown_ms: 3000 }
  2: { cooldown_ms: 2500 }
  3: { cooldown_ms: 2000 }
```

::: warning cooldown.base 什么时候不生效
`cooldown.base` 只在技能的**生态层有效**时才被读取：写了合法的 `meta.category`，并且主动技能写了 `trigger.primary`。少了其中一个，`cooldown.base` 会被忽略，冷却变成 0。没把握时就用扁平的 `cooldown_ms`。

另外，`levels` 里写了某一级却没写这一级的 `cooldown_ms`，这一级的冷却取的是顶层 `cooldown_ms`（不是 `cooldown.base`）。
:::

冷却存在玩家档案里，下线再上线、重启服务器都还在（最长保存 24 小时，超出部分丢弃）。

---

## 二、冷却缩减与消耗缩减

QS 读取 QinhCoreLib 属性系统里玩家的两个属性：

| 属性键 | 作用 | 上限 |
|---|---|---|
| `cooldown_reduction` | 冷却缩减，`0.2` = 冷却 ×0.8 | 0.9 |
| `cost_reduction` | 资源消耗缩减，`0.2` = `resource.*` 消耗 ×0.8 | 0.9 |

装备、套装、职业给这两个属性加值就能生效（属性怎么来见 [QinhCoreLib 属性系统](../../QCL/02-server-guide/attribute-system.md)）。`cost_reduction` 只影响 `resource.*`，不影响 `cost.health` / `cost.hunger` / `cost.items`。

其它插件还可以通过 API 的**技能改值器**单独改某个技能的冷却和消耗，见 [API](../04-developer/api.md)。

---

## 三、充能（多段次数）

```yaml
cooldown_ms: 4000
cooldown:
  charges: 2        # 扁平写法 charges: 2
```

- `charges` > 1 时，技能能「存」N 次，连续放 N 次后才进入真正的等待。
- 层数**逐层恢复**：每过一个冷却时长恢复 1 层，直到回满。上例：用掉 2 层后，4 秒回 1 层、8 秒回满。
- 刚登录或从未放过时，层数是满的。
- 放不出时提示「充能 0/2（下一层 x.xs）」。

内置的 `dash`（冲刺）就是 2 层充能。

::: tip 充能技能与「受击 / 命中减冷却」
下文的 `on_hit` 命中减冷却**对充能技能不起作用**。API 的减冷却方法（`reduceCooldownRemaining` / `reduceCooldownFlat`）则对充能技能有效，作用于「下一层」的恢复时间。
:::

---

## 四、冷却组

```yaml
cooldown:
  group: blades      # 扁平写法 cooldown_group: blades
  group_ms: 1500     # 可选，不写 = 本技能冷却时长
```

同一个 `group` 的技能共享一个组冷却：任何一个放出后，**整组**都要等 `group_ms`。适合「几把剑气技能共用一个间隔」。

- 组冷却与技能自身冷却**同时存在**，两者都结束才能放；
- 组名不区分大小写。

---

## 五、全局冷却（GCD）

```yaml
gcd:
  triggers_ms: 800   # 扁平写法 gcd_ms: 800
```

本技能放出后，玩家在 800 毫秒内**所有技能**都放不出（无视 GCD 的除外）。用来防止多个技能在同一瞬间叠出。

```yaml
gcd:
  ignore: true       # 扁平写法 ignore_gcd: true
```

`ignore: true` 的技能：不受别人的 GCD 限制，自己放出后也**不会触发** GCD。位移、保命技常用。

被动技能（以及被动里触发的技能）同样**不受 GCD 限制、也不触发 GCD**。

---

## 六、冲突组

```yaml
conflict_groups: [melee_burst]
```

放出一个技能后，在 `gate.conflict_window_ms`（默认 1000 毫秒）内，与它**同冲突组的其它技能**放不出，提示「技能冲突」。技能自己不和自己冲突。

内置示例里 `blade_slash` 和 `dash` 都在 `melee_burst` 组：斩完 1 秒内不能冲刺，反之亦然。

```yaml
# config.yml
gate:
  conflict_window_ms: 1000
```

> 提示：`conflict_window_ms` 只在服务器启动时读取，改完需重启。

::: tip 别和 conflicts 混淆
`conflict_groups` 是施放后的**短暂窗口互斥**；技能定义里的 `conflicts` 是给 QinhClass 用的**装备期互斥**，QS 不执行它。
:::

---

## 七、命中减冷却（on_hit）

```yaml
on_hit:
  cooldown_reduction_ms: 300     # 每次命中减 0.3 秒
  # 或 cooldown_reduction_pct: 0.1   # 每次命中减剩余冷却的 10%
```

玩家每次**造成伤害**（以 QinhCoreLib 的攻击结算事件为准），所有处于冷却中、并写了 `on_hit` 的技能都会被减冷却。两项都写时只用 `_ms`。

```yaml
# config.yml
on-hit:
  enabled: true       # 总开关
  throttle_ms: 250    # 同一玩家两次生效的最小间隔，防止 AOE / 多段伤害瞬间清空冷却
```

- 只减**技能自身**冷却（以及它的冷却组），不减 GCD；
- **充能技能不生效**。

---

## 八、冷却就绪提示

```yaml
ready_notify: true
# 或展开写
ready_notify:
  enabled: true
  sound: "block.note_block.pling"
  message: "&a{skill} &7已就绪"
```

技能冷却结束时播放音效 + 动作栏提示，`{skill}` 替换为显示名。充能技能每恢复一层提示一次。`sound` / `message` 缺省时取 `config.yml` 里的全局默认值（默认配置文件没写这两项，可以自己加）：

```yaml
# config.yml
ready_notify:
  sound: "block.note_block.pling"
  message: "&a{skill} &7已就绪"
```

---

## 九、管理员与插件怎么动冷却

| 方式 | 说明 |
|---|---|
| API `clearCooldowns(player)` | 清空玩家全部冷却 |
| API `reduceCooldownRemaining(player, skill, pct)` | 按百分比减剩余冷却 |
| API `reduceCooldownFlat(player, skill, ms)` | 按固定毫秒减 |
| API `addSkillModifier(...)` | 改某类技能的冷却 / 消耗 / 参数（加值、百分比、乘算） |

1.0.0 没有清冷却的命令。详见 [API](../04-developer/api.md)。

---

## 十、在界面上显示冷却

占位符（见 [占位符](../04-developer/placeholders.md)）：

| 占位符 | 内容 |
|---|---|
| `%qinhskills_<技能>_ready%` | 是否可放（`true` / `false`） |
| `%qinhskills_<技能>_cooldown%` | 剩余冷却（秒，一位小数） |
| `%qinhskills_<技能>_cooldown_ms%` | 剩余冷却（毫秒） |
| `%qinhskills_<技能>_charges%` / `_max_charges` | 当前 / 最大层数 |
