# iOS Quick Start

A SwiftUI app with two buttons, **Read MRZ** and **Liveness**, about 20 minutes from an empty project.
The same code, complete and compiled with every release, is in `ios/sample` in the zip.
Video version: [watch it on YouTube](https://youtu.be/czST60fg0MY).

**You need**: Xcode 26 or later, an iPhone or iPad (the simulator has no camera), `ENMobileOCR-<version>-ios.zip`, a
license and a service account ([[Backend Credentials and License|Backend-Credentials-and-License]]). No CocoaPods and
nothing to download: the packages contain every library.

## 1. Project and packages

*File → New → Project → iOS App* (SwiftUI), deployment target iOS 15.0 or later.

Copy the two folders `ios/ENMobileOCR` and `ios/ENMobileSDK` of the zip into your project, **side by side**, for
example `Packages/ENMobileOCR` and `Packages/ENMobileSDK`: `ENMobileOCR` finds the licensing core in
`../ENMobileSDK`.

In Xcode: *File → Add Package Dependencies… → Add Local…*, select `Packages/ENMobileOCR` and add the products
**ENMobileOCRSDK** and **ENMobileVisionSDK** to your app target.

Do not add Alamofire, Factory, ZIPFoundation, SwiftJWT or Reachability again from their public packages: the
Euronovate frameworks use the copies inside the two packages, and a second copy breaks the build or the app at launch.

## 2. Info.plist

```xml
<key>NSCameraUsageDescription</key>
<string>Used to capture your document and your face</string>
<key>NSMicrophoneUsageDescription</key>
<string>Used to record the liveness video</string>
```

## 3. Credentials

Add the license file to the app target as `license.enlic`, and the account as `Secrets.plist` (keep both out of
git):

```xml
<!-- Secrets.plist -->
<dict>
    <key>AuthenticationUrl</key><string>authentication URL</string>
    <key>AuthenticationTenant</key><string>tenant</string>
    <key>AuthenticationClientId</key><string>client id</string>
    <key>AuthenticationUser</key><string>user</string>
    <key>AuthenticationPassword</key><string>password</string>
    <key>OcrServiceUrl</key><string>OCR service URL</string>
    <key>VisionServiceUrl</key><string>Vision service URL</string>
</dict>
```

```swift
// Secrets.swift
import Foundation

struct Secrets {
    let values: [String: String]
    let license: String

    static func load() -> Secrets? {
        guard let plist = Bundle.main.url(forResource: "Secrets", withExtension: "plist"),
              let values = NSDictionary(contentsOf: plist) as? [String: String],
              let licenseUrl = Bundle.main.url(forResource: "license", withExtension: "enlic"),
              let license = try? String(contentsOf: licenseUrl, encoding: .utf8)
        else { return nil }
        return Secrets(values: values, license: license.trimmingCharacters(in: .whitespacesAndNewlines))
    }
    subscript(_ key: String) -> String { values[key] ?? "" }
}
```

## 4. Initialize the SDKs

`ENMobileOCRSDK` and `ENMobileVisionSDK` both declare a type named `Configuration`, so create each configuration in a
file that imports **only** that module.

```swift
// OCRSetup.swift
import ENMobileOCRSDK

enum OCRSetup {
    /// nil when the SDK is ready, otherwise the error message.
    static func run(_ s: Secrets) async -> String? {
        let configuration = Configuration(
            ocrServiceUrl: s["OcrServiceUrl"],
            authenticationUrl: s["AuthenticationUrl"],
            authenticationTenant: s["AuthenticationTenant"],
            authenticationUser: s["AuthenticationUser"],
            authenticationPassword: s["AuthenticationPassword"],
            localization: "en",
            logLevel: .info,
            removeLogsOlderThanDays: 14,
            enAuthJwt: s.license,
            authenticationClientId: s["AuthenticationClientId"],
            authenticationGrantType: "password")
        switch await ENMobileOCRSDK.shared.setup(usingConfiguration: configuration) {
        case .ok: return nil
        case .error(let message): return "OCR: \(message)"
        @unknown default: return "OCR: unknown result"
        }
    }
}
```

```swift
// VisionSetup.swift
import ENMobileVisionSDK

enum VisionSetup {
    static func run(_ s: Secrets) async -> String? {
        let configuration = Configuration(
            visionServiceUrl: s["VisionServiceUrl"],
            authenticationUrl: s["AuthenticationUrl"],
            authenticationTenant: s["AuthenticationTenant"],
            authenticationUser: s["AuthenticationUser"],
            authenticationPassword: s["AuthenticationPassword"],
            localization: "en",
            logLevel: .info,
            removeLogsOlderThanDays: 14,
            enAuthJwt: s.license,
            authenticationClientId: s["AuthenticationClientId"],
            authenticationGrantType: "password")
        switch await ENMobileVisionSDK.shared.setup(usingConfiguration: configuration) {
        case .ok: return nil
        case .error(let message): return "Vision: \(message)"
        @unknown default: return "Vision: unknown result"
        }
    }
}
```

## 5. Screens

```swift
// ContentView.swift
import SwiftUI
import ENMobileOCRSDK
import ENMobileVisionSDK

struct ContentView: View {
    @State private var status = "Initializing…"
    @State private var ready = false
    @State private var showMrz = false
    @State private var showLiveness = false

    var body: some View {
        VStack(spacing: 16) {
            Button("Read MRZ") { showMrz = true }.disabled(!ready)
            Button("Liveness") { showLiveness = true }.disabled(!ready)
            Text(status).font(.footnote)
        }
        .buttonStyle(.borderedProminent)
        .padding(24)
        .task {
            guard let secrets = Secrets.load() else { status = "Add Secrets.plist and license.enlic"; return }
            if let error = await OCRSetup.run(secrets) { status = error; return }
            if let error = await VisionSetup.run(secrets) { status = error; return }
            status = "Ready"
            ready = true
        }
        .fullScreenCover(isPresented: $showMrz) {
            ReadMrzView(isReadMrzPresented: $showMrz,
                        returnAcquiredImage: false,
                        autoCaptureEnabled: true,          // shoots when the document is steady and sharp
                        photoQualityCheckEnabled: true,
                        autoCaptureMotionThreshold: 6.8,   // see "Auto-capture" in the OCR page
                        hapticFeedbackEnabled: true,
                        onBackPressed: { showMrz = false },
                        onResult: { result in
                            if case .ok(let json, _, _, _) = result { status = json } else { status = "MRZ: \(result)" }
                            showMrz = false
                        })
        }
        .fullScreenCover(isPresented: $showLiveness) {
            LivenessView(isLivenessPresented: $showLiveness,
                         acquisitionDurationSeconds: 5,
                         threshold: 0.5,
                         faceMatchImageAndThreshold: nil,
                         phrases: nil,
                         autoCaptureEnabled: true,
                         onResult: { result in
                             if case .ok(let json, _) = result { status = json } else { status = "Liveness: \(result)" }
                             showLiveness = false
                         })
        }
    }
}
```

Set your team in *Signing & Capabilities*, run the app on the device: after *Ready*, tap **Read MRZ** and frame the MRZ
lines of a passport or ID card, then try **Liveness**.

Next: [[OCR: Documents, MRZ, Barcode|OCR-Documents-MRZ-Barcode]] · [[Liveness and Face Match|Liveness-and-Face-Match]]
· [[Troubleshooting]]
