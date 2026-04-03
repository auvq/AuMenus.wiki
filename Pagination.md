# Pagination

AuMenus supports paginated menus for displaying large item lists across multiple pages.

## Quick Example

```yaml
title: "<dark_gray>Warps {page}/{max_page}</dark_gray>"
command: warps
size: 54

page_slots: [10-16, 19-25, 28-34]

page_items:
  spawn:
    material: GRASS_BLOCK
    name: "&a&lSpawn"
    lore:
      - "&7Teleport to spawn."
    on_click:
      - player: "warp spawn"
      - close

  nether:
    material: NETHERRACK
    name: "&c&lNether"
    on_click:
      - player: "warp nether"
      - close

  end:
    material: END_STONE
    name: "&5&lThe End"
    on_click:
      - player: "warp end"
      - close

items:
  border:
    material: GRAY_STAINED_GLASS_PANE
    name: " "
    hide_tooltip: true
    slots: [0-9, 17-18, 26-27, 35-44, 45-47, 51-53]

  previous_page:
    material: ARROW
    slot: 48
    name: "&e&l<- Previous Page"
    lore:
      - "&7Page {page}/{max_page}"
    on_click:
      - prev_page

  next_page:
    material: ARROW
    slot: 50
    name: "&e&lNext Page ->"
    lore:
      - "&7Page {page}/{max_page}"
    on_click:
      - next_page

  close:
    material: FLOWER_BANNER_PATTERN
    slot: 49
    name: "&eExit"
    on_click:
      - close
```

## Config

### page_slots

```yaml
page_slots: [10-16, 19-25, 28-34]
```

Inventory slots used for paginated items. Same range/list format as item `slots`. These slots are filled with page items. All other slots are controlled by regular `items`.

### page_items

Items that fill the page slots. Defined like regular items but without `slot` or `slots` - their position is determined by `page_slots` and the current page.

```yaml
page_items:
  item_one:
    material: DIAMOND
    name: "<aqua>Item One"
  item_two:
    material: EMERALD
    name: "<green>Item Two"
```

Page items support all the same properties as regular items - actions, requirements, templates, etc.

### Placeholders

| Placeholder  | Description         |
|--------------|---------------------|
| `{page}`     | Current page number |
| `{max_page}` | Total page count    |

These work in titles, item names, and lore. If the title contains `{page}` or `{max_page}`, changing pages re-creates the inventory to update the title.

### Navigation

Use `prev_page` and `next_page` actions on regular items (not page items).

- `prev_page` does nothing on page 1
- `next_page` does nothing on the last page

```yaml
items:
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

Regular `items` (border, navigation, close button) stay fixed on every page. Only the `page_slots` area changes when navigating.

If you have 21 page slots and 50 page items:

- Page 1 shows items 1-21
- Page 2 shows items 22-42
- Page 3 shows items 43-50 (remaining slots are empty)

## Templates in Page Items

[Templates](Templates) work with page items:

```yaml
page_items:
  spawn:
    template: warp_item
    variables:
      icon: GRASS_BLOCK
      name: Spawn
      cmd: warp spawn
```

## See Also

- [Player List](Player-List) - Auto-generated paginated list of online players
- [Templates](Templates) - Reusable item definitions
