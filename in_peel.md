## Brief

Returns a value of a field/property associated with an object by name. This method uses reflection, and, therefore, can be performance intensive if used a lot.

## Arguments

| Argument      | Description                                                                             |
|---------------|-----------------------------------------------------------------------------------------|
| `object`       | Object from which data will be extracted. |
| `string`       | Name of the field/property that's associated with the object. |

## Returns

`object` - value of extracted field/property.

## Example
```
peel("Hello World", Length)
```

### Output
```
11
```

### Explanation

The first argument "Hello World" is of `System.String` type, which has a property named `Length`, which returns an exact length of the "Hello World" string, which is 11 (including whitespace).