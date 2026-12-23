# FAQ

> 上一页：[诊断与排错](troubleshooting.md)　·　下一页：[术语表](glossary.md)

---

## 安装与依赖

**Q：只装 QinhCoreLib 能用吗？**

能。镶嵌、拆卸、强化、合成、重铸、共鸣、纹脉、琢玉都有 QG 原生实现。装上 QinhItems / QinhStrengthen / QinhForge 后，孔位、强化、重铸会自动交给它们，体验更完整。唯一要注意的是默认开孔器引用的是 QI 物品，没装 QI 时要改 `socket.drill.references`。

**Q：宝石的说明文字（lore）是谁画的？**

QG 负责「装备上有哪些孔、镶了什么」的孔位区块（`socket.host-lore`）和宝石自己的说明。装备整体的说明排版（属性汇总、稀有度、星级等）属于 QinhItems。

---

## 孔与颜色

**Q：开孔器开出的孔颜色是随机的，我的红宝石镶不上？**

这是旧的孔色体系：`socket.drill.color: random` 时开出红 / 蓝 / 绿等随机颜色的孔，赤炎（红）、沧流（蓝）这类有色宝石只能进同色孔或万能孔。想取消颜色限制有三种做法：

- 把 `socket.drill.color` 改成留空或 `uncolored`，开出来的全是万能孔；
- 宝石写 `color: ""`，变成不挑孔的无色宝石（纹脉示例宝石就是这样）；
- 两套并存：有色宝石走「凑颜色」玩法，蕴纹宝石不挑孔。

详见 [孔位与孔色](../02-server-guide/sockets-colors.md)。

**Q：拆下宝石后孔还在吗？**

在。孔属于装备，拆下只是空出来。唯一例外是扩孔石（`grant-sockets`）带来的孔，扩孔石拆下时它给的孔一起消失。

**Q：孔会坏吗？**

默认不会。破损孔和修复功能都默认关闭，开启方法见 [镶嵌与拆卸](../02-server-guide/socketing-unsocketing.md)。

---

## 数值

**Q：宝石写 `attack_damage: { base: 5, per: 2 }`，为什么镶上去是 +7？**

宝石出生就是 1 级，数值 = `base + per × 等级`，1 级就已经带了一份 `per`。详见 [宝石属性与成长](../02-server-guide/gem-stats-scaling.md)。

**Q：宝石属性会随装备强化变强吗？**

默认不会。要在 `config.yml` 打开 `scaling.enabled`，见 [宝石属性与成长](../02-server-guide/gem-stats-scaling.md)。

**Q：同一件装备上能镶几颗同类宝石？**

看宝石定义的 `max` / `max-group`，以及 `restrict` 分组限制，见 [物品分组与镶嵌限制](../02-server-guide/item-groups-restrictions.md)。

---

## 纹脉

**Q：纹脉要不要单独开？**

默认开启（`veins.enabled: true`）。但只有挂了 `veins:` 段的宝石才带纹，示例里的蕴纹宝石和璞玉就是。普通宝石不受影响。

**Q：纹能洗吗？**

不能。宝石生成那一刻抽定，之后不变；合成继承第一颗材料的纹，重铸只改属性、不动纹。想要更好的纹就再刷一颗。

**Q：同一条纹两颗宝石上都有，会叠加吗？**

会。全身宝石上同一条纹的点数、定纹分配的点数、璞玉敲出来的点数全部加在一起，再按 `stage-points` 判断点亮到第几阶。但**只生效最高那一阶**，阶与阶之间不叠加。

**Q：琢玉要钱吗？**

默认免费（`veins.jade.cost.amount: 0`）。想收费改这里，见 [璞玉与琢玉](../03-veins/raw-jade-carving.md)。

**Q：浊纹会把玩家血扣到 0 吗？**

不会。浊纹的负属性受 QinhCoreLib 1.4.0+ 的属性下限兜底：生命最低 10、移速最低 0.05，可在 QCL 的 `attributes.yml` 改，设成 0 = 不兜底。兜底只管 QCL 自己加的属性修正，药水效果不受影响；也不会把玩家抬到高于原本的基础值。见 [浊纹与兜底](../03-veins/murky-veins-floors.md)。

**Q：没装职业插件，职业纹会怎样？**

没装 PlaceholderAPI 时条件一律放行；装了 PlaceholderAPI 但没装职业插件时，职业纹的 `==` 条件不成立，这条纹不会点亮。见 [职业纹](../03-veins/class-veins.md)。

---

## NPC 与界面

**Q：怎么做一个「宝石匠」NPC？**

QG 自己不做 NPC。用 Citizens 或 Typewriter 给 NPC 绑定**以玩家身份执行**的命令，例如 `/qgem socket`、`/qgem carve`、`/qgem veins`。玩家需要 `qinhgems.use` 权限（默认所有人都有），见 [权限节点](permissions.md)。

**Q：能不用界面、全程在背包里操作吗？**

能。`socket.mode` / `unsocket.mode` 设为 `both`（默认）或 `cursor` 时，光标拿宝石点装备即可镶嵌，光标拿拆卸器点装备即可拆卸；开孔器、经验卷也都支持光标点。沉浸式和界面两条路线可以共存。

**Q：控制台能帮玩家打开界面吗？**

不能，`/qgem open` 系列只能玩家自己执行。NPC 绑定请用玩家身份执行命令。
