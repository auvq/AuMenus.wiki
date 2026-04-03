# Templates

Templates let you define a reusable item layout once, then use it across menus with different values. Template files go in `plugins/AuMenus/templates/`.

## Template File

`plugins/AuMenus/templates/shop_item.yml`:

```yaml
material: '{material}'
name: '{name}'
lore:
- ''
- '<white>Price: <gold>${price}'
- ''
- '<yellow>Click to purchase'
on_click:
- take_money: '{price}'
- console: 'give %player_name% {material} 1'
- msg: '<green>Purchased!'
- sound: entity.experience_orb.pickup
- refresh: ''
click_require:
  type: has_money
  amount: '{price}'
  deny: '<red>You need ${price}!'
```

Variables use `{variable_name}` syntax. They're replaced with values before the template is parsed.

## Using a Template

In your menu config, reference the template by filename (without `.yml`) and fill in the variables:

```yaml
items:
  diamond:
    template: shop_item
    slot: 10
    variables:
      material: DIAMOND
      name: '<aqua>Diamond'
      price: '500'
  emerald:
    template: shop_item
    slot: 11
    variables:
      material: EMERALD
      name: '<green>Emerald'
      price: '300'
```

## Override Behavior

Any key you set directly on the item overrides the template value. In the example above, `slot` is set on each item since each one goes in a different position.

You can override any template property:

```yaml
items:
  special_diamond:
    template: shop_item
    slot: 13
    variables:
      material: DIAMOND
      name: '<aqua>Premium Diamond'
      price: '1000'
    lore:
      - ''
      - '<gold>SALE - 50% OFF!'
      - '<white>Price: <gold>$1000'
      - ''
      - '<yellow>Click to purchase'
```

Here, the `lore` on the item overrides the template's lore entirely.

## Templates with Page Items

Templates work with both regular `items` and `page_items` in [paginated menus](Pagination):

```yaml
page_items:
  warp_spawn:
    template: warp_item
    variables:
      icon: GRASS_BLOCK
      warp_name: Spawn
      warp_cmd: spawn
  warp_nether:
    template: warp_item
    variables:
      icon: NETHERRACK
      warp_name: Nether
      warp_cmd: nether
```

## Shop Menu Example

A complete shop using templates:

`plugins/AuMenus/templates/buy_item.yml`:

```yaml
material: '{item}'
name: '{display}'
lore:
  - ''
  - '<white>Price: <gold>${cost}'
  - '<gray>Balance: <white>$%vault_eco_balance_formatted%'
  - ''
  - '<yellow>Click to buy'
update: true
on_click:
  - take_money: '{cost}'
  - console: 'give %player_name% {item} {qty}'
  - msg: '<green>Bought {qty}x {display}!'
  - sound: entity.experience_orb.pickup
  - refresh: ''
    delay: 2
click_require:
  type: has_money
  amount: '{cost}'
  deny: '<red>You need ${cost}! (Missing: ${remaining})'
```

`plugins/AuMenus/menus/shop.yml`:

```yaml
title: '<dark_gray>Shop'
command: shop
size: 27
update_interval: 20

items:
  border:
    material: GRAY_STAINED_GLASS_PANE
    name: ' '
    hide_tooltip: true
    slots: [0-9, 17-26]

  iron:
    template: buy_item
    slot: 11
    variables:
      item: IRON_INGOT
      display: '<white>Iron Ingot'
      cost: '50'
      qty: '1'

  gold:
    template: buy_item
    slot: 13
    variables:
      item: GOLD_INGOT
      display: '<gold>Gold Ingot'
      cost: '200'
      qty: '1'

  diamond:
    template: buy_item
    slot: 15
    variables:
      item: DIAMOND
      display: '<aqua>Diamond'
      cost: '500'
      qty: '1'
```
