This app allows you to view messages sent by contacts (or regular text).
App doesn't have buttons, but it needs specific data.

## How to create the app:
```lua
--[[from different menu / hidden app]]
TriggerEvent('scalePhone.BuildApp', appID, "todoView", appName, 0--[[todo list = 12]], 0, openEvent, backEvent, data)
```

## How to build todoView data:
```lua
local data = {title = "To Do Title", line1 = "short string", line2 = "short string", footer = "long string"}
TriggerEvent('scalePhone.BuildToDoView', data, appID)
```

## Screenshot:
TODO