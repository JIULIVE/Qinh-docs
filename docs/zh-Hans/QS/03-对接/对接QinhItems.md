# 对接 QinhItems

> 上一页：[对接总览](integration-overview.md)　·　下一页：[对接 MythicMobs](mythicmobs-integration.md)

QinhItems（QI）负责把玩家的操作（右键、潜行左键、受击……）变成「放某个技能」，QS 负责门控和执行。两者通过 QinhCoreLib 的动作 handler **`qinhskills:cast`** 连接。

> QI 侧的物品、动作、组装、套装写法见 [QinhItems 文档](../../QI/index.md)，QI 视角的技能绑定说明见 [QinhItems 技能绑定](../../QI/02-服主指南/动作系统/技能绑定.md)。本页只讲与 QS 相关的部分。

---

## 一、自动连接

两个插件都装好后无需额外配置。启动日志里看到：

```
[QinhSkills] 已向 QinhItems 注册 handler qinhskills:cast
```

就说明连上了。QS 比 QI 先加载时会提示「QinhItems 尚未启用，等其启用后自动注册 handler」，属于正常现象。

---

## 二、物品动作：按键放技能

```yaml
# plugins/QinhItems/items/ 下的物品文件
demo_fire_blade:
  type: weapon
  material: golden_sword
  display_name: "<gold>炎刃剑</gold>"
  actions:
    triggers:
      left_click:
        trigger:
          atom: left_click
        refs:
          - handler: qinhskills:cast
            payload: "blade_slash"
      shift_right_click:
        trigger:
          atom: shift_right_click
        refs:
          - handler: qinhskills:cast
            payload: "dash"
```

::: warning 必须用展开写法
handler 名 `qinhskills:cast` 本身带冒号，**必须**写成 `handler:` + `payload:` 两行，不能写成 `- qinhskills:cast: blade_slash` 这种单行简写。
:::

### payload 的三种格式

| 格式 | 示例 | 说明 |
|---|---|---|
| 技能 id | `"blade_slash"` | 最常用；也可以写别名（`config.yml` 的 `aliases`）或技能图里的节点 id |
| 技能 id + 模式 | `"fire_wave:RIGHT_CLICK"` | 冒号后为模式名，1.0.0 的施法流程不使用它，写了等同于只写 id |
| JSON | `'{"skill":"fire_wave","params":{"damage":"30"}}'` | 可带 `params`，传给 MM 技能（见下） |

### 用 params 给同一技能不同数值

JSON 写法里的 `params` 会作为 MM 技能变量传入，并**覆盖**技能定义里同名的参数：

```yaml
refs:
  - handler: qinhskills:cast
    payload: '{"skill":"fire_wave","params":{"damage":"30","radius":"4"}}'
```

MM 里用 `<skill.var.damage>` 读取。这样「青铜剑」和「传说剑」可以共用一个 `fire_wave` 技能，只是数值不同。

> 提示：`params` 只传给 MythicMobs，不会出现在内联动作的 `{var_xxx}` 和脚本变量里。值只支持简单的文字和数字（不要带逗号、引号、花括号）。

### 触发名与技能图

物品的触发名会原样变成触发类型（`left_click` → `LEFT_CLICK`），QS 用它在技能图里找节点。**技能图里没有这个触发键的节点时，施放会被静默拦下**，不会自动退回入口节点。对照表与规则见 [施法来源](../02-server-guide/cast-sources.md)。

最省心的做法：让物品用的键和技能的 `trigger.primary` 一致（或者用 `SHIFT_RIGHT_CLICK`，自动图总会带上它）。

### 冷却写在哪

QI 动作自己也能写 `cooldown`，但**技能冷却请写在 QS 技能文件里**。两边都写会叠加，玩家看到的提示也不一致。

---

## 三、组装武器的部件技能

QI 的组装系统里，部件可以自带技能，组装后并入成品：

```yaml
# plugins/QinhItems/assembly/parts.yml
ex_katana_blade:
  slot: blade
  skills:
    - id: iai_slash
      ref: 'qinhskills:cast{skill=iai_slash}'
      trigger: right_click        # 默认 right_click
      cooldown: 12s               # QI 侧冷却，建议留给 QS 管
```

| 写法 | 含义 |
|---|---|
| `skill: <技能id>` | 只写技能 id，`ref` 可省略 |
| `ref: 'qinhskills:cast{skill=x}'` | 显式写法 |
| `ref: 'qinhskills:cast{skill=x,damage=40}'` | 额外的键值会作为 `params` 传给 MM（同上一节） |

- 成品手持时按 `trigger` 触发；
- 任意一个已装部件**损坏**时，成品的部件技能全部失效；
- 部件技能同样会被 [武器技能自动解锁](../02-server-guide/weapon-skill-auto-unlock.md) 识别。

::: warning 部件技能也要有 QS 定义
QI 自带示例里的 `iai_slash`、`arcane_bolt` 在 QS 里**没有**对应的技能文件，直接使用时按键**没有任何反应**（静默）。请先在 QS 的 `skills/` 下写好同名技能（和对应的 MM 技能）。
:::

---

## 四、套装技能

QI 套装（`sets/sets.yml`）集齐件数后可以解锁按键技能或战斗事件技能：

```yaml
abilities:
  - trigger: right_click
    cooldown: 8s
    actions:
      - {handler: "qinhskills:cast", payload: "mage_arcane_burst"}
  - trigger: on_kill            # 击杀时自动触发
    actions:
      - {handler: "qinhskills:cast", payload: "warrior_bloodburst"}
```

用 `on_kill` / `on_damage` / `on_hit` 这类事件触发时，QS 技能图的节点 `triggers` 也要写上对应的 `ON_KILL` / `ON_DAMAGE` / `ON_HIT`。

---

## 五、编辑器绑定与实例绑定

- **物品编辑器**：可视化地给某个触发键绑定 QS 技能（技能列表直接读取 QS 已加载的技能），保存后等同于在 `actions` 里写了一条 `qinhskills:cast`。
- **实例绑定**：`/qi bindskill` 把技能写进**某一件**物品的数据，只对这一件生效，跟着物品走。

两种方式都会被武器技能自动解锁识别。命令用法以 QinhItems 文档为准。

---

## 六、拿到武器就解锁技能

默认开启：玩家拿到带 `qinhskills:cast` 的物品就**永久解锁**上面的技能；手持 / 穿戴物品放技能时即使没解锁也直接放行。需要 QinhItems 1.58.0 及以上。

详见 [武器技能自动解锁](../02-server-guide/weapon-skill-auto-unlock.md)。如果你希望技能只能通过职业或任务获得，记得关闭：

```yaml
# QS config.yml
unlock:
  item-skills:
    on-obtain: false
    on-use: false
```

---

## 七、排查

| 现象 | 原因 |
|---|---|
| 按了没反应，也没提示 | 技能图里没有这个触发键的节点；payload 的技能 id 拼错；或 QS 里根本没有这个技能 |
| 提示「技能未解锁」 | 关闭了 `item-skills`，或物品不是从手持 / 盔甲槽触发 |
| 日志 `handler 注册失败` | 装了多份 QinhCoreLib，QS 与 QI 加载的不是同一份 |

打开 `config.yml` 的 `debug: true` 可以看到每一步的追踪日志，见 [协议与调试](../04-developer/protocol-debugging.md)。
