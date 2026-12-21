# Troubleshooting

## Build

| Problem | Platform | Fix |
|---|---|---|
| `Could not resolve com.euronovate:enmobilesdk` | Android | the `maven { url = … }` path must point to the `maven` folder copied from the zip |
| `Could not resolve` an open-source library | Android | add `maven { url = uri("https://jitpack.io") }` to the repositories |
| `2 files found with path 'META-INF/…'` | Android | add the `packaging { resources { excludes … } }` block of the [[Android Quick Start|Android-Quick-Start]] |
| `Duplicate class …` | Android | your app adds another version of a library the SDK uses: keep one |
| Duplicate framework or class (e.g. ZIPFoundation) | iOS | the package already contains its open-source libraries: remove your own copy |
| `Module compiled with Swift … cannot be imported` | iOS | use Xcode 26 or later |

## Runtime

| Problem | Platform | Fix |
|---|---|---|
| Crash with `NullPointerException` in `ENApplication.currentActivity` | Android | your `Application` must extend `ENApplication` and be declared in the manifest |
| Crash `missingParameterOfInitLibrary: pdfMiddlewareConfig` | Android | pass `ENPdfMiddlewareConfig` to `ENPdfMiddleware.Builder()` |
| `License error` at start, or `licenseNotValid` | both | see [[Licensing]] |
| "Generic error" when confirming the signature | Android | pass the biometric data certificate with the document ([[Certificates]]) |
| Event callbacks never called | iOS | subscribe **after** `build()`: initialization clears earlier subscriptions |
| No signature field in the document | both | the PDF has no signature tag: see [[Preparing PDFs|Preparing-PDFs]] |
| Stylus or finger refused on the pad | both | `signatureSourceType` limits the input: use `Any` / `.any` |

Still stuck? Open a ticket on the [Euronovate Support Platform](https://support.euronovate.com/redmine) or an
[issue](https://github.com/euronovate/ENMobileSDK/issues) with the SDK log:
[[Sending Logs to Support|Sending-Logs-to-Support]].
