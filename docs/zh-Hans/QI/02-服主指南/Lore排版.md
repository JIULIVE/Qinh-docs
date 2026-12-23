# Lore 排版与渲染

> 上一页：[品质与名称](quality-display.md)　·　下一页：[属性与数值](attributes-numbers.md)
>
> 相关：[物品定义](item-definition.md) · [宝石孔](gem-sockets.md) · [物品更新与刷新](item-updates.md) · [占位符](../05-reference/placeholders.md)

---

QI 物品的 lore 不是你一行行手写的，而是由 QI **按排版表自动拼装**：品质、附魔、类型、属性、词缀、技能说明、宝石孔、套装、描述、需求……每一段从哪来、按什么顺序、要不要出现，都由 `config/lore-layout.yml` 控制。

::: info 生态红线：QI 是 lore 渲染的唯一归口
秦淮生态里，**物品 lore 只由 QI 画**。其他模块不直接改 lore，而是通过 QI 的接口写数据，再由 QI 重新渲染：

- **QinhStrengthen（强化）**：强化加的属性经 QI 的强化桥读出，**合并进 QI 的属性行**（见 §七）；
- **QinhGems（宝石）**：`merged` 模式下宝石属性同样**合并进属性行**（见 §八）；
- **QinhForge（锻造 / 重铸）**：品质、重掷结果写进 QI 的变量 / 层数据，然后调 QI 刷新。

所以想改 lore 长什么样，改 QI 的配置就够了。
:::

---

## 一、什么时候会重新渲染

lore 在这些时候重新生成：

- 物品刚被发出（`/qi give`、掉落、商店……）；
- `/qi reload` 后自动热刷新在线玩家身上的 QI 物品；
- `/qi refresh ...` 手动刷新；
- 其他模块（强化、宝石、锻造）改完数据后调用 QI 重建；
- 开了 [自动更新](item-updates.md) 时，按其规则刷新（默认关闭）；
- 含 PAPI 占位的物品，按 `lore-placeholders` 定时刷新（见 §五）。

改完 `lore-layout.yml` 执行 `/qi reload`，在线玩家手里的物品会立即换成新排版。

---

## 二、`lore-layout.yml`：排版表

`layout` 是一个从上到下的行列表，每一项可以是：

- **`{锚点}`**：展开成对应段落的若干行；该段没内容时展开成 0 行，不留空行；
- **普通文本**：原样输出一行，支持 MiniMessage、`&` 色码、`{变量}`、`#属性#`；
- **`{blank}`**：输出一个空行。

把某个锚点从 `layout` 里删掉，那一段就彻底不显示。

```yaml
# config/lore-layout.yml（出厂排版）
layout:
  - "{tier}"
  - "{enchantments}"
  - "{item_type}"
  - "{attributes}"
  - "{mode}"
  - "{separator}"
  - "{affixes}"
  - "{gem_state}"
  - "{actions}"
  - "{sockets}"
  - "{set}"
  - "{description}"
  - "{restrictions}"
  - "{scaling}"
  - "{soulbound}"
  - "{parts}"
  - "{durability}"
```

### 可用锚点

| 锚点 | 内容 | 来源 |
|---|---|---|
| `{tier}` | 品质名 | 物品 `tier` → `types/item_tiers.yml` 的 `name` |
| `{enchantments}` | 附魔行（如「锋利 V」，按客户端语言显示） | 物品上的附魔 |
| `{item_type}` | 「物品类型：武器」 | 类型的 `display_name`，模板见 `lines.item-type` |
| `{attributes}` | 属性行（攻击力、暴击率……） | `providers.ap` + 宝石 merged + 强化合并 |
| `{mode}` | 当前模式行 + 该模式的补充 lore | 物品的 `modes` |
| `{separator}` | 分隔线 | 自动（见下） |
| `{affixes}` | 词缀 / 段产出的行 | `sections` / `affixes` |
| `{gem_state}` | 宝石状态行 | 预留段，当前版本通常为空 |
| `{actions}` | 技能 / 动作说明行 | `actions.lore` 或各触发器的 `lore` |
| `{sockets}` | 宝石孔位行（空孔 / 已镶嵌 / 破损） | `gem-sockets`、宝石插件 |
| `{set}` | 套装行（含当前激活件数） | `sets/` |
| `{description}` | 物品描述 | 物品自己的 `lore` |
| `{restrictions}` | 使用需求行（✔ / ✘） | `options.restrictions` |
| `{scaling}` | 武器补正 / 属性需求 / 双手说明 | 武器规格 |
| `{soulbound}` | 灵魂绑定归属行 | 物品实例 |
| `{parts}` | 组装武器的部件明细（部件耐久、武器等级、部件技能） | 组装武器 |
| `{durability}` | 软耐久行 | 软耐久（需开启） |
| `{blank}` | 一个空行 | — |

写了不认识的 `{xxx}` 单独占一行时，QI 会在控制台警告，并把它当普通文本（按变量）输出——所以 `{my_var}` 单独一行可以用来显示变量值。

### 分隔线 `{separator}`

分隔线只在两个条件同时满足时出现：**它上面已经输出过内容**，且**它下面还有 `separator-triggers` 里列出的段有内容**。默认触发段是 `affixes`、`gem_state`、`actions`、`sockets`。分隔线样式固定；想要别的样式，删掉 `{separator}`，自己写一行普通文本当分隔线。

### 行模板 `lines`

```yaml
lines:
  item-type: "<gray>物品类型：</gray><white>{value}</white>"   # {value} = 类型显示名
  gem-state: "<gray>▪ </gray><dark_gray>{value}</dark_gray>"
  action: "<yellow>▸ </yellow>{value}"                        # {value} = 动作说明文本
  mode: "<gray>当前模式：</gray>{value}"                       # {value} = 模式 name
  separator-triggers:                                         # 哪些段有内容时才出分隔线
    - affixes
    - gem_state
    - actions
    - sockets
```

::: warning 两条硬约束（关系到宝石不被冲掉）
1. **别删 `{sockets}`**。Legendinlay / MagicGem 的宝石就是孔位段里的那几行 lore；不渲染孔位段，玩家镶好的宝石会在下一次重建时被抹掉。QI 发现某套排版里没有 `{sockets}` 会在控制台警告。
2. **别把 `{parts}` / `{durability}` 放在 `{sockets}` 紧邻上方**（上方 3 行以内）。重建时 QI 靠 `{sockets}` 上面那几行定位旧的宝石行，而这两段是变长的，会让定位失效。放在 `{sockets}` 下方或更远处没问题。
:::

---

## 三、按类型排版与具名排版

同一份服务器里，武器和材料的 lore 往往想长得不一样。`lore-layout.yml` 支持三级排版，优先级从高到低：

1. **具名排版**：物品自己写 `lore-format: <名字>`，使用 `formats.<名字>`；
2. **按类型排版**：`per-type.<类型 id>`；
3. **全局排版**：`layout`。

```yaml
per-type:
  material:                 # 材料只显示品质、类型、描述
    - "{tier}"
    - "{item_type}"
    - "{description}"
  weapon:
    - "{tier}"
    - "{item_type}"
    - "{attributes}"
    - "{separator}"
    - "{sockets}"
    - "{blank}"
    - "<gray>—— 锻造于秦淮 ——</gray>"
    - "{description}"
    - "{restrictions}"

formats:
  showcase:
    - "{tier}"
    - "{blank}"
    - "<gray>这把刀能砍出 </gray>#attack_damage#"
    - "{blank}"
    - "{attributes}"
    - "{sockets}"
    - "{description}"
```

```yaml
# items/weapon.yml
showcase_blade:
  material: netherite_sword
  lore-format: showcase
```

- `per-type` 按**类型 id 精确匹配**，不沿父类型查找：给 `weapon` 写的排版不会作用到 `sword`、`katana`。
- `lore-format` 写了不存在的名字，QI 回退到该类型的默认排版，并在控制台警告一次。

---

## 四、三层占位：在什么时候被解析

lore 和排版的自由文本行里可以写三种占位，它们**在不同时机求值**，决定了你该用哪一个。

### 第一层：属性锚点 `#属性#`

在物品 `lore` 描述或排版的自由文本行里写 `#attack_damage#`，就把「攻击力」那一行（按它自己的渲染规则）**贴在这个位置**，而不是放进 `{attributes}` 段：

```yaml
lore:
  - "<gray>这把刀能砍出 </gray>#attack_damage#"
```

- 被锚点用掉的属性会自动从 `{attributes}` 里**剔除**，不会重复出现；
- 物品**没有**这个属性 → 整行被删掉（避免留下半句话）；
- 写了一个根本不存在的属性名 → 原样当普通文本输出。MiniMessage 的 `<#ff0000>` 颜色不受影响；
- 锚点名要和 `providers.ap` 里写的键一致（大小写不敏感）。

### 第二层：构建期变量 `{xxx}`

物品**生成 / 重建那一刻**求值，然后固化进 lore 文本：

| 写法 | 含义 |
|---|---|
| `{变量名}` | 物品自己 `variables` 里的变量（含摇号结果、`item_level` 等） |
| `{tier_name}` | 品质显示名 |
| `{tier_color}` | 品质 `item-glow.color` 的原文 |
| `{type_name}` | 类型显示名 |

数值一旦定下来就不会再变，除非物品被重建。变量名只能含字母、数字、`_`、`-`；找不到的变量原样保留 `{xxx}`。变量语法见 [变量引擎](variables.md)。

### 第三层：PAPI 占位 `%xxx%`

**故意不在构建期固化**，而是给玩家看的时候按**查看者本人**现算。适合随玩家 / 时间变化的值：自己的金币、击杀数、职业等级、剩余冷却……好处是数值变了不用重建物品；代价是不同玩家看到的不一样——**别拿它写会影响结算的数值**。需要安装 PlaceholderAPI，没装时按原文显示。

---

## 五、PAPI 动态刷新：`lore-placeholders`

```yaml
# config/display.yml
lore-placeholders:
  enabled: true        # 默认开启
  refresh-ticks: 40    # 刷新间隔（tick），范围 10~600，默认 40（2 秒）
```

开启后，QI 定时为每个在线玩家刷新**背包 36 格 + 盔甲 + 副手**里的 QI 物品，前提是：

- 物品定义的 `display_name` / `item_name` / `lore` / 动作说明里含 `%`，或者某个变量的写法依赖查看者（含 `%`、`<papi::`、`<placeholder::`、`<script::`）；
- 物品已鉴定。

lore 没变化时不会重写（不闪屏）；不含占位的物品零开销。没装 PlaceholderAPI、也没开 QinhCoreLib 的脚本引擎时，刷新任务不会启动。

::: tip 注意
- 解析后的文本会临时写进玩家背包里那件物品；交易 / 丢出后，下次重建即恢复成占位模板。这是动态 lore 的固有特性。
- 只有**物品定义里**的 `%` 会触发定时刷新。写在 `lore-layout.yml` 自由文本行里的 `%xxx%` 只在重建时解析一次。
:::

---

## 六、属性行怎么显示

`{attributes}` 段的每一行由属性键和数值生成：

- **显示名、图标、单位**来自 QinhCoreLib 的属性语言文件（`lang/` 下的 `display_name` / `prefix` / `suffix`），改名、加资源包图标去那里改，见 [属性系统](../../QCL/02-server-guide/attribute-system.md)。配置了语言文件的属性显示为「`图标` 名称: +数值`单位`」；单位含 `%` 时数值自动 ×100。
- 没配语言的属性用默认样式「名称 + 数值」；键名含 `rate` / `chance` / `penetration` 且数值在 0~1 之间时显示成百分比。
- 正数带 `+`，负数带 `-`；数值保留一位小数。

### 范围与随机的分隔符

```yaml
# config/display.yml
display:
  range-separator: " - "   # 成品上「范围伤害」的分隔符
  roll-separator: " ⎓ "    # 预览界面里「会随机摇取」的标记
```

| 写法（物品定义里） | 成品显示 | 预览显示（未鉴定 / 重铸预览） |
|---|---|---|
| `10-15`（可摇标量） | 摇出的一个数，如 `13.7` | `10 ⎓ 15` |
| `10~15`（固定范围） | `10 - 15` | `10 - 15` |
| `10-12.5 ~ 15-17.5`（可摇范围） | 两端各摇一次，如 `11.5 - 16.8` | `10 ⎓ 12.5 - 15 ⎓ 17.5` |

底层存储始终用紧凑的 `~`，这里只改**显示**符号。两个分隔符都支持任意字符串（含 MiniMessage 标签）。重铸预览「当前值 → 新范围」中间的箭头属于锻造界面，在 QinhForge 的配置里改。

> `config/display.yml` 里的 `attribute-mapping` 不是「属性的显示名」，它决定 `base_values` 与导入的属性写进 `ap` 时用的属性名，见 [属性与数值](attributes-numbers.md)。

---

## 七、强化词条合并显示：`strengthen-lore`

装了 QinhStrengthen 时，强化给 QI 物品加的属性会**合并进 QI 的属性行**，而不是另起一堆行：

- **固定值（flat）词条**：直接加进同名属性行。物品原本「攻击力: +28」，强化 +10 → 「攻击力: +38」。物品原本没有的属性会补一行。
- **百分比（relative）/ 乘算（multiply）词条**：按 `ratio-display` 显示。

```yaml
# config/display.yml
strengthen-lore:
  ratio-display: suffix        # suffix（默认）| fold
  # {value} = 百分比文本（如 +10%）/ 乘算倍率（如 1.2）
  relative-format: " <gray>(</gray><aqua>{value}</aqua><gray>)</gray>"
  multiply-format: " <gray>(</gray><light_purple>×{value}</light_purple><gray>)</gray>"
```

| 模式 | 效果 |
|---|---|
| `suffix`（默认） | 同一行加后缀：「攻击力: +45.8 (+10%) (×1.2)」 |
| `fold` | 折算进数值：(基础 + 固定) × (1 + 百分比) × 乘算，如「攻击力: +60.5」 |

- 物品原本没有该属性、只有百分比 / 乘算时，两种模式都单独显示一行，如「吸血: +5%」。
- 百分比 / 乘算在战斗中作用于**玩家的总属性**；`fold` 只是按这件物品自身数值估算展示。
- 需要支持该接口的 QinhStrengthen 版本，旧版本会自动回退到它自己的显示方式。

强化本身怎么配见 [QinhStrengthen](../../QSt/index.md)。

---

## 八、宝石属性合并：`merged` 模式

宝石同理。`config/gems.yml` 的 `gem.stats-display` 有两种：

- `socket-line`（默认）：宝石属性挂在孔位行下面单独显示；
- `merged`：宝石的固定值属性直接加进物品自己的属性行（「攻击力: +28」镶了 +40 攻击的宝石 → 「攻击力: +68」，拆下自动回落），孔位行不再重复列属性。

详见 [宝石孔](gem-sockets.md)。

---

## 九、其他段的细节

- **附魔行**：QI 用客户端翻译显示附魔名（自动跟随玩家语言）+ 罗马数字等级，并隐藏原版附魔提示。检测到 EcoEnchants、ExcellentEnchants、AdvancedEnchantments、Enchants、EnchantmentSolution、Zenchantments 这类自己画附魔 lore 的插件时，QI 自动让路：不画附魔行、也不隐藏原版附魔。想完全不显示附魔，从排版里去掉 `{enchantments}`。
- **需求行**：按**查看者**判定——满足显示绿色「✔ 需求: 等级 20」，不满足显示红色「✘」，无法判定（比如职业插件没装）显示灰色「⚠」。有 `qinhitems.bypass.restriction` 权限的人一律看到 ✔。
- **套装行**：显示查看者当前激活了几件。
- **耐久行**：软耐久物品才有，受 `config/durability.yml` 的 `soft-durability.show-lore` 控制。

> 🖼️ **[图片占位]** 一件完整武器的 lore，用色块标出 tier / attributes / affixes / sockets / description / restrictions 各段　·　建议 `assets/lore-anatomy.png`

---

## 十、一个完整的自定义排版

```yaml
# config/lore-layout.yml
layout:
  - "{tier}"
  - "{item_type}"
  - "{blank}"
  - "<gray>「 属性 」</gray>"
  - "{attributes}"
  - "{mode}"
  - "{separator}"
  - "{affixes}"
  - "{actions}"
  - "{sockets}"
  - "{set}"
  - "{blank}"
  - "{description}"
  - "{restrictions}"
  - "{scaling}"
  - "{soulbound}"
  - "{parts}"
  - "{durability}"
  - "<dark_gray>品质：{tier_name}　类型：{type_name}</dark_gray>"
```

这份排版去掉了附魔行，在属性前加了小标题，并在末尾用 token 打了一行灰字。`/qi reload` 立即生效。

---

## 下一步

- 属性数值怎么写、怎么上身 → [属性与数值](attributes-numbers.md)
- 变量和随机数值 → [变量引擎](variables.md)
- 宝石孔与 merged 模式 → [宝石孔](gem-sockets.md)
- 物品什么时候被重建 → [物品更新与刷新](item-updates.md)
