# Upgrading from 1.x

2.0.0 follows Android 1.4.38 and iOS 1.3.11. Your code keeps working: most of the work is changing where the SDK
comes from.

## 1. Change where the SDK comes from

| | 1.x | 2.x |
|---|---|---|
| Android | Euronovate Artifactory, with credentials (no longer online) | `android/maven` folder of the zip, see step 1 of the [[Android Quick Start|Android-Quick-Start]] |
| iOS | CocoaPods (`euronovate-pods`) | local Swift package from the zip, see step 1 of the [[iOS Quick Start|iOS-Quick-Start]] |

Android coordinates do not change (`com.euronovate.mobilesdk:core`, `com.euronovate.viewer:viewer`, …): replace
the Artifactory block with the local folder and set the version to 2.x. On iOS remove the `EN*` pods from the
Podfile and add the package.

## 2. Check what changed

- **iOS 15.0 minimum** (was 14.5).
- **New look by default**: viewer with a top bar, card-style signature pad, system-style dialogs.
- **Invalid license**: on Android `ENViewer.start()` and `ENDigitalSignage.start()` no longer throw; the error goes to
  the initialization callback.

<details>
<summary>Keeping the 1.x look</summary>

Set the previous types explicitly. They still work in 2.x and will be removed in 3.0.

| | Android | iOS |
|---|---|---|
| Viewer | `ENViewerConfig(viewerType = ENViewerType.simple)` or `theme1` | `ENViewerConfig(viewerType: .layout1)` or `.layout2` |
| Signature pad | `ENSignatureBoxConfig(signatureBoxType = ENSignatureBoxType.simple)`, `simpleRightConfirm` or `theme1` | `ENSignatureBoxConfig(layoutType: .layout1)`, `.layout2` or `.layout3` |
| Dialogs | `ENDialogsTheme.dialogStyle()` = `classic` | `ENAlertTheme.alertStyle = .classic` |
</details>

Full list: the `CHANGELOG.md` in the zip, section 2.0.0.

## Staying on 1.x for now

1.x receives only critical fixes, on request. The documentation stays in
[ENMobileSDK-Android](https://github.com/euronovate/ENMobileSDK-Android) and
[ENMobileSDK-iOS](https://github.com/euronovate/ENMobileSDK-iOS).

- **Android**: the Euronovate Artifactory is no longer available. The 1.x libraries, version **1.4.37**, are attached
  to the [1.4.37 release](https://github.com/euronovate/ENMobileSDK-Android/releases/tag/1.4.37) with instructions:
  copy the folder into your project and replace the Artifactory repository, nothing else changes.
- **iOS**: the CocoaPods setup of 1.3.11 still works.
