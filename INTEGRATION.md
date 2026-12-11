# Integration guide

This guide walks through a complete integration, in the order you write it. To add the package
first, see [Add the SDK](README.md#add-the-sdk).

## Contents

- [A complete integration](#a-complete-integration)
- [Handling the response](#handling-the-response)
- [Payment methods](#payment-methods)
- [Where the widget code comes from](#where-the-widget-code-comes-from)
- [Two projects in one app](#two-projects-in-one-app)
- [Returning from another app](#returning-from-another-app)
- [Signing on your server](#signing-on-your-server)
- [Everything you can set](#everything-you-can-set)

## A complete integration

```swift
import PWCoreSDK
import UIKit

final class Checkout: NSObject, PWCoreSDKDelegate {

    func startPayment(from host: UIViewController) {
        let sdk = PWCoreSDK.sharedInstance()

        // Your project key, which is also your public key.
        sdk.setGlobalProjectKey("YOUR_PROJECT_KEY")

        // PWPaymentObject is immutable — everything is set here.
        let payment = PWPaymentObject(name: "Gold pack",
                                      price: NSDecimalNumber(string: "0.99"),
                                      itemID: "item456",
                                      userID: "user123",
                                      currency: "USD",
                                      image: nil)

        let card  = PWOptionBrick()
        let local = PWOptionWidget(type: .digitalGoodsFlexible)

        sdk.showPaymentVC(withParentVC: host,
                          paymentObject: payment,
                          paymentOption: [card, local],
                          delegate: self)
    }

    func paymentResponse(_ response: PWCoreSDKResponse) {
        // See "Handling the response".
    }
}
```

`userID` and `itemID` must be alphanumeric.

## Handling the response

Every payment ends with exactly one of these codes.

```swift
import PWCoreSDK

extension Checkout {

    func handle(_ response: PWCoreSDKResponse) {
        switch response.responseCode {

        case .successful:
            // The payer completed the flow on the device. NOT proof of a settled
            // transaction — deliver goods on your server's pingback.
            break

        case .failed:
            // The payment did not go through. The SDK has already told the payer.
            break

        case .cancel:
            // The payer backed out.
            break

        case .unknown:
            // Neither success nor failure: the SDK lost the page mid-payment, so the
            // charge may or may not have been authorized. Reconcile server-side.
            // Do not treat it as a failure — refusing to ship on this alone risks
            // refusing a payment that succeeded.
            break

        case .merchantProcessing:
            // Your backend has work to do. See "Card" below.
            break

        case .signatureRequiring:
            // You did not give the SDK a secret key. See "Signing on your server".
            break

        @unknown default:
            break
        }
    }
}
```

## Payment methods

### Card

```swift
import PWCoreSDK

extension Checkout {

    func makeCardOption() -> PWOptionBrick {
        return PWOptionBrick()
    }

    // The SDK collects the card and obtains a one-time token, then calls back with
    // `.merchantProcessing`. Create the charge from your backend — never from the app.
    func continueCardCharge(_ brick: PWOptionBrick, response: PWCoreSDKResponse) {
        guard response.paymentType == PWPaymentTypeBrick else { return }

        // POST response.token to your server, which calls
        //   https://api.paymentwall.com/api/brick/charge
        // and returns the result. Then:
        brick.handleBackendChargeResult(true,
                                        chargeObject: nil,   // the charge dict, to offer "save this card"
                                        secureURL: nil,      // a URL, to run 3-D Secure
                                        errorMessage: nil)   // a message, to show the failure dialog
    }
}
```

### Local payments

```swift
import PWCoreSDK

extension Checkout {

    func makeLocalOption() -> PWOptionWidget {
        let params = PWWidgetDigitalGoodsFlexible()
        params.widget = "pw_1"        // Optional — see "Where the widget code comes from".
        params.ag_type = "fixed"

        return PWOptionWidget(type: .digitalGoodsFlexible, extraParams: params)
    }
}
```

`extraParams` can be a dictionary or one of `PWWidgetDigitalGoodsFlexible`,
`PWWidgetDigitalGoodsDefaut`, `PWWidgetVirtualCurrency` or `PWWidgetCart`. If you set a value here
that `PWPaymentObject` also has (price, currency, user id, item name), the SDK uses the payment
object's value and ignores this one.

### Prepaid

```swift
import PWCoreSDK

extension Checkout {
    func makePrepaidOption() -> PWOptionMint { return PWOptionMint() }
}
```

### MyCard

```swift
import PWCoreSDK
import PWMyCardPlugin

extension Checkout {
    func makeMyCardOption() -> PWOptionMyCard { return PWOptionMyCard() }
}
```

## Where the widget code comes from

`params.widget` is optional.

A widget is a named set of payment methods that you configure in the
[Paymentwall merchant area](https://api.paymentwall.com/) (open your project, then **Widgets**).
Each widget has a short code such as `pw_1`, and that code decides which methods the hosted
checkout offers, and to whom.

| | What happens |
|---|---|
| Leave it out | Paymentwall offers whatever your project is set up to offer. Most integrations should do this, because you can then change the method list in the merchant area without releasing a new app version |
| Set it | The checkout offers exactly that widget. Use this when one app pays through several widgets, for example a different set of methods per storefront, country or price point |

Each widget code belongs to one project and only works with the project key it was created under.
If you move a payment to a different project, change both.

## Two projects in one app

One app can take payments through more than one Paymentwall project, for example cards on one and
local payments on another. Set the key on the option itself, and it overrides `setGlobalProjectKey` for
that option only:

```swift
import PWCoreSDK

extension Checkout {

    /// Your keys, from wherever your app keeps them — a build setting, your server, the keychain.
    /// They are written as inputs here rather than as literals on purpose: see the warning below.
    struct ProjectKeys {
        let brickPublic: String
        let localProject: String
        let localSecret: String
    }

    func makeTwoProjectOptions(keys: ProjectKeys) -> [PWPaymentOptionProtocol] {
        let card = PWOptionBrick()
        card.overrideProjectKey = keys.brickPublic

        let params = PWWidgetDigitalGoodsFlexible()
        params.widget = "pw_1"
        let local = PWOptionWidget(type: .digitalGoodsFlexible, extraParams: params)
        local.overrideProjectKey = keys.localProject
        local.overrideSecretKey = keys.localSecret

        return [card, local]
    }
}
```

Anything you don't override still comes from the global keys. If your app uses a single project,
you can skip this section.

### The card option only takes a public key

Your Brick project in the merchant area shows two keys: a public one and a private one. Only the
public key goes in the app.

The private key creates the charge, and that happens on your server. The SDK gives you a token to
send there (see [Handling the response](#handling-the-response)). The SDK itself never creates a
charge. For cards, the only key it sends over the network is the public one, when it swaps the card
details for that token.

> [!WARNING]
> Never ship the private key in your app. Anyone can read what's compiled into an app, and that
> key can charge money.

Local payments work the other way round. The SDK signs the widget's request on the device, so
`overrideSecretKey` above is that project's secret key. If you'd rather keep it out of the app
entirely, sign on your server instead (see [Signing on your server](#signing-on-your-server)).

## Returning from another app

Some payment methods hand the payer off to a bank or wallet app. Wire up both hooks below. If you
only add the first one, a return that arrives as a universal link never reaches the SDK.

```swift
import PWCoreSDK
import UIKit

final class PWAppDelegateHooks {

    func application(_ app: UIApplication, open url: URL) -> Bool {
        PWCoreSDK.sharedInstance().handlePingbackURL(url)
        return true
    }

    func application(_ app: UIApplication, continue activity: NSUserActivity) -> Bool {
        PWCoreSDK.sharedInstance().handlePingbackUniversalLink(activity)
        return true
    }
}
```

## Signing on your server

Some methods need a signed request. Keep your secret key out of your app, because anyone can
extract files from an app bundle.

If you haven't given the SDK a secret key, it calls back with `.signatureRequiring` and the string
to sign. Sign it on your server and pass the signature back:

```swift
import PWCoreSDK

extension Checkout {

    func signOnServer(_ response: PWCoreSDKResponse) {
        guard let stringToSign = response.stringToSign else { return }

        // Send stringToSign to your backend, which appends your secret key and hashes it
        // with the algorithm named by response.signatureAlgorithm (.MD5 or .SHA256).
        let signature = mySigningService(stringToSign, response.signatureAlgorithm)

        PWCoreSDK.sharedInstance().continuePayment(withSign: signature)
    }

    func mySigningService(_ s: String, _ algorithm: PWSignatureType) -> String { return "" }
}
```

## Everything you can set

Call all of these on `PWCoreSDK.sharedInstance()`. Only the project key is required. Everything
else has a default.

| Method | What it does | Default |
|---|---|---|
| `setGlobalProjectKey(_:)` | Your public project key. Required. | — |
| `showPaymentVC(withParentVC:paymentObject:paymentOption:delegate:)` | Starts a payment and presents the SDK's screens. | — |
| `setShowsSuccessScreen(_:)` | Whether the SDK draws its own "Paid" confirmation before calling you back. Set `false` when your app shows its own. | `true` |
| `showsSuccessScreen()` | Reads back what the above was set to. | `true` |
| `continuePayment(withSign:)` | Resumes a payment after your server signs the string you were given. | — |
| `setRequestTimeOut(_:)` | Network timeout, in seconds. Also bounds how long the SDK waits for you after `.merchantProcessing` or `.signatureRequiring`. | `60` |
| `setExtraParams(_:)` | Extra parameters added to every payment request. | none |
| `setLogLevel(_:)` | How much the SDK logs about its own network activity. It cannot log a request body, a header or a response body. Leave it off in a shipped app. | `.none` |
| `handlePingbackURL(_:)` | Hands the SDK a URL your app was opened with, when the payer returns from another app. | — |
| `handlePingbackUniversalLink(_:)` | The same, for a universal link. Returns whether the SDK handled it. | — |

### Showing your own success screen

With `setShowsSuccessScreen(false)`, `paymentResponse(_:)` is still called exactly once with the
same response. It just arrives a few seconds earlier, while your app is on screen, so show your
confirmation from there.

The processing indicator and the failure screen stay as they are. Someone who has just entered
their card details still needs to see that something is happening, and to hear about it when the
payment fails.

```swift
PWCoreSDK.sharedInstance().setShowsSuccessScreen(false)
```
