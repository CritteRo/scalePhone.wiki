This app let's you see the contact that you might want to call. It sort-of works as a player card too, but it's clearly designed for calling.
It doesn't have buttons, but you need to build the data.

## How to create the app:
```lua
local data = {contact = "Contact Name", pic = "mugshot or CHAR_PIC", status = "phone status? 'Call Ended' / 'Calling'", canAnswer = false --[[or true]], selectEvent = "event"-[[used only if canAnswer == true]]}
TriggerEvent('scalePhone.BuildApp', appID, "callscreen", appName, 0, 0, openEvent, backEvent, data)
--[[notes
this menu will set the phone status as data.status.."\n"..wait, where 'wait' is a timer starting at 00:00 when the menu opens up.
]]--
```

## How to add the data:
```lua
local data = {contact = "Contact Name", pic = "mugshot or CHAR_PIC", status = "phone status? 'Call Ended' / 'Calling'", canAnswer = false --[[or true]], selectEvent = "event"-[[used only if canAnswer == true]]}
TriggerEvent('scalePhone.BuildCallscreenView', data, appID)
```

## Screenshot:
![callscreen](https://forum.cfx.re/uploads/default/original/4X/d/d/7/dd792687ec5691b4058fe84bcd66ffb88d7a2ebf.png)