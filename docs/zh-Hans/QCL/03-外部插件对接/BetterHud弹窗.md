> 上一页：[经济插件](economy-plugins.md)　·　下一页：[API 概览与接入](../04-developer/api-overview.md)

# 💬 BetterHud 弹窗（1.4.0）

装了 [BetterHud](https://github.com/toxicity188/BetterHud) 之后，QCL 会在战斗与属性变化时自动发出 BetterHud 的 **custom popup 事件**，你只要在 BetterHud 里写好 popup 和 layout，就能做出「暴击大字」「闪避提示」「属性 +5 上浮」之类的 HUD 效果。

- **零配置开启**：BetterHud 已启用时自动接上；没装或版本不兼容时自动跳过，不影响启动。QCL 用反射调用，不需要编译依赖。
- 走的是 BetterHud 内置的 `custom` 触发器：`triggers: { class: custom, name: <触发器名> }`。
- 只有属性模块开启（`attribute.enabled: true`）时才会发事件。
- `config.yml` 的 `debug.enabled: true` 时，每发一次控制台会打一行 `[QinhCoreLib] popup <name> -> <玩家> {变量}`，方便核对。

---

## 🎯 触发器一览

| 触发器 name | 什么时候发 | 发给谁 |
|---|---|---|
| `qinh_damage` | QCL 战斗管线结算完一次攻击，且最终伤害 > 0 | 攻击者（玩家） |
| `qinh_crit` | 同上且本次暴击（在 `qinh_damage` 之外额外再发一次） | 攻击者（玩家） |
| `qinh_damage_taken` | 同上 | 受击者（玩家） |
| `qinh_dodge` / `qinh_block` / `qinh_reduce` | `mitigations.yml` 里对应类型的条目触发（且没被其它插件取消） | 受击者（玩家） |
| `qinh_onhit` | `on-hit-effects.yml` 里的命中特效触发（且没被取消） | 攻击者（玩家） |
| `qinh_attribute_change` | 玩家某个属性的合计值变了（每变一个属性发一次） | 该玩家 |
| `qinh_attribute_up` / `qinh_attribute_down` | 同上，按涨 / 跌方向额外再发一次 | 该玩家 |

> 属性变化每 0.5 秒扫描一次；玩家进服后的前 2 秒只记录初始值、不发事件，避免登录时刷一大串。

---

## 🧾 可用变量

在 BetterHud 的 layout 文本里写 `[custom_variable:变量名]` 读取。

**伤害类**（`qinh_damage` / `qinh_crit` / `qinh_damage_taken`）

| 变量 | 含义 |
|---|---|
| `damage` | 本次最终伤害 |
| `damage_type` | 主伤害类型（`physical` / `magic` / `skill` / `true`） |
| `physical` / `magic` / `skill` / `true` | 各类型分量 |
| `element` | 占比最大的元素 id |
| `elements` | 本次涉及的全部元素，逗号分隔 |
| `element_damage` | 元素分量合计 |
| `crit` / `pvp` / `projectile` | `true` / `false` |
| `attacker` / `victim` / `victim_type` | 攻击者名、受击者名、受击者实体类型 |
| `tags` | 本次命中的标签（如 `melee`、`projectile`、`sweep`），逗号分隔 |
| `player` | 收到事件的玩家名 |

**减伤类**（`qinh_dodge` / `qinh_block` / `qinh_reduce`）

| 变量 | 含义 |
|---|---|
| `id` | `mitigations.yml` 里的条目名 |
| `kind` | `dodge` / `block` / `reduce` |
| `physical` / `bypass` | 触发时的物理部分 / 真实与元素部分（结算前） |
| `damage` | 两者之和 |
| `victim` / `player` | 受击玩家名 |

**命中特效**（`qinh_onhit`）：`effect`（规则名）、`damage`、`attacker`、`victim`、`victim_type`、`player`。

**属性变化**（`qinh_attribute_*`）：`key`、`name` / `display`（显示名）、`old`、`new` / `value`、`delta`（带 `+` 号）、`delta_value`、`delta_abs`、`direction`（`up` / `down`）、`player`。

---

## 🧪 配置样例

`plugins/BetterHud/popups/qinh.yml`：

```yaml
qinh_damage_popup:
  move:
    duration: 20
    pixel:
      x-equation: 0
      y-equation: -40t
  push: true
  triggers:
    1:
      class: custom
      name: qinh_damage
  layouts:
    1:
      name: qinh_damage_layout
      gui: { x: 0, y: 0 }
      pixel: { x: 128, y: 64 }
  duration: 40
```

`plugins/BetterHud/layouts/qinh.yml`：

```yaml
qinh_damage_layout:
  texts:
    1:
      name: your_font
      pattern: "DMG [custom_variable:damage] CRIT [custom_variable:crit]"
      x: 0
      y: 0
      scale: 1.0
      align: center
```

把 `name: qinh_damage` 换成上表任意触发器名，就能做闪避提示、属性变化上浮等效果。

::: warning 手动预览会报错
用 BetterHud 的 `/hud popup show` 手动展示这类 popup 时，`custom_variable` 会抛 `Unsupported update found: PopupUpdateEvent`——手动命令没有事件源，这是 BetterHud 自身的限制。由 QCL 的 custom 事件触发时一切正常。
:::

---

## ❓ 排查

- **完全没反应**：确认 BetterHud 已启用、QCL 属性模块开启；开 `debug.enabled` 看控制台有没有 `popup ...` 行。
- **控制台出现「BetterHud popup 发送失败，已停用」**：BetterHud 的事件类与当前版本不兼容，QCL 本次运行内会停发（`/qcl reload` 不会重新启用，需要重启服务器）。
- **闪避 / 格挡没有事件**：这三个触发器只对应 `mitigations.yml` 里的结构化条目，见 [减伤与命中特效](../02-server-guide/mitigations-on-hit-effects.md)。
