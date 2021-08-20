This app allows you to view text for "todo" style items.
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
![todo viewer](https://i.gyazo.com/ef244de87f060c915422e84adf9c1ffd.png)