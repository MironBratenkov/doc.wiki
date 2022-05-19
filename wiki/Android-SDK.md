# RBS Payment SDK

## Project modules diagram

![payment_sdk_modules_EN](https://github.com/MironBratenkov/doc/blob/main/images_android/images_android/payment_sdk_modules_EN.png)




## SDK Core

**Uses if you need only a token with data passed as parameters.**

* Token generation (Payment string Processor, RSA Cipher)
* Validators (Order Number, Card Number, Card Holder, Card Expiry, Card BindingId, PubKey)
* Models (CardInfo, CardParams, ExpiryDate, Key, ParamField, BindingParams)

## SDK Forms

**Use if you need a token with data filled via UI**

* UI Forms (New card, Cards list, Selected card)
* Filling in card information using the camera or NFC
* CardInfoProvider (provides visual information about a card by card number)
* KeyProvider (provides a key to encrypt the token)
* Google Pay

## SDK Payment

**Uses if you need whole cycle of payment**

* Performs a full payment cycle using data from the payment gateway api

## SDK TheeDS

**Uses if you need a accept 3ds transaction**

* 3ds v2 support

## Connecting to a Gradle project by adding .aar library files

You must add the `sdk_core-release.aar` library file to the `libs` folder, then specify the
dependency of the added library.

If you want to use the GUI, you should also add the `sdk_ui-release.aar` library to the `libs`
folder and indicate the dependency.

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
    // if you want to use a graphical interface
    implementation(group = "", name = "sdk_ui-release", ext = "aar")

    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.3.7")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.3.7")
    implementation("com.caverock:androidsvg-aar:1.4")
    implementation("com.google.android.material:material:1.2.0-beta01")
    implementation("io.card:android-sdk:5.5.1")
    implementation("com.github.devnied.emvnfccard:library:3.0.1")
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
    // if you want to use GUI
    implementation(group: '', name: 'sdk_ui-release', ext: 'aar')

    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.3.7")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.3.7")
    implementation("com.caverock:androidsvg-aar:1.4")
    implementation("com.google.android.material:material:1.2.0-beta01")
    implementation("io.card:android-sdk:5.5.1")
    implementation("com.github.devnied.emvnfccard:library:3.0.1")
}
```