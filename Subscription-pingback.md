When a user subscribes to your Newsstand Baker app, Baker will send a pingback to the URL specified in the `PURCHASE_CONFIRMATION_URL` constant in `Constants.h`.

The pingback will be a `POST` request with a body containing the subscription receipt that Baker received from the App Store.

The body of the request will be a JSON object with a single `receipt-data` key and a single value: the base64-encoded version of the App Store receipt.

See [Verifying Store Receipts](http://developer.apple.com/library/ios/#documentation/NetworkingInternet/Conceptual/StoreKitGuide/VerifyingStoreReceipts/VerifyingStoreReceipts.html) in the Apple [In-App Purchase Programming Guide](http://developer.apple.com/library/ios/#documentation/NetworkingInternet/Conceptual/StoreKitGuide/Introduction/Introduction.html) for more details.