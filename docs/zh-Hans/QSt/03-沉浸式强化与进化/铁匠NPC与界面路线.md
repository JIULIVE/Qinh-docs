# 铁匠NPC与界面路线

铁匠NPC使用界面路线的进化与强化。

---

## 一、设置

1. 安装 Citizens 或兼容的 NPC 插件
2. 创建 NPC 并绑定命令：
   ```
   /npc create 铁匠
   /npc command add qst strengthen
   /npc command add qst evolve
   ```
3. 将 NPC 放置在强化台附近

---

## 二、可用命令

| 命令 | 界面 |
|---|---|
| `/qst strengthen` | 强化大厅 |
| `/qst evolve` | 进化大厅 |
| `/qst open` | 打开已绑定 GUI |

---

## 三、NPC 交互

- 右键 NPC 打开界面
- 界面**始终走界面路线**（不走沉浸）
- 所有强化与进化功能可用
