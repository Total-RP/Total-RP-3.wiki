Dumps a table to chat 

```lua
TRP3_API.utils.table.dump(table, withCount)
```

## Arguments

- `table`: A lua table
- `withCount`: [Optional] bool, whether or not to print the size of the table

## Example

Dumps your current profile to chat

```lua
local tables = TRP3_API.utils.table
local tb = TRP3_API.profile.getPlayerCurrentProfile()

tables.dump(tb)
```