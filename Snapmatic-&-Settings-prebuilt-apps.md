Those are prebuilt apps, and are meant to be created with their own specific events:

```lua
TriggerEvent('scalePhone.BuildThemeSettings', appID) --builds the Settings app on the homepage. This has a Sleep Mode toggle and a couple of themes (color & background change).

TriggerEvent('scalePhone.BuildSnapmatic', appID) -- builds the Snapmatic (Photo) app on the homepage. You can use < and > buttons to change front and back camera, and ^ to switch between poses

--appID is the unique appID provided by you.
```