The development version of Baker supports basic Newsstand integration, showing up your publications from inside Newsstand. This is not a complete integration, and to be approved from Apple you need to include auto-updates.

The progress of this integration is tracked in issue [#100](https://github.com/Simbul/baker/issues/100).

## Add or remove from Newsstand Folder

This parameter in info.plist enables the app to show up in the Newsstand folder. Notice that you can edit it from inside the Xcode interface selection info.plist and can be turned off (false or NO) if needed. In iOS 5+ will present the application inside Newsstand, on iOS 4.2- it will present the app as a standard application.

    UINewsstandApp = True

This parameter inside info-plist will enable Newsstand background downloads (currently unsupported by Baker):

    UIBackgroundModes = newsstand-content


## Automatic update implementation

This part is still missing from Baker. If you plan to use Newsstand, please include it for your app to be approved.
