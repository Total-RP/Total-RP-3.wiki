The TRP3 player profiles API, found [here](https://github.com/Total-RP/Total-RP-3/blob/main/totalRP3/core/impl/profiles.lua).

```Lua
local profilesAPI = TRP3_API.profile;
```

See more about the profile structure [here](profile).

## Common Arguments

- `profileID`: A unique ID created by TRP3
- `profileName`: A player-chosen name for the given profile
- `fieldPath`: Path used to access data within a TRP3 profile, see [profile structure](profile).

## Functions

- [[getDefaultProfile]]
- [[getData]]
- [[getProfiles]]
- [[getProfileByID]]
- [[isProfileNameAvailable]]
- [[duplicateProfile]]
- [[createProfile]]
- [[editProfile]]
- [[deleteProfile]]
- [[getPlayerCurrentProfileID]]
- [[getPlayerCurrentProfile]]
- [[getPlayerCharacter]]