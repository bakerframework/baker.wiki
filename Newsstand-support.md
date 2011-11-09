The development version of Baker supports basic Newsstand integration.

## Technical details

To enable Newsstand you have to modify first info.plist.

This parameter enabled the app to show up in the Newsstand folder:

    UINewsstandApp = True

This parameter will enable Newsstand background downloads (currently unsupported by Baker):

    UIBackgroundModes = newsstand-content

