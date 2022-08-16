Allows your function to listen for TRP3 events

```lua
TRP3_API.events.listenToEvent(event, handler, handlerID)
```

## Arguments

- `event`: string, see [events](events)
- `handler`: function
- `handlerID`: string

## Returns

- `eventDispatcher`

## Example

Register a custom function to run whenever a TRP3 event is fired

```lua
local eventsAPI = TRP3_API.events

local function helloWorld()
    print("Profile Updated!")
end

local eventToTrack = "REGISTER_DATA_UPDATED"
local handlerID = "myHandler"

local callback = eventsAPI.listenToEvent(eventToTrack, helloWorld(), handlerID)
```