## I'm getting an `Invalid product identifier` error

This means that Baker has contacted the App Store to retrieve information about a given product (typically its price), but the provided product ID has not been recognised by the Store.

Double check that the product ID corresponds to the one you set up in iTunes Connect. If it does, make sure that the bundle ID for your app corresponds to the one in iTunes Connect.

## The app keeps asking the user to enter their Apple ID

This usually means that an App Store transaction is stuck in the processing queue and iOS is sending it to Baker over and over again, waiting for it to be acknowledged.

If you've set the `PURCHASE_CONFIRMATION_URL` constant, make sure that the server is responding correctly: Baker will only acknowledge a transaction after the server has responded.

Also, make sure you never remove the ID of a product a user may have purchased. When they try to restore it, they won't be able to, and the transaction will remain stuck in the queue.

## My app does not display the "Restore Purchases" button

Make sure that your shelf contains at least an issue with a valid product ID.

## An issue in the shelf is stuck on "updating price"

Check the log for `Invalid product identifier` errors and see the relevant FAQ for more info.