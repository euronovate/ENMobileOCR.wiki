# Download and Releases

Every version is published on the [Releases](https://github.com/euronovate/ENMobileOCR/releases) page with one zip per
platform and a checksum file.

| File | Contents |
|---|---|
| `ENMobileOCR-<version>-android.zip` | `android/maven` (local Maven repository with the SDK and the Euronovate libraries it needs), `android/sample`, `android/tls` |
| `ENMobileOCR-<version>-ios.zip` | `ios/ENMobileOCR` and `ios/ENMobileSDK` (two local Swift packages with signed XCFrameworks), `ios/sample` |
| `SHA256SUMS.txt` | SHA-256 of both zips |

Both zips also contain `README.md`, `GUIDE.md` (integration guide, also online: [Android](https://github.com/euronovate/ENMobileOCR/blob/main/docs/android/GUIDE.md) · [iOS](https://github.com/euronovate/ENMobileOCR/blob/main/docs/ios/GUIDE.md)), `CHANGELOG.md`, `tools/enmobile-doctor.sh`
([[Doctor Tool|Doctor-Tool]]) and two files for AI coding assistants, `AI_PROMPT.md` and `AGENTS.md`
([[Build an App with AI|Build-an-App-with-AI]]).

## No private repositories

Everything Euronovate provides is inside the zip. The open-source libraries the SDKs use come from the public
repositories (Google Maven and Maven Central on Android). On iOS the packages already contain every library: nothing
is downloaded.

## Verify the download

```bash
shasum -a 256 -c SHA256SUMS.txt          # macOS / Linux
```

```powershell
Get-FileHash ENMobileOCR-<version>-android.zip -Algorithm SHA256   # Windows: compare with SHA256SUMS.txt
```

On iOS the XCFrameworks are signed by Euronovate SA (Apple Developer ID, team `R4V4NUQ9JG`): Xcode shows the
signature in the package's *Signature* section.

## Requirements

| | Android | iOS |
|---|---|---|
| Minimum OS | Android 5.0 (API 21) | iOS 15.0 |
| Build tools | JDK 17 or later, `compileSdk` 36, Kotlin 2.1 or later, Hilt 2.57 or later | Xcode 26 or later |
| Device | a real device with a camera | an iPhone or iPad (the simulator has no camera) |

## Upgrading

Read the *Before you upgrade* notes of every version between yours and the new one in `CHANGELOG.md`. Android and iOS
share the version number of each release.

Version 1.x: see [[Legacy 1.x|Legacy-1.x]].
