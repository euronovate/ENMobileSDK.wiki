# Certificates

A signature uses two certificates with two different jobs. Most apps only need the first one, and the zip
provides it.

| | Biometric data certificate | Seal certificate |
|---|---|---|
| **Job** | encrypts the biometric data of each signature | seals the PDF, so any later change is detectable |
| **What you do** | ship `certificates/EuronovateSA_2029.pem` from the zip with your app | nothing: the SDK creates one on the device |
| **Needed for** | every signature, FEA and FES | every signed PDF |

## Biometric data certificate (escrow)

During an FEA signature the SDK records how the person signs (pressure, speed, timing) and stores it in the PDF,
**encrypted** with a public key. The matching private key is held in escrow by Euronovate. Nobody can read the
biometric data, your app included, unless it is decrypted by the key holder, for example for a handwriting
expert in a dispute.

`EuronovateSA_2029.pem` contains only the public key: it is not secret and can be bundled with the app.

| Platform | Where to pass it |
|---|---|
| Android | `ENSignDocument(certPemBase64 = …)` for each document |
| iOS | `ENBioLibraryConfig(publicKey:)` at initialization and `ENDocum(publicKey:)` for each document |

Pass it in FES mode too: the SDK needs it to complete the signature even when the biometric data is not stored in
the PDF.

**Expiry: 6 July 2029.** A later SDK release will ship its replacement; update the file in your app before that
date. To use a certificate whose private key you or a third party (for example a notary) holds, open a ticket on the
[Euronovate Support Platform](https://support.euronovate.com/redmine).

## Seal certificate

When the user confirms, the SDK signs the whole PDF with a digital signature (PAdES). Any PDF reader can then show
whether the document was changed after signing.

By default the SDK generates the key and the certificate on the device the first time it signs. You can set the
name shown in the certificate:

```kotlin
// Android
ENMobileSdkConfig(certificateOwnerInfo = ENCertificateOwnerInfo(
    organization = "My Company", countryCode = "IT", localityName = "Milan", commonName = "My App"))
```

```swift
// iOS
.with(certificateOwnerInfo: ENCertificateOwnerInfo(
    organization: "My Company", countryCode: "IT", localityName: "Milan", commonName: "My App"))
```

A generated certificate proves that the PDF was not changed, but PDF readers show it as "identity unknown",
because nobody vouches for it.

<details>
<summary>Using your own certificate (P12)</summary>

If you want the seal to show your organization as a verified signer, get a document-signing certificate from a
certification authority, as a `.p12` file with its password, and pass it at initialization:

```kotlin
// Android
ENMobileSdkConfig(certificateIntegrity = ENCertificateIntegrityType.P12(
    certificateBase64 = p12Base64, password = p12Password))
```

```swift
// iOS
ENMobileSDKConfig(enabledLanguages: [.en], certificateSourceType: .p12(base64: p12Base64, password: p12Password))
```

- On Android use a certificate with an **RSA 2048-bit** key.
- The `.p12` contains a private key: do not bundle it in clear in the app. Download it from your back end or store it
  in the platform keystore, and never commit it.
</details>
