This a list app, that looks like a "to do list". At least, that's what R* uses it for. Color scheme is hardcoded by Rockstar, can't change it.
Requires buttons.

## How to create the app:
```lua
--[[from homepage]]
TriggerEvent('scalePhone.BuildHomepageApp', appID, "todoList", appName, appIcon, appNotifications, openEvent, "scalePhone.GoToHomepage", {})

--[[from different app / hidden app]]
TriggerEvent('scalePhone.BuildApp', appID, "todoList", appName, appIcon, appNotifications, openEvent, backEvent, data)
```

## App Params:
* appID = any = unique app id
* appName = string = Name of the app (shows as header on homepage)
* appIcon = integer = Icon id for the app. Only shown on homepage
* appNotification = integer = Notification number that shows in the corner of app icon. Only used on homepage
* openEvent = string = name of the event that will be triggered when the app is opened.
* backEvent = string = name of the event that will be triggered when the user TRIES to hit the back button on the phone. (this handles moving back on menues)
* data = any/array = various data needed for events. It's loaded as only param for backEvent

## How to add buttons:
```lua
local logT = {title = "Item title", text = "short text", procent = 50, event = 'selectEvent', eventParams = {}}
TriggerEvent('scalePhone.BuildAppButton', appID, logT, TopOrBottom, -1)
--[[notes
on 'BuildAppButton', -1 references a param that overrides an existing button. -1 = "don't use that". 0, 1, 2, etc will override that button.

'selectEvent' clientside event will be triggered when you the user selects (Enter by default) this button. eventParams will be used as the only variable of the event.
]]--
```

## Screenshot:
![todo list](https://i.gyazo.com/97043072b372d7e5bdd8fcd972fd61a3.png)