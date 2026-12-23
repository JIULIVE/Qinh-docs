# 技能图与连招

> 上一页：[武器技能自动解锁](weapon-skill-auto-unlock.md)　·　下一页：[被动技能](passive-skills.md)

技能图（graph）回答一个问题：**在某个状态下按了某个键，走哪个节点、放哪个 MM 技能。** 单段技能的图只有一个节点；连招技能则由多个节点加一段 `combos` 组成。

---

## 一、图文件写法

文件放在 `plugins/QinhSkills/graphs/` 下任意子目录，文件名以 `.graph.yml` 结尾。

```yaml
graph_id: fire_wave          # 图 id；不写则用 id: 或文件名（去掉 .graph.yml）
entry: fire_wave             # 入口节点名（必填，也认 entry_node）

nodes:                       # 节点表（必填）
  fire_wave:                 # 节点名
    skill_id: fire_wave      # 走 QS 的哪个技能定义（门控用它），默认 = 节点名
    mythic_skill: fire_wave  # 执行哪个 MM 技能；不写 = 用技能定义 / 内联动作
    require_state: IDLE      # 只在这个状态下可用，默认 IDLE
    triggers:                # 哪些触发类型会走到这个节点；不写默认 [RIGHT_CLICK]
      - RIGHT_CLICK
    transitions: {}          # 可选：节点跳转表（目前只用于校验，见下）

combos: []                   # 可选：连招序列
combo_exclusive: false       # 可选：连招排他
combo_cancel: SHIFT_TOGGLE   # 可选：取消连招的输入
```

| 字段 | 默认 | 说明 |
|---|---|---|
| `graph_id` | `id` / 文件名 | 图 id，建议 = 技能 id |
| `entry` | — | 入口节点名；缺失则整张图不加载 |
| `nodes.<名>.skill_id` | 节点名 | 门控、冷却、消耗用哪个技能定义 |
| `nodes.<名>.mythic_skill` | 空 | 执行的 MM 技能，**优先于**技能定义里的 `execution.mythic_skill` |
| `nodes.<名>.require_state` | `IDLE` | `IDLE` / `COMBO_WINDOW` 等 |
| `nodes.<名>.triggers` | `[RIGHT_CLICK]` | 触发类型列表 |
| `nodes.<名>.transitions` | 空 | `键: 目标节点`。**当前只参与校验与可达性分析，不影响运行时选节点** |

节点名、`skill_id` 一律转小写。

---

## 二、触发类型一览

| 触发类型 | 含义 | 可作连招输入 |
|---|---|---|
| `RIGHT_CLICK` / `LEFT_CLICK` | 右键 / 左键 | ✅ |
| `SHIFT_RIGHT_CLICK` / `SHIFT_LEFT_CLICK` | 潜行 + 右键 / 左键 | ✅ |
| `SHIFT_TOGGLE` | 按下潜行 | ✅ |
| `DOUBLE_SHIFT_TOGGLE` | 双击潜行 | ✅ |
| `DOUBLE_RIGHT_CLICK` / `DOUBLE_LEFT_CLICK` | 双击右键 / 左键 | ✅ |
| `HOLD_RIGHT_CLICK` / `HOLD_LEFT_CLICK` | 按住右键 / 左键 | ✅ |
| `ON_HIT` / `ON_DAMAGE` / `ON_KILL` / `TICK` | 物品插件的命中 / 受伤 / 击杀 / 周期触发 | ❌ |
| `PASSIVE` | 被动技能节点 | ❌ |
| `API` / `COMMAND` / `CI_TEST` | 直放来源（不需要写进节点） | ❌ |

物品能发出哪些触发，取决于物品插件；QinhItems 的触发名与上表同名（小写），见 [施法来源](cast-sources.md)。

---

## 三、QS 怎么选节点

1. **直放**（命令 / API / `cast_skill`）→ 直接用入口节点。
2. 配了 `combo_cancel`，且玩家正在攒连招时按下它 → 清空连招进度，本次什么也不放。
3. **连招命中** → 走该连招的 `finalize_skill` 节点。
4. 开了 `combo_exclusive`，且玩家正在攒连招 → 只记进度，不放基础技能。
5. 在所有节点里找「`triggers` 包含本次触发类型」**且**「`require_state` 等于玩家当前状态」的节点；找不到 → `CAST_MODE_BLOCKED`。

::: warning 触发键对不上不会「回退到入口节点」
`integrations/qinhitems_action_example.yml` 的注释里说「物品按键和技能对不上时会回退到入口节点仍能放」——这**不成立**。入口节点本身也要满足「触发类型在 `triggers` 里 + 状态匹配」，否则就是 `CAST_MODE_BLOCKED`。
:::

---

## 四、状态与连招窗口

| 状态 | 何时进入 |
|---|---|
| `IDLE` | 默认；施法失败、窗口过期、封锁结束后 |
| `COMBO_WINDOW` | 成功放出一个**图里带 `combos`** 的技能后 |
| `LOCKED` | 被 `/qs silence` 或 API 封锁 |

- 连招窗口时长 = `config.yml` 的 `runtime.combo_window_ms`（默认 **800 毫秒**）。窗口内每成功接一段，窗口重新计时。
- 图里**没有** `combos` 的技能，放完立刻回到 `IDLE`。
- **窗口期间，其它要求 `IDLE` 的技能会被挡住**（`CAST_MODE_BLOCKED`），直到窗口过期。直放不受影响。
- 状态是**每个玩家一份**，不分技能图。

---

## 五、连招 combos

```yaml
combos:
  - id: blaze                                       # 连招 id（反馈消息里的 %combo%）
    inputs: [RIGHT_CLICK, RIGHT_CLICK, LEFT_CLICK]  # 完整输入序列（含起手）
    window_ms: 1500                                 # 整串输入必须在这段时间内打完，默认 800
    state_required: COMBO_WINDOW                    # 最后一下时玩家须处于的状态，默认 COMBO_WINDOW
    finalize_skill: fire_combo_blaze                # 命中后走哪个节点（必须是本图里的节点名）
```

- QS 为每个玩家记录最近的点击 / 潜行类输入（最多 10 秒内）。每次输入都会检查「最近 N 次输入」是否恰好等于某个 `inputs`，且最早那一下在 `window_ms` 之内。
- 只有点击与潜行类输入计入连招（上表 ✅ 的那些）。
- 多条连招按书写顺序检查，**先写的先命中**。短序列是长序列的结尾时，长序列永远轮不到——`reload` 时会给出 `prefix-shadowed` 警告。

### `combo_exclusive` 与 `combo_cancel`

| 键 | 默认 | 效果 |
|---|---|---|
| `combo_exclusive: true` | 关 | 正在攒连招（已按出某个连招的前几下）时，中间每一下只推进进度，不再放单击对应的基础技能。适合「必须打满才出终结技」 |
| `combo_cancel: <触发类型>` | 无 | 攒连招时按下这个输入，立即清空进度（开启反馈时提示「连招已取消」） |

---

## 六、完整示例：炎爆连舞

内置 `graphs/combo/fire_combo_finisher.graph.yml`：

```yaml
graph_id: fire_combo_finisher
entry: fire_combo_finisher

nodes:
  fire_combo_finisher:          # ① 空闲时右键：普通斩
    skill_id: fire_combo_finisher
    mythic_skill: fire_combo_strike
    require_state: IDLE
    triggers: [RIGHT_CLICK]

  fire_combo_chain:             # ② 窗口内再右键：再一记普通斩
    skill_id: fire_combo_chain
    mythic_skill: fire_combo_strike
    require_state: COMBO_WINDOW
    triggers: [RIGHT_CLICK]

  fire_combo_blaze:             # ③ 终结技
    skill_id: fire_combo_blaze
    mythic_skill: fire_combo_blaze
    require_state: COMBO_WINDOW
    triggers: [LEFT_CLICK]

combos:
  - id: blaze
    inputs: [RIGHT_CLICK, RIGHT_CLICK, LEFT_CLICK]
    window_ms: 1500
    finalize_skill: fire_combo_blaze
```

流程：空闲右键 → 节点①放出，进入连招窗口 → 0.8 秒内右键 → 节点②放出，窗口刷新 → 0.8 秒内左键 → 最近三下凑齐 `[右, 右, 左]` → 节点③放出终结技。

::: warning 每个节点的 skill_id 都要有技能定义
节点的 `skill_id` 找不到技能定义时，这一段会走「直放」：要求玩家档案里**已解锁这个 skill_id**。而 `/qs unlock` 只接受已定义的技能，所以内置示例里的 `fire_combo_chain`、`fire_combo_blaze` 两段，玩家默认是打不出来的（提示「技能未解锁」，连招中断）。

两种修法任选：

1. 把后两个节点的 `skill_id` 都改成 `fire_combo_finisher`（共用起手技能的解锁与门控，MM 技能仍按节点各自的 `mythic_skill` 执行）；
2. 为 `fire_combo_chain`、`fire_combo_blaze` 各写一个技能定义，单独控制冷却与消耗。
:::

::: tip 连招技能的冷却设 0
连招的每一段都要能在窗口内立刻接上。起手技能如果有冷却，第二下就会被「技能冷却中」拦下。真正的冷却放到终结技上（单独定义或在 MM 里控制）。
:::

---

## 七、连招反馈（默认关闭）

```yaml
combo:
  feedback:
    enabled: false
    hit_sound: entity.player.attack.crit
    fail_sound: block.note_block.bass
    hit_message: "§a连招命中 §f%combo%"
    progress_message: "§e连招 §f%count% §7连击"
```

开启方式：`enabled: true` 后 `/qs reload`。只对配了 `combos` 的技能图生效。

| 时机 | 反馈 |
|---|---|
| 连招命中 | 动作栏 `hit_message`（`%combo%` = 连招 id）+ `hit_sound` |
| 攒连招中 | 动作栏 `progress_message`（`%count%` = 已对上的输入数） |
| 已连 ≥2 段后按错 | `fail_sound` |
| 按下 `combo_cancel` | 动作栏 `cancel_message`（默认 `§c连招已取消`）+ `cancel_sound`（默认 `block.note_block.bass`） |

`cancel_message`、`cancel_sound` 不在默认配置里，需要时手动加到 `combo.feedback` 下。消息为空字符串时不发送。
