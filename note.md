## [v2.5.19](https://github.com/andreasonny83/twilio-remote-cli/compare/v0.0.1...v0.0.2) (2022-05-25)

SDK Payment

### New Features
* Added support for ThreeDS of the first version




Add the optional use3ds2sdk setting to use ThreeDS version one:

```kotlin

SDKPayment.init(paymentConfig, use3ds2sdk = false)

```

By default the second version of the ThreeDS is used.(use3ds2sdk = true)

And mdOrder should contain returnUrl and no other parameters with Url, like failUrl.

A new SDKNotConfigureException(is SDKException) has been added. 
It is thrown when Merchant is not configured to be used without 3DS2SDK