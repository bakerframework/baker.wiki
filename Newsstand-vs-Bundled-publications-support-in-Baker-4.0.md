&nbsp;

Since version 4.0, Baker has a shelf that supports two modes: 

1. with Newsstand support (default).
2. without Newsstand using bundled publications.

&nbsp;


# Mode 1: Newsstand (default)

By default Baker 4.0 uses Newsstand. It works out of the box in this way.  
This means that the constant `NEWSSTAND_MANIFEST_URL` in `Constants.h` is present.

&nbsp;

# Mode 2: Bundled (without Newsstand)

If you don't want to have your application in Newsstand (with all its features) then Baker 4.0 supports bundled publications as well.

To do this, you have to remove the Newsstand support from your Baker application in order for Apple to accept it in the App Store. Here's what you need to do:

 * **Delete** `#define BAKER_NEWSSTAND YES` in `Constants.h` *(you need to delete it, setting it to `NO` will _not_ work)*
 * **Remove** `NewsstandKit.framework` from the list of linked libraries
 * **Remove** the following entries from `Baker-Info.plist`:
   * `UIBackgroundModes` ("Required background modes")
   * `UINewsstandApp` ("Application presents content in Newsstand")

![Baker-Info.plist](http://d.pr/i/1G2c+)

Once you did this you can add your publications in the `books` folder in Xcode and build the application.