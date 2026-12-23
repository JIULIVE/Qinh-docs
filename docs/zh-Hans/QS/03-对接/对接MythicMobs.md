# 对接 MythicMobs

> 上一页：[对接 QinhItems](qinhitems-integration.md)　·　下一页：[对接 QinhCoreLib](qinhcorelib-integration.md)

MythicMobs（MM）负责技能的**真实表现**：粒子、音效、伤害、位移、投射物。QS 在门控全部通过后，以玩家为施法者调用 MM 技能，并把参数、目标一起传过去。

---

## 一、QS 用哪个 MM 技能

按优先级：

1. 技能图节点上的 `mythic` / `mythic_skill`；
2. 技能定义的 `execution.mythic_skill`（或扁平 `mythic_skill`）；
3. 自动生成的技能图（没有图文件时）会把技能 id 当作 MM 技能名。

```yaml
# QS 技能
id: fire_wave
execution:
  mythic_skill: fire_wave
```

```yaml
# plugins/MythicMobs/skills/ 下
fire_wave:
  Cooldown: 0               # 冷却交给 QS
  Skills:
  - effect:particles{particle=flame;amount=40;hS=1.5;vS=0.4} @Self
  - damage{amount=<skill.var.damage>} @EntitiesInRadius{r=4}
```

::: tip MM 技能里不要写冷却
冷却、消耗统一写在 QS 里。MM 技能的 `Cooldown` 写 0，否则两边冷却叠加，玩家看到的冷却提示也对不上。
:::

---

## 二、传给 MM 的东西

### 施法者与目标

- 施法者 = 玩家；
- 配了 `target:` 自动索敌时，选到的目标作为触发者 / 目标传入（MM 里用 `@Target`），多目标时作为目标集合；详见 [目标与索敌](../02-server-guide/targeting.md)；
- 没配时，目标由 MM 技能自己的目标器决定（`@Self`、`@EntitiesInRadius` 等）。

### 变量

在 MM 里用 `<skill.var.名字>` 读取。包括技能参数（`variables` + 等级参数 + 物品带来的 `params`）、施法者的 QinhCoreLib 属性值、`toggle_state`、`target_type` 等。完整清单见 [消耗 / 条件 / 变量](../02-server-guide/cost-conditions-variables.md)。

```yaml
fire_wave:
  Skills:
  - damage{amount=<skill.var.damage>} @EntitiesInRadius{r=<skill.var.radius>}
  - message{m="&7法术攻击：<skill.var.magic_attack>"} @Self
```

::: warning 没有 level 和 player 变量
MM 里**拿不到** `<skill.var.level>` 和 `<skill.var.player>`。施法者名字请用 `<skill.var.playerName>`（或 MM 自带的 `<caster.name>`）；随等级变化的数值请在 `levels.<N>.params` 里写好再传。QS 内置的 `integrations/mythic/QinhSkillsEcosystem.yml` 注释里提到的 `<skill.var.level>` / `<skill.var.player>` 在 1.0.0 中不可用。
:::

### 伤害类型

MM 技能在这次施法期间造成的伤害，会按技能的 `execution.damage_type` 交给 QinhCoreLib 属性系统结算（默认 `skill` 技能伤害）：

```yaml
execution:
  mythic_skill: fire_wave
  damage_type: magic     # physical / magic / skill / true / projectile，也认中文
```

不同类型吃不同的增伤、暴击、减免属性，见 [对接 QinhCoreLib](qinhcorelib-integration.md)。

---

## 三、MM 技能不存在怎么办：技能桥

QS 启动约 3 秒后、MM 启用时、`/qs reload` 时，会检查所有技能定义和技能图文件里引用的 MM 技能名：

| 情况 | QS 的处理 |
|---|---|
| MM 里已经有这个技能 | 不动它，直接用（记为 external） |
| MM 里没有 | 自动注册一个**占位技能**：施放时只在聊天栏显示 `[QinhSkills] <技能名>` |

占位技能让你可以**先配好 QS、后写 MM**：没写 MM 技能前放技能能看到占位提示，确认门控、冷却、消耗都正常；等你在 MM 里写好同名技能，执行 `/mm reload` 再 `/qs reload`，QS 会自动删除对应的占位。

```yaml
# config.yml
mythic:
  bridge_enabled: true                 # 总开关
  bridge_mode: AUTO                    # AUTO（推荐）/ API_MODE / YAML_STUB
  bridge_debug: false                  # 输出每个技能的处理结果
  bridge_verify_after_register: true   # 注册后验证 MM 能否找到
  bridge_verify_cast: false            # 保留项，1.0.0 无实际效果
  bridge_mythic_yaml_file: QinhSkillsBridge.yml
  bridge_stub_mechanic: 'message{m="&7[QinhSkills] &f{skill}"} @Self'   # 占位技能的内容，{skill} = 技能名
```

| 模式 | 做法 |
|---|---|
| `AUTO` | 先通过 MM 接口直接注册；失败时写入 `plugins/MythicMobs/skills/QinhSkillsBridge.yml` 并让 MM 重新加载技能 |
| `API_MODE` | 只用接口注册，失败就报警告，不写文件 |
| `YAML_STUB` | 只写文件再让 MM 加载 |

相关文件：

- `plugins/QinhSkills/mythic-bridge/qinhskills-bridge.yml`：QS 自己的占位清单；
- `plugins/MythicMobs/skills/QinhSkillsBridge.yml`：写给 MM 的占位技能（仅在需要时生成）。

> 提示：QS **永远不会覆盖**你在 MM 里写的同名技能。不想要占位技能，把 `bridge_enabled` 设为 `false`——此时引用了不存在的 MM 技能的施放会直接「技能释放失败」并退还资源。

启动日志会输出汇总：

```
[QinhSkills][MythicBridge] mode=AUTO total=8 external=6 api=2 yaml=0 failed=0
```

`failed` 大于 0 表示有技能既不存在、占位也没注册成功，打开 `bridge_debug` 查看是哪几个。如果 `/mm reload` 后占位技能失效，执行一次 `/qs reload` 重新同步。

---

## 四、MM 执行失败时

| 情况 | 结果 |
|---|---|
| 没装 MM / MM 未启用 | 需要 MM 的技能全部「技能释放失败」，资源退还；纯内联动作技能不受影响 |
| MM 技能执行返回失败或抛异常 | 「技能释放失败」，资源退还，不进冷却 |
| MM 成功但内联动作失败 | MM 效果已出，不退费，提示「技能部分效果执行失败」 |

---

## 五、目标判定条件（无 MythicLib 时）

很多 MM 技能用 `?mmoCanTarget` / `?canTarget` 判断「能不能打这个目标」，这两个条件原本由 MythicLib 提供。**没装 MythicLib 时**，QS 会自动注册同名条件，规则：

- 不能选自己、死亡实体、盔甲架；
- 非玩家生物：可以；
- 玩家：攻击类（默认 `OFFENSE_SKILL` / `OFFENSE_ACTION`）只能打**非同队**玩家，且世界开启 PVP；辅助类（`SUPPORT_SKILL` / `SUPPORT_ACTION`）只能作用于**同队**玩家（世界关闭 PVP 时可作用于任意玩家）。

```yaml
- damage{amount=20} @EntitiesInRadius{r=5} ?mmoCanTarget{interact=OFFENSE_SKILL}
- heal{amount=10} @PlayersInRadius{r=8} ?mmoCanTarget{interact=SUPPORT_SKILL}
```

队伍关系来自 QinhCoreLib 的组队桥（例如 QinhClass 的队伍）。装了 MythicLib 时用 MythicLib 自己的实现。

---

## 六、内置示例

`plugins/QinhSkills/integrations/mythic/QinhSkillsEcosystem.yml` 是内置技能对应的 MM 技能示例（`fire_wave`、`blade_slash`、`dash`、`shield` 等）。把它复制到 `plugins/MythicMobs/skills/` 再 `/mm reload` 即可让内置技能有真实表现。详见 [内置技能与示例](../05-reference/bundled-skills-examples.md)。
