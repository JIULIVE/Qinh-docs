# 站点绑定与 NPC

> 上一页：[工坊总菜单](workshop-hub.md)　·　下一页：[多方块锻炉](multiblock-furnaces.md)

界面路线的入口有三种：**命令**、**绑定方块**、**NPC**。其中 NPC **不由 QF 制作**——QF 只提供一条可以给任何人打开界面的命令，NPC 本身交给 Citizens、Typewriter 等专业插件。

---

## 一、`/qf open`：万能入口

```text
/qf open [目标] [玩家]
```

| 目标 | 打开 |
|---|---|
| 不填 / `forge` / `锻造` / `锻造台` | 默认锻造站（`config.yml` → `default-station`） |
| `<站点id>` | 指定锻造站（任何 type） |
| `workshop` / `工坊` | 秦淮工坊总菜单 |
| `strengthen` / `强化` / `强化台` | QSt 强化大厅（需装 QSt） |
| `identify` / `鉴定` / `鉴定台` | 鉴定台 |
| `reforge` / `重铸` / `重铸台` | 重铸台 |
| `repair` / `修复` / `修复台` | 修复台 |
| `disassemble` / `拆解` / `拆解台` / `分解` / `分解台` | 拆解台 |
| `assembly` / `assemble` / `组装` / `组装台` | 组装工作站（需 `qinhforge.assemble`） |
| `reskin` / `换皮` / `换皮台` | 换皮工作台 |

- `identify` / `reforge` / `repair` / `disassemble`：如果存在该类型、且有配方的站点，打开 **id 排序第一** 的那座（有多座时会提示玩家「选了哪座、还有哪些」）；一座都没有时打开使用全局配置的通用工作台。想精确打开某一座，直接写站点 id。
- **带 `[玩家]`**：给指定在线玩家打开，需要 `qinhforge.admin`。**控制台可以执行**——这就是给 NPC 绑定用的。
- 不带玩家时只能由玩家自己执行，需要 `qinhforge.use`。

---

## 二、绑定方块

```text
/qf bind <站点id | workshop | assembly | reskin>     看着方块执行（6 格内）
/qf unbind                                           看着方块执行，自动识别是哪种绑定
```

- 绑定后，玩家**右键**该方块即打开对应界面；**潜行右键不打开**，方便管理员拆方块或放东西。
- 一个方块只能绑一种：重新绑定会自动解除旧的。
- 需要 `qinhforge.admin`。数据存在 `blocks.yml`、`assembly-blocks.yml`、`reskin-blocks.yml`。
- 玩家需要 `qinhforge.use`（组装台需要 `qinhforge.assemble`）。

> 🖼️ **[图片占位]** 主城铁匠铺：锻造台方块、砂轮、制图台分别绑成锻造站 / 修复台 / 工坊　·　建议 `assets/bind-blocks.png`

---

## 三、NPC（Citizens / Typewriter）

QF **不自造 NPC**，你用熟悉的 NPC 插件做好铁匠，然后给它绑命令。

### Citizens

```text
# 以玩家身份执行（玩家需要 qinhforge.use）
/npc command add qf open workshop -p

# 以控制台身份执行，<p> 由 Citizens 替换成点击者
/npc command add qf open workshop <p>
```

把 `workshop` 换成任何目标即可，例如：

| NPC | 命令 |
|---|---|
| 铁匠（总菜单） | `qf open workshop <p>` |
| 锻造师 | `qf open default_forge <p>` |
| 修理匠 | `qf open repair <p>` |
| 鉴定师 | `qf open identify <p>` |
| 强化师（QSt） | `qf open strengthen <p>` |

> 具体的 Citizens 命令参数（`-p`、`<p>`、左右键区分等）以 Citizens 官方文档为准。

### Typewriter / 其它 NPC 插件

只要它能「以控制台身份执行一条命令，并把玩家名填进去」，就写：

```text
qf open <目标> <玩家名占位符>
```

---

## 四、QI 物品动作

QI 物品可以挂动作打开 QF 界面（需装 QI）：

| 动作 | 参数 | 作用 |
|---|---|---|
| `forge:open` | 站点 id；或 `workshop`；留空 = 默认站 | 打开锻造站 / 工坊 |
| `forge:assemble` | — | 打开组装工作站 |

适合做「随身锻造手册」「工坊传送石」之类的道具。
