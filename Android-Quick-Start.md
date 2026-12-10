# Android Quick Start

A Jetpack Compose app with two buttons, **Read MRZ** and **Liveness**, about 20 minutes from an empty project.
The same code, complete and compiled with every release, is in `android/sample` in the zip.
Video version: [watch it on YouTube](https://youtu.be/7L7xTZ22gxo).

**You need**: Android Studio, JDK 17 or later, a real device with a camera, `ENMobileOCR-<version>-android.zip`, a
license and a service account ([[Backend Credentials and License|Backend-Credentials-and-License]]).

## 1. Project and local repository

*New Project → Empty Activity*. Copy the `android/maven` folder of the zip into the project as
`libs/euronovate-maven` and declare it:

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("${rootDir}/libs/euronovate-maven") }
    }
}
```

## 2. Plugins and dependencies

The SDKs are provided through Hilt dependency injection. Kotlin 2.1 or later and Hilt 2.57 or later are required.

```kotlin
// build.gradle.kts (project)
buildscript {
    // Hilt 2.57 needs JavaPoet 1.13.0; the Android Gradle plugin brings an older one.
    dependencies { classpath("com.squareup:javapoet:1.13.0") }
}
plugins {
    id("com.android.application") version "8.13.0" apply false
    id("org.jetbrains.kotlin.android") version "2.2.20" apply false
    id("org.jetbrains.kotlin.plugin.compose") version "2.2.20" apply false
    id("org.jetbrains.kotlin.kapt") version "2.2.20" apply false
    id("com.google.dagger.hilt.android") version "2.57.2" apply false
}
```

```kotlin
// app/build.gradle.kts
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("org.jetbrains.kotlin.plugin.compose")
    id("org.jetbrains.kotlin.kapt")
    id("com.google.dagger.hilt.android")
}

android {
    compileSdk = 36
    defaultConfig { minSdk = 24 }
    buildFeatures { compose = true; buildConfig = true }
}

dependencies {
    implementation("com.euronovate.mobile:ocr-vision:2.1.0")   // the version of your zip
    implementation("com.google.dagger:hilt-android:2.57.2")
    kapt("com.google.dagger:hilt-android-compiler:2.57.2")
    implementation("androidx.hilt:hilt-navigation-compose:1.2.0")
}
```

```kotlin
@HiltAndroidApp
class MyApplication : Application()
```

Register it with `android:name=".MyApplication"` in the manifest and annotate the Activity with `@AndroidEntryPoint`.
Camera, microphone and internet permissions come from the SDK manifest; the SDK screens ask for them at runtime.

## 3. TLS on Android 13 and older

Some Euronovate services use a certificate chain that ends at *ISRG Root X2*, missing on older Android versions
(`CertPathValidatorException`). Copy `android/tls/isrg_root_x2.pem` of the zip to `res/raw/isrg_root_x2.pem` and trust
it **in addition to** the system roots, only for the Euronovate domains:

```xml
<!-- res/xml/network_security_config.xml -->
<network-security-config>
    <domain-config>
        <domain includeSubdomains="true">euronovate.com</domain>
        <domain includeSubdomains="true">euronovategroup.com</domain>
        <trust-anchors>
            <certificates src="system" />
            <certificates src="@raw/isrg_root_x2" />
        </trust-anchors>
    </domain-config>
</network-security-config>
```

```xml
<application android:name=".MyApplication"
             android:networkSecurityConfig="@xml/network_security_config" ...>
```

## 4. Credentials

Copy the license file to `res/raw/enauth_license.enlic`. Put the account in `secrets.properties` at the project root
(add it to `.gitignore`) and expose it through `BuildConfig`:

```properties
# secrets.properties
AUTH_URL=<authentication URL>
AUTH_TENANT=<tenant>
AUTH_CLIENT_ID=<client id>
AUTH_USER=<user>
AUTH_PASSWORD=<password>
OCR_SERVICE_URL=<OCR service URL>
VISION_SERVICE_URL=<Vision service URL>
```

```kotlin
// app/build.gradle.kts
val secrets = java.util.Properties().apply {
    rootProject.file("secrets.properties").takeIf { it.exists() }?.inputStream()?.use { load(it) }
}
android {
    defaultConfig {
        listOf("AUTH_URL", "AUTH_TENANT", "AUTH_CLIENT_ID", "AUTH_USER", "AUTH_PASSWORD",
               "OCR_SERVICE_URL", "VISION_SERVICE_URL").forEach {
            buildConfigField("String", it, "\"${secrets.getProperty(it, "")}\"")
        }
    }
}
```

## 5. ViewModel: initialize both SDKs

```kotlin
@HiltViewModel
class MainViewModel @Inject constructor(
    val ocrSdk: ENMobileOcrSDK,
    val visionSdk: ENMobileVisionSDK,
    @ApplicationContext private val context: Context,
) : ViewModel() {

    var status by mutableStateOf("Initializing…")
    var ready by mutableStateOf(false)
        private set

    init {
        viewModelScope.launch {
            val jwt = context.resources.openRawResource(R.raw.enauth_license)
                .bufferedReader().use { it.readText() }.trim()
            val ocr = ocrSdk.init(ENMobileOcrSDK.InitializationConfiguration(
                context = context,
                ocrServiceUrl = BuildConfig.OCR_SERVICE_URL,
                authenticationUrl = BuildConfig.AUTH_URL,
                authenticationTenant = BuildConfig.AUTH_TENANT,
                authenticationUser = BuildConfig.AUTH_USER,
                authenticationPassword = BuildConfig.AUTH_PASSWORD,
                authenticationClientId = BuildConfig.AUTH_CLIENT_ID,
                authenticationGrantType = "password",
                customizedColors = null,
                customizedStrings = null,
                localization = "en",
                logLevel = LogLevel.INFO,
                enAuthServerUrl = null,
                enAuthLicenseKey = null,
                enAuthJwt = jwt,
            ))
            val vision = visionSdk.init(ENMobileVisionSDK.InitializationConfiguration(
                context = context,
                visionServiceUrl = BuildConfig.VISION_SERVICE_URL,
                authenticationUrl = BuildConfig.AUTH_URL,
                authenticationTenant = BuildConfig.AUTH_TENANT,
                authenticationUser = BuildConfig.AUTH_USER,
                authenticationPassword = BuildConfig.AUTH_PASSWORD,
                authenticationClientId = BuildConfig.AUTH_CLIENT_ID,
                authenticationGrantType = "password",
                customizedColors = null,
                customizedStrings = null,
                localization = "en",
                logLevel = LogLevel.INFO,
                enAuthServerUrl = null,
                enAuthLicenseKey = null,
                enAuthJwt = jwt,
            ))
            ready = ocr is ENMobileOcrSDK.InitializationResult.Ok &&
                    vision is ENMobileVisionSDK.InitializationResult.Ok
            status = when {
                ocr is ENMobileOcrSDK.InitializationResult.Error -> "OCR: ${ocr.message}"
                vision is ENMobileVisionSDK.InitializationResult.Error -> "Vision: ${vision.message}"
                else -> "Ready"
            }
        }
    }
}
```

## 6. Screens

The SDK screens are composables: show them in place of your content and go back in the callbacks.

```kotlin
@Composable
fun MainScreen(vm: MainViewModel = hiltViewModel()) {
    var screen by remember { mutableStateOf("home") }
    when (screen) {
        "mrz" -> vm.ocrSdk.ReadMrz(
            returnAcquiredImage = false,
            autoCaptureEnabled = true,           // shoots when the document is steady and sharp
            photoQualityCheckEnabled = true,
            autoCaptureMotionThreshold = 9.0,    // see "Auto-capture" in the OCR page
            hapticFeedbackEnabled = true,
            onBackPressed = { screen = "home" },
            onResult = { result ->
                vm.status = if (result is ENMobileOcrSDK.OcrResult.Ok) result.result   // JSON
                            else "MRZ: ${result::class.simpleName}"
                screen = "home"
            },
        )
        "liveness" -> vm.visionSdk.Liveness(
            acquisitionDurationSeconds = 5,
            threshold = 0.5,
            faceMatchImageAndThreshold = null,
            phrases = null,
            autoCaptureEnabled = true,           // starts recording when the face is steady
            onResult = { result ->
                vm.status = if (result is ENMobileVisionSDK.LivenessResult.Ok) result.livenessResult   // JSON
                            else "Liveness: ${result::class.simpleName}"
                screen = "home"
            },
        )
        else -> Column(Modifier.padding(24.dp), verticalArrangement = Arrangement.spacedBy(16.dp)) {
            Button(onClick = { screen = "mrz" }, enabled = vm.ready) { Text("Read MRZ") }
            Button(onClick = { screen = "liveness" }, enabled = vm.ready) { Text("Liveness") }
            Text(vm.status)
        }
    }
}
```

Run the app on a device: after *Ready*, tap **Read MRZ** and frame the MRZ lines of a passport or ID card, then try
**Liveness**.

Next: [[OCR: Documents, MRZ, Barcode|OCR-Documents-MRZ-Barcode]] · [[Liveness and Face Match|Liveness-and-Face-Match]]
· [[Troubleshooting]]
