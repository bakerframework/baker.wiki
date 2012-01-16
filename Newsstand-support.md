The development version of Baker supports basic Newsstand integration, showing up your publications from inside Newsstand. This is not a complete integration, and to be approved from Apple you need to include auto-updates.

The progress of this integration is tracked in issue [#100](https://github.com/Simbul/baker/issues/100).

## Add or remove from Newsstand Folder

The parameter `UINewsstandApp` in the `info.plist` file specifies whether the app will show up in the Newsstand folder. Notice that you can edit it from inside the Xcode interface (inside the Info tab for the main target) and that it can be turned off (setting it to `false` or `NO`) if needed.

On iOS 5+, enabling the parameter will present the application inside Newsstand. On iOS 4.2 (and older) it will present the app as a standard application.

    UINewsstandApp = YES

The following parameter, when specified in the `info.plist` file, will enable Newsstand background downloads (currently unsupported by Baker):

    UIBackgroundModes = newsstand-content


## Automatic update implementation

This part is still missing from Baker. If you plan to use Newsstand, please include it for your app to be approved by Apple.