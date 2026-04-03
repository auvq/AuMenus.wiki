# Animated Items

Items can cycle through multiple visual states (frames) to create animations.

## Example

```yaml
items:
  animated_icon:
    material: DIAMOND
    slot: 13
    name: "<aqua>Spinning"
    frames:
      1:
        material: DIAMOND
        name: "<aqua>Frame 1"
      2:
        material: EMERALD
        name: "<green>Frame 2"
      3:
        material: RUBY
        name: "<red>Frame 3"
    frame_interval: 10
    frame_loop: true
```

This cycles through diamond, emerald, and ruby every 10 ticks (half a second).

## Config

### frames

A numbered map of frame definitions. Each frame can override any visual property of the base item:

```yaml
frames:
  1:
    material: LIME_WOOL
    name: "<green>ON"
    lore:
      - "<gray>Status: Active"
  2:
    material: RED_WOOL
    name: "<red>OFF"
    lore:
      - "<gray>Status: Inactive"
```

Each frame supports these properties:

| Property | Description |
|----------|-------------|
| `material` | Override material |
| `name` | Override display name |
| `lore` | Override lore |
| `amount` | Override stack size |
| `enchantments` | Override enchantments |
| `enchantment_glint_override` | Override glint |
| `hide_tooltip` | Override tooltip visibility |
| `rarity` | Override rarity |
| `item_flags` | Override item flags |
| `unbreakable` | Override unbreakable |
| `model_data` | Override model data |
| `item_model` | Override item model |
| `tooltip_style` | Override tooltip style |
| `rgb` | Override RGB color |
| `damage` | Override damage |

Only the properties you specify in a frame are overridden. Everything else comes from the base item.

### frame_interval

```yaml
frame_interval: 20
```

Ticks between frame changes. Defaults to 20 (1 second). Lower values = faster animation.

### frame_reverse

```yaml
frame_reverse: true
```

Play frames in reverse order (last to first). Defaults to `false`.

### frame_loop

```yaml
frame_loop: true
```

Loop back to the first frame after the last one. Defaults to `true`. When `false`, the animation plays once and stays on the last frame.

## Status Indicator Example

```yaml
items:
  status:
    material: REDSTONE_TORCH
    slot: 4
    name: "<red>Loading..."
    frames:
      1:
        material: REDSTONE_TORCH
        name: "<red>Loading."
      2:
        material: REDSTONE_TORCH
        name: "<red>Loading.."
      3:
        material: REDSTONE_TORCH
        name: "<red>Loading..."
    frame_interval: 15
    frame_loop: true
```

## Notes

- Animated items are built when the menu opens and cached. They don't support placeholders within frames.
- The base item's `material`, `name`, and `slot` are used for the initial display before the first frame tick.
- The `update_interval` on the menu controls placeholder updates. `frame_interval` on the item controls animation speed. They're independent.
