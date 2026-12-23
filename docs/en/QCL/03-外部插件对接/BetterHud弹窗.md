> Previous: [Economy Plugins](economy-plugins.md)　·　Next: [API Overview](../04-developer/api-overview.md)

# 💬 BetterHud Popups (1.4.0)

Once [BetterHud](https://github.com/toxicity188/BetterHud) is installed, QCL automatically fires BetterHud **custom popup events** on combat and attribute changes. All you have to do is write the popups and layouts in BetterHud, and you get HUD effects such as big crit numbers, dodge hints or floating "attribute +5" text.

- **Zero-config**: it hooks in automatically when BetterHud is enabled. If BetterHud is missing or the version is incompatible, it is skipped and startup is unaffected. QCL calls BetterHud via reflection, so no compile dependency is needed.
- It uses BetterHud's built-in `custom` trigger: `triggers: { class: custom, name: <trigger name> }`.
- Events are fired only while the attribute module is on (`attribute.enabled: true`).
- With `debug.enabled: true` in `config.yml`, every event prints a console line `[QinhCoreLib] popup <name> -> <player> {variables}` so you can check it.

---

## 🎯 Triggers

| Trigger name | When it fires | Sent to |
|---|---|---|
| `qinh_damage` | The QCL combat pipeline finished resolving an attack and final damage > 0 | Attacker (player) |
| `qinh_crit` | Same as above, and the attack was a crit (fired in addition to `qinh_damage`) | Attacker (player) |
| `qinh_damage_taken` | Same as above | Victim (player) |
| `qinh_dodge` / `qinh_block` / `qinh_reduce` | An entry of that type in `mitigations.yml` triggered (and was not cancelled by another plugin) | Victim (player) |
| `qinh_onhit` | An on-hit effect from `on-hit-effects.yml` triggered (and was not cancelled) | Attacker (player) |
| `qinh_attribute_change` | The total of one of the player's attributes changed (one event per changed attribute) | That player |
| `qinh_attribute_up` / `qinh_attribute_down` | Same as above, fired once more depending on the direction | That player |

> Attribute changes are scanned every 0.5 seconds. For the first 2 seconds after a player joins, QCL only records the starting values and fires nothing, so logging in does not flood the HUD.

---

## 🧾 Variables

Read them in BetterHud layout text with `[custom_variable:name]`.

**Damage** (`qinh_damage` / `qinh_crit` / `qinh_damage_taken`)

| Variable | Meaning |
|---|---|
| `damage` | Final damage of this hit |
| `damage_type` | Main damage type (`physical` / `magic` / `skill` / `true`) |
| `physical` / `magic` / `skill` / `true` | The amount of each type |
| `element` | The element id with the largest share |
| `elements` | All elements involved, comma-separated |
| `element_damage` | Sum of the element parts |
| `crit` / `pvp` / `projectile` | `true` / `false` |
| `attacker` / `victim` / `victim_type` | Attacker name, victim name, victim entity type |
| `tags` | Tags of this hit (e.g. `melee`, `projectile`, `sweep`), comma-separated |
| `player` | Name of the player receiving the event |

**Mitigation** (`qinh_dodge` / `qinh_block` / `qinh_reduce`)

| Variable | Meaning |
|---|---|
| `id` | Entry name in `mitigations.yml` |
| `kind` | `dodge` / `block` / `reduce` |
| `physical` / `bypass` | The physical part / the true and element part at trigger time (before resolution) |
| `damage` | The sum of both |
| `victim` / `player` | Name of the player who was hit |

**On-hit effects** (`qinh_onhit`): `effect` (rule name), `damage`, `attacker`, `victim`, `victim_type`, `player`.

**Attribute changes** (`qinh_attribute_*`): `key`, `name` / `display` (display name), `old`, `new` / `value`, `delta` (with a `+` sign), `delta_value`, `delta_abs`, `direction` (`up` / `down`), `player`.

---

## 🧪 Example config

`plugins/BetterHud/popups/qinh.yml`:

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

`plugins/BetterHud/layouts/qinh.yml`:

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

Replace `name: qinh_damage` with any trigger name from the table above to build dodge hints, floating attribute changes and so on.

::: warning Manual preview throws an error
If you show one of these popups by hand with BetterHud's `/hud popup show`, `custom_variable` throws `Unsupported update found: PopupUpdateEvent`. The manual command has no event source; this is a BetterHud limitation. Everything works when the popup is triggered by QCL's custom event.
:::

---

## ❓ Troubleshooting

- **Nothing happens at all**: make sure BetterHud is enabled and the QCL attribute module is on. Turn on `debug.enabled` and check the console for `popup ...` lines.
- **The console says "BetterHud popup 发送失败，已停用"** (BetterHud popup send failed, disabled): BetterHud's event classes are incompatible with this version. QCL stops sending for the rest of this run. `/qcl reload` does not re-enable it; restart the server.
- **No events for dodge / block**: these three triggers only map to the structured entries in `mitigations.yml`. See [Mitigations & On-Hit Effects](../02-server-guide/mitigations-on-hit-effects.md).
