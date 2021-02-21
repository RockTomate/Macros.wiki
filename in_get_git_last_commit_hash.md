## Brief

Returns hash of the latest commit of a given Git repository.

## Arguments

| Argument      | Description                                                                             |
|---------------|-----------------------------------------------------------------------------------------|
| `string`      | Path to the Git repository. |

## Returns

`string` - commit hash.

## Example
```
get_git_last_commit_hash("C:/Path/To/Correct/Git/Repository/Directory")
```

### Output
```
fbbf816046bd1dd6f076d35e051fed07964d5add
```