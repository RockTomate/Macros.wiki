## Brief

Gets a specific item from an array from a given index.

## Arguments

| Argument      | Description        |
|---------------|--------------------|
| `IEnumerable` | Target collection  |
| `int`         | Index of an item   |

## Returns

`object` - an item at a specified index of a collection.

## Example

Given a variable: `fruits` = ['apple', 'banana', 'orange']

```
get(%fruits%, 2)
```

### Output
```
orange
```