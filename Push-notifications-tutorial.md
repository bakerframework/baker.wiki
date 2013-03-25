This will only be a tutorial on implementing Push Notifications _in Baker_. For general information about Push Notifications, see:
* [Apple Push Notification Services Tutorial: Part 1/2](http://www.raywenderlich.com/3443/apple-push-notification-services-tutorial-part-12) by Ray Wenderlich
* Apple's own documentation [About Local Notifications and Push Notifications](http://developer.apple.com/library/ios/#documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/Introduction/Introduction.html) and [Newsstand FAQ](http://developer.apple.com/library/ios/#technotes/tn2280/_index.html)

You will need an *APNS device token* for any device you want to send a notification to. The token is generated on the device when a user agrees to receiving push notifications when first opening an app.
Baker will send the token to your server using the [APNS device token endpoint](https://github.com/Simbul/baker/wiki/Baker-Server-API#apns-device-token).