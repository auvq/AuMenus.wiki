# Player List

The player list feature auto-generates a paginated list of online players. Each player gets an item based on a template you define.

## Example

```yaml
title: "<dark_gray>Online Players {page}/{max_page}"
command: players
size: 54

page_slots: [10-16, 19-25, 28-34]

player_list:
  material: "head-%player_name%"
  name: "<yellow>%player_name%"
  lore:
    - ""
    - "<gray>Level: <white>%player_level%"
    - "<gray>World: <white>%player_world%"
    - "<gray>Health: <white>%player_health%/%player_max_health%"
    - ""
    - "<yellow>Click to teleport"
  on_click:
    - player: "tp %player_name%"
    - close

items:
  border:
    material: GRAY_STAINED_GLASS_PANE
    name: " "
    hide_tooltip: true
    slots: [0-9, 17-18, 26-27, 35-53]

  prev:
    material: ARROW
    slot: 48
    name: "<yellow><- Previous"
    on_click:
      - prev_page

  next:
    material: ARROW
    slot: 50
    name: "<yellow>Next ->"
    on_click:
      - next_page
```

## How It Works

1. AuMenus gets the list of online players
2. For each player, it creates an item using the `player_list` template
3. Placeholders in the template (`%player_name%`, `%player_level%`, etc.) resolve against each individual online player
4. Items are placed into `page_slots` with pagination

The player list replaces `page_items`. If `player_list` is defined, `page_items` is ignored.

## Config

### player_list

The item template applied to each online player.

| Key | Description |
|-----|-------------|
| `material` | Item material. `head-%player_name%` gives each player their own head. |
| `name` | Display name. Placeholders resolve per-player. |
| `lore` | Lore lines. Placeholders resolve per-player. |
| `on_click` | Actions when clicking a player's item. `%player_name%` is that player. |
| `on_left_click` | Left click actions |
| `on_right_click` | Right click actions |

### page_slots

```yaml
page_slots: [10-16, 19-25, 28-34]
```

Same as [pagination](Pagination) - defines which slots show the player list.

## Notes

- The player list generates items dynamically from currently online players. It updates when the page is rendered.
- Placeholders like `%player_name%`, `%player_health%`, and any PAPI placeholders resolve for each individual player in the list, not the viewer.
- You still need navigation items (`prev_page`, `next_page`) in the regular `items` section for multi-page lists.
- `{page}` and `{max_page}` work in the title and item lore for page indicators.
