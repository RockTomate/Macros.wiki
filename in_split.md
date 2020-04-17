## Brief

Splits a string and puts contents into a collection.

## Arguments

| Argument      | Description                                 |
|---------------|---------------------------------------------|
| `string`      | String that will be split                   |
| `string`      | Character(s) a string will be separated by  |

## Returns

`IEnumerable<string>` - collection of split strings.

## Example
```
split('this;is;pretty;neat', ';')
```

### Output (if contents printed out)
```
this
is
pretty
neat
```