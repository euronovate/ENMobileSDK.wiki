# iOS Quick Start

From an empty project to a signed PDF. The code on this page is tested on a device with every release.

Video version: [watch it on YouTube](https://youtu.be/26Nd1xWTNfQ).

**You need**: a Mac with Xcode 26 or later, `ENMobileSDK-<version>-ios.zip`, an iOS license. No CocoaPods.

## 1. Add the SDK to the project

Create a project with *File → New → Project → iOS App*, interface **SwiftUI**, minimum deployment **iOS 15.0**.

Copy the `ios/ENMobileSDK` folder of the zip next to your project. In Xcode: *File → Add Package Dependencies… →
Add Local…*, select the copied `ENMobileSDK` folder, and add the **ENMobileSDK** product to your app target.

That single product gives you every module (`import ENViewer`, `import ENSignatureBox`, …).

<details>
<summary>Your app already uses one of the open-source libraries of the SDK?</summary>

The package includes its open-source dependencies (ZIPFoundation, swift-log, Reachability and others, listed in
`ios/INTEGRATION_IOS.md`). Remove the copy you added from Swift Package Manager or CocoaPods, otherwise the two
copies clash at build or launch time.
</details>

## 2. Add the files

Add to the app target:

| File | From |
|---|---|
| `enmobilesdk_license.txt` | your license (text). Keep it out of public repositories |
| `EuronovateSA_2029.pem` | `certificates/` in the zip |
| `sample.pdf` | a PDF with a signature field, e.g. `ios/sample/DemoLocalSign/Resources/1-mandatory.pdf` |

## 3. Initialize and sign

The whole app: one button that signs `sample.pdf`, and a status line.

```swift
import SwiftUI
import ENMobileSDK
import ENViewer
import ENPDFMiddleware
import ENBioLibrary
import ENSignatureBox
import ENPresenter

@main
struct SignDemoApp: App {
    @StateObject private var signer = Signer()

    var body: some Scene {
        WindowGroup {
            VStack(spacing: 24) {
                Text(signer.status).multilineTextAlignment(.center)
                Button("Sign sample PDF") { signer.signSample() }
                    .buttonStyle(.borderedProminent)
            }
            .padding()
            .onAppear { signer.start() }
        }
    }
}

@MainActor
final class Signer: ObservableObject {
    @Published var status = "Initializing…"

    /// Public key that encrypts the biometric data: see the Certificates page
    private let escrowCertificate = Signer.resource("EuronovateSA_2029", "pem").base64EncodedString()

    func start() {
        guard ENMobileSDK.shared == nil else { return }
        let license = String(decoding: Signer.resource("enmobilesdk_license", "txt"), as: UTF8.self)
            .trimmingCharacters(in: .whitespacesAndNewlines)

        Task {
            await ENMobileSDK
                .with(enAuthConfig: ENAuthConfig(baseUrl: "", license: "", jwt: license),   // offline license
                      enMobileSDKConfig: ENMobileSDKConfig(enabledLanguages: [.en],
                                                           keepScreenAlwaysOn: true,
                                                           considerAllSignatureFieldCharacters: false,
                                                           defaultSignatureMode: .graphometricFEA))
                .with(customTheme: nil)                                    // nil = the SDK's default look
                .with(certificateOwnerInfo: ENCertificateOwnerInfo())
                .with(logLevel: .info, logServerSource: .none)
                .with(initCallback: { [weak self] response in
                    Task { @MainActor in
                        if case .error(let error) = response { self?.status = "License error: \(error.localizedDescription)" }
                    }
                })
                .with(responseCallback: { [weak self] response in
                    Task { @MainActor in
                        if case .error(let error) = response { self?.status = "Error: \(error.localizedDescription)" }
                    }
                })
                .with(authenticable: ENBioLibrary.with(bioLibraryConfig: ENBioLibraryConfig(publicKey: escrowCertificate)).build())
                .with(authenticable: ENSignatureBox.with(signatureBoxConfig: ENSignatureBoxConfig(
                    signatureSourceType: .any,                             // finger or Apple Pencil
                    signatureImageConfig: .justSignature,
                    useAlpha: false,
                    signatureContentMode: .ignoreFieldRatio,
                    enableSignatureOverwrite: true)).build())
                .with(authenticable: ENPDFMiddleware.with(config: ENPDFMiddlewareConfig(
                    closeDocumentStatusOnConfirm: true, abortDocumentStatusOnCancel: false)).build())
                .with(authenticable: ENPresenter())
                .with(authenticableToEndBuilder: ENViewer.with(config: ENViewerConfig(
                    signFieldPlaceholder: .defaultPlaceholder)).build())
                .build()

            // Subscribe after build(): initialization clears earlier subscriptions
            ENMobileSDK.subscribe(toSocketEvent: .closedDocument()) { [weak self] payload in
                Task { @MainActor in
                    if case .local(let path) = payload as? DocumentEventPayload { self?.status = "Signed: \(path)" }
                }
            }
            ENMobileSDK.subscribe(toSocketEvent: .abortedDocument) { [weak self] _ in
                Task { @MainActor in self?.status = "Cancelled" }
            }
            if status == "Initializing…" { status = "Ready" }
        }
    }

    func signSample() {
        guard let url = Bundle.main.url(forResource: "sample", withExtension: "pdf") else { return }
        let document = ENDocum(name: "sample", url: url.absoluteString, publicKey: escrowCertificate)
        ENMobileSDK.publish(model: document,
                            toListenerToEvent: .signLocalDocument(document: document, forcedSignatureMode: .graphometricFEA))
    }

    private static func resource(_ name: String, _ ext: String) -> Data {
        guard let url = Bundle.main.url(forResource: name, withExtension: ext),
              let data = try? Data(contentsOf: url) else { fatalError("Missing \(name).\(ext) in the app bundle") }
        return data
    }
}
```

<details>
<summary>What each piece does</summary>

| Piece | Role |
|---|---|
| `ENAuthConfig` | the license; with an online license pass `license` and `baseUrl` instead of `jwt` ([[Licensing]]) |
| `ENMobileSDKConfig` | languages and default signature mode (FEA or FES) |
| `ENCertificateOwnerInfo` | owner data of the certificate that seals the PDF ([[Certificates]]) |
| `ENBioLibrary` | captures and encrypts the biometric data of the signature |
| `ENSignatureBox` | the signature pad |
| `ENPDFMiddleware` | reads the signature fields and writes the signed PDF |
| `ENViewer`, `ENPresenter` | show the document |
| `.closedDocument` / `.abortedDocument` | the user confirmed (you get the path of the signed PDF) or cancelled |
</details>

## 4. Run

Choose your **Team** under *Signing & Capabilities*, run on an iPad or iPhone, tap **Sign sample PDF**, tap the
signature field, sign, then **Confirm** in the pad and in the bottom bar. The status shows the path of the signed
PDF.

| 1. Tap the field | 2. Sign and confirm | 3. The signature is in the document |
|---|---|---|
| ![Signature field in a contract](images/android-2-viewer.png) | ![Signature pad](images/android-3-signature-pad.png) | ![Signature applied](images/android-4-signed-field.png) |

When every required field is signed, **Confirm** in the bottom bar seals the document:

<img src="images/android-5-all-signed.png" alt="All signatures done, ready to confirm" width="360">

*Screens taken on Android: the iOS SDK shows the same viewer and signature pad.*

## Next steps

- Sign your own PDFs: [[Preparing PDFs|Preparing-PDFs]].
- Your colors and fonts: pass your own `ENTheme` to `with(customTheme:)` ([iOS reference](https://github.com/euronovate/ENMobileSDK/blob/main/docs/README.md)).
- Something went wrong: [[Troubleshooting]].
