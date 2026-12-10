# OCR: Documents, MRZ, Barcode

The OCR SDK has three screens. Each one opens the back camera, guides the user, takes the photo, sends it to the OCR
service and returns the result as JSON.

| Screen | Android | iOS | Reads |
|---|---|---|---|
| Document | `ocrSdk.Read(...)` | `ReadDocumentView(...)` | a supported identity document, front and (if needed) back |
| MRZ | `ocrSdk.ReadMrz(...)` | `ReadMrzView(...)` | the machine-readable zone of passports and ID cards |
| Barcode | `ocrSdk.ReadBarcode(...)` | `ReadBarcodeView(...)` | the barcode of a document |

| | MRZ | Document | Barcode |
|---|---|---|---|
| Android | <img src="images/android-mrz.png" alt="MRZ screen on Android" width="220"> | <img src="images/android-document-front.png" alt="Document screen on Android, front side" width="220"> | <img src="images/android-barcode.png" alt="Barcode screen on Android" width="220"> |
| iOS | <img src="images/ios-mrz.png" alt="MRZ screen on iPad" width="220"> | <img src="images/ios-document-front.png" alt="Document screen on iPad, front side" width="220"> | <img src="images/ios-barcode.png" alt="Barcode screen on iPad" width="220"> |

*Auto-capture off: the shutter button is shown. The thumbnail at the top shows what to frame. Personal data
covered.*

Initialize the SDK first ([[Android Quick Start|Android-Quick-Start]], [[iOS Quick Start|iOS-Quick-Start]]): before a
successful init every screen returns `SdkNotInitialized`.

## Parameters

| Parameter | Meaning |
|---|---|
| `documentCountry`, `documentType`, `documentVersion` | Document screen only: which document to read, from `getSupportedDocuments()` |
| `returnAcquiredImage` | Also return the captured photos (front and back) with the result |
| `autoCaptureEnabled` | Take the photo automatically when the document is steady and sharp; when off, the screen shows a shutter button |
| `photoQualityCheckEnabled` | Reject blurry or overexposed photos before sending them, and ask the user to retry |
| `autoCaptureMotionThreshold` | Auto-capture sensitivity, see below |
| `hapticFeedbackEnabled` | Vibrate at every capture (useful with auto-capture, to notice the switch from front to back) |
| `onBackPressed` | Called when the user leaves the screen |
| `onResult` | Called once with the result |
| `isRead…Presented` | iOS only: the binding of the `fullScreenCover` that shows the screen |

### Auto-capture

The screen takes the photo after several consecutive frames that are sharp and still. `autoCaptureMotionThreshold`
is how much movement still counts as "still": higher values shoot sooner and more easily, lower values wait for a
steadier hand.

| Platform | Recommended start | Notes |
|---|---|---|
| Android | `9.0` | tuned on a tablet held in hand; also the SDK default |
| iOS | `6.8` | tuned on iPad |

Try it on the devices your users have: the sample apps have a slider for this value. If the screen never shoots, raise
it; if it shoots blurry photos, lower it (the quality check also rejects them).

## Choose a document

`getSupportedDocuments()` returns the documents the connected OCR service can read. Call it after a successful init
and use it to build a document picker (the thumbnails are images of a sample of each document):

<img src="images/android-ocr-documents.png" alt="Document picker on Android, built from getSupportedDocuments()" width="420"> <img src="images/ios-ocr-documents.png" alt="Document picker on iPad" width="420">

| Field | Meaning |
|---|---|
| `country`, `type`, `version` | pass them to the document screen |
| `isDoubleSide` | the screen will also ask for the back |
| `documentRatioWidth`, `documentRatioHeight` | shape of the frame shown on the camera |
| front / back thumbnail | Android: `frontThumbnailBase64` (Base64 image); iOS: `frontThumbnail` (`UIImage`) |

```kotlin
// Android: plain function, null when the list is not available
val documents: List<OcrSupportedDocument>? = ocrSdk.getSupportedDocuments()

ocrSdk.Read(
    documentCountry = doc.country,
    documentType = doc.type,
    documentVersion = doc.version.toInt(),
    returnAcquiredImage = true,
    autoCaptureEnabled = true,
    photoQualityCheckEnabled = true,
    autoCaptureMotionThreshold = 9.0,
    hapticFeedbackEnabled = true,
    onBackPressed = { /* close the screen */ },
    onResult = { result -> /* see below */ },
)
```

```swift
// iOS: async
let documents = await ENMobileOCRSDK.shared.getSupportedDocuments() ?? []

ReadDocumentView(documentCountry: doc.country,
                 documentType: doc.type,
                 documentVersion: doc.version,
                 isReadDocumentPresented: $showDocument,
                 returnAcquiredImage: true,
                 autoCaptureEnabled: true,
                 photoQualityCheckEnabled: true,
                 autoCaptureMotionThreshold: 6.8,
                 hapticFeedbackEnabled: true,
                 onBackPressed: { showDocument = false },
                 onResult: { result in /* see below */ })
```

If the list cannot be downloaded at init, `initializationWarnings` contains `SupportedDocumentsUnavailable`: the
document screen is not available, MRZ and barcode keep working.

## Results

| Android `OcrResult` | iOS `OCRResult` | Meaning |
|---|---|---|
| `Ok(result, acquiredFrontImage, acquiredBackImage, metrics)` | `.ok(json, front, back, metrics)` | `result` / `json` is the JSON returned by the OCR service; images only with `returnAcquiredImage` |
| `Cancel` | `.cancel` | the user left the screen |
| `SdkNotInitialized` | `.sdkNotInitialized` | init missing or failed |
| `DocumentNotSupported` | `.documentNotSupported` | the requested document is not in the service list |
| `CannotGetSupportedDocuments` | `.cannotGetSupportedDocuments` | the document list could not be downloaded |
| `IssueWithImages` | `.issueWithImages` | the photo could not be captured or did not pass the quality check |
| `Error(error)` | `.error(error)` | network, HTTP or parsing error |

```kotlin
onResult = { result ->
    when (result) {
        is ENMobileOcrSDK.OcrResult.Ok -> handleJson(result.result)
        ENMobileOcrSDK.OcrResult.Cancel -> Unit
        else -> showError(result)
    }
}
```

```swift
onResult: { result in
    if case .ok(let json, let front, let back, _) = result { handle(json, front, back) }
}
```

The Euronovate demo app shows the JSON as a list of fields, with the checks done by the service:

<img src="images/android-result.png" alt="OCR result on Android" width="400"> <img src="images/ios-result.png" alt="OCR result on iPad" width="400">

The content of the JSON depends on the document and on the OCR service version: read the fields you need and ignore
the others. Never log or store document data you do not need.
