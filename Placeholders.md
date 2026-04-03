# Built-in Placeholders

These work without PlaceholderAPI.

## Player Placeholders

| Placeholder              | Description              |
|--------------------------|--------------------------|
| `%player%`               | Player name              |
| `%player_name%`          | Player name              |
| `%player_displayname%`   | Player display name      |
| `%player_level%`         | Experience level         |
| `%player_health%`        | Current health (1 decimal) |
| `%player_max_health%`    | Max health (1 decimal)   |
| `%player_food_level%`    | Food level               |
| `%player_world%`         | World name               |
| `%player_x%`             | Block X coordinate       |
| `%player_y%`             | Block Y coordinate       |
| `%player_z%`             | Block Z coordinate       |
| `%player_gamemode%`      | Game mode name           |
| `%player_uuid%`          | Player UUID              |

## Server Placeholders

| Placeholder              | Description              |
|--------------------------|--------------------------|
| `%server_online%`        | Online player count      |
| `%server_max_players%`   | Max player count         |

## Random Placeholders

| Placeholder              | Description              |
|--------------------------|--------------------------|
| `%random_100%`           | Random number 0-99       |
| `%random_1000%`          | Random number 0-999      |

## Internal Placeholders

These use curly braces and resolve in specific contexts.

| Placeholder    | Context | Description |
|----------------|---------|-------------|
| `{page}`       | Titles, lore, names | Current page number |
| `{max_page}`   | Titles, lore, names | Total page count |
| `{player}`     | Titles, lore, names | Player name |
| `{target}`     | Titles, lore, names | Target player name (see [Target Player](Target-Player)) |
| `{arg_name}`   | Titles, lore, names, actions | Menu argument value (replace `arg_name` with your arg name) |
| `{input}`      | Input on_submit actions | Text the player entered |

### Deny Context Placeholders

Available in deny actions when a requirement fails.

| Placeholder    | Description |
|----------------|-------------|
| `{needed}`     | Required value |
| `{has}`        | Player's current value |
| `{remaining}`  | Difference (needed - has) |
| `{input}`      | `input` value from the check |
| `{output}`     | `output` value from the check |

## PlaceholderAPI

When PAPI is installed, any external placeholder works in AuMenus configs:

```yaml
lore:
  - "&7Balance: &a$%vault_eco_balance_formatted%"
  - "&7Rank: &e%luckperms_primary_group_name%"
```

AuMenus also registers its own PAPI expansion:

| Placeholder                   | Description |
|-------------------------------|-------------|
| `%aumenus_is_in_menu%`        | `true` if player has a menu open |
| `%aumenus_current_menu%`      | Name of the menu currently open, empty if none |
| `%aumenus_last_menu%`         | Last menu opened (persists after closing) |
| `%aumenus_previous_menu%`     | The menu before the current one |
| `%aumenus_meta_<key>_<TYPE>%` | Meta value (empty if not set) |
| `%aumenus_meta_<key>_<TYPE>_<default>%` | Meta value with fallback |
| `%aumenus_meta_has_value_<key>%` | `true`/`false` if key exists |
| `%aumenus_meta_has_value_<key>_<TYPE>%` | `true`/`false` if key exists as type |

See the [Meta System](Meta-System) for details on meta placeholders.
