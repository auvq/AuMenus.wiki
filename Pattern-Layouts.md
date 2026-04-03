# Pattern Layouts

Patterns let you define a menu layout visually using a character grid instead of slot numbers.

## Example

```yaml
title: "<dark_gray>Shop</dark_gray>"
size: 27

pattern:
  - "BBBBBBBBB"
  - "B       B"
  - "BBBBBBBBB"

keys:
  B:
    material: GRAY_STAINED_GLASS_PANE
    name: " "
    hide_tooltip: true

items:
  diamond:
    material: DIAMOND
    slot: 13
    name: "<aqua>Diamond"
```

Each character in the `pattern` list maps to a key defined in the `keys` section. Spaces are empty slots. The grid is 9 characters wide (one per column) and each line is a row.

## How It Works

1. Each row in `pattern` represents a row of slots in the inventory
2. Each character in a row maps to a slot (column 0-8)
3. Characters are looked up in the `keys` section
4. Spaces are skipped (no item placed)
5. Pattern items and regular `items` are merged together

## Config Format

### pattern

A list of strings, one per row. Each string should be up to 9 characters long.

```yaml
pattern:
  - "AAAAAAAAA"
  - "A       A"
  - "A       A"
  - "AAAAAAAAA"
```

For a 36-slot chest (4 rows), you need 4 lines. For 54 slots, 6 lines. Characters beyond the menu size are ignored.

### keys

Each key is a single character mapped to an item definition. Keys support all the same properties as regular items - material, name, lore, actions, requirements, enchantments, etc.

```yaml
keys:
  B:
    material: BLACK_STAINED_GLASS_PANE
    name: " "
    hide_tooltip: true
  X:
    material: BARRIER
    name: "<red>Close"
    on_click:
      - close
  I:
    material: BOOK
    name: "<yellow>Info"
    lore:
      - "<gray>Click for help"
    on_click:
      - msg: "<green>Welcome to the shop!"
```

## Combining with Items

Pattern items and regular `items` are merged. If both define an item at the same slot, the regular item takes priority.

```yaml
pattern:
  - "BBBBBBBBB"
  - "B       B"
  - "BBBBBBBBB"

keys:
  B:
    material: GRAY_STAINED_GLASS_PANE
    name: " "

items:
  special:
    material: NETHER_STAR
    slot: 13
    name: "<gold>Special Item"
```

Here, the border is handled by the pattern and the center item is a regular item.

## Full Example

```yaml
title: "<dark_gray>Confirmation</dark_gray>"
size: 27

pattern:
  - "BBBBBBBBB"
  - "B Y   N B"
  - "BBBBBBBBB"

keys:
  B:
    material: BLACK_STAINED_GLASS_PANE
    name: " "
    hide_tooltip: true
  Y:
    material: LIME_WOOL
    name: "<green><bold>Confirm"
    on_click:
      - player: "confirm"
      - close
  N:
    material: RED_WOOL
    name: "<red><bold>Cancel"
    on_click:
      - msg: "<red>Cancelled."
      - close
```

This creates a confirmation dialog with a green "Confirm" button and a red "Cancel" button surrounded by a border, all without specifying a single slot number.
