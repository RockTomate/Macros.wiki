## Brief

Returns contents of a text file.

## Arguments

| Argument      | Description            |
|---------------|------------------------|
| `string`      | Path of a file to read |

## Returns

`string` - contents of a text file.

## Example

Given the following text file located at `C:/Path/To/shopping_list.txt`:

```
Shopping List:
- apples
- bananas
- oranges
```

Formula
```
read('C:/Path/To/shopping_list.txt')
```

### Output
```
Shopping List:
- apples
- bananas
- oranges
```