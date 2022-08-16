Creates a new TRP3 profile with the given name.

```Lua
TRP3_API.profile.createProfile(profileName)
```

## Arguments

- `profileName`: The name to use for the new profile.

## Returns

- `profile`: The newly created TRP3 profile.

## Example

Creating a new profile with the name "Ghost"

```lua
local myProfileName = "Ghost"
local myProfile = TRP3_API.profile.createProfile(myProfileName)

print(myProfile)
```