# Example of payment with 3DS

## Connecting to a Gradle project by adding maven implementation

You must specify the dependency of the added library.

### build.gradle.kts

```kotlin

val sdk_versions = 0.0.6

dependencies { 
    // dependency is mandatory to add
    implementation("net.payrdr.mobile:sdk-threeds:$sdk_versions")
}
```

## Connecting the 3DS2 library

You need to add the `sdk_threeds-release.aar` library file to the `libs` folder, then specify the
dependency on the added library.

In SDK versions <= 2.5.5 add the `sdk_listeners_android.jar` file to the `libs` folder. Since SDK
2.5.6 there is no need to add the `sdk_listeners_android.jar` file.

### build.gradle.kts

```kotlin
    allprojects {
    repositories {
       // ...
       flatDir {
          dirs("libs")
       }
    }
}

dependencies {
   // dependency for connecting the confirmation functionality via 3DS
   implementation(group = "", name = "sdk_threeds-release", ext = "aar")
   implementation("com.google.code.gson:gson:2.8.5")
   implementation("com.squareup.okhttp3:okhttp:3.11.0")
   implementation("com.google.android.gms:play-services-ads:17.2.1")
   implementation("com.google.android.gms:play-services-location:16.0.0")
}
```

### build.gradle

```groovy
    allprojects {
    repositories {
       // ...
       flatDir {
          dirs 'libs'
       }
    }
}

dependencies {
   // dependency for connecting the confirmation functionality via 3DS
   implementation(group = "", name = "sdk_threeds-release", ext = "aar")
   implementation("com.google.code.gson:gson:2.8.5")
   implementation("com.squareup.okhttp3:okhttp:3.11.0")
   implementation("com.google.android.gms:play-services-ads:17.2.1")
   implementation("com.google.android.gms:play-services-location:16.0.0")
}
```

## Payment execution with confirmation via 3DS2

```kotlin
private val factory = Factory()

threeDS2Service = factory.newThreeDS2Service()
val configParams = factory.newConfigParameters()
val uiCustomization = factory.newUiCustomization()
threeDS2Service.initialize(
    context,
    configParams,
    "en-US",
    uiCustomization
)

val dsRoot: String = "MII346GU349HDE5FH..." //your root-certificate in base64 format
val transaction = threeDS2Service.createTransaction("F000000000", "", "2.1.0", dsRoot)

//  An example of creating a transaction with deviceInfo encryption with a transmitted RSA key.
//  val rsaPem: String = ...
//  val dsRoot: String = ...
//  transaction = threeDS2Service.createTransaction(
//      "",
//      rsaPem,
//      "2.1.0",
//      dsRoot
//   )

//  An example of creating a transaction with deviceInfo encryption with a transmitted EC key.
//  val ecPem: String = ...
//  val directoryServerID: String = ...
//  val dsRoot: String = ...
//  transaction = threeDS2Service.createTransaction(
//      directoryServerID,
//      ecPem,
//      "2.1.0",
//      dsRoot
//   )

// Available data, to be sent to the payment gateway
val authRequestParams = transaction.authenticationRequestParameters!!
val encryptedDeviceInfo: String = authRequestParams.deviceData
val sdkTransactionID: String = authRequestParams.sdkTransactionID
val sdkAppId: String = authRequestParams.sdkAppID
val sdkEphmeralPublicKey: String = authRequestParams.sdkEphemeralPublicKey
val sdkReferenceNumber: String = authRequestParams.sdkReferenceNumber

val challengeParameters = factory.newChallengeParameters()

// Parameters for starting Challenge Flow.
challengeParameters.acsTransactionID =
    paymentOrderSecondStepResponse.threeDSAcsTransactionId
challengeParameters.acsRefNumber = paymentOrderSecondStepResponse.threeDSAcsRefNumber
challengeParameters.acsSignedContent =
    paymentOrderSecondStepResponse.threeDSAcsSignedContent
challengeParameters.set3DSServerTransactionID(paymentOrderResponse.threeDSServerTransId)

// Listener to handle the Challenge Flow execution process.
val challengeStatusReceiver: ChallengeStatusReceiver = object : ChallengeStatusReceiver {

    override fun cancelled() {}

    override fun protocolError(protocolErrorEvent: ProtocolErrorEvent) {}

    override fun runtimeError(runtimeErrorEvent: RuntimeErrorEvent) {}

    override fun completed(completionEvent: CompletionEvent) {}

    override fun timedout() {}
}

val timeOut = 5

// Starting Challenge Flow.
transaction.doChallenge(
    activity,
    challengeParameters,
    challengeStatusReceiver,
    timeOut
)
```

You can see a complete code sample in the
file `ru.rbs.mobile.payment.sample.kotlin.threeds.ThreeDSActivity`.

# Features of app self-test with connected 3DS2

When initializing the `ThreeDS2Service`, the application performs a series of self-compromising
checks. The list with warnings is returned using the `ThreeDS2Service.getWarnings` method If there
are no warnings, an empty list is returned.

The list of checks includes:

1) Checking root access on the device (according to rule `SW01`)
    * It returns a warning when triggered `The device is rooted`.
2) Checking to install the app only from approved app stores (according to rule `SW02`)
    * It returns a warning when triggered `The integrity of the SDK has been tampered`.
    * By default, sdk allows installation of the application only from the Play Market.
    * If it is necessary to add other markets (for example, App Gallery), they can be passed
      to `configParams`.

```kotlin
val factory = Factory()
val threeDS2Service = factory.newThreeDS2Service()
val configParams = factory.newConfigParameters()
val trustedAppStores = listOf<String>("com.android.vending", "com.huawei.appmarket")

configParams.removeParam("security", "trustedAppStores")
configParams.addParam("security", "trustedAppStores", StringUtils.makeString(trustedAppStores))
```

3) Checking application signature mismatch (according to rule `SW02`)
    * It returns a warning when triggered `The integrity of the SDK has been tampered.`
    * An example of passing a signature in `configParams`:

```kotlin
val factory = Factory()
val threeDS2Service = factory.newThreeDS2Service()
val configParams = factory.newConfigParameters()
val youAppSignature = //signature of your application

    configParams.removeParam("security", "appSignature")
configParams.addParam("security", "appSignature", youAppSignature)
```

4) Checking for malicious applications on the device (according to rule `SW02`)
    * It returns a warning when triggered `The integrity of the SDK has been tampered`.
    * By default, applications with the following package names are denied:
        * de.robv.android.xposed
        * de.robv.android.xposed.installer
        * com.saurik.substrate
    * If it is necessary to set your own list of prohibited applications, the names of their
      packages can be passed to `configParams`.

```kotlin
val factory = Factory()
val threeDS2Service = factory.newThreeDS2Service()
val configParams = factory.newConfigParameters()
val maliciousApps = listOf<String>("com.zhiliaoapp.musically", "com.othersapp.harmful")

configParams.removeParam("security", "maliciousApps")
configParameters.addParam("security", "maliciousApps", StringUtils.makeString(maliciousApps))
```

5) Checking to run the application from under the emulator (according to rule `SW03`)
    * It returns a warning when triggered `An emulator is being used to run the App`.
6) Checking for the presence of a debugger connected to the application (according to rule `SW04`)
    * It returns a warning when triggered `A debugger is attached to the App`.
7) Checking that the Android version is up-to-date (according to rule `SW05`)
    * It returns a warning when triggered `The OS or the OS version is not supported.`
    * Versions over API 16 (JELLY BEAN) are considered to be up-to-date (safe)

Under `documentation/threeds` you can find more information describing the
available `ConfigParameters` and
`UiCustomization` parameters to customize the 3DS screen, as well as a description of the 3DS SDK
server application interaction process

Example of a confirmation code input screen:

![threeds_challenge_flow](https://github.com/MironBratenkov/doc/blob/main/images_android/images_android/threeds_challenge_flow.png)