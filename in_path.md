## Brief

Resolves path with a wildcard in it.

## Arguments

| Argument      | Description         |
|---------------|---------------------|
| `string`      | Path to to resolve. |

## Returns

`string[]` - Array of resolved paths

## Example

Given the following project structure:

```
Assets/
├── Scenes/
│   ├── scene1.unity
│   ├── scene2.unity
│   ├── scene3.unity
│   └── scene4.unity
└── Scripts/
    ├── PlayerController.cs
    ├── EnemyController.css
    └── InventoryManager.cs
```
Formula
```
path('%AssetsDir%/*.cs, true)
```

### Output (if contents printed out)
```
Assets/PlayerController.cs
Assets/EnemyController.cs
Assets/InventoryManager.cs
```