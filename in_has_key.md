## Brief

Determines whether a given EditorPrefs key exists.

## Arguments

| Argument      | Description                  |
|---------------|------------------------------|
| `string`      | Name of the key to look for. |

## Returns

`bool` - True if EditorPrefs of given key exists.

## Example
```
has_key('key_that_does_not_exist')
```

### Output
```
False
```