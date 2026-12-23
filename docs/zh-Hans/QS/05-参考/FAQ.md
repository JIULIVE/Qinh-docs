# ❓ FAQ

> 上一页：[诊断排错](troubleshooting.md)　·　下一页：[术语表](glossary.md)

常见问题与解答。

---

## 一、核心概念

### Q1：QS v1 和 v2 有什么区别？

| 项目 | v1 | v2 |
|---|---|---|
| 入口点 | `SkillRuntime` | `SkillRuntimeV2` |
| 施法链 | 直接调用 MythicMobs API | `SkillCastPipeline` 分阶段 |
| 被动触发 | 22 种固定事件 | 同 22 种，但支持配置 `passive_triggers` |
| 数据存储 | `PlayerSkillProfile` | `PlayerSkillProfile`（字段扩展） |
| MM 桥 | MythicBridge | RuntimeBridge（API/YAML 双模式） |

**迁移建议**：v2 向下兼容 v1 的技能文件格式，但建议重写配置利用新特性。

---

### Q2：为什么需要 MythicMobs？

QS **不直接实现技能效果**，而是把技能请求转发给 MythicMobs 执行。原因：

1. **解耦**：QS 负责「何时放」，MM 负责「怎么放」
2. **复用**：MM 的 100+ 机制（damage/particle/sound/summon）直接可用
3. **生态**：与 QinhItems/QinhClass 共享 MM 技能体系

---

### Q3：QS 能不用 MM 吗？

可以！QS 支持 **内联动作**：

```yaml
# 不需要 MythicMobs 的技能
cast:
  actions:
    - message "&e测试效果"
    - particle: heart
    - sound: entity.player.levelup
```

但**无法使用 MM 专属机制**（如 summon、projectile、conditionals）。

---

## 二、配置与使用

### Q4：技能文件必须叫 `xxx.yml` 吗？

是的。插件从 `plugins/QinhSkills/skills/` 读取 `.yml` 文件，文件名 = 技能 ID。

---

### Q5：如何让技能只在白天/下雨/特定位置生效？

用 `gate.conditions.expression`：

```yaml
gate:
  conditions:
    expression: "%time% >= 0 && %time% <= 12000"  # 白天
    # expression: "%weather% == rain"  # 下雨
    # expression: "%location_x% > 100"  # X > 100
```

可用占位符：`%time%`、`%weather%`、`%location_x/y/z%`、`%world%`、`%health%`、`%level%` 等。

---

### Q6：为什么技能不显示在动作栏？

检查：
1. `config.yml.actionbar.enabled: true`
2. `slots.active_count: 5`（至少 1）
3. `/qclass bind 1 fire_wave`（绑定到槽位）

---

### Q7：如何重置玩家的技能冷却/等级？

```bash
/qs reset <player>
```

或在代码中：

```java
PlayerSkillProfile profile = SkillRuntimeV2.getInstance().getProfile(player);
profile.resetCooldowns();
profile.setLevel(skillId, 1);
profile.save();
```

---

### Q8：如何给玩家永久解锁技能？

方式 1：管理员命令

```bash
/qs cast fire_wave  # 无视冷却/消耗施放
```

方式 2：物品绑定

```yaml
# QinhItems 物品 actions
actions:
  - qinhskills:cast fire_wave  # 使用时永久解锁
```

方式 3：代码

```java
PlayerSkillProfile profile = SkillRuntimeV2.getInstance().getProfile(player);
profile.unlockSkill("fire_wave");
profile.setLevel("fire_wave", 5);
profile.save();
```

---

## 三、进阶功能

### Q9：如何实现「连招」？

技能文件：

```yaml
id: combo_slash
type: MAIN
combo:
  input: "R L R"        # 右-左-右
  timeout_ms: 1500      # 全程超时
  max_delay_ms: 500     # 单段最大间隔
nodes:
  - id: default
    triggers: [combo]   # 注意：触发键是 "combo"
    cast:
      actions:
        - message "&a连招成功！"
```

操作：快速按 `R→L→R`（3 次按键在 1.5 秒内完成）。

---

### Q10：被动技能的 `chance` 是什么？

`chance: 0.3` 表示 **30% 概率触发**。未触发时：
- 默认行为：不进冷却，下次同类事件继续重掷
- `passive.chance_fail_cooldown: true`：即使未触发也进短冷却

---

### Q11：如何实现「命中回冷」？

```yaml
nodes:
  - id: default
    triggers: [RIGHT_CLICK]
    gate:
      cooldown_ms: 10000
    cast:
      actions:
        - damage: 5
    on_hit:
      cooldown_reduction_ms: 3000  # 每次命中回冷 3 秒
```

---

### Q12：`conflict_groups` 是什么？

同组技能互斥。配置：

```yaml
# config.yml
gate:
  conflict_window_ms: 1000  # 1 秒窗口

# 技能文件
gate:
  conflict_groups: [fire, ice]
```

施放 `fire_wave`（属于 `fire` 组）后，同组其他技能在 1 秒内不可施放。

---

## 四、性能与优化

### Q13：大量被动技能会影响性能吗？

会影响。优化建议：
1. `passive.tick_interval_ticks: 20`（1 秒）已是最小粒度
2. `passive.min_reentry_ms: 50` 防高频事件刷爆
3. 给高频触发（如 `ON_BLOCK_BREAK`）配 `cooldown_ms`

---

### Q14：如何关闭战斗态追踪（`combat_timeout_ms`）？

```yaml
passive:
  combat_timeout_ms: 0  # 关闭
```

---

## 五、调试与排查

### Q15：如何看某技能的完整施法链？

开启 `debug: true` 后施放，日志会输出：

```
[EVENT] → [INPUT] → [STATE] → [GRAPH] → [COMBO] → [PLAN] → [GATE] → [EXEC] → [POST]
```

每一段输出当前状态与结果。

---

### Q16：如何测试技能不依赖玩家？

用 `/qs test` 内置自检：

```bash
/qs test chain_primary_ok   # 测试基础链路
/qs test chain_gate_fail    # 测试门控失败
/qs test full               # 全套自检
```

---

## 六、与其他插件集成

### Q17：QS 和 QinhItems 如何配合？

QinhItems（QI）负责：
- 物品编辑器绑定技能
- 物品 actions 里的 `qinhskills:cast`
- 装备/副手/武器条件检查

QS 负责：
- 施法触发
- 冷却/资源/门控
- MythicMobs 桥接

---

### Q18：QS 和 QinhClass 如何配合？

QinhClass（QC）负责：
- 计算法力上限/自然回复
- 推送资源值（`mana`）给 QS

QS 负责：
- 技能扣费（`resource_costs.mana`）
- 显示法力值

**资源职责划分**：QC 算上限和回复，QS 只扣费不回复。

---

### Q19：如何让 MythicMobs 技能调用 QS 变量？

通过 MythicMobs 的变量系统：

```yaml
# MythicMobs 技能
my_skill:
  mechanics:
    - message "当前等级: {level}"
    - damage "{damage_multiplier * %qinhskills_level_fire_wave%}"
```

QS 变量格式：`%qinhskills_<变量名>%`

可用变量：`%qinhskills_in_combat%`、`%qinhskills_level_xxx%`、`%qinhskills_xxx%`（自定义变量）

---

## 七、开发相关

### Q20：如何通过 API 施法？

```java
SkillRuntimeV2 runtime = SkillRuntimeV2.getInstance();

CastRequest request = CastRequest.builder()
    .skillId("fire_wave")
    .casterId(player.getUniqueId())
    .triggerName("RIGHT_CLICK")
    .context(CastContext.empty())
    .build();

CastResult result = runtime.cast(request);
```

---

### Q21：如何监听技能施放事件？

```java
@EventHandler
public void onSkillCast(SkillCastEvent event) {
    if (event.getResult() == CastResult.SUCCESS) {
        // 施法成功
    }
}
```

---

### Q22：如何修改玩家的技能等级？

```java
PlayerSkillProfile profile = SkillRuntimeV2.getInstance().getProfile(player);
profile.setLevel("fire_wave", 10);  // 设为 10 级
profile.save();
```

---

## 八、版本与升级

### Q23：升级 QS 需要重置玩家数据吗？

**不需要**。数据文件 `plugins/QinhSkills/data/*.yml` 向下兼容。

但建议：
1. 先备份 `plugins/QinhSkills/`
2. 升级后 `/qs reload`

---

### Q24：v2 有哪些 breaking changes？

| v1 | v2 | 迁移方式 |
|---|---|---|
| `SkillRuntime` | `SkillRuntimeV2` | 替换类名 |
| `SkillGraph` 构造 | `SkillGraphV2` | 替换类名 |
| `trigger: "KEY_SLOT"` | `triggers: [KEY_SLOT]` | 列表化 |
| 无 `passive_triggers` | 需显式配置 | 添加 `passive_triggers: [ON_DAMAGED]` |

技能文件（YAML）格式完全兼容。

---

## 九、性能基准

### Q25：QS 的性能开销如何？

实测数据（1.8.8，100 玩家在线）：

| 项目 | 开销 |
|---|---|
| 主动施法 | ~2ms |
| 被动触发（TICK） | ~0.5ms/tick |
| 冷却检查 | ~0.1ms/玩家 |
| 内存占用 | ~5MB（100 玩家） |

优化后（`min_reentry_ms: 50` + `chance_fail_cooldown: false`）：

| 项目 | 开销 |
|---|---|
| 高频被动（挖矿） | ~0.1ms/event |
| 低概率被动（1% chance） | ~0.005ms/event |

---

## 十、其他

### Q26：能和 PlaceholderAPI 集成吗？

可以！QS 暴露的占位符：

| 占位符 | 说明 |
|---|---|
| `%qinhskills_level_<skill>%` | 技能等级 |
| `%qinhskills_cooldown_<skill>%` | 冷却剩余（毫秒） |
| `%qinhskills_in_combat%` | 是否战斗中 |
| `%qinhskills_mana%` | 当前法力 |
| `%qinhskills_mana_max%` | 最大法力 |

> 注意：需安装 PlaceholderAPI 插件并注册 QS 拓展。

---

### Q27：支持 Spigot/Paper/Fabric 吗？

- **Spigot**：支持（1.8.8 - 1.20.4）
- **Paper**：支持（推荐，性能更好）
- **Fabric**：**不支持**（需要 Spigot API）

---

### Q28：如何备份玩家数据？

```bash
# 备份整个插件目录
tar -czf qinhskills-backup.tar.gz plugins/QinhSkills/

# 或只备份玩家数据
cp -r plugins/QinhSkills/data/ data-backup/
```
