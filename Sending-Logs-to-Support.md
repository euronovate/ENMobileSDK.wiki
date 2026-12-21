# Sending Logs to Support

The SDK keeps a log on the device. When you ask for help, attach it: it shows what the SDK did, step by step.
At the default (info) level it contains no license and no biometric data.

## 1. Add a "Send logs" action to your app

A button in a settings or help screen is enough. The SDK zips its log and opens the share sheet (mail, Drive,
Files, …).

```kotlin
// Android
import com.euronovate.logger.extension.sendLogEmailIntent
import com.euronovate.logger.extension.zipLogFile

if (ENLogger.getInstance().zipLogFile() != null) {
    ENLogger.getInstance().sendLogEmailIntent(appName = "MyApp", activity = this)
}
```

```swift
// iOS
let zipURL = ENLogger.shared.generateLogsZipFile()
let share = UIActivityViewController(activityItems: [zipURL], applicationActivities: nil)
share.popoverPresentationController?.sourceView = view   // required on iPad
present(share, animated: true)
```

The sample apps in the zip have this button.

## 2. Reproduce the problem, then send

Reproduce the problem on the device, tap **Send logs** and attach the zip to a ticket on the
[Euronovate Support Platform](https://support.euronovate.com/redmine), or to a
[GitHub issue](https://github.com/euronovate/ENMobileSDK/issues). Add:

- SDK version, device model and OS version;
- what you did, what you expected and roughly when it happened.

<details>
<summary>More detail in the log</summary>

The log level is set at initialization. Use info in production; for a hard problem switch to debug, reproduce it,
then switch back:

```kotlin
// Android
ENLogger.with(ENLogger.Builder().with(ENLoggerConfig(debuggable = true, logLevel = ENLogger.DEBUG)).build())
```

```swift
// iOS
.with(logLevel: .debug, logServerSource: .none)
```
</details>

Never send the license file or credentials: the log zip is all we need.
