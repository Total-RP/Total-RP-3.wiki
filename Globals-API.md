Allows developers to interact with the global variables of TRP3

## Tables

```lua
local globals = TRP3_API.globals -- stores the global variables and addon information
local relationString = TRP3_API.globals.RELATIONS -- a list of backwards-compatible relationship IDs
local relationOrder = TRP3_API.globals.RELATIONS_ORDER -- defines a logical ordering for relations
```

The globals table can be found [here](https://github.com/Total-RP/Total-RP-3/blob/37e889db164ab9a0722b54e600bfea60c9dbca57/totalRP3/core/impl/globals.lua#L36)