# Backend Credentials and License

The SDKs need two things from Euronovate: a **license** (checked offline on the device) and a **service account**
(used to log in to the OCR and Vision services). Request them at
[support@euronovate.com](mailto:support@euronovate.com?subject=ENMobileOCR%20license%20request), telling us your app
ids (Android `applicationId`, iOS bundle id) and whether you need OCR, Vision or both.

## What you receive and where it goes

| Value | Android and iOS field | Notes |
|---|---|---|
| License file `.enlic` | `enAuthJwt` | Pass the **text** of the file, not its path. One file per platform. |
| Authentication URL | `authenticationUrl` | Without the tenant: the SDK calls `<authenticationUrl>/<tenant>` |
| Tenant | `authenticationTenant` | |
| Client id | `authenticationClientId` | |
| User and password | `authenticationUser`, `authenticationPassword` | |
| — | `authenticationGrantType` | Always `"password"` |
| OCR service URL | `ocrServiceUrl` | Without `/v2`: the SDK adds it |
| Vision service URL | `visionServiceUrl` | |

OCR and Vision use the **same account**: pass the same values to both configurations. `enAuthServerUrl` and
`enAuthLicenseKey` stay `null` / `nil`.

The license must contain the product of the SDK and of the platform: a license issued for Android does not work on
iOS, and an OCR-only license does not start Vision.

## Load the license

```kotlin
// Android: file copied to res/raw/enauth_license.enlic
val enAuthJwt = context.resources.openRawResource(R.raw.enauth_license)
    .bufferedReader().use { it.readText() }.trim()
```

```swift
// iOS: file added to the app bundle
let url = Bundle.main.url(forResource: "license", withExtension: "enlic")!
let enAuthJwt = try String(contentsOf: url, encoding: .utf8)
    .trimmingCharacters(in: .whitespacesAndNewlines)
```

## Check the account

Before integrating, call the token endpoint directly. It is the same request the SDK makes at init:

```bash
curl -X POST "<AUTHENTICATION_URL>/<TENANT>" \
  --data-urlencode "username=<USER>" --data-urlencode "password=<PASSWORD>" \
  --data-urlencode "client_id=<CLIENT_ID>" --data-urlencode "grant_type=password"
```

| Answer | Meaning |
|---|---|
| 200 with `access_token` | The account works: the same values will work in the SDK |
| 401 `invalid_grant` | Wrong user or password, **or wrong tenant** (a wrong tenant looks exactly like a wrong password) |
| 404 | Tenant missing from the URL, or wrong authentication URL |

The [[Doctor Tool|Doctor-Tool]] runs this check for you, together with the license and service checks.

## Keep them safe

The SDK needs the user and password on the device, so they end up inside your app. The account Euronovate gives you
only has the permissions needed for OCR and Vision, but still:

- never commit them: load them from your build configuration (as the sample apps do with `secrets.properties` and
  `Secrets.plist`, both excluded from git) or from your back end;
- keep them in secure storage on the device (Android Keystore / `EncryptedSharedPreferences`, iOS Keychain);
- use separate test and production accounts, and ask us to rotate the password if you think it has leaked.

The SDKs never write passwords, tokens or the license to their logs.
