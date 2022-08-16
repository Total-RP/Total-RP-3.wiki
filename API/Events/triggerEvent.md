Triggers a TRP3 event

```lua
TRP3_API.events.fireEvent(event, ...)
```

## Arguments

- `event`: event string, see [events](events)
- `...`: args for each event are defined in [events](events)

## Example

Trigger the "CONFIGURATION_CHANGED" event

```lua
local event = "CONFIGURATION_CHANGED"

TRP3_API.events.fireEvent(event)
```