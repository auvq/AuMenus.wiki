# Expressions

The `javascript` (or `expression`) requirement type lets you write multiple conditions in a single check. Placeholders are resolved before evaluation.

```yaml
click_require:
  type: javascript
  expression: '"%some_placeholder%" == "yes" && %player_level% >= 5 && %balance% > 0'
  deny: "&cRequirements not met!"
```

This is useful when you need a complex condition to count as one check for `minimum` counting.

## Operators

### Comparison

`==`, `!=`, `>`, `<`, `>=`, `<=`, `===`, `!==`

### Logic

- `&&` - all conditions must pass (AND)
- `||` - any group can pass (OR)
- `(parentheses)` - grouping for complex logic
- `!` prefix - negation

## String Methods

```yaml
expression: '"%player_name%".contains("Steve")'
expression: '"%player_name%".startsWith("A")'
expression: '"%player_name%".endsWith("_alt")'
expression: '"%player_name%".equalsIgnoreCase("notch")'
expression: '"%player_name%".length() >= 3'
expression: '"%some_value%".isEmpty()'
```

## Values

- Quoted strings: `"value"` or `'value'`
- Numbers: `123`, `45.6`
- Booleans: `true`, `false`
- PAPI placeholders: resolved before the expression runs

## Examples

Simple AND chain:

```yaml
type: javascript
expression: '%has_permission_vip% == true && %player_level% >= 10'
```

OR groups:

```yaml
type: javascript
expression: '%player_world% == "world" || %player_world% == "world_nether"'
```

Grouped logic:

```yaml
type: javascript
expression: '(%credits% >= 100 && %level% > 5) || %rank% == "admin"'
```

Negation:

```yaml
type: javascript
expression: '!(%player_is_banned% == true) && %player_level% > 0'
```

## Migrating from DeluxeMenus

DeluxeMenus uses a Nashorn JavaScript engine for expressions. AuMenus does not run real JavaScript, but it supports the same comparison and logic patterns that DM users typically write. Simple `&&` / `||` chains with `==`, `!=`, `>`, `<` comparisons work the same way.

If your DM expression uses actual JavaScript functions or methods beyond what's listed above, you'll need to rewrite it using AuMenus requirement types instead.
