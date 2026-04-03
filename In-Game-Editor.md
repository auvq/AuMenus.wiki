# In-Game Editor

AuMenus includes a visual editor for arranging items in menus without editing YAML.

## Usage

Create a new menu and open the editor:

```
/am create <name> <size>
```

Edit an existing menu:

```
/am editor <menu>
```

Permission: `aumenus.admin`

## How It Works

1. The editor opens as a normal inventory showing current items
2. Move items between slots by clicking and dragging, or place items from your inventory
3. Closing the editor saves changes to the YAML file and reloads the menu

Existing items (loaded from config) keep all their configuration - only slot positions update. New items placed from your inventory are saved with basic properties only (material, name, lore, amount, slot). Cleared slots are removed from config.

## What It's For

The editor is best for:

- Quickly laying out a new menu's slot positions
- Rearranging items without counting slot numbers
- Previewing how items look in the menu

## Limitations

- Only handles slot positioning. Configure actions, requirements, and other properties in the YAML file.
- New items from your inventory capture only basic properties (material, plain text name/lore, amount).
- Does not support editing page items for paginated menus.
- One editor per menu at a time.

## Workflow

A typical workflow:

1. `/am create shop 27` - creates the file and opens the editor
2. Place items from your inventory into the slots you want
3. Close the inventory to save
4. Open `plugins/AuMenus/menus/shop.yml` and add actions, requirements, lore, etc.
5. `/am reload` to load your changes
