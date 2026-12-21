# ENMobileOCR

Add identity document reading and liveness checks to your Android or iOS app. Two SDKs, same API on both platforms:

- **OCR**: reads identity documents (front and back), the MRZ of passports and ID cards, and barcodes. Your app gets
  the recognized data as JSON.
- **Vision**: records a short video of the user's face and checks that a live person is in front of the camera
  (liveness), optionally comparing the face with a reference photo (face match).

The SDKs show ready-made camera screens: your app opens a screen and receives the result in a callback.

<img src="images/android-home.png" alt="Euronovate demo app on Android" height="420"> <img src="images/ios-home.png" alt="Euronovate demo app on iPad" height="420">

## Get going in three steps

1. **Download** the zip for your platform from the [Releases](https://github.com/euronovate/ENMobileOCR/releases).
   It contains everything: libraries, a sample app, an integration guide and a setup checker. No private
   repositories, no accounts to create. See [[Download and Releases|Download-and-Releases]].
2. **Ask for a license and a service account** at [info@euronovate.com](mailto:info@euronovate.com?subject=ENMobileOCR%20license%20request). The SDKs
   do not start without them. See [[Backend Credentials and License|Backend-Credentials-and-License]].
3. **Follow the quick start** for your platform, about 20 minutes from an empty project to an MRZ read and a liveness
   check:

   | Android | iOS |
   |---|---|
   | [[Android Quick Start|Android-Quick-Start]] | [[iOS Quick Start|iOS-Quick-Start]] |

Prefer to start from working code? Open the sample app in the zip (`android/sample` or `ios/sample`), add your
license and account, and run it on a device. Using an AI coding assistant? See
[[Build an App with AI|Build-an-App-with-AI]].

## How it works

```
your app ──init──▶ license check + login + service check
your app ──open screen──▶ camera ──capture──▶ Euronovate service ──JSON──▶ callback in your app
```

1. Your app initializes each SDK once (`init` on Android, `setup` on iOS): offline license check, login to the
   Euronovate back end, check of the service.
2. It opens a screen: `Read` (document), `ReadMrz`, `ReadBarcode` or `Liveness`.
3. The screen guides the user, captures automatically when the document or the face is steady, sends the images or
   the video to the service and returns the result.

The access token is renewed automatically: your app never handles it.

## More

- Features: [[OCR: Documents, MRZ, Barcode|OCR-Documents-MRZ-Barcode]] ·
  [[Liveness and Face Match|Liveness-and-Face-Match]] · [[Customization]]
- Help: [[Troubleshooting]] · [[Doctor Tool|Doctor-Tool]] · [[Sending Logs to Support|Sending-Logs-to-Support]]
- In the same app as the signature SDK: [[Using with ENMobileSDK|Using-with-ENMobileSDK]]
- Older versions: [[Legacy 1.x|Legacy-1.x]]
