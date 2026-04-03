# FAQ

## My menu command shows up as red / "Unknown command"

Dynamically registered commands may appear red in tab completion until the server restarts. The commands still work when typed. Restart the server after adding new menu commands for clean tab completion.

## MiniMessage or legacy color codes?

Both are supported and can be mixed:

- Legacy: `&a`, `&l`, `&#RRGGBB`
- MiniMessage: `<red>`, `<bold>`, `<gradient:#FF0000:#00FF00>`, `<rainbow>`

Legacy codes are converted to MiniMessage internally. MiniMessage is recommended for new menus. All item text has `<!italic>` prepended automatically to prevent Minecraft's default italic on custom names and lore.

## Does AuMenus support Folia?

Yes. The same jar works on both Paper and Folia. Player operations use the player scheduler, console commands use the global scheduler, and async tasks (head fetching, placeholder resolution) use the async scheduler.

## Is PlaceholderAPI required?

No. [Built-in placeholders](Placeholders) cover common values (name, health, level, world, etc.). PAPI is optional and adds external expansion support plus AuMenus-specific placeholders.

## Is Vault required?

No. Vault is optional. Without it, economy actions (`take_money`, `give_money`), economy requirements (`has_money`), and permission actions (`give_perm`, `take_perm`) are disabled silently.

## Items show as red stained glass with "Config Error"

The item failed to load. Error details are in the lore and console log. Common causes:

- Invalid material name
- Slot out of range
- Bad enchantment format (should be `name;level`)
- Bad RGB format (should be `R,G,B`)

The rest of the menu still loads. Fix the broken item and `/am reload`.

## How do I make an item show only for certain players?

Use `view_require` with `priority`. See [Requirements](Requirement-Types).

```yaml
vip_item:
  material: NETHER_STAR
  slot: 13
  priority: 0
  view_require:
    perm: group.vip

default_item:
  material: PAPER
  slot: 13
  priority: 1
```

The first item whose `view_require` passes is shown. Items without `view_require` act as the fallback.

## How do I update items with live data?

Set `update_interval` on the menu, `update: true` on the item, and use placeholders in name/lore.

```yaml
update_interval: 20

items:
  balance:
    material: GOLD_INGOT
    slot: 4
    name: "<gold>Balance"
    lore:
      - "<white>$%vault_eco_balance_formatted%"
    update: true
```

## How do I open a menu from another plugin?

```java
AuMenusAPI.openMenu(player, "shop");
```

Or from the console/command blocks: `/am open shop PlayerName`

See the [Developer API](Developer-API) for more.

## What inventory types are supported?

`CHEST`, `BARREL`, `ENDER_CHEST`, `SHULKER_BOX`, `HOPPER`, `DISPENSER`, `DROPPER`, `FURNACE`, `BLAST_FURNACE`, `SMOKER`, `BREWING`, `WORKBENCH`, `ANVIL`.

## Can I use AuMenus menus on signs or NPCs?

AuMenus doesn't handle sign/NPC interactions directly. Use another plugin (like Citizens or Interact) to run `/am open <menu>` on interaction.
