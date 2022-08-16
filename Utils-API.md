TRP3 Utilities API found [here](https://github.com/Total-RP/Total-RP-3/blob/main/totalRP3/core/impl/utils.lua)

```lua
local utils = TRP3_API.utils
```

### Functions

#### Logging

```lua
local logger = TRP3_API.utils.log
```

- [log](log)

#### Messaging

```lua
local messaging = TRP3_API.utils.message
```

- [displayMessage](displayMessage)

#### Tables

```lua
local tables = TRP3_API.utils.table
```

- [dump](tableDump)
- [copy](tableCopy)
- [size](tableSize)
- [remove](tableRemove)
- [keys](tableKeys)
- [getTempTable](tableGetTempTable)
- [releaseTempTable](tableReleaseTempTable)

#### Strings

```lua
local stringUtils = TRP3_API.utils.str
```

- [match](strMatch)
- [generateID](strGenerateID)
- [unitInfoToID](strUnitInfoToID)
- [unitIDtoInfo](strUnitIDtoInfo)
- [companionIDtoInfo](strCompanionIDtoInfo)
- [getUnitID](strGetUnitID)
- [getUnitDataFromGUIDDirect](strGetUnitDataFromGUIDDirect)
- [getUnitDataFromGUID](strGetUnitDataFromGUID)
- [getUnitNPCID](strGetUnitNPCID)
- [getGuildName](strGetGuildName)
- [getGuildRank](strGetGuildRank)
- [getRace](strGetRace)
- [getClass](strGetClass)
- [getFaction](strGetFaction)
- [texture](strTexture)
- [icon](strIcon)
- [getIconTexture](strGetIconTexture)
- [color](strColor)
- [emptyToNil](strEmptyToNil)
- [nilToEmpty](strNilToEmpty)
- [buildZoneText](strBuildZoneText)
- [safeMatch](strSafeMatch)
- [sanitize](strSanitize)
- [crop](strCrop)
- [convertSpecialChars](strConvertSpecialChars)

#### GUID

```lua
local guidUtils = TRP3_API.utils.guid
```

- [GUID_TYPES](guidTypes) - constants
- [getUnitType](getUnitType)
- [isAPlayerGUID](isAPlayerGUID)

#### Math

```lua
local mathUtils = TRP3_API.utils.math
```

- [incrementNumber](incrementNumber)
- [lerp](lerp)
- [round](round)