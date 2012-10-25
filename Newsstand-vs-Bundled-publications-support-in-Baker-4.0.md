The Baker shelf supports two modes: 

1. with Newsstand support (default).
2. without Newsstand using bundled publications.


***


Baker supports Newsstand out of the box, so if you need Newsstand you don't need to change anything (other than configuring minor attributes such as `NEWSSTAND_MANIFEST_URL`).

If you don't need Newsstand, you will have to remove it from your Baker application in order for Apple to accept it in the App Store. Here's what you need to do:

 * Delete `#define BAKER_NEWSSTAND YES` in `Constants.h` (you need to delete it, setting it to `NO` will _not_ work)
 * Remove `NewsstandKit.framework` from the list of linked libraries
 * Remove the following entries from `Baker-Info.plist`:
   * `UIBackgroundModes`
   * `UINewsstandApp`