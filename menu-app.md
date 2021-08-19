The menu app is the most generic app on the phone, but probably the most important too. It's a simple list menu, built the same way I build all my menus.
Requires buttons(of course)

## How to create the app
```lua
--[[from homepage]]
TriggerEvent('scalePhone.BuildHomepageApp', appID, "menu", appName, appIcon, appNotification, openEvent, "scalePhone.GoToHomepage", {})

--[[from other app / hidden app]]
TriggerEvent('scalePhone.BuildApp', appID, "menu", appName, appIcon, appNotification, openEvent, backEvent, data)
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
TriggerEvent('scalePhone.BuildAppButton', appID, {text = "buttonText", event = "selectEvent", eventParams = {}}, TopOrBotton, -1)
--[[notes
"selectEvent" is the event that will trigger when you select this button. eventParams will be passed as the only param.
"TopOrBottom" is a bool variable. true = button will be added at the top of the list, false = bottom of the list.
"-1" is a row override. -1 = don't use. 0 = first list item, 1 and up = the rest. I don't recommend using it, at the moment.
]]
```

## Screenshot:
![menu](https://forum.cfx.re/uploads/default/original/4X/1/f/f/1ff76705b2bf53be0e94a15742eaee6ad38f7cf3.png)