Returns specific data about the currently active TRP profile.

```Lua
TRP3_API.profile.getData(fieldPath, profileRef)
```

## Arguments

- `fieldPath`: Path to the desired data within the TRP profile, see [Profile Structure](profile).
- `profileRef`: [Optional] profileID or profileName | Uses [[getPlayerCurrentProfile]] if no profileRef is defined.

## Returns

- `data`: A reference to the requested data.

## Example

You can use this method to get the "currently" section of your profile. To better understand the path variable, see [Profile Structure](profile).

```Lua
local path = "player/character"
local currently = TRP3_API.profile.getData(path).CU

print(currently)
```
