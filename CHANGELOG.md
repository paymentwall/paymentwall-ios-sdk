# Changelog

## 4.2.0 - 2026-09-28

Existing integrations keep working. Every change below either needs no code or is opt-in.

Add the package from `https://github.com/paymentwall/paymentwall-ios-sdk`, from `4.2.0`. Products:
`PWCoreSDK`, and `PWMyCardPlugin` if you offer MyCard.

### Card payments
* [ADDED] When the issuer supports it, the 3-D Secure challenge now appears natively in your app
  instead of in a web view. Otherwise the web-view flow is unchanged. A native challenge takes two
  charges: charge the token as usual, and if the SDK then reports a token with `secureToken` set,
  charge again with `secure_token` and `charge_id`. Send `reference_id` from
  `PWBrickToken.secureReferenceId` whenever it is set; without it, the gateway can't offer a native
  challenge for that payment.
* [ADDED] `PWBrickToken.secureReferenceId`, `.secureToken` and `.chargeId`, the three values a
  3-D Secure 2 charge needs. All three are nil when the payment has no 3-D Secure session.
* [CHANGED] `-[PWOptionBrick handleBackendChargeResult:chargeObject:secureURL:errorMessage:]` now
  reads the charge response you pass in. If `chargeObject` has a `secure` object, the SDK starts the
  challenge from it, so you can pass the gateway's response through unchanged. Passing `secureURL:`
  yourself works as before.
* [CHANGED] A charge held for fraud review (`captured: true` with `risk: "pending"`) is no longer
  reported as `PWPaymentResponseCodeSuccessful`. The SDK now shows a "Payment under review" screen
  and polls the charge. An approved charge reports success, a rejected one reports failure, and a
  review still open when the screen closes reports the new `PWPaymentResponseCodePending`.
  * Treat `PWPaymentResponseCodePending` like `PWPaymentResponseCodeUnknown`: it is neither a
    success nor a failure, so ship when Paymentwall's pingback arrives.
  * A `switch` over `PWPaymentResponseCode` with no `default` warns until you add the new case. The
    case is at the end of the enumeration, so existing cases keep their raw values.
  * Polling needs a secret key in the app, which we don't recommend. Without one, the SDK skips the
    review screen and reports `Pending` immediately. To enable polling, set
    `PWOptionBrick.overrideSecretKey` or `-[PWCoreSDK setGlobalSecretKey:]`, keeping in mind that
    anyone can extract a key from an app.
  * An `approved` charge, or a charge response with no `risk` field, behaves as before, including
    the "Store card?" prompt.

### PWCoreSDK
* [ADDED] `-[PWCoreSDK setShowsSuccessScreen:]`. Set it to `NO` to return a successful payment to
  your app immediately, without the SDK's confirmation countdown. `-paymentResponse:` is still
  called exactly once with the same response. The processing and failure screens are unchanged.
  Defaults to `YES`.
* [ADDED] `overrideProjectKey` on `PWPaymentOptionProtocol` (`@optional`), so an option can carry
  its own key and one app can pay through more than one Paymentwall project. See
  *Two projects in one app* in the [integration guide](INTEGRATION.md).
* [CHANGED] The payment sheet is now one flat list, with one row per option in the order you
  register them. Previously, options were split into a top-level group and a "Local Payments"
  sub-list.
* [CHANGED] You control the row order. Card and prepaid were previously moved above local methods
  regardless of registration order. If you want cards first, put them first in the array.
* [CHANGED] A global project key is no longer required when every option has its own. The check now
  runs per option, and one global key no longer covers an option with no key of its own.
* [CHANGED] The payment screens link to Paymentwall's privacy policy in their footer, so payers can
  read it before they pay.
* [DEPRECATED] `-[PWPaymentOptionProtocol presentation]` and `PWPaymentOptionPresentationMain`. The
  SDK no longer reads them. They still compile and will be removed in the next major version.
