# Progress Bars

Progress items display a visual bar across multiple slots, filling proportionally based on a current/max value.

## Example

```yaml
items:
  health_bar:
    type: progress
    slots: [0-9]
    current: "%player_health%"
    max: "%player_max_health%"
    update: true
    filled:
      material: LIME_STAINED_GLASS_PANE
      name: "<green>Health"
      lore:
        - "<white>%player_health%/%player_max_health%"
    empty:
      material: RED_STAINED_GLASS_PANE
      name: "<red>Health"
      lore:
        - "<white>%player_health%/%player_max_health%"
```

If a player has 15/20 health and 10 slots, 8 slots show lime glass (filled) and 2 show red glass (empty).

## Config

### type

```yaml
type: progress
```

Must be set to `progress` to enable progress bar behavior.

### current

```yaml
current: "%player_health%"
```

The current value. Supports placeholders. Must resolve to a number.

### max

```yaml
max: "%player_max_health%"
```

The maximum value. Supports placeholders. Must resolve to a number.

### slots

```yaml
slots: [0-9]
```

The slots the progress bar fills. The bar fills left to right through these slots. More slots = more granularity.

### filled

```yaml
filled:
  material: LIME_STAINED_GLASS_PANE
  name: "<green>Filled"
```

The appearance of filled slots. Supports the same properties as [animated item frames](Animated-Items) - `material`, `name`, `lore`, `amount`, `enchantments`, `enchantment_glint_override`, `hide_tooltip`, `rarity`, `item_flags`, `unbreakable`, `model_data`, `item_model`, `tooltip_style`, `rgb`, `damage`.

### empty

```yaml
empty:
  material: RED_STAINED_GLASS_PANE
  name: "<red>Empty"
```

The appearance of empty slots. Same properties as `filled`.

## How Filling Works

The fill ratio is calculated as `current / max`, clamped between 0 and 1. The number of filled slots is `round(ratio * total_slots)`.

- `current: 0, max: 100` with 10 slots = 0 filled
- `current: 50, max: 100` with 10 slots = 5 filled
- `current: 100, max: 100` with 10 slots = 10 filled
- `current: 33, max: 100` with 10 slots = 3 filled

If `max` is 0 or negative, the bar shows as completely empty.

## Experience Bar Example

```yaml
items:
  exp_bar:
    type: progress
    slots: [45-53]
    current: "%player_exp%"
    max: "%player_exp_to_level%"
    update: true
    filled:
      material: LIME_STAINED_GLASS_PANE
      name: "<green>EXP"
      lore:
        - "<white>Level %player_level%"
    empty:
      material: GRAY_STAINED_GLASS_PANE
      name: "<gray>EXP"
      lore:
        - "<white>Level %player_level%"
```

## Notes

- Set `update: true` on the progress item so it refreshes when placeholders change.
- If `filled` or `empty` is omitted, the base item's appearance is used for that state.
- Progress items use `slots` (not `slot`), since a progress bar needs multiple slots.
