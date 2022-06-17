## Connecting to a Gradle project by adding maven implementation

You must specify the dependency of the added library.

### build.gradle.kts

```kotlin

val sdk_versions = 0.0.6

dependencies {
    // dependency is mandatory to add
    implementation("net.payrdr.mobile:sdk-core:$sdk_versions")
}
``` 

## Connecting to a Gradle project by adding .aar library files

You must add the `sdk_core-release.aar` library file to the `libs` folder, then specify the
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
    implementation(group = "", name = "sdk_core-release", ext = "aar")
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
    implementation(group: '', name: 'sdk_core-release', ext: 'aar')
}
```

# External dependencies

For generation token it is necessary to set the public key.

```kotlin
val publicKey: String =
    "-----BEGIN PUBLIC KEY-----MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAoIITqh9xlGx4tWA+aucb0V0YuFC9aXzJb0epdioSkq3qzNdRSZIxe/dHqcbMN2SyhzvN6MRVl3xyjGAV+lwk8poD4BRW3VwPUkT8xG/P/YLzi5N8lY6ILlfw6WCtRPK5bKGGnERcX5dqL60LhOPRDSYT5NHbbp/J2eFWyLigdU9Sq7jvz9ixOLh6xD7pgNgHtnOJ3Cw0Gqy03r3+m3+CBZwrzcp7ZFs41bit7/t1nIqgx78BCTPugap88Gs+8ZjdfDvuDM+/3EwwK0UVTj0SQOv0E5KcEHENL9QQg3ujmEi+zAavulPqXH5907q21lwQeemzkTJH4o2RCCVeYO+YrQIDAQAB-----END PUBLIC KEY-----"
```

# Token generation method

```kotlin
val context: Context = //android context for getting string resources
val sdkCore: SDKCore = SDKCore(context)

val cardParams: CardParams = CardParams(
    mdOrder = "mdOrder",
    pan = "5536913776755304",
    cvc = "123",
    expiryMMYY = "12/22",
    cardHolder = "Korotkov Alex",
    pubKey = "publicKey"
)
val tokenResult = sdkCore.generationWithCard(cardParams)


val bindingParams: BindingParams = BindingParams(
    mdOrder = "mdOrder",
    bindingID = "das",
    cvc = "123",
    pubKey = "publicKey"
)

val tokenResult = sdkCore.generateWithBinding(bindingParams)

```

# Models

## CardParams

|Property name|Data type|Default value|Optional|Description|
|:-----------|:------|:------|:-----|:---------|
|mdOrder|String| - | No |order number|
|pan|String| - | No |card number| 
|cvc|String| - | No |secret crd code| 
|expiryMMYY|String| - | No |expiry date for card| 
|cardHolder|String?| - | No |first and last name of cardholder| 
|pubKey|String| - | No | public key| 

## BindingParams

|Property name|Data type|Default value|Optional|Description|
|:-----------|:------|:------|:-----|:---------|
|mdOrder|String| - | No |order number|
|bindingId|String| - | No |number of binding card| 
|cvc|String?| - | No |secret code for card| 
|pubKey|String| - | No |public key| 

## TokenResult

|Property name|Data type|Default value|Optional|Description|
|:-----------|:--------|:------|:-----|:---------|
|token|String?| - | No |token as string|
|errors|Map<ParamField, String>| - | No |error while generating token| 

# Field validation errors

|ParamField|Error|Description|
|:-----------|:---------|:---------------------|
| PAN        | required | An empty field is specified  |
|            | invalid  |Invalid value    |
|            | invalid-format  | Invalid characters are used. Only numbers are available   |
| CVC        | required | An empty field is specified  |
|            | invalid  | Invalid value   |
| EXPIRY     | required | An empty field is specified  |
|            | invalid  | Invalid value   |
|            | invalid-format  | The format does not match the template MM/YY   |
| CARDHOLDER | required | An empty field is specified  |
|            | invalid  | Invalid value   |
|            | invalid-format  | Invalid characters are used. Only characters and the space bar are available   |
| BINDING_ID | required | An empty field is specified  |
|            | invalid  | Invalid value   |
| MD_ORDER   | required | An empty field is specified  |
|            | invalid  | Invalid value   |
| PUB_KEY    | required | An empty field is specified  |

# Example Kotlin_core (no GUI)

## Example of cryptogram formation

```kotlin

import net.payrdr.mobile.payment.sdk.core.SDKCore
import net.payrdr.mobile.payment.sdk.core.TokenResult
import net.payrdr.mobile.payment.sdk.core.model.BindingParams
import net.payrdr.mobile.payment.sdk.core.model.CardParams
import net.payrdr.mobile.payment.sdk.core.validation.BaseValidator
import net.payrdr.mobile.payment.sdk.core.validation.CardCodeValidator
import net.payrdr.mobile.payment.sdk.core.validation.CardExpiryValidator
import net.payrdr.mobile.payment.sdk.core.validation.CardHolderValidator
import net.payrdr.mobile.payment.sdk.core.validation.CardNumberValidator
import net.payrdr.mobile.payment.sdk.core.validation.OrderNumberValidator

class MainActivity : AppCompatActivity() {
    // initialization of validators for card information entry fields
    private val cardNumberValidator by lazy { CardNumberValidator(this) }
    private val cardExpiryValidator by lazy { CardExpiryValidator(this) }
    private val cardCodeValidator by lazy { CardCodeValidator(this) }
    private val cardHolderValidator by lazy { CardHolderValidator(this) }
    private val orderNumberValidator by lazy { OrderNumberValidator(this) }
    private val sdkCore by lazy { SDKCore(context = this) }

    override fun onCreate(savedInstanceState: Bundle?) {
        // installation of validators on the card information entry fields
        cardNumberInput.setupValidator(cardNumberValidator)
        cardExpiryInput.setupValidator(cardExpiryValidator)
        cardCodeInput.setupValidator(cardCodeValidator)
        cardHolderInput.setupValidator(cardHolderValidator)
        mdOrderInput.setupValidator(orderNumberValidator)

        // creation of an object and initialization of fields for a new card
        val params = CardParams(
            mdOrder = mdOrderInput.text.toString(),
            pan = cardNumberInput.text.toString(),
            cvc = cardCodeInput.text.toString(),
            expiryMMYY = cardExpiryInput.text.toString(),
            cardHolder = cardHolderInput.text.toString(),
            pubKey = pubKeyInput.text.toString()
        )
        // method call to get the cryptogram for a new card
        sdkCore.generateWithCard(params)

        // Creation of an object and initialization of fields for the linked card
        val params = BindingParams(
            mdOrder = mdOrderInput.text.toString(),
            bindingID = bindingIdInput.text.toString(),
            cvc = "123",
            pubKey = pubKeyInput.text.toString()
        )
        // method call to get the cryptogram for the linked card
        sdkCore.generateWithBinding(params)
    }
}
```