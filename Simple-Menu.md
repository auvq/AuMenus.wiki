# Simple Menu

Each menu is a YAML file in `plugins/AuMenus/menus/`. The file name (without `.yml`) becomes the menu name.

## Minimal Example

```yaml
title: "<dark_gray>My Menu</dark_gray>"
size: 27

items:
  example:
    material: DIAMOND
    slot: 13
    name: "<aqua>Hello"
```

## Menu Options

### title

```yaml
title: "<dark_gray>My Shop</dark_gray>"
title: "&8Profile: {player_name}"
```

Inventory title. Supports MiniMessage, legacy codes, placeholders, and argument references.

For live-updating titles, see [Dynamic Titles](Dynamic-Titles).

### size

```yaml
size: 27
```

Chest slot count. Must be a multiple of 9: 9, 18, 27, 36, 45, or 54. Ignored for non-chest types.

### type

```yaml
type: HOPPER
```

Inventory type. Defaults to `CHEST`.

Valid types: `CHEST`, `BARREL`, `ENDER_CHEST`, `SHULKER_BOX`, `HOPPER`, `DISPENSER`, `DROPPER`, `FURNACE`, `BLAST_FURNACE`, `SMOKER`, `BREWING`, `WORKBENCH`, `ANVIL`.

### command

```yaml
command: shop
```

Registers a command that opens this menu. Players type `/shop` to open it.

### command_aliases

```yaml
command_aliases:
  - "store"
  - "buy"
```

Additional command aliases for the menu.

### register_command

```yaml
register_command: false
```

Whether to register the command with the server. Defaults to `true`. Set to `false` to only open via `/am open`.

### update_interval

```yaml
update_interval: 40
```

Ticks between item refreshes for items with `update: true`. Defaults to the `default_update_interval` from `config.yml` (20 ticks). Set to 0 to disable.

### click_cooldown

```yaml
click_cooldown: 5
```

Per-menu click cooldown in ticks. Overrides the global `click_cooldown` from `config.yml`. Useful for sensitive menus like shops or confirmation dialogs.

Set to `-1` (or omit) to use the global default. Set to `0` to disable cooldown for this menu.

### allow_target_player

```yaml
allow_target_player: true
```

Enables the `-p:playername` flag for this menu's command. When used, PAPI placeholders and `{target}` resolve for the specified player instead of the sender. Defaults to `false`.

Can also be set globally via `default_allow_target_player` in `config.yml`. See [Target Player](Target-Player).

### target_player_arg

```yaml
allow_target_player: true
target_player_arg: true
```

When `allow_target_player` is enabled, this lets the first command argument be the target player name directly, without needing the `-p:` prefix. Tab completion suggests online player names.

With this, `/stats Steve` resolves placeholders for Steve. Without it, you'd need `/stats -p:Steve`. Both forms work when this is enabled. Defaults to `false`.

### allow_offline_target

```yaml
allow_offline_target: true
```

When `allow_target_player` is enabled, this allows targeting offline players. Defaults to `false`. Most PAPI placeholders won't resolve for offline players.

Can also be set globally via `default_allow_offline_target` in `config.yml`.

### args

```yaml
args:
  - player_name
```

Argument names the menu accepts. Passed via command or `/am open`.

With `command: profile`, running `/profile Steve` makes `{player_name}` resolve to `Steve` in titles, names, lore, and actions.

### args_usage

```yaml
args_usage: "&cUsage: /profile <player>"
```

Message shown when required arguments are missing.

### arg_require

```yaml
arg_require:
  player_name:
    type: is_object
    object: PLAYER
    deny: "&cPlayer '{player_name}' is not online!"
```

Requirements to validate argument values before the menu opens. Each key matches an argument name from the `args` list.

### open_require

```yaml
open_require:
  perm: shop.access
  deny: "&cYou don't have permission to open this shop."
```

Requirements checked before the menu opens. See [Requirement Types](Requirement-Types).

Players with `aumenus.bypass.openrequirement` skip open requirements.

### on_open / on_close

```yaml
on_open:
  - sound: block.chest.open
on_close:
  - sound: block.chest.close
```

Actions on menu open or close. `on_close` does not fire during reload or when transitioning to another menu via `open`.

## Complete Example

```yaml
title: "<dark_gray>Server Shop</dark_gray>"
command: shop
size: 27
update_interval: 20

open_require:
  perm: shop.access
  deny: "&cYou don't have permission!"

on_open:
  - sound: block.chest.open

on_close:
  - sound: block.chest.close

items:
  diamond:
    material: DIAMOND
    slot: 13
    name: "&bDiamond"
    lore:
      - "&7Price: &a$100"
    on_click:
      - take_money: 100
      - console: "give %player% diamond 1"
      - msg: "&aPurchased!"
      - sound: entity.experience_orb.pickup
      - refresh
    click_require:
      money: 100
      deny: "&cYou need $100! Missing: ${remaining}"
```
