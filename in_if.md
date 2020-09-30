## Brief

Returns the choice between 2 objects depending on a boolean value.

## Arguments

| Argument     | Description                              |
|--------------|------------------------------------------|
| `bool`       | Boolean that determines which of the other parameters to return. |
| `object`     | Parameter that will be returned if boolean is `true`. |
| `object`     | Parameter that will be returned if boolean is `false`. |

## Returns

`object` - Returned object depending on the boolean value.

## Example
```
if(true, "Foo", "Bar")
```

### Output
```
"Foo"
```