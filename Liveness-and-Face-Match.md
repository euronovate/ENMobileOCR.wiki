# Liveness and Face Match

The Vision SDK has one screen. It opens the front camera, records a short video of the user's face, sends it to the
Vision service and returns the result as JSON:

- **liveness**: whether a live person was in front of the camera (not a photo, a screen or a mask);
- **face match** (optional): whether the face matches a reference image, for example the photo read from a document.

| Android | iOS |
|---|---|
| `visionSdk.Liveness(...)` | `LivenessView(...)` |

<img src="images/android-liveness.png" alt="Liveness screen on Android" height="420"> <img src="images/ios-liveness.png" alt="Liveness screen on iPad" height="420">

## Parameters

| Parameter | Meaning |
|---|---|
| `acquisitionDurationSeconds` | Length of the video, in seconds (5 is a good default) |
| `threshold` | Liveness threshold between 0 and 1 used by the service (0.5 is a good default) |
| `faceMatchImageAndThreshold` | `null` / `nil`, or a reference image with its match threshold: Android `Pair(bitmap, 0.7)`, iOS `(image, 0.7)` |
| `phrases` | `null` / `nil`, or phrases the user reads aloud during the recording, one at a time |
| `autoCaptureEnabled` | Start recording when the face is steady inside the oval; if no face is found, a record button appears so the user is never stuck |
| `onResult` | Called **once** with the result |
| `isLivenessPresented` | iOS only: the binding of the `fullScreenCover` that shows the screen |

```kotlin
visionSdk.Liveness(
    acquisitionDurationSeconds = 5,
    threshold = 0.5,
    faceMatchImageAndThreshold = null,   // or Pair(referenceBitmap, 0.7)
    phrases = null,
    autoCaptureEnabled = true,
    onResult = { result ->
        when (result) {
            is ENMobileVisionSDK.LivenessResult.Ok -> handle(result.livenessResult, result.livenessVideoPath)
            ENMobileVisionSDK.LivenessResult.Cancel -> Unit
            else -> showError(result)
        }
    },
)
```

```swift
LivenessView(isLivenessPresented: $showLiveness,
             acquisitionDurationSeconds: 5,
             threshold: 0.5,
             faceMatchImageAndThreshold: nil,     // or (referenceImage, 0.7)
             phrases: nil,
             autoCaptureEnabled: true,
             onResult: { result in
                 if case .ok(let json, let videoPath) = result { handle(json, videoPath) }
                 showLiveness = false
             })
```

## Results

| Android `LivenessResult` | iOS `LivenessResult` | Meaning |
|---|---|---|
| `Ok(livenessResult, livenessVideoPath)` | `.ok(json, videoPath)` | JSON returned by the Vision service and path of the recorded video |
| `Cancel` | `.cancel` | the user left the screen |
| `SdkNotInitialized` | `.sdkNotInitialized` | init missing or failed |
| `Error(error)` | `.error(error)` | network, HTTP or parsing error |

Each session delivers exactly one result: `Cancel` always means that the user really cancelled.

The video stays on the device, in your app's private storage (Android: the same file, overwritten at every session;
iOS: the app's temporary folder). Delete it when you no longer need it, and do not upload it elsewhere without the
user's consent.

## Tips for good results

- Even light on the face, no strong light behind the user.
- Face fully inside the oval, at arm's length; no sunglasses, hats or masks.
- The user keeps still during the recording; with `phrases`, they read each phrase aloud.
