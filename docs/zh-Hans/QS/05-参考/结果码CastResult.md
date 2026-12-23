# 🔢 结果码 CastResult

> 上一页：[配置文件](config-file.md)　·　下一页：[消息文案速查](messages.md)

QS 所有施法结果的枚举，由 `SkillRuntimeV2.cast()` 返回。

---

## 一、结果码列表

| 枚举 | 数值 | 说明 |
|---|---|---|---|
| `SUCCESS` | 0 | 施放成功 |
| `SKILL_NOT_FOUND` | 1 | 技能不存在（ID 错/未注册/别名无效） |
| `GATE_BLOCKED` | 2 | 门控失败（冷却/消耗/前置条件/权限） |
| `INSUFFICIENT_RESOURCE` | 3 | 资源不足（法力/体力不够） |
| `ON_COOLDOWN` | 4 | 技能正在冷却 |
| `MISSING_REQUIREMENT` | 5 | 缺少前置（装备/副手/特定工具） |
| `STATE_BLOCKED` | 6 | 状态不符（如连招窗口中按了只允许 IDLE 的键） |
| `GROUP_CONFLICT` | 7 | 冲突组冲突（同组技能互斥窗口内） |
| `SCRIPT_BLOCKED` | 8 | 脚本拦截（`cast_skill` 套娃/重入过深） |
| `PLAYER_ONLY` | 9 | 仅限玩家（如 NPC 施放需要 MM 支持） |
| `MISSING_TARGET` | 10 | 缺少目标（LOOK/NEAREST 模式无有效目标） |
| `UNLOCKED_ONLY` | 11 | 未解锁（技能未习得） |
| `UNSPECIFIED` | -1 | 未指定/未知错误 |

---

## 二、门控失败细分

`GATE_BLOCKED` 是组合码，具体原因由 `castContext.lastGateResult` 决定：

| 原因 | 说明 |
|---|---|
| `COOLDOWN` | 技能正在冷却 |
| `RESOURCE` | 资源不足 |
| `REQUIREMENT` | 缺少前置条件 |
| `REQUIREMENT_ITEM` | 装备/工具不符 |
| `REQUIREMENT_LOCATION` | 位置不符（如必须在水中） |
| `REQUIREMENT_STATE` | 状态不符（如必须空手） |
| `REQUIREMENT_PERMISSION` | 缺少权限节点 |
| `REQUIREMENT_SKILL_LEVEL` | 技能等级不足 |
| `REQUIREMENT_CONDITION` | 条件表达式为假 |

---

## 三、使用示例

### Java

```java
CastResult result = runtime.cast(castRequest);
if (result == CastResult.SUCCESS) {
    // 施法成功
} else if (result == CastResult.ON_COOLDOWN) {
    player.sendMessage("技能正在冷却");
} else if (result == CastResult.INSUFFICIENT_RESOURCE) {
    player.sendMessage("法力不足");
}
```

### Lua（MythicMobs）

```lua
-- 通过 API 调用
local success, result = pcall(function()
    return QinhSkills.castSkill(player, skillId, triggerName, context)
end)

if not success then
    print("Cast failed: " .. tostring(result))
end
```

---

## 四、与玩家消息的映射

| 结果码 | 消息占位符 | 默认文案 |
|---|---|---|
| `ON_COOLDOWN` | `%error_on_cooldown%` | `"技能冷却中"` |
| `INSUFFICIENT_RESOURCE` | `%error_insufficient_resource%` | `"资源不足"` |
| `MISSING_REQUIREMENT` | `%error_missing_requirement%` | `"条件不满足"` |
| `SKILL_NOT_FOUND` | `%error_skill_not_found%` | `"技能不存在"` |
| `STATE_BLOCKED` | `%error_state_blocked%` | `"状态不符"` |
| `GROUP_CONFLICT` | `%error_group_conflict%` | `"技能冲突"` |
| `UNLOCKED_ONLY` | `%error_unlocked_only%` | `"尚未习得此技能"` |

> 提示：消息文案可通过 `messages.yml` 自定义（见 [消息文案速查](messages.md)）。

---

## 五、日志输出

开启 `debug: true` 后，每次施法在 `[GATE]` 阶段输出：

```
[QinhSkills][GATE] fail skill=fire_wave reason=COOLDOWN remaining=1234ms
[QinhSkills][GATE] fail skill=fire_wave reason=INSUFFICIENT_RESOURCE need=20 have=10
[QinhSkills][GATE] fail skill=fire_wave reason=REQUIREMENT_ITEM need=DIAMOND_SWORD actual=IRON_SWORD
```

---

## 六、自定义结果处理

可通过 `SkillCastPipeline` 的 `afterCast` 回调自定义：

```java
pipeline.registerAfterCast((player, request, result, context) -> {
    if (result == CastResult.ON_COOLDOWN) {
        // 自定义冷却提示逻辑
    }
});
```
