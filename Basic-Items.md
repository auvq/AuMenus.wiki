# Basic Items

Items are defined under the `items` section of a menu file.

```yaml
items:
  my_item:
    material: DIAMOND
    slot: 13
    name: "&bDiamond"
    lore:
      - "&7A shiny diamond."
```

## Display Properties

### name

```yaml
name: "<bold><gradient:#FC5C5C:#FCD05C>Rainbow</gradient></bold>"
```

Display name. Supports MiniMessage and legacy codes.

### lore

```yaml
lore:
  - "&7Price: &a$100"
  - "&eBalance: &a$%vault_eco_balance_formatted%"
```

List of lore lines. Supports MiniMessage, legacy codes, and placeholders.

### amount / dynamic_amount

```yaml
amount: 32
dynamic_amount: "%player_level%"
```

Stack size (1-64). `dynamic_amount` resolves a placeholder to a number at render time.

## Slot Placement

### slot

```yaml
slot: 13
```

Single slot position. Slots are 0-based, left to right, top to bottom.

### slots

```yaml
slots: [0-8, 18-26]
slots:
  - 0-8
  - 18-26
```

Multiple slots. Supports ranges (`0-8`) and individual numbers. The same item is placed in all specified slots.

## Conditional Display

### priority

```yaml
vip_item:
  material: NETHER_STAR
  slot: 13
  priority: 0
  view_require:
    perm: group.vip

regular_item:
  material: COAL
  slot: 13
  priority: 1
```

For conditional display when multiple items share a slot. Lower numbers are checked first. Defaults to 0. The first item whose `view_require` passes is shown. Items without `view_require` act as fallbacks.

### view_require

```yaml
view_require:
  perm: group.vip
```

Controls item visibility. Uses the same syntax as other [requirements](Requirement-Types).

## Live Updates

### update

```yaml
update: true
```

When `true`, the item rebuilds on each update tick (set by `update_interval` on the menu). Use for items with live placeholders like balances or stats.

## Visual Properties

### enchantments

```yaml
enchantments:
  - "sharpness;5"
  - "unbreaking;3"
```

List in `name;level` format. Both modern Minecraft names and old Bukkit names are accepted.

### enchantment_glint_override

```yaml
enchantment_glint_override: true
```

Force the enchantment glint on or off regardless of actual enchantments.

### item_flags

```yaml
item_flags:
  - HIDE_ENCHANTS
  - HIDE_ATTRIBUTES
```

Hide item tooltip sections.

### unbreakable

```yaml
unbreakable: true
```

### hide_tooltip

```yaml
hide_tooltip: true
```

Hide the entire tooltip (1.20.5+). Useful for border/decoration items.

### rarity

```yaml
rarity: EPIC
```

Values: `COMMON`, `UNCOMMON`, `RARE`, `EPIC`.

### model_data

```yaml
material: DIAMOND_SWORD
model_data: 12345
```

Custom model data value for resource packs. The number must match what your pack defines.

### item_model

```yaml
item_model: "myplugin:custom_sword"
```

Custom item model key using Minecraft's 1.21.2+ item model system. A namespaced key pointing to a model defined in a resource pack under `assets/<namespace>/models/item/`. This is the newer alternative to `model_data`. Only works on Paper 1.21.2+.

### tooltip_style

```yaml
tooltip_style: "myplugin:rare_tooltip"
```

Custom tooltip background style (1.21.2+). Only works on Paper 1.21.2+.

### light_level

```yaml
light_level: 15
```

Light emission level for the item.

### rgb

```yaml
material: LEATHER_CHESTPLATE
rgb: "255,105,180"
```

RGB color for leather armor or potions in `R,G,B` format.

### damage

```yaml
material: DIAMOND_PICKAXE
damage: 500
```

Durability damage for damageable items.

## Special Item Meta

### banner_meta / base_color

```yaml
material: RED_BANNER
base_color: RED
banner_meta:
  - "WHITE;cross"
  - "BLACK;border"
```

Banner patterns in `COLOR;PATTERN` format. `base_color` sets the banner's DyeColor.

### trim_material / trim_pattern

```yaml
material: DIAMOND_CHESTPLATE
trim_material: gold
trim_pattern: sentry
```

Armor trim for armor items.

### potion_effects

```yaml
material: POTION
potion_effects:
  - "instant_health;1;1"
  - "speed;600;2"
```

Potion effects in `effect;duration;amplifier` format. Duration in ticks.

### lore_append_mode

Controls lore behavior for equipment material sources (`main_hand`, `off_hand`, etc.).

| Value      | Behavior                       |
|------------|--------------------------------|
| `OVERRIDE` | Replace existing lore (default)|
| `TOP`      | Prepend above existing lore    |
| `BOTTOM`   | Append below existing lore     |
| `IGNORE`   | Keep existing lore unchanged   |

## Click Actions

```yaml
on_click:              # Any click (fallback)
on_left_click:         # Left click
on_right_click:        # Right click
on_shift_left_click:   # Shift + left
on_shift_right_click:  # Shift + right
on_middle_click:       # Middle click (creative mode only)
```

Specific click types take priority over `on_click`. If `on_left_click` is defined, a left click runs those actions and does NOT also run `on_click`. Middle click only works in creative mode.

See [Action Types](Action-Types) for all actions.

## Click Requirements

```yaml
click_require:               # Any click (fallback)
left_click_require:          # Left click
right_click_require:         # Right click
shift_left_click_require:    # Shift + left
shift_right_click_require:   # Shift + right
middle_click_require:        # Middle click
```

Same priority rules as click actions. See [Requirement Types](Requirement-Types).
