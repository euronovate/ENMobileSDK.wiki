# Android Quick Start

From an empty project to a signed PDF. The code on this page is tested on a device with every release.

Video version: [watch it on YouTube](https://youtu.be/5sOpoG0yrlw).

**You need**: Android Studio, JDK 17 or later, `ENMobileSDK-<version>-android.zip`, an Android license.

## 1. Add the SDK to the project

Create a project with *File → New → New Project → Empty Activity* (minimum SDK 24 or later).

Copy the `android/maven` folder of the zip into the project as `libs/enmobile-maven`, then in
`settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://jitpack.io") }               // some open-source libraries used by the SDK
        maven { url = uri("${rootDir}/libs/enmobile-maven") }   // Euronovate libraries from the zip
    }
}
```

and in `app/build.gradle.kts`:

```kotlin
android {
    packaging {
        resources {
            excludes += "META-INF/DEPENDENCIES"
            excludes += "META-INF/versions/9/OSGI-INF/MANIFEST.MF"
        }
    }
}

dependencies {
    implementation("com.euronovate:enmobilesdk:2.0.1")   // every module in one line
}
```

<details>
<summary>Only some modules?</summary>

`com.euronovate:enmobilesdk` pulls in all nine modules. To keep the app smaller, declare only the ones you use
instead: the list is in the [Android integration guide](https://github.com/euronovate/ENMobileSDK/blob/main/docs/android/INTEGRATION_ANDROID.md).
</details>

## 2. Add the files

| File | Where |
|---|---|
| your license (text) | `app/src/main/res/raw/enmobilesdk_license.txt` |
| `certificates/EuronovateSA_2029.pem` from the zip | `app/src/main/assets/` |
| a PDF with a signature field, e.g. `android/sample/app/src/main/assets/1-mandatory.pdf` | `app/src/main/assets/sample.pdf` |

Keep the license out of public repositories.

## 3. Application class

The SDK needs to know the current screen, so your `Application` must extend `ENApplication`:

```kotlin
class MyApplication : ENApplication()   // import com.euronovate.utils.applicationcontext.ENApplication
```

```xml
<!-- AndroidManifest.xml -->
<application android:name=".MyApplication" ...>
```

## 4. Initialize and sign

The whole `MainActivity`: one button that signs `sample.pdf`, and a status line.

```kotlin
class MainActivity : ComponentActivity() {

    private var status by mutableStateOf("Initializing…")

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        initSdk()
        setContent {
            MaterialTheme {
                Column(
                    Modifier.fillMaxSize().padding(24.dp),
                    verticalArrangement = Arrangement.Center,
                    horizontalAlignment = Alignment.CenterHorizontally,
                ) {
                    Text(status)
                    Spacer(Modifier.height(24.dp))
                    Button(onClick = { signSamplePdf() }) { Text("Sign sample PDF") }
                }
            }
        }
    }

    private fun initSdk() {
        val license = resources.openRawResource(R.raw.enmobilesdk_license)
            .bufferedReader().use { it.readText() }.trim()

        // services shared by all modules
        ENContextManager.initBuilder(ENContextProvider(applicationContext))
        ENSettings.with(ENSettings.Builder().build())
        ENLogger.with(ENLogger.Builder().with(ENLoggerConfig(debuggable = true, logLevel = ENLogger.INFO)).build())
        ENTimeConsumingUtils.with(ENTimeConsumingUtils.Builder().build())

        val builder = ENMobileSDK.Builder()
            .with(applicationContext)
            .with(ENAuthConfig(licenseKey = "", serverUrl = "", jwt = license))   // offline license
            .with(ENMobileSdkConfig(defaultSignatureMode = SignatureMode.GraphometricFea))
            .with { response ->
                runOnUiThread {
                    status = when (response) {
                        is ENMobileSDKResponse.success -> "Ready"
                        is ENMobileSDKResponse.error -> "License error: ${response.error.message}"
                    }
                }
            }
        builder.with(ENDefaultTheme())
        builder.withBio(ENBio.Builder().build())
        builder.withSignatureBox(ENSignatureBox.Builder()
            .with(ENSignatureBoxConfig(
                signatureSourceType = ENSignatureSourceType.Any,   // finger or stylus
                signatureImageConfig = ENSignatureImageConfig(
                    useAlpha = false, signatureContentMode = ENSignatureContentMode.ignoreFieldRatio),
            )).build())
        builder.withPdfMiddleware(ENPdfMiddleware.Builder()
            .with(ENPdfMiddlewareConfig(closeDocumentStatusOnConfirm = true, abortDocumentStatusOnCancel = false))
            .build())
        builder.withViewer(ENViewer.Builder().with(ENViewerConfig(
            signFieldPlaceholder = ENSignFieldPlaceholder.defaultPlaceholder())).build())
        ENPresenter.with(ENPresenter.Builder().build())
        builder.build()

        // the outcome: confirmed (signed PDF in PdfContainer.path) or cancelled
        ENMobileSDK.subscribeEvent(ENEventCallback(ENEventType.closedDocument) { data ->
            runOnUiThread { status = "Signed: ${(data as? PdfContainer)?.path}" }
        })
        ENMobileSDK.subscribeEvent(ENEventCallback(ENEventType.abortedDocument) {
            runOnUiThread { status = "Cancelled" }
        })
    }

    private fun signSamplePdf() {
        ENMobileSDK.emitEvent(
            ENEventType.signDocument,
            ENSignDocument(
                documentType = ENDocumentSourceType.asset("sample.pdf"),
                // public key that encrypts the biometric data: see the Certificates page
                certPemBase64 = ENBase64Utils.toBase64(assets.open("EuronovateSA_2029.pem").readBytes()),
            ),
        )
    }
}
```

<details>
<summary>Imports</summary>

```kotlin
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.euronovate.auth.model.ENAuthConfig
import com.euronovate.bio.ENBio
import com.euronovate.bio.extension.with as withBio
import com.euronovate.bio.model.enums.ENSignatureSourceType
import com.euronovate.logger.ENLogger
import com.euronovate.logger.model.ENLoggerConfig
import com.euronovate.mobilesdk.ENMobileSDK
import com.euronovate.mobilesdk.extensions.emitEvent
import com.euronovate.mobilesdk.extensions.subscribeEvent
import com.euronovate.mobilesdk.model.ENEventCallback
import com.euronovate.mobilesdk.model.ENMobileSDKResponse
import com.euronovate.mobilesdk.model.ENMobileSdkConfig
import com.euronovate.mobilesdk.model.SignatureMode
import com.euronovate.mobilesdk.model.enums.ENDocumentSourceType
import com.euronovate.mobilesdk.model.enums.ENEventType
import com.euronovate.mobilesdk.model.events.ENSignDocument
import com.euronovate.mobilesdk.theme.ENDefaultTheme
import com.euronovate.mobilesdk.theme.with
import com.euronovate.pdfmiddleware.ENPdfMiddleware
import com.euronovate.pdfmiddleware.extension.with as withPdfMiddleware
import com.euronovate.pdfmiddleware.model.ENPdfMiddlewareConfig
import com.euronovate.pdfmiddleware.model.PdfContainer
import com.euronovate.presenter.ENPresenter
import com.euronovate.signaturebox.ENSignatureBox
import com.euronovate.signaturebox.extension.with as withSignatureBox
import com.euronovate.signaturebox.model.ENSignatureBoxConfig
import com.euronovate.signaturebox.model.ENSignatureImageConfig
import com.euronovate.signaturebox.model.enums.ENSignatureContentMode
import com.euronovate.utils.context.ENContextManager
import com.euronovate.utils.context.ENContextProvider
import com.euronovate.utils.preferences.ENSettings
import com.euronovate.utils.util.ENBase64Utils
import com.euronovate.utils.util.ENTimeConsumingUtils
import com.euronovate.viewer.ENViewer
import com.euronovate.viewer.extension.with as withViewer
import com.euronovate.viewer.model.ENViewerConfig
import com.euronovate.viewer.model.enums.ENSignFieldPlaceholder
```
</details>

<details>
<summary>What each piece does</summary>

| Piece | Role |
|---|---|
| `ENAuthConfig` | the license; with an online license pass `licenseKey` and `serverUrl` instead of `jwt` ([[Licensing]]) |
| `ENMobileSdkConfig` | default signature mode (FEA or FES) and the certificate that seals the PDF ([[Certificates]]) |
| `ENBio` | captures the biometric data of the signature |
| `ENSignatureBox` | the signature pad |
| `ENPdfMiddleware` | reads the signature fields and writes the signed PDF |
| `ENViewer`, `ENPresenter` | show the document |
| `closedDocument` / `abortedDocument` | the user confirmed (you get the signed PDF) or cancelled |
</details>

## 5. Run

Run on a device, tap **Sign sample PDF**, tap the signature field, sign, then **Confirm** in the pad and in the
bottom bar. The status shows the path of the signed PDF: it is in the app cache, so copy it where you need it.

| 1. Tap the field | 2. Sign and confirm | 3. The signature is in the document |
|---|---|---|
| ![Signature field in a contract](images/android-2-viewer.png) | ![Signature pad](images/android-3-signature-pad.png) | ![Signature applied](images/android-4-signed-field.png) |

When every required field is signed, **Confirm** in the bottom bar seals the document:

<img src="images/android-5-all-signed.png" alt="All signatures done, ready to confirm" width="360">

*Screens from a 40-page demo contract with three signature fields.*

## Next steps

- Sign your own PDFs: [[Preparing PDFs|Preparing-PDFs]]. Other sources (file path, base64): `ENDocumentSourceType`.
- Your colors and fonts: themes in [ENCore](https://github.com/euronovate/ENMobileSDK/blob/main/docs/android/ENCore.md).
- Something went wrong: [[Troubleshooting]].
