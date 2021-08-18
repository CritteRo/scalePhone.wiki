This template builds an app that shows your X, Y and Z coordinates (up to 2 decimals), and the Name of the zone you are in (ex: La Puerta)
App doesn't need view building, or buttons.

## How to build it:
```lua
--[[from homepage]]
TriggerEvent('scalePhone.BuildHomepageApp', appID, "gps", appName, appIcon, appNotification, openEvent, backEvent, data)

--[[from a different app / hidden app]]
TriggerEvent('scalePhone.BuildApp', appID, "gps", appName, 0, 0, openEvent, backEvent, data)
```

## Params:
* appID = any = unique app id
* appName = string = Name of the app (shows as header on homepage)
* appIcon = integer = Icon id for the app. Only shown on homepage
* appNotification = integer = Notification number that shows in the corner of app icon. Only used on homepage
* openEvent = string = name of the event that will be triggered when the app is opened.
* backEvent = string = name of the event that will be triggered when the user TRIES to hit the back button on the phone. (this handles moving back on menues)

## Screenshot:
![gps](https://forum.cfx.re/uploads/default/original/4X/f/4/0/f40537686e8a2d5ba1d88c4aee7472b2df4ac005.png)