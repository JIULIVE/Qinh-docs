# 显示与 lore

> 上一页：[动作与日志](actions-logging.md)　·　下一页：[宝石与铁砧保护](gems-anvil-protection.md)

强化后装备「看起来」怎么变：名字后缀 `+N`、lore 数值、行尾增量、汇总行、经验行。核心原则：**QSt 只写数据；QI 物品的 lore 由 QinhItems 统一渲染**。

---

## 一、`display` 配置

```yaml
display:
  enabled: true                                  # 显示总开关（关掉只保留数据）
  name-suffix: " <gray>+<yellow>{level}"         # 名字后缀，{level} = 强化等级
  show-delta: false                              # lore 末尾追加一行「强化加成」汇总
  delta-line-prefix: "<dark_gray>强化加成: "
  stat-changes: false                            # 在各属性行末尾标出强化贡献
  stat-change-suffix: " <dark_gray>(<green>{delta}</green>)"
  stat-changes-chat: true                        # 强化成功后聊天栏列出本次涨了什么
```

| 键 | 默认 | 效果 |
|---|---|---|
| `name-suffix` | ` +N` | 名字后面加强化等级；+0 时去掉。**只对有自定义名字的物品生效**（原版无名物品不加） |
| `show-delta` | 关 | lore 末尾一整行：`强化加成: 攻击力 +10, 暴击率 +5%, 生命 ×1.2`。每次重写，不堆叠 |
| `stat-changes` | 关 | 每条属性行末尾贴增量：`攻击力: 14 (+4)`。行末带隐藏标记，每次先剥旧后缀再重贴，不会叠成 `(+4)(+8)`；关掉后下次强化自动清除 |
| `stat-change-suffix` | | `{delta}` 自带 `+` / `-` 号，**别再自己写 `+`**，否则出现 `(++4)` |
| `stat-changes-chat` | 开 | 聊天栏列出「旧值 → 新值」，百分比词条显示 `15%→20%`；仅原生引擎 |

### 数字格式

- 行尾增量与汇总行保留**一位小数**，末尾的 0 去掉：`+4`、`+2.5`；
- 名字带 `rate` / `chance` / `penetration` 的词条（暴击率、穿透等）且数值 ≤ 1 时按百分比显示：`+5%`；
- 汇总行里 `percent` 词条显示 `+20%`，`multiply` 词条显示 `×1.4`。

> 一件装备带多套强化数据时，**汇总全部配方一次渲染**：名字后缀取最高星级，同名属性相加。

---

## 二、QI 物品：交给 QI 合并显示

装了 QinhItems 且版本支持时（QI 提供「合并强化词条」能力），QI 物品的属性 lore **完全由 QI 渲染**：

- QI 把「物品基础值 + 宝石 + 强化」合并成同一行显示；物品原本没有的属性（如强化随机授予的「生命」）会**新增一行**；
- `flat` 词条直接加进数值；`percent` / `multiply` 词条按 QI 配置显示；
- QSt 只在 QI 渲染结果上追加：名字 `+N`、经验行（若开启）、可选的行尾增量 / 汇总行。

QI 的配置在 `plugins/QinhItems/config/display.yml`：

```yaml
strengthen-lore:
  ratio-display: suffix      # suffix（默认）| fold
  relative-format: " <gray>(</gray><aqua>{value}</aqua><gray>)</gray>"
  multiply-format: " <gray>(</gray><light_purple>×{value}</light_purple><gray>)</gray>"
```

| `ratio-display` | 显示 |
|---|---|
| `suffix` | 同一行加后缀：`攻击力: +45.8 (+10%) (×1.2)` |
| `fold` | 折算进数值：`(基础 + 固定) × (1 + 百分比) × 乘算`，如 `攻击力: +60.5` |

物品原本没有该属性、只有百分比 / 乘算时，两种模式都单独显示一行，如 `吸血: +5%`。`fold` 只是按这件物品自身数值估算展示，战斗中百分比 / 乘算作用于玩家的总属性。详见 [QinhItems 文档](../../QI/index.md)。

> QI 的**组装成品**不能直接强化（强化部件后再组装），所以不存在重复计算。

---

## 三、非 QI 物品：就地改写数字

原版、MI、NI、CE 等物品，QSt **就地改写 lore 里已有属性行的数字**：严格保持原格式和颜色，只改数值，不新增行。

- 匹配规则：配方词条的 `display` 必须和物品 lore 里的属性名**一致**才能找到那一行；
- 区间写法（`10 - 15`）会整体平移；带 `+` 的保留 `+`；原来有小数的保留小数；
- 第一次改写前记下原始数值作为基线，之后都基于基线计算，不会越改越偏；某条词条被清空后自动恢复原值；
- 物品原本没有对应 lore 行 → 数值依然生效，只是 lore 看不出来，这时可开 `show-delta`。

---

## 四、经验行

经验强化配方默认**不把经验写到物品上**（只在强化界面预览里显示），想写请开 `strengthen-xp.display.on-item: true`。详见 [经验强化](experience-mode.md)。

---

## 五、常见问题

- **名字没有 `+N`**：物品没有自定义名字（原版无名物品），或 `display.enabled: false`。
- **lore 数字没变**：非 QI 物品的词条 `display` 与 lore 行属性名对不上；或该 token 是 `percent` / `multiply`（只有 `flat` 改数字）。
- **QI 物品上强化新增的属性不显示**：QI 版本过旧、不支持合并强化词条，QSt 自动回退到「只改已有数字」的模式，没有对应行的词条就看不到。升级 QI 即可。
