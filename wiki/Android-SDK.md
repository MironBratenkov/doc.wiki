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