# Legacy 1.x

The 1.x line (last versions: Android 1.0.16, iOS 1.0.4) is in maintenance: it receives only critical fixes, and no
new features. New integrations should start from 2.x.

## Moving to 2.x

The screens and their parameters are the same. What changes is the integration:

| | 1.x | 2.x |
|---|---|---|
| Distribution | private repositories (Artifactory, CocoaPods) | zip from the [Releases](https://github.com/euronovate/ENMobileOCR/releases): local Maven repository (Android), local Swift packages (iOS) |
| Licensing core | ENMobileSDK 1.x | ENMobileSDK core 2.0.1 or later, shared with the signature SDK |
| Android toolchain | Kotlin 1.x, Hilt 2.4x | Kotlin 2.1 or later, Hilt 2.57 or later, `compileSdk` 36 |
| iOS | CocoaPods, iOS 14.5 | Swift Package Manager, iOS 15.0, Xcode 26 or later |

Follow the [[Android Quick Start|Android-Quick-Start]] or the [[iOS Quick Start|iOS-Quick-Start]] for the new setup,
then read the *Before you upgrade* notes in `CHANGELOG.md`. Your backend account stays the same; ask Euronovate to
check that your license is valid for 2.x.

## Need 1.x?

If you still need a 1.x build, or a fix on it, open a ticket on the [Euronovate Support Platform](https://support.euronovate.com/redmine).
