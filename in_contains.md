## Brief

Determines whether a given collection contains a value

## Arguments

| Argument      | Description          |
|---------------|----------------------|
| `IEnumerable` | Collection to check. |
| `object`      | Item to look for.    |

## Returns

`bool` - True if collection does contain an item.

## Example

Given a variable: `fruits` = ['apple', 'banana', 'orange']

```
contains(%fruits%, 'apple')
```

### Output
```
True
```