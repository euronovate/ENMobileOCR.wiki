# Troubleshooting

Start with the [[Doctor Tool|Doctor-Tool]]: it finds most setup problems. Then look for your symptom below. If it is
not here, [[send the logs to support|Sending-Logs-to-Support]].

## Initialization

| Symptom | Platform | Fix |
|---|---|---|
| `ENAuth license expired on <date> (product …)` | both | Ask Euronovate for a new `.enlic` file |
| `license does not include product …` | both | The license is for another SDK or platform: an Android license does not work on iOS, an OCR-only license does not start Vision |
| `ENAuth verification KO: …` | both | The license text is damaged or altered: copy the `.enlic` file again, as text, without editing it |
| HTTP 401 `invalid_grant` | both | Wrong user or password, **or wrong tenant**: test the account with `curl` ([[Backend Credentials and License|Backend-Credentials-and-License]]) |
| HTTP 404 at login | both | Wrong `authenticationUrl`, or tenant missing: the SDK calls `<authenticationUrl>/<tenant>` |
| Init OK, but warnings `OcrServiceUnreachable` or `SupportedDocumentsUnavailable` | both | The OCR service did not answer within 15 s, or the document list could not be downloaded: check `ocrServiceUrl` and the network. MRZ and barcode still work |
| Every OCR call fails with 404 or 400 | both | `ocrServiceUrl` must not end with `/v2/`: the SDK adds it |
| Every screen returns `SdkNotInitialized` | both | `init` / `setup` failed or had not finished when the screen was shown |

## Network

| Symptom | Platform | Fix |
|---|---|---|
| `CertPathValidatorException` | Android 13 and older | Add `isrg_root_x2.pem` and the network security config ([[Android Quick Start|Android-Quick-Start]], step 3) |
| Liveness fails with `API Network error` (404), OCR works | iOS, before 2.1.0 | Write `visionServiceUrl` without the final `/`, or upgrade to 2.1.0 |

## Build

| Symptom | Platform | Fix |
|---|---|---|
| `incompatible version of Kotlin` | Android | Use Kotlin 2.1 or later (plugin `org.jetbrains.kotlin.plugin.compose`) |
| Hilt cannot read the SDK classes, or `NoSuchMethodError` on JavaPoet | Android | Hilt 2.57 or later, and `classpath("com.squareup:javapoet:1.13.0")` in the project `buildscript` |
| `… is not annotated with @HiltAndroidApp` / SDK not injected | Android | `@HiltAndroidApp` on the Application (registered in the manifest), `@AndroidEntryPoint` on the Activity |
| `'Configuration' is ambiguous` | iOS | Create each configuration in a file that imports only `ENMobileOCRSDK` or only `ENMobileVisionSDK` |
| Duplicate symbols, or crash at launch in Alamofire / Factory | iOS | The app adds a library the packages already contain: remove the second copy |
| Xcode cannot resolve the package `ENMobileSDK` | iOS | `ENMobileOCR` and `ENMobileSDK` must be side by side in the same folder |

## Screens

| Symptom | Platform | Fix |
|---|---|---|
| Auto-capture never shoots | both | Raise `autoCaptureMotionThreshold` (Android `9.0`, iOS `6.8` to start), improve the light, or turn auto-capture off to use the shutter button ([[OCR: Documents, MRZ, Barcode|OCR-Documents-MRZ-Barcode]]) |
| Dark camera preview, hint text at the bottom under the shutter button | Android, before 2.1.0 | Show the SDK screen inside a `Box` or a `NavHost`, not directly in a Material3 `Surface`, or upgrade to 2.1.0 |
| Screens mirrored, or not mirrored, in Arabic | both | The layout direction follows `localization`, not the device language ([[Customization]]) |
| Black camera on the simulator | iOS | The simulator has no camera: use a device |
