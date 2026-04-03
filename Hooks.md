# Hooks

AuMenus hooks into other plugins when they're installed. All hooks are optional. The plugin works fully standalone without any of them.

When a hooked plugin is detected on startup, you'll see a message in console. If it's not installed, the features that depend on it are skipped silently.

## Vault

Enables economy and permission features.

- `has_money` [requirement type](Requirement-Types)
- `take_money` and `give_money` [actions](Action-Types)
- `give_perm` and `take_perm` actions
- `%vault_eco_balance%` and related PAPI placeholders (requires PlaceholderAPI too)

## PlaceholderAPI

Enables external placeholder resolution in menu titles, item names, lore, and requirement configs.

- Any `%placeholder%` from any PAPI expansion works in menu configs
- AuMenus registers its own expansion with the `aumenus` prefix (see [Placeholders](Placeholders))
- Placeholders refresh on the `update_interval` tick for items with `update: true`

## HeadDatabase

Enables custom player heads by HeadDatabase ID.

```yaml
material: "hdb-12345"
```

Browse heads at [minecraft-heads.com](https://minecraft-heads.com/) or in-game with HeadDatabase's `/hdb` command. The number is the head ID from the database.

## ItemsAdder

Enables custom items from ItemsAdder.

```yaml
material: "itemsadder-namespace:item_name"
```

The format is `itemsadder-` followed by the ItemsAdder item ID (namespace:name).

## Oraxen

Enables custom items from Oraxen.

```yaml
material: "oraxen-custom_sword"
```

The format is `oraxen-` followed by the Oraxen item ID.

## Nexo

Enables custom items from Nexo.

```yaml
material: "nexo-custom_armor"
```

The format is `nexo-` followed by the Nexo item ID.

## Missing Hooks

If a material prefix is used but the hook plugin isn't installed (e.g. `hdb-12345` without HeadDatabase), AuMenus logs a warning and shows a stone block instead. The rest of the menu loads normally.
