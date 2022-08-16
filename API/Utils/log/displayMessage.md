Displays a message

```lua
TRP3_API.utils.message.displayMessage(message, messageType, noPrefix, chatFrameIndex)
```

## Arguments

- `message`: string, message to display
- `messageType`: [Optional] message.type
  - `CHAT_FRAME` = 1
  - `ALERT_POPUP` = 2
  - `RAID_ALERT` = 3
  - `ALERT_MESSAGE` = 4
- `noPrefix`: [Optional] bool, send message with or without prefix
- `chatFrameIndex`: [Optional] int, chatFrameIndex

## Example

Display a message

```lua
local messageAPI = TRP3_API.utils.message
local message = "Ghost was here"

messageAPI.displayMessage(message)
```