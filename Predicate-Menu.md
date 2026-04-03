# Predicate Menu

A predicate menu doesn't display its own inventory. Instead, it evaluates a condition and redirects the player to one of two menus based on the result.

This is useful when you want a single command to open different menus depending on a player's state - like VIP vs regular shop, or different UIs based on a quest flag.

## Example

```yaml
command: shop
predicate:
  type: has_permission
  permission: group.vip
  pass: vip_shop
  fail: regular_shop
```

When a player runs `/shop`:

1. AuMenus checks if they have the `group.vip` permission
2. If yes, opens the `vip_shop` menu
3. If no, opens the `regular_shop` menu

The `vip_shop` and `regular_shop` are separate menu files in `plugins/AuMenus/menus/`.

## Config Format

```yaml
predicate:
  type: <requirement_type>
  # ... requirement-specific config keys ...
  pass: <menu_name>
  fail: <menu_name>
```

| Key | Required | Description |
|-----|----------|-------------|
| `type` | Yes | Any [requirement type](Requirement-Types) |
| `pass` | Yes | Menu to open if the check passes |
| `fail` | Yes | Menu to open if the check fails |

All other keys in the `predicate` section are passed as the requirement config. So for `has_permission`, you add `permission`. For `has_money`, you add `amount`. Same keys as the requirement type expects.

## More Examples

### Route by balance

```yaml
command: shop
predicate:
  type: has_money
  amount: 10000
  pass: premium_shop
  fail: budget_shop
```

### Route by meta value

```yaml
command: quest
predicate:
  type: has_meta
  key: tutorial_complete
  meta_type: BOOLEAN
  value: "true"
  pass: quest_board
  fail: tutorial_menu
```

### Route by expression

```yaml
command: hub
predicate:
  type: javascript
  expression: '%player_level% >= 30'
  pass: advanced_hub
  fail: beginner_hub
```

## Chain Depth

Predicate menus can chain - the `pass` or `fail` menu can itself be a predicate menu. AuMenus limits this to 5 levels deep to prevent infinite loops. If the chain exceeds 5, a warning is logged and the menu doesn't open.

## Notes

- The predicate menu file doesn't need `title`, `size`, or `items`. It only needs the `predicate` section (and optionally `command`).
- `open_require`, `on_open`, and other menu options still work on the predicate menu itself. Open requirements are checked before the predicate evaluates.
- Arguments passed to the predicate menu carry through to the target menu.
