# Boosters (boosters.yml)

> Previous: [Professions](professions.md)　·　Next: [API](../04-developer/api.md)

Boosters are **timed bonuses**: server-wide double EXP, personal EXP boosts, faster mana regen, temporary stat blessings, timed VIP... They are started by an admin (or by other plugins / shops via console commands), end automatically when time runs out, and **survive restarts**.

---

## 1. Commands

| Command | Effect |
|---|---|
| `/qbooster` or `/qbooster list` | List active boosters (scope + remaining time) and all available definitions |
| `/qbooster start <id> [seconds] [player]` | Start. Omit `[seconds]` = use `duration-seconds` from the definition; omit `[player]` = server-wide |
| `/qbooster stop <id> [player]` | Stop. Omit `[player]` = stop the server-wide instance |

- Alias `/qboost`, permission `qinhclass.admin` (OP by default).
- When targeting a single player, you must specify the seconds first: `/qbooster start xp_personal 3600 Steve`.
- The target player must be online to start it; once started it stays in effect for them, and keeps counting down while they're offline.
- Starting the same booster again for the same target = refresh (the new duration applies).

---

## 2. Definition fields

```yaml
boosters:
  xp_2x:
    display-name: "双倍经验"
    duration-seconds: 172800          # Default duration in seconds (0 = permanent, until manually stopped)
    exp-multiplier: 2.0
    on-start:
      broadcast: "<gold>★ 全服活动：<yellow>{booster}</yellow> 开启，经验翻倍！</gold>"
```

(`display-name` is "Double EXP"; the broadcast reads "★ Server event: {booster} is live, EXP doubled!")

| Field | Default | Notes |
|---|---|---|
| `display-name` | id | Display name, placeholder `{booster}` |
| `duration-seconds` | `0` | Default duration; 0 = permanent |
| `exp-multiplier` | `1.0` | EXP multiplier |
| `exp-professions` / `exp-profession` | empty | Optional: only applies to EXP for these professions (list / single). Once set, **class EXP is no longer boosted** |
| `resource-regen-multiplier` | `1.0` | Resource regen multiplier |
| `resource-pools` | empty (all) | Resource pools the regen multiplier applies to, e.g. `[mana]` |
| `stats` | empty | Temporary stats `key: value`, stacked via a separate QCL source (source `qinhclass_booster:<id>:<target>`), removed automatically on end |
| `on-start` | — | Fired on start; see the table below |
| `on-expire` | — | Fired on end (expiry or manual stop) |

`on-start` / `on-expire` subfields:

| Subfield | Notes | Offline players |
|---|---|---|
| `commands` | Console commands, with `{player}` `{booster}` placeholders | **Works** (personal boosters run by player name) |
| `items` | Items as `"reference*amount"` (`on-start` only) | Online only |
| `message` | Private message, single line or list | Online only |
| `broadcast` | Server-wide broadcast (`on-start` only), supports MiniMessage | — |

> For server-wide boosters, `commands` run once for each player **online at the moment of start / end**.

---

## 3. Stacking rules

- When multiple boosters are active at once: **EXP multipliers multiply, resource multipliers multiply, stats stack under separate sources, and commands each run independently**.
- Server-wide and personal boosters also stack. Example: server-wide `xp_2x` (×2) + personal `xp_personal` (×1.5) = ×3.
- Booster EXP multipliers apply to EXP the player **gains themselves** (class + profession); the portion shared to party members is calculated using **each member's own** booster multiplier.
- Recommended: "**one booster does one thing**" — when you need "EXP + stats", run two boosters; this is more flexible than packing both into one and easier to toggle individually.

---

## 4. Persistence and restarts

- Active boosters are stored in `plugins/QinhClass/boosters_active.yml` and restored automatically after restart (including remaining duration).
- For boosters that expired while the server was down, their `on-expire` commands are run on the next startup (e.g. revoking a VIP permission group).
- When a player logs in, active stat bonuses are re-applied automatically.

---

## 5. Default examples

| id | Effect |
|---|---|
| `xp_2x` | Server-wide double EXP for 48 hours, with a broadcast on start |
| `xp_personal` | Personal EXP ×1.5, 1 hour |
| `mana_regen_2x` | Mana regen ×2, 30 minutes, `mana` pool only |
| `might` | Physical damage +0.15, defense +20, 10 minutes |
| `vip_7d` | 7-day VIP: `lp user {player} parent add vip` on start, `parent remove vip` on expiry (runs even if offline) |

Alternative for `vip_7d`: remove `on-expire` and change the start command to LuckPerms' built-in timed grant `lp user {player} parent addtemp vip 7d accumulate`, letting LP handle the expiry itself.

---

## 6. Integration with other plugins

- Shop / daily check-in / voting plugins: run the console command `qbooster start xp_personal 3600 {player}` to grant a personal booster.
- Level-up rewards: boosters can also be started from `commands` in `rewards.yml`.
