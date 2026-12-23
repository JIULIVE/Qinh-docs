# 职业 GUI（gui/*.yml）

> 上一页：[升级特效](level-up-effects.md)　·　下一页：[组队与经验分享](../03-party-progression/party-exp-sharing.md)

QC 的界面全部是 yml，跑在 QinhCoreLib 的自定义 GUI 框架上：槽位、材质、名称、lore、按钮动作都能改。通用语法（`items` 槽位写法、`click-actions`、`pagination`）见 [QCL 自定义 GUI](../../QCL/02-server-guide/custom-gui.md) 与 [GUI 动作与条件速查](../../QCL/02-server-guide/gui-actions-conditions.md)。本页只讲 QC 特有的部分。

---

## 一、文件与入口

| 文件 | 顶层菜单 id | 打开命令 | 用途 |
|---|---|---|---|
| `gui/menu.yml` | `menu` | `/qclass menu` | 主菜单，集中所有入口 |
| `gui/class_select.yml` | `class_select` | `/qclass gui`、`/qclass select`（不带参数） | 职业选择 / 转职 |
| `gui/skills.yml` | `skills` | `/qclass skills` | 职业技能面板、技能加点 |
| `gui/attributes.yml` | `attributes` | `/qclass attributes` | 属性点分配 |
| `gui/spec.yml` | `spec` | `/qclass spec` | 专精选择 |
| `gui/professions.yml` | `professions` | `/qclass professions` | 副职业展示 |
| `gui/skilltree.yml` | — | `/qclass tree` | 技能树（独立布局格式，见 [技能树](skill-trees.md#layout)） |

- 每个文件的**顶层键 = 菜单 id**，QC 按 id 打开。改了顶层键名，对应命令就找不到菜单了（提示"菜单 'xxx' 未配置"）。
- `gui/` 目录下的其他 yml 也会被读取，顶层键可作为 `open:<id>` 的目标。
- 缺失的默认文件会在重载时自动补回。改完 `/qclass reload`。

> 🖼️ **[图片占位]** 主菜单 GUI（职业 / 技能 / 属性点 / 专精 / 副职业 / 组队 六个入口）　·　建议 `assets/gui-main-menu.png`

---

## 二、菜单级占位符

在任意 QC 菜单的标题、名称、lore 里可用：

| 占位符 | 内容 |
|---|---|
| `{qc_class}` / `{qc_class_id}` | 当前职业显示名 / id（无职业显示"无"） |
| `{qc_level}` / `{qc_max_level}` | 当前等级 / 满级 |
| `{qc_exp}` / `{qc_exp_next}` | 本级经验 / 升级所需（满级显示 MAX） |
| `{qc_points}` | 可分配属性点 |
| `{qc_skill_points}` | 技能点 |
| `{qc_spec}` | 专精显示名（未选显示"未选择"） |
| `{qc_mana}` / `{qc_mana_max}` | 法力当前 / 上限 |
| `{qc_stamina}` / `{qc_stamina_max}` | 耐力当前 / 上限 |

PlaceholderAPI 的 `%...%` 占位符也照常可用（由 QCL GUI 框架处理）。

---

## 三、列表数据源

需要"一项一个图标"的地方用 `pagination.source-type` 指定 QC 提供的数据源，`item-template` 里用 `{字段}` 引用：

| `source-type` | 列出什么 | 模板字段 | 点击行为 |
|---|---|---|---|
| `qc_classes` | 全部职业，按阶位 → id 排序 | `{name}` `{id}` `{tier}` `{max_level}` `{status}` | 选择 / 转职该职业 |
| `qc_skills` | 当前职业的技能（QS 中标为隐藏的不显示），按解锁等级排序 | `{id}` `{status}` `{params}` `{tags}` `{requires}` `{conflicts}` | 左键升级 / 右键降级（仅加点模式技能） |
| `qc_specs` | 当前职业的专精 | `{name}` `{id}` `{status}` `{bonus}` | 选择该专精 |
| `qc_professions` | 全部副职业 | `{name}` `{id}` `{level}` `{max_level}` `{exp}` `{exp_next}` | 无（刷新） |
| `qc_attributes` | 全部主属性 | `{name}` `{id}` `{invested}` `{cap}` `{bonus}` | 左键 +1、右键 −1；Shift ×5 |

- 图标材质由 QC 决定：职业用职业 `icon`（锁定时灰色染料），技能已解锁为附魔书 / 未解锁为书，专精用专精 `icon`（未解锁时灰色染料），副职业和主属性用各自 `icon`。模板里的 `material` 仅作兜底。
- `{status}` 是 QC 生成的带颜色的状态文字，例如 `✔ 当前职业`、`🔒 前置条件未达成：…`、`▶ 点击选择`。
- 职业选择有 0.4 秒点击防抖，防止连点重复转职。

---

## 四、按钮可用的 QC 动作

除了 QCL 通用动作（`player_command`、`close`、`refresh` 等），QC 菜单还认识以下动作字符串（通常由数据源自动生成，也可以手写在按钮上）：

| 动作 | 作用 |
|---|---|
| `open:<菜单id>` | 打开另一个 QC 菜单 |
| `cmd:<命令>` | 让玩家执行命令（不带 `/`） |
| `select:<职业id>` | 选择 / 转职 |
| `spec:<专精id>` | 选择专精 |
| `alloc:<主属性id>` / `dealloc:<主属性id>` | 加点 / 退点（Shift ×5；退点受 `allow-free-deallocate` 控制） |
| `respec` | 属性洗点（收 `attribute-cost-items`） |
| `learn:<技能id>` / `unlearn:<技能id>` | 技能升一级 / 降一级（降级受 `allow-free-skill-refund` 控制） |
| `skillrespec` | 技能加点重置 |

默认菜单里的导航按钮用的是 QCL 通用的 `player_command`，例如：

```yaml
"11":
  material: ENCHANTED_BOOK
  name: "&b技能"
  click-actions:
    player_command: { type: player_command, value: "qclass skills", click-types: [LEFT] }
```

---

## 五、常见改法

- **去掉主菜单的"专精"按钮**（专精完全由技能树决定时）：删掉 `menu.yml` 的 `"13"` 项，把那格改回玻璃板。
- **加一个"技能树"按钮**：在 `menu.yml` 加一项，`value: "qclass tree"`。
- **转职导师 NPC**：用 Citizens 等插件给 NPC 绑定玩家命令 `qclass gui`。
- **职业选择界面显示更多职业**：调大 `rows` 并扩充 `item-slots`，或依靠 `previous-page-slot` / `next-page-slot` 翻页。
