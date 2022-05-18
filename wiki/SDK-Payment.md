# Example of a full payment cycle via SDK

## The start payment process

The start of the payment process and the receipt of the result is carried out through
the `SDK Payment` class, which is included in the` sdk_payment` module.

```kotlin
val dsRoot = "MII2HI58HN4KY89..." //your root-certificate in base64 format
val paymentConfig =
    SDKPaymentConfig(baseURL = "https://web.rbsdev.com/multigatepayment-release/rest")
SDKPayment.init(paymentConfig)
// A link to an activity or a fragment is required. Order number is required. 
SDKPayment.checkout(activity = this, mdOrder = "eecbbe96-973e-422e-a220-e9fa8d6cb124")
```

The base URL for accessing payment gateway methods, and root certificate for verification signatures
is specified through the object of the `SDKPaymentConfig` class.

The checkout method is available in two variations, to be called from `Activity` and` Fragment`:

    checkout(activity: Activity, mdOrder: String)
    checkout(fragment: Fragment, mdOrder: String)

## Payment result processing

For `Activity` and` Fragment`, you need to override the `onActivityResult` method.

```kotlin
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
    super.onActivityResult(requestCode, resultCode, data)
    // Processing the result of the payment cycle. 
    SDKPayment.handleCheckoutResult(requestCode, data, object :
        ResultPaymentCallback<PaymentData> {
        override fun onSuccess(result: PaymentData) {
            // The result of payment. 
            log("PaymentData(${result.mdOrder}, ${result.status})")
        }

        override fun onFail(e: SDKException) {
            // An error has occurred.
            when (e) {
                is SDKAlreadyPaymentException -> "Some action"
                is SDKCryptogramException -> "Some action"
                is SDKDeclinedException -> "Some action"
                is SDKPaymentApiException -> "Some action"
                is SDKTransactionException -> "Some action"
                is SDKOrderNotExistException -> "Some action"
                else -> log("${e.message} ${e.cause}")
            }
        }
    })
}
```

On successful payment, a `PaymentData` object is returned containing the` status` text field with
the result of the payment.

If an error occurs, `SDK Exception` is returned. Types of errors that occur when working with the
SDK:

- SDKAlreadyPaymentException - payment of a successfully paid order
- SDKCryptogramException - error while creating cryptogram
- SDKDeclinedException - order was canceled on previous payment cycle
- SDKPaymentApiException - error when working with gateway API methods
- SDKTransactionException - error when creating a transaction when paying through 3ds
- SDKOrderNotExistException - payment for a non-existent order

## Payment via Google pay by the SDK Payment module

To make a payment via Google Pay by the SDK Payment module, you need to call the payment method  
checkout() with the passing true value of the gPayClicked flag. The default is false.

```kotlin
fun checkout(activity: Activity, mdOrder: String, gPayClicked: Boolean = false) {
}
```