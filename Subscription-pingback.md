When a user subscribes to your Newsstand Baker app, Baker will send a pingback to the URL specified in the `PURCHASE_CONFIRMATION_URL` constant in `Constants.h`.

The pingback will be a `POST` request with a body containing the subscription receipt that Baker received from the App Store.

See [[Baker Server API]] for more information on the format of the call.

See [Verifying Store Receipts](http://developer.apple.com/library/ios/#documentation/NetworkingInternet/Conceptual/StoreKitGuide/VerifyingStoreReceipts/VerifyingStoreReceipts.html) in the Apple [In-App Purchase Programming Guide](http://developer.apple.com/library/ios/#documentation/NetworkingInternet/Conceptual/StoreKitGuide/Introduction/Introduction.html) for more details on what to do with the receipt.