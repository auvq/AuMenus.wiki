# Meta System

AuMenus stores persistent player data using Bukkit's PersistentDataContainer (PDC). Values survive server restarts.

## Data Types

`STRING`, `INTEGER`, `LONG`, `DOUBLE`, `BOOLEAN` (stored as STRING internally).

## Meta Actions

Use the `meta` action type in menu configs:

```yaml
- meta: set coins INTEGER 100
- meta: add coins INTEGER 50
- meta: subtract coins INTEGER 10
- meta: switch notifications BOOLEAN
- meta: remove coins
```

| Operation | Description |
|-----------|-------------|
| `set` | Assign a value |
| `add` | Add to a numeric value (starts at 0 if unset) |
| `subtract` | Subtract from a numeric value |
| `switch` | Toggle a boolean (defaults to switching from `false` to `true`) |
| `remove` | Delete the key. Only needs the key name. |

## Meta Commands

```
/am meta Steve set coins INTEGER 100
/am meta Steve add coins INTEGER 50
/am meta Steve subtract coins INTEGER 10
/am meta Steve switch vip BOOLEAN
/am meta Steve get coins INTEGER
/am meta Steve remove coins INTEGER
/am meta Steve list
```

See [Commands](Commands-and-Permissions) for full `/am meta` syntax.

## Meta in Placeholders

With PlaceholderAPI installed, you can read meta values anywhere:

```yaml
# Basic - returns empty string if not set
lore:
  - "Coins: %aumenus_meta_coins_INTEGER%"

# With default value
lore:
  - "Coins: %aumenus_meta_coins_INTEGER_0%"

# Check if key exists
view_require:
  type: string_equals
  input: "%aumenus_meta_has_value_vip%"
  output: "true"
```

## Meta in Requirements

```yaml
click_require:
  checks:
    quest_done:
      type: has_meta
      key: "quest_complete"
      meta_type: BOOLEAN
      value: "true"
      deny:
        - msg: "&cComplete the quest first!"
```

Omit `value` to check existence only:

```yaml
click_require:
  checks:
    has_coins:
      type: has_meta
      key: "coins"
      meta_type: INTEGER
      deny:
        - msg: "&cYou haven't earned any coins yet!"
```

## Example: Toggle Setting

```yaml
items:
  toggle_notifications:
    material: BELL
    slot: 22
    name: "&bNotifications"
    lore:
      - "&7Status: %aumenus_meta_notifications_BOOLEAN_true%"
    update: true
    on_click:
      - meta: switch notifications BOOLEAN
      - refresh
```

Each click flips the boolean. The lore updates to show the current state.

## Example: Currency System

```yaml
items:
  balance:
    material: GOLD_INGOT
    slot: 4
    name: "<gold>Balance"
    lore:
      - "<white>Coins: %aumenus_meta_coins_INTEGER_0%"
    update: true

  earn:
    material: EMERALD
    slot: 12
    name: "<green>Earn 10 Coins"
    on_click:
      - meta: add coins INTEGER 10
      - msg: "<green>+10 coins!"
      - sound: entity.experience_orb.pickup
      - refresh

  spend:
    material: REDSTONE
    slot: 14
    name: "<red>Spend 50 Coins"
    on_click:
      - meta: subtract coins INTEGER 50
      - msg: "<red>-50 coins!"
      - refresh
    click_require:
      checks:
        has_enough:
          type: has_meta
          key: coins
          meta_type: INTEGER
          value: "50"
          deny:
            - msg: "<red>You need at least 50 coins!"
```
