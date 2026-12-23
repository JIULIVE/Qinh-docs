# 加成 Booster（boosters.yml）

> 上一页：[副职业](professions.md)　·　下一页：[API](../04-developer/api.md)

Booster 是**限时加成**：全服双倍经验、个人经验加速、回蓝加速、临时属性祝福、限时 VIP……由管理员（或其他插件 / 商店通过控制台命令）启动，到时自动结束，**重启不丢**。

---

## 一、命令

| 命令 | 作用 |
|---|---|
| `/qbooster` 或 `/qbooster list` | 列出生效中的加成（范围 + 剩余时间）和全部可用定义 |
| `/qbooster start <id> [秒] [玩家]` | 启动。省略 `[秒]` = 用定义里的 `duration-seconds`；省略 `[玩家]` = 全服 |
| `/qbooster stop <id> [玩家]` | 停止。省略 `[玩家]` = 停止全服版本 |

- 别名 `/qboost`，权限 `qinhclass.admin`（默认 OP）。
- 给单个玩家时必须先写秒数：`/qbooster start xp_personal 3600 Steve`。
- 目标玩家必须在线才能启动；启动后对他持续生效，离线期间照样计时。
- 同一个 Booster 对同一目标重复启动 = 刷新（以新时长为准）。

---

## 二、定义字段

```yaml
boosters:
  xp_2x:
    display-name: "双倍经验"
    duration-seconds: 172800          # 默认持续秒数（0 = 永久，直到手动 stop）
    exp-multiplier: 2.0
    on-start:
      broadcast: "<gold>★ 全服活动：<yellow>{booster}</yellow> 开启，经验翻倍！</gold>"
```

| 字段 | 默认 | 说明 |
|---|---|---|
| `display-name` | id | 显示名，占位符 `{booster}` |
| `duration-seconds` | `0` | 默认时长；0 = 永久 |
| `exp-multiplier` | `1.0` | 经验倍率 |
| `exp-professions` / `exp-profession` | 空 | 可选：只对这些副职业的经验生效（列表 / 单个）。写了之后**职业经验不再加成** |
| `resource-regen-multiplier` | `1.0` | 资源回复倍率 |
| `resource-pools` | 空（全部） | 限定回复倍率作用的资源池，如 `[mana]` |
| `stats` | 空 | 临时属性 `键: 数值`，经 QCL 分源叠加（来源 `qinhclass_booster:<id>:<目标>`），结束自动撤销 |
| `on-start` | — | 开始时触发，见下表 |
| `on-expire` | — | 结束（到期或手动 stop）时触发 |

`on-start` / `on-expire` 子字段：

| 子字段 | 说明 | 离线玩家 |
|---|---|---|
| `commands` | 控制台命令，`{player}` `{booster}` 占位 | **有效**（个人 Booster 按玩家名执行） |
| `items` | 物品 `"引用*数量"`（仅 `on-start`） | 仅在线 |
| `message` | 私聊，单条或列表 | 仅在线 |
| `broadcast` | 全服广播（仅 `on-start`），支持 MiniMessage | — |

> 全服 Booster 的 `commands` 只对**启动 / 结束那一刻在线的玩家**各执行一次。

---

## 三、叠加规则

- 多个 Booster 同时生效时：**经验倍率相乘、资源倍率相乘、属性各自分源叠加、命令各跑各的**。
- 全服 Booster 与个人 Booster 也叠加。例：全服 `xp_2x`（×2）+ 个人 `xp_personal`（×1.5）= ×3。
- Booster 经验倍率作用于该玩家**自己获得**的经验（职业 + 副职业）；组队分享给队友的那部分，按**队友自己**的 Booster 倍率计算。
- 推荐"**一个 Booster 只做一件事**"：需要"经验 + 属性"时开两个，比塞进一个更灵活、好单独开关。

---

## 四、持久化与重启

- 生效中的 Booster 存在 `plugins/QinhClass/boosters_active.yml`，重启后自动恢复（含剩余时长）。
- 停服期间到期的 Booster，下次启动时会补执行它的 `on-expire` 命令（例如收回 VIP 权限组）。
- 玩家上线时自动补上生效中的属性加成。

---

## 五、默认示例

| id | 作用 |
|---|---|
| `xp_2x` | 全服双倍经验 48 小时，开始时广播 |
| `xp_personal` | 个人经验 ×1.5，1 小时 |
| `mana_regen_2x` | 法力回复 ×2，30 分钟，仅 `mana` 池 |
| `might` | 物理增伤 +0.15、防御 +20，10 分钟 |
| `vip_7d` | 7 天 VIP：开始时 `lp user {player} parent add vip`，到期 `parent remove vip`（离线也会执行） |

`vip_7d` 的备选方案：删掉 `on-expire`，把开始命令改成 LuckPerms 自带限时 `lp user {player} parent addtemp vip 7d accumulate`，让 LP 自己到期。

---

## 六、和其他插件联动

- 商店 / 签到 / 投票插件：执行控制台命令 `qbooster start xp_personal 3600 {player}` 即可发个人加成。
- 升级奖励：`rewards.yml` 的 `commands` 里也可以启动 Booster。
