# Dynamic Titles

By default, inventory titles are set once when the menu opens. With `dynamic_title`, the title updates on every refresh tick, so placeholders in the title stay current.

## Config

```yaml
title: "<dark_gray>Balance: $%vault_eco_balance_formatted%"
dynamic_title: true
update_interval: 20
size: 27
```

| Key | Description |
|-----|-------------|
| `dynamic_title` | Set to `true` to enable live title updates. Defaults to `false`. |
| `update_interval` | How often to refresh (in ticks). Required - must be greater than 0. |

## Example

```yaml
title: "<dark_gray>Health: %player_health%/%player_max_health%"
command: healthmenu
dynamic_title: true
update_interval: 10
size: 9

items:
  info:
    material: GOLDEN_APPLE
    slot: 4
    name: "<red>Health Info"
    lore:
      - "<white>Your health updates in the title above."
```

The title refreshes every 10 ticks (half a second), showing the player's current health.

## When to Use

Dynamic titles are useful when you want the title to reflect changing data:

- Balance displays in shop menus
- Health/status indicators
- Timer countdowns
- Stats that change while the menu is open

For static titles or titles that only use `{page}`/`{max_page}` (which update on page change anyway), you don't need `dynamic_title`.

## Notes

- `dynamic_title` requires a positive `update_interval`. If `update_interval` is 0 or unset, the title won't update and a config warning is logged.
- Title updates use the same refresh cycle as item updates (`update: true`). They happen on the same tick.
- All the same placeholders work in dynamic titles: PAPI placeholders, built-in placeholders, `{player}`, `{target}`, arguments, `{page}`, and `{max_page}`.
