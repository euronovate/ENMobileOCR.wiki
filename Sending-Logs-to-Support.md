# Sending Logs to Support

Both SDKs keep a log on the device. When you ask for help, attach it: it shows what the SDK did, step by step.
The log never contains passwords, tokens or the license.

## 1. Add a "Send logs" action to your app

A button in a settings or help screen is enough: zip the log, share it, then delete the zip.

```kotlin
// Android
val zip: File? = ocrSdk.createLogsZipFile(context)
if (zip != null) {
    val uri = FileProvider.getUriForFile(context, "${context.packageName}.fileprovider", zip)
    context.startActivity(Intent.createChooser(
        Intent(Intent.ACTION_SEND).setType("application/zip")
            .putExtra(Intent.EXTRA_STREAM, uri)
            .addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION),
        "Send logs"))
}
// later, when the user is back in the app
ocrSdk.cleanLogZip(context)
```

The zip is in the app's private files folder: declare a `FileProvider` for it in your manifest (path type
`files-path`).

```swift
// iOS
let zipURL = try await ENMobileOCRSDK.shared.createLogsZipFile()
let share = UIActivityViewController(activityItems: [zipURL], applicationActivities: nil)
share.popoverPresentationController?.sourceView = view   // required on iPad
present(share, animated: true)
// later
try await ENMobileOCRSDK.shared.cleanLogZip()
```

The same functions exist on `ENMobileVisionSDK`.

## 2. Reproduce the problem, then send

Reproduce the problem on the device, tap **Send logs** and attach the zip to a ticket on the
[Euronovate Support Platform](https://support.euronovate.com/redmine), or to a
[GitHub issue](https://github.com/euronovate/ENMobileOCR/issues). Add:

- SDK version, device model and OS version;
- what you did, what you expected and roughly when it happened;
- the report of the [[Doctor Tool|Doctor-Tool]], if the problem is at initialization.

<details>
<summary>More detail in the log</summary>

The log level is set at initialization (`logLevel`). Use info in production; for a hard problem switch to debug,
reproduce it, then switch back. Log files older than `removeLogsOlderThanDays` are deleted at init.
</details>

Never send the license file, credentials or images of real documents: the log zip is all we need.
