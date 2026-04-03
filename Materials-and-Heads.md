# Materials & Heads

The `material` key determines what item is displayed. AuMenus supports standard materials, player heads, third-party custom items, and equipment slots.

## Standard Materials

```yaml
material: DIAMOND_SWORD
material: GOLD_INGOT
material: STONE
```

Any [Bukkit Material name](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).

## Player Heads

```yaml
material: "head-Notch"
material: "head-%player_name%"
```

Player head by name. Supports placeholders for dynamic heads.

## Base64 Heads

```yaml
material: "basehead-eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA..."
```

Head from a base64-encoded skin texture. You can find these on sites like [minecraft-heads.com](https://minecraft-heads.com/) - look for the "Value" field in the "Other" section.

## Texture ID Heads

```yaml
material: "texture-b1dd4ff419a91472bf9b620321393332eba399e5628b534e95cfab39a517"
```

Head from a Minecraft texture ID. This is the hash from the texture URL (`textures.minecraft.net/texture/<id>`).

## Placeholder Material

```yaml
material: "placeholder-%some_material_placeholder%"
```

Resolves a PlaceholderAPI placeholder to a material name at render time. The placeholder must return a valid Bukkit material name.

## Third-Party Items

These require the respective plugin to be installed. If the plugin is missing, a warning is logged and a stone block is shown instead.

### HeadDatabase

```yaml
material: "hdb-12345"
```

Head by [HeadDatabase](https://headdb.org) ID. Browse heads at https://minecraft-heads.com or in-game with `/hdb`.

### ItemsAdder

```yaml
material: "itemsadder-namespace:item_name"
```

Custom item from [ItemsAdder](https://www.spigotmc.org/resources/itemsadder.73355/). Format: `itemsadder-` followed by the namespace:name.

### Oraxen

```yaml
material: "oraxen-custom_sword"
```

Custom item from [Oraxen](https://www.spigotmc.org/resources/oraxen.72448/). Format: `oraxen-` followed by the item ID.

### Nexo

```yaml
material: "nexo-custom_armor"
```

Custom item from [Nexo](https://www.spigotmc.org/resources/nexo.81070/). Format: `nexo-` followed by the item ID.

## Equipment Slots

Display items from the player's equipment:

```yaml
material: main_hand
material: off_hand
material: armor_helmet
material: armor_chestplate
material: armor_leggings
material: armor_boots
```

These show whatever the player is currently wearing or holding. Use `lore_append_mode` to control how your lore interacts with the item's existing lore. See [Basic Items](Basic-Items) for `lore_append_mode` options.

## Special Materials

```yaml
material: water_bottle
material: air
```

`water_bottle` displays a water bottle item. `air` displays nothing (empty slot).
