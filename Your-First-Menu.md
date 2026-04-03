# Your First Menu

Let's create a simple shop menu from scratch.

## Create the File

Create `plugins/AuMenus/menus/shop.yml`:

```yaml
title: "<dark_gray>My Shop</dark_gray>"
command: shop
size: 27

items:
  diamond:
    material: DIAMOND
    slot: 13
    name: "<aqua>Diamond</aqua>"
    lore:
      - ""
      - "<white>Price: <gold>$100"
      - ""
      - "<yellow>Click to purchase"
    on_click:
      - take_money: 100
      - console: "give %player_name% diamond 1"
      - msg: "<green>Purchased!"
      - sound: entity.experience_orb.pickup
      - refresh
    click_require:
      money: 100
      deny: "<red>You need $100!"

  close:
    material: BARRIER
    slot: 22
    name: "<red>Close"
    on_click:
      - close
```

Run `/am reload` to load it, then `/shop` to open.

## What Each Part Does

### Menu-level settings

```yaml
title: "<dark_gray>My Shop</dark_gray>"
```

The inventory title. Supports [MiniMessage](https://docs.advntr.dev/minimessage/format.html) tags and legacy `&` codes.

```yaml
command: shop
```

Registers `/shop` as a command that opens this menu.

```yaml
size: 27
```

Chest size in slots. Must be a multiple of 9 (9, 18, 27, 36, 45, 54).

### Items

Items go under the `items:` section. Each item has a unique key name (like `diamond` or `close` above).

```yaml
material: DIAMOND
slot: 13
```

The [Bukkit material name](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) and slot position (0-based, left to right, top to bottom).

```yaml
name: "<aqua>Diamond</aqua>"
lore:
  - ""
  - "<white>Price: <gold>$100"
```

Display name and lore lines. Both support MiniMessage and placeholders.

### Click Actions

```yaml
on_click:
  - take_money: 100
  - console: "give %player_name% diamond 1"
  - msg: "<green>Purchased!"
  - sound: entity.experience_orb.pickup
  - refresh
```

Actions run in order when clicked. This takes $100, gives a diamond via console command, sends a message, plays a sound, and refreshes the menu.

See [Action Types](Action-Types) for all available actions.

### Click Requirements

```yaml
click_require:
  money: 100
  deny: "<red>You need $100!"
```

Checks before the click actions run. If the player doesn't have $100, they see the deny message and nothing happens.

See [Requirement Types](Requirement-Types) for all available checks.

## Adding a Border

A common pattern is filling empty slots with glass panes:

```yaml
items:
  border:
    material: GRAY_STAINED_GLASS_PANE
    name: " "
    hide_tooltip: true
    slots: [0-8, 18-26]
```

The `slots` key accepts ranges. `0-8` fills the top row, `18-26` fills the bottom row of a 27-slot menu.

## Next Steps

- [Menu Options](Simple-Menu) - All menu-level settings
- [Item Properties](Basic-Items) - All item configuration options
- [Commands](Commands-and-Permissions) - All plugin commands
