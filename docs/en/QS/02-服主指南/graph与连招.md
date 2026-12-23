# Skill Graphs & Combos

> Previous: [Weapon Skill Auto-Unlock](weapon-skill-auto-unlock.md)　·　Next: [Passive Skills](passive-skills.md)

A skill graph answers one question: **in a given state, when a given key is pressed, which node runs and which MM skill fires?** The graph of a single-stage skill has just one node; a combo skill is several nodes plus a `combos` section.

---

## 1. Writing the graph file

Files live in any subdirectory under `plugins/QinhSkills/graphs/`; file names end in `.graph.yml`.

```yaml
graph_id: fire_wave          # graph id; if omitted, falls back to id: or the file name (with .graph.yml stripped)
entry: fire_wave             # entry node name (required; entry_node is also accepted)

nodes:                       # node table (required)
  fire_wave:                 # node name
    skill_id: fire_wave      # which QS skill definition to run through the gate, defaults to the node name
    mythic_skill: fire_wave  # which MM skill to execute; if omitted = use the skill definition / inline actions
    require_state: IDLE      # usable only in this state, default IDLE
    triggers:                # which trigger types route here; defaults to [RIGHT_CLICK]
      - RIGHT_CLICK
    transitions: {}          # optional: node transition table (currently validation-only, see below)

combos: []                   # optional: combo sequences
combo_exclusive: false       # optional: combo exclusivity
combo_cancel: SHIFT_TOGGLE   # optional: input that cancels a combo
```

| Field | Default | Description |
|---|---|---|
| `graph_id` | `id` / file name | Graph id; recommend = the skill id |
| `entry` | — | Entry node name; if missing, the whole graph is not loaded |
| `nodes.<name>.skill_id` | node name | Which skill definition the gate, cooldown, and costs come from |
| `nodes.<name>.mythic_skill` | empty | The MM skill to execute; **takes precedence over** `execution.mythic_skill` in the skill definition |
| `nodes.<name>.require_state` | `IDLE` | `IDLE` / `COMBO_WINDOW` etc. |
| `nodes.<name>.triggers` | `[RIGHT_CLICK]` | List of trigger types |
| `nodes.<name>.transitions` | empty | `key: target node`. **Currently only used for validation and reachability analysis; it does not affect node selection at runtime** |

Node names and `skill_id` are always lowercased.

---

## 2. Trigger types at a glance

| Trigger type | Meaning | Usable as combo input |
|---|---|---|
| `RIGHT_CLICK` / `LEFT_CLICK` | Right click / left click | ✅ |
| `SHIFT_RIGHT_CLICK` / `SHIFT_LEFT_CLICK` | Sneak + right / left click | ✅ |
| `SHIFT_TOGGLE` | Press sneak | ✅ |
| `DOUBLE_SHIFT_TOGGLE` | Double-tap sneak | ✅ |
| `DOUBLE_RIGHT_CLICK` / `DOUBLE_LEFT_CLICK` | Double right / left click | ✅ |
| `HOLD_RIGHT_CLICK` / `HOLD_LEFT_CLICK` | Hold right / left click | ✅ |
| `ON_HIT` / `ON_DAMAGE` / `ON_KILL` / `TICK` | Item plugin hit / damaged / kill / periodic triggers | ❌ |
| `PASSIVE` | Passive skill node | ❌ |
| `API` / `COMMAND` / `CI_TEST` | Direct-cast sources (no need to write them into a node) | ❌ |

Which triggers an item can emit depends on the item plugin; QinhItems' trigger names match the table above (lowercase), see [Cast Sources](cast-sources.md).

---

## 3. How QS picks a node

1. **Direct cast** (command / API / `cast_skill`) → use the entry node.
2. `combo_cancel` is set and the player presses it while building a combo → clear combo progress; nothing is cast.
3. **Combo match** → go to that combo's `finalize_skill` node.
4. `combo_exclusive` is on and a combo is in progress → only record progress; don't cast the base skill.
5. Look for a node whose `triggers` include this trigger type **and** whose `require_state` equals the player's current state; none found → `CAST_MODE_BLOCKED`.

::: warning A mismatched trigger key does not "fall back to the entry node"
The comment in `integrations/qinhitems_action_example.yml` claims that "if the item key doesn't match the skill, it falls back to the entry node and still casts" — that is **not true**. The entry node itself must also satisfy "trigger type in `triggers` + state matches", or the result is `CAST_MODE_BLOCKED`.
:::

---

## 4. States and the combo window

| State | When entered |
|---|---|
| `IDLE` | The default; after a failed cast, window expiry, or silence ending |
| `COMBO_WINDOW` | After successfully casting a skill **whose graph has `combos`** |
| `LOCKED` | Silenced via `/qs silence` or the API |

- The combo window length is `runtime.combo_window_ms` in `config.yml` (default **800 milliseconds**). Each successful follow-up inside the window restarts it.
- Skills whose graph has **no** `combos` return to `IDLE` immediately after casting.
- **While the window is open, other skills that require `IDLE` are blocked** (`CAST_MODE_BLOCKED`) until the window expires. Direct casts are unaffected.
- State is **per player**, not per skill graph.

---

## 5. Combos

```yaml
combos:
  - id: blaze                                       # combo id (available as %combo% in feedback messages)
    inputs: [RIGHT_CLICK, RIGHT_CLICK, LEFT_CLICK]  # full input sequence (including the opener)
    window_ms: 1500                                 # the whole sequence must be completed within this time; default 800
    state_required: COMBO_WINDOW                    # the state the player must be in for the final input; default COMBO_WINDOW
    finalize_skill: fire_combo_blaze                # node to take on a match (must be a node in this graph)
```

- QS records each player's recent click / sneak inputs (up to 10 seconds back). On every input it checks whether "the last N inputs" exactly equal some `inputs` and whether the earliest one falls within `window_ms`.
- Only click and sneak inputs count toward combos (the ✅ rows above).
- Multiple combos are checked in written order — **the first match wins**. When a shorter sequence is the tail of a longer one, the longer one never gets its turn; `reload` emits a `prefix-shadowed` warning.

### `combo_exclusive` and `combo_cancel`

| Key | Default | Effect |
|---|---|---|
| `combo_exclusive: true` | off | While a combo is being built (some leading inputs of a combo have been pressed), each intermediate input only advances progress and no longer casts the base skill for that single click. Good for "you must complete the full chain to get the finisher" |
| `combo_cancel: <trigger type>` | none | Pressing this input while building a combo clears progress immediately (shows "Combo cancelled" when feedback is enabled) |

---

## 6. Full example: Blaze Combo

The built-in `graphs/combo/fire_combo_finisher.graph.yml`:

```yaml
graph_id: fire_combo_finisher
entry: fire_combo_finisher

nodes:
  fire_combo_finisher:          # ① right-click while idle: normal strike
    skill_id: fire_combo_finisher
    mythic_skill: fire_combo_strike
    require_state: IDLE
    triggers: [RIGHT_CLICK]

  fire_combo_chain:             # ② right-click again inside the window: another normal strike
    skill_id: fire_combo_chain
    mythic_skill: fire_combo_strike
    require_state: COMBO_WINDOW
    triggers: [RIGHT_CLICK]

  fire_combo_blaze:             # ③ finisher
    skill_id: fire_combo_blaze
    mythic_skill: fire_combo_blaze
    require_state: COMBO_WINDOW
    triggers: [LEFT_CLICK]

combos:
  - id: blaze
    inputs: [RIGHT_CLICK, RIGHT_CLICK, LEFT_CLICK]
    window_ms: 1500
    finalize_skill: fire_combo_blaze
```

The flow: right-click while idle → node ① fires, entering the combo window → right-click within 0.8 s → node ② fires and the window refreshes → left-click within 0.8 s → the last three inputs line up as `[right, right, left]` → node ③ fires the finisher.

::: warning Every node's skill_id needs a skill definition
When a node's `skill_id` has no skill definition, that step falls into "direct cast": it requires the player profile to **have that skill_id unlocked**. But `/qs unlock` only accepts defined skills, so in the built-in example a player can't pull off the `fire_combo_chain` and `fire_combo_blaze` steps by default (they get "Skill not unlocked" and the combo breaks).

Two fixes, either works:

1. Change both later nodes' `skill_id` to `fire_combo_finisher` (they then share the opener's unlock and gate, while MM skills still run per each node's own `mythic_skill`);
2. Write a separate skill definition for each of `fire_combo_chain` and `fire_combo_blaze` to control cooldown and cost individually.
:::

::: tip Set combo skill cooldowns to 0
Every step of a combo must be able to chain immediately inside the window. If the opener has a cooldown, the second input gets blocked with "Skill on cooldown". Put the real cooldown on the finisher (as its own definition or inside MM).
:::

---

## 7. Combo feedback (off by default)

```yaml
combo:
  feedback:
    enabled: false
    hit_sound: entity.player.attack.crit
    fail_sound: block.note_block.bass
    hit_message: "§a连招命中 §f%combo%"
    progress_message: "§e连招 §f%count% §7连击"
```

To enable it, set `enabled: true` and run `/qs reload`. It only applies to skill graphs that have `combos`.

| Timing | Feedback |
|---|---|
| Combo hits | Action bar `hit_message` (`%combo%` = combo id) + `hit_sound` |
| Building a combo | Action bar `progress_message` (`%count%` = number of matched inputs) |
| Wrong input after ≥2 chained steps | `fail_sound` |
| `combo_cancel` pressed | Action bar `cancel_message` (default `§c连招已取消`) + `cancel_sound` (default `block.note_block.bass`) |

`cancel_message` and `cancel_sound` are not in the default config; add them under `combo.feedback` if you need them. Messages set to an empty string are not sent.
