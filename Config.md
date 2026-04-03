# Config

The main plugin config lives at `plugins/AuMenus/config.yml`.

```yaml
# Enable debug logging
debug: false

# Check for updates on startup
check_updates: true

# Default placeholder refresh interval (ticks) for menus without update_interval
default_update_interval: 20

# Global click cooldown in ticks (2 = 100ms)
click_cooldown: 2

# Global defaults for target player (can be overridden per menu)
default_allow_target_player: false
default_allow_offline_target: false

# Configurable messages (MiniMessage supported)
messages:
  player_not_found: "&cPlayer '{player}' not found."
```

## Settings

| Key | Default | Description |
|-----|---------|-------------|
| `debug` | `false` | Enables debug logging to console |
| `check_updates` | `true` | Checks for new versions on startup |
| `default_update_interval` | `20` | Default placeholder refresh rate in ticks for menus that don't set their own `update_interval` |
| `click_cooldown` | `2` | Global click cooldown in ticks. Prevents spam-clicking. 2 ticks = 100ms. |
| `default_allow_target_player` | `false` | Global default for [target player](Target-Player) support |
| `default_allow_offline_target` | `false` | Global default for offline target player support |
| `messages.player_not_found` | `&cPlayer '{player}' not found.` | Message when a target player isn't found. Use `{player}` for the name. |

## Ticks

Minecraft runs at 20 ticks per second. Common conversions:

| Ticks | Time |
|-------|------|
| 1 | 50ms |
| 2 | 100ms |
| 5 | 250ms |
| 10 | 500ms |
| 20 | 1 second |
| 40 | 2 seconds |
| 100 | 5 seconds |
