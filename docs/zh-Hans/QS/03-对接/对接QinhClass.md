# 对接 QinhClass

> 上一页：[对接 QinhCoreLib](qinhcorelib-integration.md)　·　下一页：[对接其他物品插件](other-item-plugins.md)

QinhClass（QC）是职业 / 等级插件。装上它之后，玩家的技能**获取、升级、装配、法力**都可以交给职业系统管理，QS 只负责施放。QC 通过 QS 的公开 API 对接，QS 不需要任何额外配置。

> QC 侧的配置（职业技能表、技能树、技能槽、资源池）见 [QinhClass 文档](../../QC/index.md)。本页讲 QS 这一侧会看到什么。

---

## 一、谁负责什么

| 事情 | QC 负责 | QS 负责 |
|---|---|---|
| 技能从哪来 | 按职业、等级、技能点、技能树决定 | 只认档案里的「已解锁」 |
| 技能等级 | 加点、技能树加成后写入 QS | 按等级取 `levels.<N>` 的冷却、消耗、参数 |
| 技能槽 | `/qclass bind` 绑定、锁定槽、分型槽、同标签上限 | 按槽位号施放（按键槽 / 滚轮） |
| 法力 / 耐力 | 算上限与每秒回复，推送给 QS | 施法时扣除；不做回复 |
| 前置 / 互斥 / 标签 | 读取 QS 技能的 `requires`、`conflicts`、`tags` 并执行限制 | 只存储、不执行 |
| 冷却 | 管理员 `/qclass nocooldown` 一键清除 | 计时与判定 |

---

## 二、QC 会对 QS 档案做的操作

| 时机 | 操作 |
|---|---|
| 玩家达到职业技能的解锁等级 / 学习技能 | 解锁技能（`unlock`），写入技能等级（`setLevel`） |
| 换职业、洗点、等级不足 | 锁定（`lock`）原职业管理的技能，清空对应技能槽 |
| `/qclass bind` / `unbind`、锁定槽 | 写入 / 清空技能槽（`setSlot`） |
| 登录、等级变化、属性变化、定时回复 | 推送资源当前值与上限（`setResource` / `setResourceMax`） |
| `/qclass nocooldown` | 清空全部冷却与充能（`clearCooldowns`） |
| 绑定技能槽时 | 读取技能是主动还是被动（`isPassive`），检查是否符合分型槽的要求 |

所以装了 QC 之后：

- **别再用 `/qs unlock` / `/qs lock` 手动管理职业技能**，QC 下次刷新时会按职业规则改回去；
- 职业以外的技能（任务奖励、武器技能等）依然可以用 QS 的命令或 [武器技能自动解锁](../02-server-guide/weapon-skill-auto-unlock.md) 管理。

---

## 三、技能树元数据

QS 技能文件里的这几项**专门给 QC 读**：

```yaml
tags: [melee, burst]            # QC 的「同标签最多装备 N 个」
requires:                       # 前置：需要 demo_slash 达到 3 级
  demo_slash: 3
conflicts: [shield]             # 互斥：不能和 shield 同时装备
hidden: false                   # 是否在技能列表界面隐藏（由前端决定如何使用）
```

QS 不执行这些限制。字段写法见 [技能定义全字段](../02-server-guide/skill-definition-fields.md)。

---

## 四、资源

QC 把职业资源池（`mana`、`stamina` 等）的**上限**和**当前值**推送进 QS 档案，QS 施法时从中扣除。因此：

- 技能消耗里的资源名（`resource.mana`）要和 QC 资源池的名字一致；
- 动作栏和 `%qinhskills_mana_max%` 显示的上限来自 QC 推送；
- 回复速度、战斗中是否回复都在 QC 的资源池里配置。

没装 QC 时 QS 不会回复资源，见 [消耗 / 条件 / 变量](../02-server-guide/cost-conditions-variables.md)。

---

## 五、技能槽与按键

QC 绑定的槽位号就是 QS 按键槽的数字键：`/qclass bind 1 fire_wave` 后，潜行 + 数字键 1 放出 `fire_wave`。详见 [按键槽与滚轮施法](../02-server-guide/key-slots-scroll-wheel.md)。

---

## 六、与 MMOCore 的旧说明

插件目录里的 `integrations/QinhClass_MMOCore.md` 是早期写的 QC / MMOCore 对比说明，其中「QC 不管理资源」等内容已经过时，请以本页和 QC 文档为准。
