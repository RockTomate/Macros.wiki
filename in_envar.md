## Brief

Retrieves a value of an environment variable.

## Arguments

| Argument     | Description                              |
|--------------|------------------------------------------|
| `string`     | Name of the environment variable. |

## Returns

`string` - Value of an environment variable.

## Example

Given that a machine has an environment variable `ACCOUNT_USERNAME` with a value of `Heavy_Weapons_Guy`.

```
envar("ACCOUNT_USERNAME")
```

### Output
```
"Heavy_Weapons_Guy"
```