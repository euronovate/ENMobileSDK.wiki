# ENMobileSDK

Add PDF signing with a handwritten, biometric signature to your Android or iOS app.
The user signs on the screen with a finger or a stylus; your app gets back a sealed PDF.

## Get going in three steps

1. **Download** the zip for your platform from the [Releases](https://github.com/euronovate/ENMobileSDK/releases).
   It contains everything: libraries, a sample app and the docs. No accounts, no private repositories.
2. **Ask for a license** at [support@euronovate.com](mailto:support@euronovate.com). The SDK does not start without
   one. See [[Licensing]].
3. **Follow the quick start** for your platform, about 15 minutes from an empty project to a signed PDF:

   | Android | iOS |
   |---|---|
   | [[Android Quick Start|Android-Quick-Start]] | [[iOS Quick Start|iOS-Quick-Start]] |

Prefer to start from working code? Open the sample app in the zip (`android/sample` or `ios/sample`), add your
license and run it.

## What happens when a user signs

| Tap the field | Sign | Done |
|---|---|---|
| ![Signature field in a contract](images/android-2-viewer.png) | ![Signature pad](images/android-3-signature-pad.png) | ![Signature applied](images/android-4-signed-field.png) |

```
your app ──open PDF──▶ viewer ──tap field──▶ signature pad ──confirm──▶ sealed PDF ──event──▶ your app
```

1. Your app initializes the SDK once and asks it to sign a PDF.
2. The SDK shows the document; the user taps a signature field and signs.
3. When all required fields are signed and the user confirms, the SDK seals the PDF and sends your app an event
   with the path of the signed file.

Which PDFs work, and how to place signature fields: [[Preparing PDFs|Preparing-PDFs]].

## Two kinds of signature

| Mode | What goes into the PDF | Typical use |
|---|---|---|
| **FEA** (advanced) | signature image + the encrypted biometric data (pressure, speed, timing) | contracts that must hold up in court |
| **FES** (simple) | signature image only | acknowledgements, internal forms |

Both modes seal the PDF, so any later change is detectable. The certificates involved are explained in
[[Certificates]].

## More

- [[Build an App with AI|Build-an-App-with-AI]]: let a coding assistant create the starter app from the zip.
- [[Troubleshooting]] and [[Sending Logs to Support|Sending-Logs-to-Support]].
- [[Upgrading from 1.x|Migrating-from-1.x]].
- Reference for every module and option: the [reference guides](https://github.com/euronovate/ENMobileSDK/blob/main/docs/README.md) (the same files are in the zip).
