# Using with ENMobileSDK

ENMobileOCR and [ENMobileSDK](https://github.com/euronovate/ENMobileSDK) (electronic signature) share the Euronovate
licensing core: an app can use both, with one copy of the core.

| | Android | iOS |
|---|---|---|
| Licensing core | `com.euronovate.mobilesdk:core` 2.0.1 or later | `ENMobileSDK` package 2.0.1 or later |
| What to do | add both local Maven repositories (or merge them into one folder): Gradle picks the newest `core` | keep **one** `ENMobileSDK` folder next to `ENMobileOCR`: the one of the ENMobileSDK release, which contains everything the OCR needs |

## License

One license can contain the products of both SDKs: ask Euronovate for a license with signature, OCR and Vision for
your app, and pass the license text in `enAuthJwt` to ENMobileOCR and ENMobileVision too. The OCR SDKs check their own
products in it without touching the license of the signature SDK.

## Order of initialization

Initialize ENMobileSDK first, as its documentation describes, then ENMobileOCR and ENMobileVision. Each SDK keeps its
own backend login and its own logs.

## iOS: no second copy of the libraries

Both releases contain the same open-source libraries (Alamofire, Factory, ZIPFoundation, SwiftJWT, Reachability)
inside their packages. Link them once, from the `ENMobileSDK` package, and never add them again from their public
repositories or from CocoaPods.
