# paymentwall-ios-sdk

The Paymentwall iOS SDK lets you accept payments inside your iOS app. Paymentwall is a payment
gateway covering more than 200 countries and 100+ alternative payment methods. We provide native
payment screens that run inside your app, so your payers never leave it for a browser. The screens
follow the payer's light or dark mode and format the total the way it is written in the payer's
region.

Get started with our [integration guide](INTEGRATION.md) and the [Demo](Demo) app.

> [!NOTE]
> Updating from 3.x? Version 4 ships through Swift Package Manager as signed dynamic frameworks,
> with fewer modules. It isn't on CocoaPods: `pod 'PWCoreSDK'` still resolves 3.1.1 and won't
> receive v4.

## Releases

- The [changelog](CHANGELOG.md) summarizes the changes in each release.

## Requirements

- iOS 15.0 and above
- Xcode 15 and above
- Swift is optional. The API is Objective-C and works from either language; our samples are in Swift.
- Device `arm64`; simulator `arm64` and `x86_64`, so the SDK runs on Apple Silicon Macs

## How it works

1. Add the package to your app.
2. Your app builds a `PWPaymentObject` and presents the SDK.
3. The SDK shows a payment screen with the methods you listed, takes the payment, and hands back a
   typed result.
4. Your server confirms the payment when Paymentwall's pingback arrives. Treat the pingback as the
   record of truth (more in [Confirming a payment](#confirming-a-payment)).

## Credentials

Your app needs a project key. You can find it in the application settings of your Merchant Account
at [paymentwall.com](https://api.paymentwall.com/developers/applications).

The project key is also your public key, and the card form uses the same value. If card payments
fail with *"Public key is missed or invalid"*, enable card processing for the project in the
merchant portal.

Keep your secret key on your server. Some payment methods need a signed request: your server signs
it and passes the signature back to the app. For more information, see
[Signing on your server](INTEGRATION.md#signing-on-your-server).

> [!WARNING]
> Anyone can extract files from an app bundle. If a secret key has shipped inside an app, treat it
> as compromised.

## Add the SDK

The SDK ships through Swift Package Manager. In Xcode, choose **File > Add Package Dependencies…**
and enter

```
https://github.com/paymentwall/paymentwall-ios-sdk
```

then pick **Up to Next Major Version** from `4.2.0`. If you use a `Package.swift` instead:

```swift
dependencies: [
    .package(url: "https://github.com/paymentwall/paymentwall-ios-sdk", from: "4.2.0")
]
```

Add the `PWCoreSDK` product to your target. If you offer MyCard, also add `PWMyCardPlugin`.

> [!IMPORTANT]
> A plugin needs `PWCoreSDK` in the same target. Swift Package Manager can't declare a dependency
> between binary targets, so a plugin added on its own fails to link with an undefined symbol that
> names `PWCoreSDK`.

The frameworks are dynamic. Xcode embeds them for package dependencies; if you add an
`.xcframework` by hand, choose **Embed & Sign**. You don't need `-ObjC` in *Other Linker Flags*,
and Swift code doesn't need a bridging header. Use `import PWCoreSDK`.

To verify frameworks you received from someone else, check them against `SHA256SUMS` and the code
signature:

```sh
shasum -a 256 -c SHA256SUMS
codesign -dv --verbose=2 Frameworks/PWCoreSDK.xcframework   # TeamIdentifier=D44Q8LH786
```

The [integration guide](INTEGRATION.md) covers the full payment flow and every callback.

## Payment methods

| Method | What it is | How to add it |
|---|---|---|
| Local payments (`PWOptionWidget`) | Paymentwall's hosted page with local methods, bank transfer, cash and wallets, picked for the payer's country | Built in |
| Card (`PWOptionBrick`) | Visa, Mastercard and Amex in a native card form | Built in |
| Prepaid (`PWOptionMint`) | Vouchers and ePins | Built in |
| MyCard (`PWOptionMyCard`) | Taiwan prepaid card | Separate product: add `PWMyCardPlugin` |

The first three only need `PWCoreSDK`. You choose the methods for each payment, and the SDK shows
only those.

## Confirming a payment

`PWPaymentResponseCodeSuccessful` means the payer finished the flow on the device. It doesn't
confirm that the transaction settled. Deliver goods when your server receives the pingback.

`PWPaymentResponseCodeUnknown` means the SDK lost the page during the payment, and the charge may
or may not have been authorized. Reconcile it on your server instead of treating it as a failure.

## Diagnostics

The SDK logs nothing by default. To see what it's doing while you integrate:

```swift
import PWCoreSDK

PWCoreSDK.sharedInstance().setLogLevel(.info)
```

The logging API takes no strings, and the SDK strips the query from URLs before printing them, so
logs don't contain payment data. Turn logging off before you ship.

## Examples

- The [Demo](Demo) project is a complete integration built only against the frameworks published
  here. It contains no credentials; you enter your keys in the running app.

## Support

For questions and integration help, contact [support@paymentwall.com](mailto:support@paymentwall.com).

## License

[MIT](LICENSE)
