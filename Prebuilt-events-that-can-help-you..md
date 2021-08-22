On this page will go into detail on the prebuilt events, what and where are used, and how YOU can use and abuse them.

## scalePhone.OpenApp
```lua
TriggerEvent('scalePhone.OpenApp', appID, isForced)
```
This trigger is used on the homepage screen internally, but can also be set as the "event" on buttons, with the "eventParam" being set as the appID that you want to open.
* appID = unique appID that you want to open
* isForced = optional, bool. When this is `true`, it will also open the phone, in case it's closed. Best used when creating "call" apps. I use it to show the player stats.


## scalePhone.GoBackApp
```lua
TriggerEvent('scalePhone.GoBackApp', backApp)
```
This trigger can be used as the backEvent of any app. It will open the previous app that you had opened, or the `backApp`, if specified. Only if the phone is also opened.
* backApp = optional. unique appID that you want to go back to.


## scalePhone.GoToHomepage
```lua
TriggerEvent('scalePhone.GoToHomepage')
```
Should be used by all homepage apps as the `backEvent`. It will open the homepage directly, if the phone is also open.


## scalePhone.NumpadAddNumber
```lua
TriggerEvent('scalePhone.NumpadAddNumber', _data)
```
This trigger is used to add (or reset) characters on the 'numpad' app. **Can only be used when a numpad app is opened!**
* _data = {add = number or string that you want to add}
* You should find an example of this being used in the numpad app wiki page.


## scalePhone.ResetAppButtons
```lua
TriggerEvent('scalePhone.ResetAppButtons', appID)
```
This trigger resets / deletes / destroys / whatever, all buttons created on the appID.
* appID = unique appID that you have created.
* It can be used on the homepage too, but I WOULDN'T SUGGEST! I will create a different event for that.

## scalePhone.AddAppNotification
```lua
TriggerEvent('scalePhone.AddAppNotification', appID, customValue)
```
This trigger can be used to add notifications to Homepage apps.
* appID = homepage appID that you want to add notifications to. Will not do anything for non-homepage apps.
* customValue = optional. If you want to **SET** the notifications back to 0, or **SET** a custom number. If not provided, it will **ADD** 1.