## Connecting to a Gradle project by adding maven implementation

You must specify the dependency of the added library.

### build.gradle.kts

```kotlin

val sdk_versions = 0.0.6

dependencies {
    // dependency is mandatory to add
    implementation("net.payrdr.mobile:sdk-forms:$sdk_versions")
}
```

## Connecting to a Gradle project by adding .aar library files

You must add the `sdk_forms-release.aar` library file to the `libs` folder, then specify the
dependency of the added library.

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
  // dependency is mandatory to add
  implementation(group = "", name = "sdk_forms-release", ext = "aar")

  implementation("androidx.cardview:cardview:1.0.0")
  implementation("com.github.devnied.emvnfccard:library:3.0.1")
  implementation("com.caverock:androidsvg-aar:1.4")
  implementation("io.card:android-sdk:5.5.1")
  implementation("com.google.android.gms:play-services-wallet:18.0.0")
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
  // dependency is mandatory to add
  implementation(group = "", name = "sdk_forms-release", ext = "aar")
  implementation("androidx.cardview:cardview:1.0.0")
  implementation("com.github.devnied.emvnfccard:library:3.0.1")
  implementation("com.caverock:androidsvg-aar:1.4")
  implementation("io.card:android-sdk:5.5.1")
  implementation("com.google.android.gms:play-services-wallet:18.0.0")
}
```

## SDK configuration

For initialization it is necessary to set the source of receiving the key. This can be done using
the build method.
`.keyProvider()`. If necessary, you can override the card type information using
the `.cardInfoProvider()` method. Can use ready-made solutions RemoteKeyProvider,
RemoteCardInfoProvider. You can also use your provider that implements the KeyProvider or
CardInfoProvider interfaces, respectively.

```kotlin
SDKForms.init(
    SDKConfigBuilder()
        .keyProvider(
            RemoteKeyProvider("https://securepayments.bank.ru/payment/se/keys.do")
        )
        .cardInfoProvider(
            RemoteCardInfoProvider(
                url = "https://mrbin.io/bins/display",
                urlBin = "https://mrbin.io/bins/"
            )
        ).build()
)
```

### Obtaining a key from a remote service

To get a key from a remote service, you can use the ready-made build method `.keyProviderUrl()`
When calling two methods `.keyProviderUrl()` and `.keyProvider()` in one builder, an error will be
received
`You should use only one key provider build-method`. Use only one of them.

```kotlin
SDKForms.init(
    SDKConfigBuilder()
        .keyProviderUrl("https://securepayments.bank.ru/payment/se/keys.do")
        .build()
)
```

The service should respond in the following format:

```json
{
  "keys": [
    {
      "keyValue": "-----BEGIN PUBLIC KEY-----****-----END PUBLIC KEY-----",
      "protocolVersion": "RSA",
      "keyExpiration": 1598527672000
    }
  ]
}
```

### Receiving card information from a remote service

```kotlin
SDKForms.init(
    SDKConfigBuilder()
        .cardInfoProvider(
            RemoteCardInfoProvider(
                url = "https://mrbin.io/bins/display",
                urlBin = "https://mrbin.io/bins/"
            )
        ).build()
)
```

The service should respond in the following format:

```json
{
  "backgroundColor": "#008bd0",
  "backgroundGradient": [
    "#00bcf2",
    "#004e90"
  ],
  "supportedInvertTheme": true,
  "textColor": "#fff",
  "logo": "logo/main/a559252b-3772-4b7e-817d-27b16db17580/1.svg",
  "logoInvert": "logo/invert/a559252b-3772-4b7e-817d-27b16db17580/1.svg",
  "paymentSystem": "mastercard",
  "status": "SUCCESS"
}
```

### Implementing your own providers

You can use the providers' own implementations to provide encryption key and card information.

```kotlin
SDKForms.init(
    SDKConfigBuilder()
        .keyProvider(
            KeyProvider() {
                // TODO
            }
        )
        .cardInfoProvider(
            CardInfoProvider() {
                // TODO
            }
        )
        .build()
)
```

## Stylization

To change the appearance, you need to override the following resources:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <!--primary color-->
    <color name="payrdr_color_primary"></color>
    <!--primary dark color -->
    <color name="payrdr_color_primaryDark"></color>
    <!--accent color (selected input field)-->
    <color name="payrdr_color_accent"></color>
    <!--error text output color-->
    <color name="payrdr_color_error_text"></color>
    <!--form background color-->
    <color name="payrdr_color_main_background"></color>
    <!--the color of the saved card code field-->
    <color name="payrdr_color_saved_card_cvc_background">#FFFFFF</color>
    <!--the color of the hint in the saved card code entry field-->
    <color name="payrdr_color_saved_card_cvc_hint">#8A000000</color>
    <!--the color of the text in the saved card code input field-->
    <color name="payrdr_color_saved_card_cvc_text">#808084</color>
    <!--button text color-->
    <color name="payrdr_color_button_text"></color>
    <!--form text color-->
    <color name="payrdr_color_text"></color>
    <!--hint text color-->
    <color name="payrdr_color_hint_text"></color>
    <!--shadow color-->
    <color name="payrdr_color_shadow"></color>
    <!--Default card color-->
    <color name="payrdr_color_card_background"></color>
    <!--divider color in the card list-->
    <color name="payrdr_color_list_divider"></color>
</resources>
```

To override the colors in the light theme, you need to override the colors in the "values" folder.
And in order to override the colors in the dark theme, you need to override the colors in the "
values-night" folder.

## Google play

### Google Pay button

The SDK provides a GooglePayButton component to display a payment button using the Google Pay.

```xml

<net.payrdr.mobile.payment.sdk.ui.GooglePayButton android:id="@+id/gpayButtonXmlConfig"
    android:layout_width="wrap_content" android:layout_height="wrap_content"
    android:layout_gravity="center_horizontal" />
```

The external view of the GooglePayButton can be customized with the following attributes:

```xml

<net.payrdr.mobile.payment.sdk.ui.GooglePayButton
    app:payrdr_google_pay_button_image_format="with_text"
    app:payrdr_google_pay_button_background_format="shadow" />
```

```xml

<net.payrdr.mobile.payment.sdk.ui.GooglePayButton
    app:payrdr_google_pay_button_image_format="without_text"
    app:payrdr_google_pay_button_background_format="outlet" />
```

### Payment via Google pay

To start paying via Google Pay, you need to prepare a payment configuration GooglePayPaymentConfig.

```kotlin
private fun createGooglePayConfig(): GooglePayPaymentConfig {
    val paymentData = GooglePayPaymentDataRequest.paymentDataRequestCreate {
        allowedPaymentMethods = AllowedPaymentMethods.allowedPaymentMethodsCreate {
            method {
                type = GooglePayPaymentMethod.CARD
                parameters = PaymentMethodParameters.paymentMethodParametersCreate {
                    allowedAuthMethods = mutableSetOf(
                        GooglePayAuthMethod.PAN_ONLY,
                        GooglePayAuthMethod.CRYPTOGRAM_3DS
                    )
                    allowedCardNetworks =
                        mutableSetOf(
                            GooglePayCardNetwork.AMEX,
                            GooglePayCardNetwork.DISCOVER,
                            GooglePayCardNetwork.INTERAC,
                            GooglePayCardNetwork.JCB,
                            GooglePayCardNetwork.MASTERCARD,
                            GooglePayCardNetwork.VISA
                        )
                }
                tokenizationSpecification =
                    TokenizationSpecification.tokenizationSpecificationCreate {
                        type = GoogleTokenizationSpecificationType.PAYMENT_GATEWAY
                        parameters =
                            TokenizationSpecificationParameters.tokenizationSpecificationParametersCreate {
                                gateway = "bank"
                                gatewayMerchantId = "sbersafe_test"
                            }
                    }
            }
        }
        transactionInfo = TransactionInfo.transactionInfoCreate {
            totalPrice = BigDecimal.valueOf(1)
            totalPriceStatus = GooglePayTotalPriceStatus.FINAL
            countryCode = "US"
            currencyCode = "USD"
            checkoutOption = GooglePayCheckoutOption.COMPLETE_IMMEDIATE_PURCHASE
        }
        merchantInfo = MerchantInfo.merchantInfoCreate {
            merchantName = "Example Merchant"
            merchantId = "01234567890123456789"
        }
    }.toJson().toString()

    return GooglePayButtonConfigBuilder(
        order = "eecbbe96-973e-422e-a220-e9fa8d6cb124",
        paymentData = PaymentDataRequest.fromJson(paymentData)
    ).testEnvironment(true)
        .build()
}
```

The `paymentData` parameter can be generated using Google documentation or you can use
GooglePayPaymentDataRequest.

Where `order` is an order identifier (it will be returned in the SDK response), and `paymentData` is
PaymentData object from Google Wallet library.

```kotlin
SDKForms.cryptogram(this@MainActivity, googlePayConfig)
```

The results of the payment will be returned to the calling Activity.

```kotlin
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
    super.onActivityResult(requestCode, resultCode, data)

    // Result handling.
    SDKForms.handleCryptogramResult(requestCode, data, object : ResultCallback<PaymentData> {

        override fun onSuccess(result: PaymentData) {
            // Cryptogram formation result.
            when {
                result.status.isSucceeded() -> {
                    val info = result.info
                    if (info is PaymentInfoGooglePay) {
                        log("Google Pay ${info.order}")
                    }
                    log("$result")
                }
                result.status.isCanceled() -> {
                    log("canceled")
                }
            }
        }

        override fun onFail(e: Exception) {
            // An error occurred.
            log(e.toString())
        }
    })
}
```

### Checking the possibility to pay via Google Pay

To check the possibility of making a payment via Google Pay, you can use the method
`possiblyShowGooglePayButton`:

```kotlin
GooglePayUtils.possiblyShowGooglePayButton(
    context = this,
    paymentsClient = GooglePayUtils.createPaymentsClient(
        context = this,
        environment = WalletConstants.ENVIRONMENT_TEST
    ),
    isReadyToPayJson = JSONObject(),
    callback = object : GooglePayUtils.GooglePayCheckCallback {
        override fun onNoGooglePlayServices() {
            // No Google Play services on the device
        }

        override fun onNotReadyToRequest() {
            // the app is not ready to pay via Google Pay
        }

        override fun onReadyToRequest() {
            // the app is ready to pay via Google Pay
        }
    }
)
```

## Functionality description

### New card payment screen

On this screen, the user can make a payment by entering the card details. When paying, the user has
an opportunity to save the card for future payments.

![new_card](https://github.com/MironBratenkov/doc/blob/main/images_android/images_android/new_card.png)

### Saved card selection screen

On this screen, the user can make a payment by selecting one of the saved cards or specify the
details of a new card.

![saved_cards_list](https://github.com/MironBratenkov/doc/blob/main/images_android/images_android/saved_cards_list.png)

### Saved card payment screen

On this screen, the user confirms the payment with the saved card. Depending on the settings,
entering the card secret code may be mandatory or optional.

![selected_card](https://github.com/MironBratenkov/doc/blob/main/images_android/images_android/selected_card.png)

## Configuration description

### Localization

The payment form can be displayed using the following languages:

- English
- Russian
- Ukrainian
- German
- French
- Spanish

By default, the current application language is used. If the current language is not on the list of
available ones - English is used.

```kotlin
val paymentConfig = PaymentConfigBuilder(order)
    .locale(english())
    .build()
```

### Light and dark theme

The payment form supports two design themes: light and dark.

Possible setting options:

- LIGHT - light theme.
- DARK - dark theme.
- SYSTEM - The theme is selected based on the current system theme (this option works on Android 10
  and higher).

```kotlin
val paymentConfig = PaymentConfigBuilder(order)
    .theme(Theme.SYSTEM)
    .build()
```

![new_card_dark_theme](https://github.com/MironBratenkov/doc/blob/main/images_android/images_android/new_card_dark_theme.png)

### Card reading via NFC

The new card details can be filled in by leaning it against the back of the phone, if the card
supports contactless payment, and the phone is equipped with NFC.

- ENABLED - NFC reading function is enabled
- DISABLED - NFC reading function is disabled.

If NFC reading is enabled, the NFC icon will be displayed on the new card data entry form. If there
is no NFC on the device, the icon will be hidden.

```kotlin
val paymentConfig = PaymentConfigBuilder(order)
    .nfcScannerOptions(NfcScannerOptions.ENABLED)
    .build()
```

![nfc_available](https://github.com/MironBratenkov/doc/blob/main/images_android/images_android/nfc_available.png)

If NFC is disabled on your device, tapping the NFC icon displays a dialog with a prompt to turn on
NFC with an option to go directly to the phone settings.

![nfc_disabled_on_device](https://github.com/MironBratenkov/doc/blob/main/images_android/images_android/nfc_disabled_on_device.png)

### Reading card details via camera

The New card details can be filled in using the phone camera. There are two options for configuring
the card scanner.

- ENABLED - the card scanner function via the camera is enabled.
- DISABLED - the card scanner function via the camera is disabled.

```kotlin
val paymentConfig = PaymentConfigBuilder(order)
    .cameraScannerOptions(CameraScannerOptions.ENABLED)
    .build()
```

### Button text configuration

The payment form allows you to override the text value by default. To override the button text, you
need to pass the text via the payment configuration.

```kotlin
val paymentConfig = PaymentConfigBuilder(order)
    .buttonText("Pay 200 Ꝑ")
    .build()
```

The text of the button must be in the language used in the application, because this text is
displayed as it is and is not translated by the payment form. If the default button text is used, it
will be translated into the available languages.

### Saving a card

When you enter information about a new card, you can control the display of the switch to save the
card.

- HIDE - The save card option is hidden.
- YES_BY_DEFAULT - Access card save option, default value: Yes.
- NO_BY_DEFAULT - Access card save option, default value: No.

```kotlin
val paymentConfig = PaymentConfigBuilder(order)
    .cardSaveOptions(CardSaveOptions.YES_BY_DEFAULT)
    .build()
```

In the response from the payment form, a field is returned indicating the user's choice - whether
they want to save the card for further payments.

### Cardholder name input field

When you enter information about a new card, you can control the display of the cardholder input
field.

- HIDE - The cardholder input option is hidden.
- VISIBLE - The cardholder input option is displayed.

```kotlin
val paymentConfig = PaymentConfigBuilder(order)
    .holderInputOptions(HolderInputOptions.VISIBLE)
    .build()
```

### List of saved cards

If the user already has some saved cards, their list can be passed through the parameter "cards".

```kotlin
val paymentConfig = PaymentConfigBuilder(order)
    .cards(cards)
    .build()
```

If the list of cards is empty or missing, the payment form displays the data input screen for a new
card. If there is one or more cards on the list, the form of payment first offers to choose a card
from the list or make a payment with a new card.

### Request for a card code to pay with a saved card

If the user has chosen to pay with a saved card, he is redirected to the payment confirmation and
entering the card code screen. By default, the card code field is required. This check can be
disabled:

```kotlin
val paymentConfig = PaymentConfigBuilder(order)
    .bindingCVCRequired(false)
    .build()
```

In this case, the payment form will not require you to fill in the field for entering the card code.
But if at least one digit is entered in the field, the form will require the full value.

### Payment identifier

When you create a payment configuration, the payment ID is generated automatically. If necessary,
you can override it manually:

```kotlin
val paymentConfig = PaymentConfigBuilder(order)
    .uuid("27fb1ebf-895e-4b15-bfeb-6ecae378fe8e")
    .build()
```

### Payment execution time

When you create a payment configuration, the time of payment is fixed automatically and has the
value of the current time on the phone. If necessary, you can override it manually:

```kotlin
val paymentConfig = PaymentConfigBuilder(order)
    .timestamp(System.currentTimeMillis())
    .build()
```

### Description of the saved card

When you describe a saved card, the card number may be in full format or truncated. If you indicate
the full card number, then only the first 6 and last 4 digits will be displayed, the rest of the
digits will be hidden.

The binding ID is passed in the required format used by the store, its value will be returned after
completion of the payment form.

The validity period of the card is set in a separate class, to indicate the date and month,
excluding the possibility to indicate only one of the values.

Example:

```kotlin
Card("492980xxxxxx7724", "aa199a55-cf16-41b2-ac9e-cddc731edd19", ExpiryDate(2025, 12))
```

# Example Kotlin_ui (with GUI)

## Example of cryptogram formation

```kotlin

import ru.rbs.mobile.payment.sdk.form.SDKConfigBuilder
import ru.rbs.mobile.payment.sdk.form.SDKForms

class MarketApplication : Application() {

    override fun onCreate() {
        super.onCreate()
        SDKForms.init(
            SDKConfigBuilder()
                .keyProviderUrl("https://ecommerce.radarpayments.com/payment/se/keys.do")
                .build()
        )
    }
}

import ru . rbs . mobile . payment . sdk . core . model . ExpiryDate
        import ru . rbs . mobile . payment . sdk . form . GooglePayConfigBuilder
        import ru . rbs . mobile . payment . sdk . form . PaymentConfigBuilder
        import ru . rbs . mobile . payment . sdk . form . ResultCryptogramCallback
        import ru . rbs . mobile . payment . sdk . form . SDKException
        import ru . rbs . mobile . payment . sdk . form . SDKForms
        import ru . rbs . mobile . payment . sdk . form . gpay . AllowedPaymentMethods
        import ru . rbs . mobile . payment . sdk . form . gpay . GooglePayAuthMethod
        import ru . rbs . mobile . payment . sdk . form . gpay . GooglePayCardNetwork
        import ru . rbs . mobile . payment . sdk . form . gpay . GooglePayCheckoutOption
        import ru . rbs . mobile . payment . sdk . form . gpay . GooglePayPaymentDataRequest
        import ru . rbs . mobile . payment . sdk . form . gpay . GooglePayPaymentMethod
        import ru . rbs . mobile . payment . sdk . form . gpay . GooglePayTotalPriceStatus
        import ru . rbs . mobile . payment . sdk . form . gpay . GooglePayUtils
        import ru . rbs . mobile . payment . sdk . form . gpay . GoogleTokenizationSpecificationType
        import ru . rbs . mobile . payment . sdk . form . gpay . MerchantInfo
        import ru . rbs . mobile . payment . sdk . form . gpay . PaymentMethodParameters
        import ru . rbs . mobile . payment . sdk . form . gpay . TokenizationSpecification
        import ru . rbs . mobile . payment . sdk . form . gpay . TokenizationSpecificationParameters
        import ru . rbs . mobile . payment . sdk . form . gpay . TransactionInfo
        import ru . rbs . mobile . payment . sdk . form . model . CameraScannerOptions
        import ru . rbs . mobile . payment . sdk . form . model . Card
        import ru . rbs . mobile . payment . sdk . form . model . CardSaveOptions
        import ru . rbs . mobile . payment . sdk . form . model . CryptogramData
        import ru . rbs . mobile . payment . sdk . form . model . GooglePayPaymentConfig
        import ru . rbs . mobile . payment . sdk . form . model . HolderInputOptions
        import ru . rbs . mobile . payment . sdk . form . model . NfcScannerOptions
        import ru . rbs . mobile . payment . sdk . form . model . PaymentInfoBindCard
        import ru . rbs . mobile . payment . sdk . form . model . PaymentInfoGooglePay
        import ru . rbs . mobile . payment . sdk . form . model . PaymentInfoNewCard
        import ru . rbs . mobile . payment . sdk . form . model . Theme
        import ru . rbs . mobile . payment . sdk . form . ui . helper . Locales . english
        import ru . rbs . mobile . payment . sdk . form . ui . helper . Locales . french
        import ru . rbs . mobile . payment . sdk . form . ui . helper . Locales . german
        import ru . rbs . mobile . payment . sdk . form . ui . helper . Locales . russian
        import ru . rbs . mobile . payment . sdk . form . ui . helper . Locales . spanish
        import ru . rbs . mobile . payment . sdk . form . ui . helper . Locales . ukrainian
        import ru . rbs . mobile . payment . sdk . form . model . CardDeleteOptions

class MainActivity : AppCompatActivity() {

    private fun executeCheckout(bindingCVCRequired: Boolean) {
        // List of binding cards.
        val cards = setOf(
            Card(
                "492980xxxxxx7724", "aa199a55-cf16-41b2-ac9e-cddc731edd19",
                ExpiryDate(2025, 12)
            ),
            Card(
                "558620xxxxxx6614", "6617c0b1-9976-45d9-b659-364ecac099e2",
                ExpiryDate(2024, 6)
            ),
            Card(
                "415482xxxxxx0000", "3d2d320f-ca9a-4713-977c-c852accf8a7b",
                ExpiryDate(2019, 1)
            ),
            Card("411790xxxxxx123456", "ceae68c1-cb02-4804-9526-6d6b2f1f2793")
        )

        // Order ID is required.
        val order = "00210bac-0ed1-474b-8ec2-5648cdfc4212"
        val paymentConfig = PaymentConfigBuilder(order)
            // Optional, by default localized translation "Pay".
            .buttonText("Оплатить 200 Ꝑ")
            // Optional, default HIDE.
            .cardSaveOptions(CardSaveOptions.YES_BY_DEFAULT)
            // Optional, default HIDE.
            .holderInputOptions(HolderInputOptions.VISIBLE)
            // Optional, default true.
            .bindingCVCRequired(bindingCVCRequired)
            // Optional, default ENABLED.
            .cameraScannerOptions(CameraScannerOptions.ENABLED)
            // Optional, default ENABLED.
            .nfcScannerOptions(NfcScannerOptions.ENABLED)
            // Optional, default DEFAULT.
            .theme(Theme.DEFAULT)
            // Optionally, the locale of the payment form is determined automatically.
            .locale(launchLocale)
            // Optional, the default is an empty list.
            .cards(cards)
            // Optionally, a unique payment identifier is generated automatically.
            .uuid("27fb1ebf-895e-4b15-bfeb-6ecae378fe8e")
            // Optionally, the time for generating the payment is set automatically.
            .timestamp(System.currentTimeMillis())
            // Опционально, по умолчанию NO_DELETE.
            .cardDeleteOptions(CardDeleteOptions.NO_DELETE)
            .build()

        // Calling up the payment screen.
        SDKForms.cryptogram(this, paymentConfig)
    }

    override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
        super.onActivityResult(requestCode, resultCode, data)
        // Processing the result.
        SDKForms.handleCryptogramResult(requestCode, data, object :
            ResultCryptogramCallback<CryptogramData> {

            override fun onSuccess(result: CryptogramData) {
                // The result of creating a cryptogram.
                when {
                    result.status.isSucceeded() -> {
                        val info = result.info
                        if (info is PaymentInfoNewCard) {
                            log("New card ${info.holder} ${info.saveCard}")
                        } else if (info is PaymentInfoBindCard) {
                            log("Saved card ${info.bindingId}")
                        } else if (info is PaymentInfoGooglePay) {
                            log("Google Pay ${info.order}")
                            googlePayCryptogram.text = result.cryptogram
                        }
                        log("$result")
                        log("Deleted cards ${result.deletedCardsList}")
                    }
                    result.status.isCanceled() -> {
                        log("canceled")
                        log("Deleted cards ${result.deletedCardsList}")
                    }
                }
            }

            override fun onFail(e: SDKException) {
                // An error has occurred.
                log("${e.message} ${e.cause}")
            }
        })
    }
}
```

## Removing binding cards

It is possible to delete binding cards only from the cryptogram creation screen.

You must specify the option to delete a card (`YES_DELETE`) when creating a config. The default
is `NO_DELETE`. An example can be found in the documentation sections "Example Kotlin_ui (with GUI)"
or "Example java_ui (with GUI)".

After enabling the option, the "Pencil" icon will appear on the screen for creating a cryptogram.

![edited_card_list](https://github.com/MironBratenkov/doc/blob/main/images_android/images_android/edited_card_list.png)

![dropped_card_list](https://github.com/MironBratenkov/doc/blob/main/images_android/images_android/dropped_card_list.png)

# Example Java_ui (with GUI)

## Example of cryptogram formation

```java

import ru.rbs.mobile.payment.sdk.form.SDKConfigBuilder;
import ru.rbs.mobile.payment.sdk.form.SDKForms;

public class MarketApplication extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        SDKForms.INSTANCE.init(new SDKConfigBuilder()
                .keyProviderUrl("https://ecommerce.radarpayments.com/payment/se/keys.do")
                .build()
        );
    }
}

import ru.rbs.mobile.payment.sdk.core.model.ExpiryDate;
        import ru.rbs.mobile.payment.sdk.form.PaymentConfigBuilder;
        import ru.rbs.mobile.payment.sdk.form.ResultCryptogramCallback;
        import ru.rbs.mobile.payment.sdk.form.SDKException;
        import ru.rbs.mobile.payment.sdk.form.SDKForms;
        import ru.rbs.mobile.payment.sdk.form.model.CameraScannerOptions;
        import ru.rbs.mobile.payment.sdk.form.model.Card;
        import ru.rbs.mobile.payment.sdk.form.model.CardSaveOptions;
        import ru.rbs.mobile.payment.sdk.form.model.CryptogramData;
        import ru.rbs.mobile.payment.sdk.form.model.HolderInputOptions;
        import ru.rbs.mobile.payment.sdk.form.model.PaymentConfig;
        import ru.rbs.mobile.payment.sdk.form.model.PaymentInfo;
        import ru.rbs.mobile.payment.sdk.form.model.PaymentInfoBindCard;
        import ru.rbs.mobile.payment.sdk.form.model.PaymentInfoGooglePay;
        import ru.rbs.mobile.payment.sdk.form.model.PaymentInfoNewCard;

public class MainActivity extends AppCompatActivity {

    private void executeCheckout() {
        // List of binding cards.
        Set<Card> cards = new HashSet();
        cards.add(new Card("492980xxxxxx7724", "ee199a55-cf16-41b2-ac9e-cc1c731edd19", new ExpiryDate(2025, 12)));
        cards.add(new Card("558620xxxxxx6614", "6617c0b1-9976-45d9-b659-364ecac099e2", new ExpiryDate(2024, 6)));
        cards.add(new Card("415482xxxxxx0000", "3d2d320f-ca9a-4713-977c-c852accf8a7b", new ExpiryDate(2019, 1)));
        cards.add(new Card("411790xxxxxx123456", "ceae68c1-cb02-4804-9526-6d6b2f1f2793", null));

        // Order ID is required.
        String order = "00210bac-0ed1-474b-8ec2-5648cdfc4212";
        PaymentConfig paymentConfig = new PaymentConfigBuilder(order)
                // Optional, by default localized translation "Pay".
                .buttonText("Оплатить 200 Ꝑ")
                // Optional, default HIDE.
                .cardSaveOptions(CardSaveOptions.YES_BY_DEFAULT)
                // Optional, default HIDE.
                .holderInputOptions(HolderInputOptions.VISIBLE)
                // Optional, default true.
                .bindingCVCRequired(false)
                // Optional, default ENABLED.
                .cameraScannerOptions(CameraScannerOptions.ENABLED)
                // Optionally, the locale of the payment form is determined automatically.
                .locale(launchLocale)
                // Optional, the default is an empty list.
                .cards(cards)
                // Optionally, a unique payment identifier is generated automatically.
                .uuid("27fb1ebf-895e-4b15-bfeb-6ecae378fe8e")
                // Optionally, the time for generating the payment is set automatically.
                .timestamp(System.currentTimeMillis())
                .build();

        // Calling up the payment screen.
        SDKForms.INSTANCE.cryptogram(MainActivity.this, paymentConfig);
    }

    @Override
    protected void onActivityResult(int requestCode, final int resultCode, @Nullable Intent data) {
        super.onActivityResult(requestCode, resultCode, data);

        // Processing the result.
        SDKForms.INSTANCE.handleCryptogramResult(requestCode, data, new ResultCryptogramCallback<CryptogramData>() {
            @Override
            public void onSuccess(CryptogramData result) {
                // The result of creating a cryptogram.
                if (result.getStatus().isSucceeded()) {
                    PaymentInfo info = result.getInfo();
                    if (info instanceof PaymentInfoNewCard) {
                        PaymentInfoNewCard newCardInfo = (PaymentInfoNewCard) info;
                        log("New card " + newCardInfo.getHolder() + " " + newCardInfo.getSaveCard());
                    } else if (info instanceof PaymentInfoBindCard) {
                        PaymentInfoBindCard bindCard = (PaymentInfoBindCard) info;
                        log("Saved card " + bindCard);
                    } else if (info instanceof PaymentInfoGooglePay) {
                        PaymentInfoGooglePay googlePay = (PaymentInfoGooglePay) info;
                        log("Google pay " + googlePay);
                    }
                    log(result.toString());
                } else if (result.getStatus().isCanceled()) {
                    log("canceled");
                }
            }

            @Override
            public void onFail(SDKException e) {
                // An error has occurred.
                log(e.getMessage() + " " + e.getCause());
            }
        });
    }
}
```

