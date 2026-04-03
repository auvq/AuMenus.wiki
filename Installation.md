# Installation

## Requirements

- Paper or Folia 1.21.1 or newer
- Java 21+

No other plugins are required. Vault, PlaceholderAPI, and other integrations are optional.

## Setup

1. Download the latest `AuMenus.jar` from [BuiltByBit](https://builtbybit.com/resources/aumenus.100035/)
2. Drop it into your server's `plugins/` folder
3. Restart the server

That's it. AuMenus creates its config and an example menu on first start.

## File Structure

After first launch, your `plugins/AuMenus/` folder looks like this:

```
plugins/AuMenus/
  config.yml              # Main plugin config
  menus/                  # Menu files go here
    example.yml           # Example menu
  templates/              # Reusable item templates
```

Each `.yml` file in `menus/` is a separate menu. The file name (without `.yml`) becomes the menu name.

## Optional Plugins

| Plugin | What it adds |
|--------|-------------|
| [Vault](https://www.spigotmc.org/resources/vault.34315/) | Economy actions (`take_money`, `give_money`) and permission actions |
| [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | External placeholder support (`%vault_eco_balance%`, etc.) |
| [HeadDatabase](https://www.spigotmc.org/resources/head-database.14280/) | Custom heads by ID (`hdb-12345`) |
| [ItemsAdder](https://www.spigotmc.org/resources/itemsadder.73355/) | Custom items (`itemsadder-namespace:item`) |
| [Oraxen](https://www.spigotmc.org/resources/oraxen.72448/) | Custom items (`oraxen-item_id`) |
| [Nexo](https://www.spigotmc.org/resources/nexo.81070/) | Custom items (`nexo-item_id`) |

If a hooked plugin is missing, features that depend on it are silently skipped. No errors, no crashes.

## Next Steps

Head to [Your First Menu](Your-First-Menu) to create a working menu.
