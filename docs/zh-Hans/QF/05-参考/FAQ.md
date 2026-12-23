# FAQ 常见问题

> 上一页：[诊断与排错](troubleshooting.md)　·　下一页：[术语表](glossary.md)

---

## 定位与路线

**Q：QF 和 QinhStrengthen 有什么区别？**
A：QF 管「**用材料造东西**」和「**对装备动手**」（重铸、修复、鉴定、拆解、组装、换皮）；QSt 管「**+几**」（强化星级与成功率）。典型闭环：QF 锻出胚子 → QSt 强化 → QG 镶宝石。QF 重铸时会保住 QSt 的星级。见 [概览](../01-getting-started/overview.md)。

**Q：界面锻造和沉浸锻造只能选一个吗？**
A：不用选，两条路线并存、互不嵌套，读同一套配方。主城给铁匠 NPC，生存区让玩家自己搭炉。见 [两条路线概览](../03-workshop-immersive/two-routes-overview.md)。

**Q：QF 能不能自己做铁匠 NPC？**
A：不能，也不打算做。用 Citizens / Typewriter 做 NPC，给它绑 `qf open workshop <p>` 之类的命令。见 [站点绑定与 NPC](../03-workshop-immersive/station-binding-npcs.md)。

**Q：右键锻炉核心为什么不能直接点按钮锻造？**
A：故意的——不然搭炉就没意义了。核心默认打开只读的锻造图谱。确实想要按钮界面，改 `immersive.core-action: classic` 或打开 `immersive.guide.classic-button`。

**Q：没装 QinhItems 能用吗？**
A：能。材料和产物写 `vanilla:` / `mmoitems:` 等引用即可。只有组装工作站、QI 鉴定 / 重铸、`forge:open` 动作这些依赖 QI 的功能不可用。

---

## 配方与锻造

**Q：`output.amount: 4` 和批量锻造 4 次有什么区别？**
A：前者一次锻造出 4 个，只扣一份材料；后者是 4 次完整锻造，扣 4 份。两者可叠加。见 [锻造站与配方](../02-server-guide/stations-recipes.md)。

**Q：`chance: 1` 是 1% 吗？**
A：**不是**，是 100%。大于 1 的数按百分数理解，1 恰好是「必出」。想要 1% 写 `0.01` 或 `"1%"`。注意全局拆解表的 `chance` 只认 0~1 小数。

**Q：耗时锻造玩家下线了怎么办？**
A：队列按真实时间计时，下线也在走；上线时提醒「有 N 项锻造已完成」，回锻造台领取。

**Q：怎么删掉默认的鉴定台 / 修复台？**
A：默认站点文件被删会在重载时重新释放。把它的 `recipes:` 清空即可（没有配方的站点不会被 `/qf open identify` 这类按类型打开的入口选中，工坊也按「有配方的站点」判断入口）。

**Q：同一个配方能同时有「一次性图纸」和「永久图纸」吗？**
A：能。`blueprint_once:<配方>` 掉落用、`blueprint_keep:<配方>` 商店卖，互不影响。

---

## 品质与沉浸

**Q：我的材料明明是稀有品质，为什么品质分是 0？**
A：`quality-scores` 的 key 要和物品库里的品质字段值拼写一致；QI 物品读 `quality-variable` 指定的变量（缺省是 `rarity`，用 QI 的 `tier` 要显式写 `quality-variable: tier`）。见 [品质与柔性投料](../02-server-guide/quality-flexible-recipes.md)。

**Q：沉浸锻造比界面锻造强吗？**
A：同一配方，沉浸锻造额外有炉温火力（加品质分）、火焰倍率（乘属性）、敲锤节奏加成、逐锤属性中完美一击的额外加成。这些只对带 `quality` + `generate` 的配方有意义。

**Q：飘字里的 1.2k、3.5w 是什么？能改成中文单位吗？**
A：QCL 的数字单位缩写，全生态共用。在 QinhCoreLib 的 `config.yml` → `number-units.tiers` 改成「万 / 亿」即可。

**Q：锻造锤一定要用 QI 的吗？**
A：不用。默认任何原版重锤（mace）都算锤子；也可以在 `immersive.hammer.items` 写 CraftEngine 物品。只想认 QI 锤子就写 `items: []`。

**Q：别人能拿走我放在锻砧上的材料吗？**
A：不能。第一个放料的人是这块锻砧的物主，别人取料、开锤都会被拒（管理员除外）。锻炉也只有建造者能拆。

**Q：服务器重启后砧上的材料会丢吗？**
A：不会，砧面物品随锻炉存档保存，重启后原样恢复。敲到一半的进度不保存。

---

## 重铸 / 修复 / 拆解

**Q：为什么工作台重铸提示「没有绑定的重铸配方」，重铸石却能用？**
A：通用重铸（`/qf hand reforge`、没有重铸站点时的通用界面、锻砧）只认 `reforge.applies-to`；重铸石自带操作，不受这个限制。重铸台站点按配方 `input:` 匹配。

**Q：重铸会不会把我的强化星级、宝石弄没？**
A：不会。`protect-strengthen: true`（默认）迁回星级；装了 QG 时宝石孔与已镶宝石也会带回。

**Q：拆解会吃掉宝石吗？**
A：默认 `gems.on-destroy: refuse`，有宝石不让拆；改 `salvage` 自动取回宝石再拆。无论如何不会静默吃掉宝石（除非你设 `ignore`）。

**Q：拆解没出东西也扣了装备？**
A：是的。只要命中拆解配方，概率产物一个没中也照常消耗，防止玩家反复刷稀有产物。完全不匹配的物品不消耗。
