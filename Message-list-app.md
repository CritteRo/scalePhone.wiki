The message list app is a template menu designed for well...messsages. PMs, SMS, whatever. You can add a name, short text and "hour:minute" for every row.

## How to create the app:
```lua
--[[from homepage]]
TriggerEvent('scalePhone.BuildHomepageApp', appID, "messagesList", appName, appIcon--[[2 = messages]], appNotification, openEvent, "scalePhone.GoToHomepage", {})

--[[from other apps / hidden app]]
TriggerEvent('scalePhone.BuildApp', appID, "messagesList", appName, 0, 0, openEvent, backEvent, data)
```

## App Params:
* appID = any = unique app id
* appName = string = Name of the app (shows as header on homepage)
* appIcon = integer = Icon id for the app. Only shown on homepage
* appNotification = integer = Notification number that shows in the corner of app icon. Only used on homepage
* openEvent = string = name of the event that will be triggered when the app is opened.
* backEvent = string = name of the event that will be triggered when the user TRIES to hit the back button on the phone. (this handles moving back on menues)
* data = any/array = various data needed for events. It's loaded as only param for backEvent

## How to add buttons / messages:
```lua
local sms= {contact = "Contact Name", h = GetClockHours()--[[in-game hour]], m = GetClockMinutes()--[[in-game minutes]], message = "Message text here", event = 'selectEvent', isentthat = true --[[true = you wrote the text, false = you received it]], hasPic = "mugshot, CHAR_PIC or nil(will add a generic image)", eventParams = {}}
sms.eventParams = sms -- we set the eventParams the same as the entire "sms". This can be helpful when going from messages list to a message viewer menu.
TriggerEvent('scalePhone.BuildAppButton', appID, sms, true--[[will add the button at the top of the list]], -1)
```

## Screenshot:
![messages list](https://forum.cfx.re/uploads/default/original/4X/e/a/9/ea989f5c2f01931c36bde9d05b48142e61845ae4.png)