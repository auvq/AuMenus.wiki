# Target Player

Menus with `allow_target_player: true` can resolve placeholders against a different player. The menu opens for the sender, but all PAPI placeholders and `{target}` resolve for the specified player.

## Config

```yaml
title: 'Stats - {target}'
command: stats
allow_target_player: true
target_player_arg: true
size: 27
```

| Key | Default | Description |
|-----|---------|-------------|
| `allow_target_player` | `false` | Enable target player support |
| `target_player_arg` | `false` | Allow the first argument to be the target name (without `-p:` prefix) |
| `allow_offline_target` | `false` | Allow targeting offline players |

## Usage

There are two ways to specify the target:

### Direct argument (requires `target_player_arg: true`)

```
/stats Steve
/profile Notch
```

### Flag (works with any `allow_target_player` menu)

```
/stats -p:Steve
/am open stats -p:Notch
```

Both forms work when `target_player_arg` is enabled. Tab completion suggests online player names.

## Example Menu

```yaml
title: '<dark_gray>{target} - Stats'
command: stats
allow_target_player: true
target_player_arg: true
size: 27

items:
  head:
    material: "head-{target}"
    slot: 4
    name: "<yellow>{target}"
    lore:
      - ""
      - "<gray>Level: <white>%player_level%"
      - "<gray>Health: <white>%player_health%/%player_max_health%"
      - "<gray>World: <white>%player_world%"
    update: true

  balance:
    material: GOLD_INGOT
    slot: 13
    name: "<gold>Economy"
    lore:
      - ""
      - "<gray>Balance: <white>$%vault_eco_balance_formatted%"
    update: true
```

Running `/stats Notch` opens a stats menu where all placeholders show Notch's data, not the viewer's.

## Global Defaults

Both options can be set globally in `config.yml`:

```yaml
default_allow_target_player: false
default_allow_offline_target: false
```

Per-menu settings override the global defaults.

## Offline Targets

By default, only online players can be targeted. Add `allow_offline_target: true` for offline players, but be aware that most PAPI placeholders won't resolve for offline players.

```yaml
allow_target_player: true
allow_offline_target: true
```
