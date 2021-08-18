The contacts list app helps you add...well...contacts, in a list menu.
List items contains the name of the contact, and a mugshot / notification-character picture.

## How to create it:
```lua
--[[from homepage]]
TriggerEvent('scalePhone.BuildHomepageApp', appID, "contacts", appName, appIcon--[[5 = contacts]], appNotifications, openEvent, "scalePhone.GoToHomepage", {})

--[[from a different app / hidden app]]
TriggerEvent('scalePhone.BuildApp', appID, "contacts", appName, 0, 0, openEvent, backApp, data)
```

## App Params:
* appID = any = unique app id
* appName = string = Name of the app (shows as header on homepage)
* appIcon = integer = Icon id for the app. Only shown on homepage
* appNotification = integer = Notification number that shows in the corner of app icon. Only used on homepage
* openEvent = string = name of the event that will be triggered when the app is opened.
* backEvent = string = name of the event that will be triggered when the user TRIES to hit the back button on the phone. (this handles moving back on menues)
* data = any/array = various data needed for events. It's loaded as only param for backEvent

## How to create buttons:
```lua
local contact = {name = "Contact Name", pic = "Mugshot or CHAR_PIC", isBot = false--[[or true]], event = "selectEvent", eventParams = {data1 = "any"--[[any data here]]}}
TriggerEvent('scalePhone.BuildAppButton', appID, contact, TopOrBottom--[[bool. true = set button at top of list, false = bottom]], -1)

--[[notes
on 'BuildAppButton', -1 references a param that overrides an existing button. -1 = "don't use that". 0, 1, 2, etc will override that button.

'selectEvent' clientside event will be triggered when you the user selects (Enter by default) this button. eventParams will be used as the only variable of the event.
]]--
```

## How to remove buttons:
```lua
TriggerEvent('scalePhone.ResetAppButtons', appID) --removes all buttons from that appID
```

## Screenshot:
![contacts](https://forum.cfx.re/uploads/default/original/4X/b/d/4/bd467b680273887b9beaa87a396fef6a699fa8ce.jpeg)