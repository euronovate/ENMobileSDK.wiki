# Licensing

The SDK starts only with a valid license. Android and iOS are separate licenses.

## Get a license

Write to [support@euronovate.com](mailto:support@euronovate.com?subject=ENMobileSDK%20license%20request) with:

- company and contact person;
- app name, Android **package name** and/or iOS **bundle identifier**;
- offline or online license (below), evaluation or production.

Pricing: [info@euronovate.com](mailto:info@euronovate.com).

## Offline or online

| | Offline | Online |
|---|---|---|
| You receive | a token (text) | a license key and a server URL |
| Network | never used | needed to activate; then checked every few hours |
| Configure (Android) | `ENAuthConfig(licenseKey = "", serverUrl = "", jwt = token)` | `ENAuthConfig(licenseKey = key, serverUrl = url, jwt = "")` |
| Configure (iOS) | `ENAuthConfig(baseUrl: "", license: "", jwt: token)` | `ENAuthConfig(baseUrl: url, license: key, jwt: "")` |

<details>
<summary>How the online check works</summary>

After the first activation the SDK stores the license on the device and contacts the server again only when it
is older than 4 hours, when a module is about to expire, or when the requested modules change.

If the server cannot be reached, the SDK keeps working with the stored license until it expires. If the server
answers that the license is not valid, initialization ends with an error and every module refuses to work
(`licenseNotValid`). The SDK shows nothing to the user: your app decides what to say, using the initialization
callback.
</details>

## Keep it safe

- Do not commit the license to a public repository and do not paste it in issues or chats.
- If it leaks, ask support to revoke it and issue a new one.

## Errors

| Message | Cause |
|---|---|
| `No product to activate` | the license is for the other platform |
| `licenseNotValid` | expired or revoked license, or a package name / bundle id that does not match |
