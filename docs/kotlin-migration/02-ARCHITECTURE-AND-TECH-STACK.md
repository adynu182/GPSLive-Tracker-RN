# 02 — Arsitektur & Tech Stack (100% Kotlin Android)

Dokumen ini mendefinisikan arsitektur teknis, stack teknologi beserta versi stabil terbaru (per Desember 2026), struktur folder/package Kotlin, keputusan teknis kritis (terutama MapLibre Compose vs Native `MapView`), izin Android, dan konfigurasi R8/ProGuard.

---

## 1. Pemetaan Tech Stack (React Native / Expo → 100% Kotlin)

| Lapisan | Project Sumber (RN / Expo) | Pengganti 100% Kotlin Android | Alasan |
|---|---|---|---|
| Bahasa | TypeScript `6.0.3` | **Kotlin `2.2.x`** | 100% Kotlin, null-safety, Coroutines & Flow |
| Build System | Expo / Metro / EAS | **Gradle (Kotlin DSL) + AGP `9.x` + Version Catalog (`libs.versions.toml`)** | Standar modern Android |
| UI Framework | React Native `0.86.3` | **Jetpack Compose + Material 3 (`compose-bom:2026.11.01`)** | UI deklaratif modern, desain fleksibel (Keputusan #2) |
| Navigasi | `expo-router` (`Stack`) | **Navigation Compose (`2.10.2`)** + Intent Deep Link parser di `MainActivity` | 2 rute (`JoinRoute`, `TrackerRoute`) + auto-join via Intent (Keputusan #7) |
| State Management | `zustand ^5.1.0` | **`ViewModel` + `StateFlow` (UDF)** + Singleton `SessionManager` / Repositories | Native, lifecycle-aware, tanpa boilerplate berlebih |
| Dependency Injection | Module singletons | **Hilt (`2.61`)** + KSP (atau manual `AppContainer` untuk project sekecil ini) | Hilt direkomendasikan agar mudah di-unit-test |
| Async & Concurrency | JS Promises / `async-await` / `setInterval` | **Kotlin Coroutines (`1.11.0`) + `Flow` / `callbackFlow`** | Cancellation terstruktur menggantikan `_generation` |
| Peta | `@maplibre/maplibre-react-native ^11.5.2` | **MapLibre Native Android SDK `13.8.0`** atau **MapLibre Compose `0.21.0`** *(lihat Bagian 3)* | Engine render identik & mendukung OpenFreeMap |
| Real-time DB | `firebase ^12.19.0` (RTDB) | **Firebase Android BoM `35.3.0` + `firebase-database`** | Interoperable 100% dengan RN/PWA |
| HTTP Client (OSRM) | `fetch()` | **Ktor Client `3.6.3` (`ktor-client-android` + `ContentNegotiation`)** atau OkHttp | 100% Kotlin, timeout & cancellation rapi |
| JSON Parsing | JS `JSON` | **`kotlinx-serialization-json 1.13.0`** | Compile-time safe, kompatibel R8 |
| Lokasi GPS | `expo-location` (`watchPositionAsync`) | **Google Play Services `play-services-location:21.4.0` (`FusedLocationProviderClient`)** | Akurasi tinggi & hemat baterai |
| Kompas / Heading | `expo-location` (`watchHeadingAsync`) | **Android `SensorManager` (`TYPE_ROTATION_VECTOR` + fallback `ACCELEROMETER` & `MAGNETIC_FIELD`)** | Tanpa dependensi tambahan |
| Penyimpanan Lokal | `@react-native-async-storage/async-storage` | **Jetpack DataStore Preferences `1.3.0`** | Asinkron, type-safe, pengganti resmi SharedPreferences |
| Network Monitor | `@react-native-community/netinfo` | **Android `ConnectivityManager.NetworkCallback`** | Built-in OS, real-time |
| Background Service | Tidak ada (hanya `keep-awake`) | **`LocationTrackingService` (`ForegroundService`, `type="location"`)** + sticky notification | Tetap melacak saat layar mati / app di-minimize (Keputusan #5) |
| Wake Lock (Foreground) | `expo-keep-awake` | **`view.keepScreenOn = true`** (saat `TrackerScreen` terbuka) | Tanpa permission `WAKE_LOCK` tambahan |
| Clipboard | `expo-clipboard` (belum dipakai UI) | **Android `ClipboardManager`** | Ikon salin kecil di samping kode room (Keputusan #6) |
| Share Sheet | `react-native` `Share.share` | **Android `Intent.ACTION_SEND` + `Intent.createChooser`** | Native system share |
| Toast Queue | `react-native-toast-message` | **Custom Compose Overlay (`ToastHost`)** dikendalikan `ToastQueueController` | Parity 1:1 styling, FIFO, & dynamic topOffset |
| Ikon | `@expo/vector-icons` (`MaterialCommunityIcons`) | **Vector Drawable XML hasil ekspor MDI** *(atau `material-icons-extended` untuk yang sama)* | Menjamin bentuk ikon 100% identik (lihat Doc 03) |
| Splash Screen | Expo Splash Config | **`androidx.core:core-splashscreen`** (`setKeepOnScreenCondition`) | Menunggu DataStore tema termuat tanpa *flash* |

---

## 2. Arsitektur Aplikasi

Menggunakan **Clean Architecture Ringan + MVVM + Unidirectional Data Flow (UDF)** yang proporsional dengan skala project (~2 layar, ~11 komponen):

```mermaid
flowchart TB
    subgraph UI["Layer UI (Jetpack Compose)"]
        Root["MainActivity + AppNavHost + GlobalToastHost"]
        Join["JoinScreen + JoinViewModel"]
        Tracker["TrackerScreen + TrackerViewModel"]
        MapComp["AppMapView + MemberMarkers + RouteLayer"]
    end

    subgraph Domain["Layer Domain / Core Logic"]
        GeoMath["GeoMath (haversine, bearing, smoothHeading)"]
        Constants["AppConstants (COLORS, EMOJIS, room code, regex)"]
        Models["Domain Models (MemberData, LastKnown, RouteInfo, ToastItem)"]
        UseCases["SessionController & RouteController"]
    end

    subgraph ServiceLayer["Layer Background Service"]
        FGS["LocationTrackingService (ForegroundService: location + Sticky Notification)"]
    end

    subgraph Data["Layer Data & Platform Services"]
        FBRepo["FirebaseRoomRepository (RTDB + onDisconnect + anti-ghost)"]
        OsrmClient["OsrmRoutingService (Ktor + GeoJSON)"]
        PrefsRepo["UserPreferencesRepository (DataStore Preferences)"]
        LocProvider["LocationTracker (FusedLocation + SensorManager + DemoMode)"]
        NetMonitor["NetworkMonitor (ConnectivityManager -> Flow)"]
    end

    Root --> Join
    Root --> Tracker
    Tracker --> MapComp
    Join --> UseCases
    Tracker --> UseCases
    Join --> PrefsRepo
    Tracker --> PrefsRepo
    UseCases --> FGS
    FGS --> LocProvider
    FGS --> UseCases
    UseCases --> FBRepo
    UseCases --> OsrmClient
    UseCases --> LocProvider
    UseCases --> NetMonitor
    UseCases --> GeoMath
    UseCases --> Constants
```

### Prinsip Penting Arsitektur
1. **Service-Owned Tracking Lifecycle (Krusial untuk Keputusan #5!):**
   Karena tracking harus tetap hidup saat `Activity` di-minimize atau layar mati, **`SessionController`, `RouteController`, `LocationTracker`, `FirebaseRoomRepository`, dan `NetworkMonitor` di-scope sebagai `@Singleton` (bukan di `ViewModel`!)**. `LocationTrackingService` bertindak sebagai *keep-alive host* berprioritas foreground dengan sticky notification yang mengobservasi `SessionStateHolder.state` untuk memperbarui teks notifikasi secara real-time.
   - `MainActivity` / `TrackerScreen` hanya **mengobservasi** `StateFlow` dan mengirim aksi UI — ketika user me-minimize app, `TrackerScreen` berhenti me-render peta tetapi `LocationTrackingService` terus menjalankan `FusedLocationProviderClient` → `FirebaseRoomRepository` → `RouteController`.
   - Saat user mengetuk `Keluar` (dialog) atau tombol aksi **`Hentikan`** di sticky notification, `SessionController.performLogout()` dipanggil → melepas semua listener → memanggil `LocationTrackingService.stop(context)` (`stopForeground` + `stopSelf()`).
2. **Single Source of Truth:** `SessionStateHolder` (DI singleton `StateFlow<SessionState>`) menyimpan seluruh state lintas-layar (termasuk `pendingDeepLinkRoom: String?` untuk Intent auto-join) — setara langsung dengan Zustand store di `src/state.ts`.
3. **Event-driven Camera Commands:** Counter integer di RN (`fitAllCounter`, `zoomInCounter`, `zoomOutCounter`, `resetCompassCounter`, `navZoomCounter`) diganti dengan **`SharedFlow<MapCameraCommand>`** (sealed interface: `ZoomIn`, `ZoomOut`, `ResetCompass`, `NavZoom`, `FitAll(bounds)`, `FlyTo(latLng, durationMs)`, `EaseTo(latLng, bearing, pitch, durationMs)`). Lebih bersih dan bebas re-trigger saat recomposition/rotasi.
4. **Structured Concurrency menggantikan `_generation`:** Semua listener GPS, kompas, simulasi demo, dan Firebase diikat ke `CoroutineScope` sesi (`SupervisorJob`) yang di-*cancel* bersih saat `stopSession()` atau `performLogout()`.
5. **One-Shot Navigation:** `isSessionActive` diobservasi oleh `AppNavHost` / `LaunchedEffect` dengan `popUpTo` agar back button dari `TrackerScreen` tidak kembali ke `JoinScreen` tanpa sengaja (menampilkan dialog konfirmasi logout).
6. **Deep Link Handling (`cold` & `warm` start):** `MainActivity` mengekstrak `?room=` dari `intent` di `onCreate()` dan `onNewIntent()`, mensanitasinya, lalu meneruskannya ke `SessionController.handleIncomingRoomCode(code)`.

---

## 3. Keputusan Teknis Kritis: MapLibre Native SDK vs MapLibre Compose

Ini adalah keputusan arsitektural **paling penting** karena marker anggota di RN (`MemberMarker.tsx`) adalah view React kompleks (emoji, lingkaran berwarna, border, shadow, badge angka di sudut kanan atas, label nama dinamis, serta panah navigasi merah dengan bayangan hijau).

| Aspek | Opsi A: `org.maplibre.gl:android-sdk:13.8.0` (`AndroidView` + `MapView`) | Opsi B: `org.maplibre.compose:maplibre-compose:0.21.0` |
|---|---|---|
| **Custom Compose Marker (1:1 visual)** | **Sangat mudah & fleksibel** — bisa pakai overlay `Box` Compose yang di-posisikan via `map.projection.toScreenLocation(LatLng)` setiap frame kamera & animasi smoothing (60 FPS smooth), **atau** render ke `Bitmap` + `SymbolLayer`. | `org.maplibre.compose` berbasis **GeoJSON `SymbolLayer`** (tidak punya `MarkerComposable` built-in seperti Google Maps Compose). Harus mengonversi tiap kombinasi emoji+badge+label+warna ke `Bitmap` image asset di style map. |
| **Rendering Emoji Multi-OS / ZWJ** | Sempurna jika memakai Compose `Text` overlay (dukungan emoji font sistem Android native, termasuk `🧑‍💻`, `🧑‍🎤`, `🧑‍🚀`). | Harus render lewat `Canvas` / `StaticLayout` ke `Bitmap` per member & invalidate tiap nama/label/status berubah. |
| **Kontrol Kamera (`flyTo`, `easeTo`, `fitBounds`, `userInteraction`)** | Kontrol penuh imperative 1:1 dengan `@maplibre/maplibre-react-native` (`CameraUpdateFactory`, `animateCamera`, `easeCamera`, `OnCameraMoveStartedListener(REASON_API_GESTURE)`). | Kontrol deklaratif via `CameraState.animateTo(...)`. |
| **Kematangan & ProGuard** | Sangat matang, dokumentasi melimpah, langsung cocok dengan aturan keep `org.maplibre.**`. | Masih pre-1.0 (`0.21.0`), API dapat berubah antar versi. |
| **Rekomendasi** | **Direkomendasikan untuk Paritas 1:1 v1.0** (dengan wrapper composable `MapLibreMapContainer` + `MapMarkerOverlay`). | Opsi valid bila ingin KMP (*Kotlin Multiplatform*) di masa depan. |

> **Catatan Backend Render (Vulkan vs OpenGL):**
> MapLibre Native Android `13.8.0` menggunakan **Vulkan** sebagai backend default pada perangkat yang mendukung. Uji pada emulator dan perangkat low-end Android; jika ditemukan glitch grafis di perangkat lama, tersedia artifact fallback `org.maplibre.gl:android-sdk-opengl:13.8.0` atau `android-sdk-vulkan-opengl`.

### Detail Penting Pola `MapView` Overlay untuk `MemberMarker`
- Bungkus `org.maplibre.android.maps.MapView` dalam Composable dengan `DisposableEffect` yang meneruskan seluruh callback `Lifecycle.Event` (`ON_START`, `ON_RESUME`, `ON_PAUSE`, `ON_STOP`, `ON_DESTROY`).
- Tambahkan `map.addOnCameraMoveListener` & `map.addOnCameraIdleListener` + `withFrameNanos` hanya saat animasi marker berlangsung untuk memproyeksikan `(lat, lng)` → `(xPx, yPx)` via `map.projection.toScreenLocation(...)`.
- Gunakan `Modifier.graphicsLayer { translationX = xPx - anchorX; translationY = yPx - anchorY }` (bukan `offset(dp)` yang memicu *relayout*!) supaya pergerakan marker saat pan/zoom/nav-mode benar-benar 60 FPS tanpa *jank*.
- Untuk `RouteLayer`: gunakan native `GeoJsonSource("route-src")` + `LineLayer("route-lyr")` di dalam `style` MapLibre (dengan `lineColor`, `lineWidth`, `lineOpacity`, `lineCap`, `lineJoin`), sehingga polyline selalu berada di bawah marker overlay dan mengikuti rotasi/pitch 3D secara presisi!
- Pastikan saat `appTheme` berganti (`liberty` ↔ `fiord`), setelah `map.setStyle(styleUrl)` selesai dimuat (`Style.OnStyleLoaded`), `route-src` dan `route-lyr` **dipasang ulang** otomatis (karena `setStyle` menghapus seluruh custom layer di MapLibre Native).

---

## 4. Struktur Package Kotlin yang Disarankan

> **Catatan Package / Application ID (Keputusan #1):** `applicationId` dan `namespace` menggunakan **`com.adynu.GPSLiveTrackerRN`** agar cocok langsung dengan `google-services.json` dan project Firebase yang sudah dipakai oleh app React Native.

```text
app/src/main/java/com/adynu/GPSLiveTrackerRN/
├── GPSLiveApp.kt                     # @HiltAndroidApp + NotificationChannel creation
├── MainActivity.kt                   # Edge-to-edge, SplashScreen gate, Deep Link parser (onCreate/onNewIntent)
├── service/
│   ├── LocationTrackingService.kt    # @AndroidEntryPoint ForegroundService (type=location) + sticky notification
│   └── TrackingNotificationHelper.kt # Builder notifikasi dinamis + PendingIntent ("Buka" & "Hentikan")
├── di/
│   ├── AppModule.kt                  # DataStore, Ktor HttpClient, Json, CoroutineScope
│   ├── FirebaseModule.kt             # FirebaseDatabase instance
│   └── LocationModule.kt             # FusedLocationProviderClient, SensorManager
├── core/
│   ├── constants/
│   │   └── AppConstants.kt           # COLORS, EMOJIS, ROOM_CODE_ALPHABET, timeouts, URLs
│   ├── math/
│   │   ├── GeoMath.kt                # haversine, computeBearing, smoothCircularAngle
│   │   └── PositionSmoother.kt       # Ease-out cubic interpolator (1500ms)
│   ├── util/
│   │   ├── Formatters.kt             # fmtDist, fmtDuration
│   │   ├── RoomCodeUtil.kt           # genRoomCode, sanitizeRoomCode, parseRoomDeepLink, genId, safeColor
│   │   ├── ShareHelper.kt            # Intent.ACTION_SEND share room code
│   │   └── ClipboardHelper.kt        # Salin kode room + trigger toast
│   └── ui/
│       └── theme/
│           ├── Theme.kt              # AppColorScheme (Light/Dark eksak), MaterialTheme wrapper
│           └── AppIcons.kt           # Helper Vector Drawables setara MaterialCommunityIcons
├── data/
│   ├── preferences/
│   │   └── UserPreferencesRepository.kt  # DataStore: name, emoji, color, room, deviceId, theme
│   ├── firebase/
│   │   ├── MemberDto.kt              # Schema RTDB (lat, lng, sharing, name, emoji, color, ts, joinedAt, deviceId)
│   │   └── FirebaseRoomRepository.kt # checkExistingMembers, writePresence, removePresence, observeMembers, observeConnected, goOnline
│   ├── routing/
│   │   ├── OsrmDtos.kt               # @Serializable OsrmResponse, Route, Geometry
│   │   └── OsrmRoutingService.kt     # Ktor GET route endpoint + error mapping
│   ├── location/
│   │   ├── LocationTracker.kt        # FusedLocation + SensorManager compass + DemoMode Jakarta
│   │   └── HeadingTracker.kt         # Hysteresis moving state + circular smoothing
│   └── network/
│       └── NetworkMonitor.kt         # ConnectivityManager -> Flow<Boolean>
├── domain/
│   ├── model/
│   │   ├── MemberData.kt
│   │   ├── LastKnownPosition.kt
│   │   ├── RouteModels.kt            # RouteMode, RouteDest, RouteInfo, RouteLastCalc, GeoJsonLine
│   │   ├── ToastItem.kt
│   │   ├── MapCameraCommand.kt       # Sealed interface kamera
│   │   └── AccuracyLevel.kt          # GOOD, MEDIUM, POOR
│   └── state/
│       ├── SessionStateHolder.kt     # StateFlow<SessionState> (padanan Zustand store)
│       ├── SessionController.kt      # startTracking, startOfflineNav, performLogout, toggleSharing
│       ├── RouteController.kt        # requestRoute, maybeRecalculateRoute, toggleRoute
│       └── ToastQueueController.kt   # FIFO queue manager
└── ui/
    ├── navigation/
    │   └── AppNavHost.kt             # JoinRoute <-> TrackerRoute
    ├── components/
    │   ├── ToastHost.kt              # Single root overlay FIFO
    │   ├── TopHeader.kt
    │   ├── MembersList.kt
    │   ├── ConnectionBadge.kt
    │   ├── FollowIndicator.kt
    │   ├── MapControls.kt
    │   ├── BottomBar.kt
    │   ├── Toolbar.kt
    │   ├── MemberMarkerOverlay.kt    # Projected Compose markers + Nav Arrow + Dest Pin
    │   └── AppMapView.kt             # MapLibre MapView wrapper + RouteLayer
    └── screens/
        ├── join/
        │   ├── JoinScreen.kt
        │   └── JoinViewModel.kt
        └── tracker/
            ├── TrackerScreen.kt
            └── TrackerViewModel.kt
```

---

## 5. Contoh `gradle/libs.versions.toml` (Versi Terverifikasi)

> **Catatan:** Versi di bawah diperoleh dari pencarian resmi per Desember 2026. Saat inisialisasi di Android Studio, pastikan `compileSdk` dan JDK yang terpasang sesuai dengan requirement AGP `9.x` dan Compose BOM `2026.11.01` (`compileSdk = 37` / `Kotlin 2.2+` / `Gradle 9.1+`).

```toml
[versions]
agp = "9.0.1"
kotlin = "2.2.10"
ksp = "2.2.10-2.0.2" # sesuaikan patch KSP persis dengan versi Kotlin yang dipakai
composeBom = "2026.11.01"
navigationCompose = "2.10.2"
lifecycle = "2.9.0"
activityCompose = "1.10.1"
coreSplashscreen = "1.0.1"
datastore = "1.3.0"
coroutines = "1.11.0"
serializationJson = "1.13.0"
ktor = "3.6.3"
hilt = "2.61"
hiltNavigationCompose = "1.4.0"
firebaseBom = "35.3.0"
googleServices = "4.4.2"
playServicesLocation = "21.4.0"
maplibre = "13.8.0"

[libraries]
# Compose BOM
androidx-compose-bom = { group = "androidx.compose", name = "compose-bom", version.ref = "composeBom" }
androidx-compose-ui = { group = "androidx.compose.ui", name = "ui" }
androidx-compose-ui-graphics = { group = "androidx.compose.ui", name = "ui-graphics" }
androidx-compose-ui-tooling = { group = "androidx.compose.ui", name = "ui-tooling" }
androidx-compose-ui-tooling-preview = { group = "androidx.compose.ui", name = "ui-tooling-preview" }
androidx-compose-material3 = { group = "androidx.compose.material3", name = "material3" }
androidx-compose-material-icons-extended = { group = "androidx.compose.material", name = "material-icons-extended" }

# Core / Navigation / Lifecycle / Splash
androidx-activity-compose = { group = "androidx.activity", name = "activity-compose", version.ref = "activityCompose" }
androidx-core-splashscreen = { group = "androidx.core", name = "core-splashscreen", version.ref = "coreSplashscreen" }
androidx-navigation-compose = { group = "androidx.navigation", name = "navigation-compose", version.ref = "navigationCompose" }
androidx-lifecycle-runtime-compose = { group = "androidx.lifecycle", name = "lifecycle-runtime-compose", version.ref = "lifecycle" }
androidx-lifecycle-viewmodel-compose = { group = "androidx.lifecycle", name = "lifecycle-viewmodel-compose", version.ref = "lifecycle" }

# Storage
androidx-datastore-preferences = { group = "androidx.datastore", name = "datastore-preferences", version.ref = "datastore" }

# Coroutines & Serialization
kotlinx-coroutines-android = { group = "org.jetbrains.kotlinx", name = "kotlinx-coroutines-android", version.ref = "coroutines" }
kotlinx-coroutines-play-services = { group = "org.jetbrains.kotlinx", name = "kotlinx-coroutines-play-services", version.ref = "coroutines" }
kotlinx-serialization-json = { group = "org.jetbrains.kotlinx", name = "kotlinx-serialization-json", version.ref = "serializationJson" }

# Networking (OSRM)
ktor-client-android = { group = "io.ktor", name = "ktor-client-android", version.ref = "ktor" }
ktor-client-content-negotiation = { group = "io.ktor", name = "ktor-client-content-negotiation", version.ref = "ktor" }
ktor-serialization-kotlinx-json = { group = "io.ktor", name = "ktor-serialization-kotlinx-json", version.ref = "ktor" }

# DI (Hilt)
hilt-android = { group = "com.google.dagger", name = "hilt-android", version.ref = "hilt" }
hilt-compiler = { group = "com.google.dagger", name = "hilt-compiler", version.ref = "hilt" }
androidx-hilt-navigation-compose = { group = "androidx.hilt", name = "hilt-navigation-compose", version.ref = "hiltNavigationCompose" }

# Firebase
firebase-bom = { group = "com.google.firebase", name = "firebase-bom", version.ref = "firebaseBom" }
firebase-database = { group = "com.google.firebase", name = "firebase-database" }

# Location & Maps
play-services-location = { group = "com.google.android.gms", name = "play-services-location", version.ref = "playServicesLocation" }
maplibre-android-sdk = { group = "org.maplibre.gl", name = "android-sdk", version.ref = "maplibre" }

# Testing
junit = { group = "junit", name = "junit", version = "4.13.2" }
kotlinx-coroutines-test = { group = "org.jetbrains.kotlinx", name = "kotlinx-coroutines-test", version.ref = "coroutines" }
turbine = { group = "app.cash.turbine", name = "turbine", version = "1.2.0" }

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
kotlin-compose = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }
kotlin-serialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
hilt-android = { id = "com.google.dagger.hilt.android", version.ref = "hilt" }
google-services = { id = "com.google.gms.google-services", version.ref = "googleServices" }
```

---

## 6. Konfigurasi `AndroidManifest.xml` & Permissions

### `AndroidManifest.xml` & Permissions (v1.0 dengan `ForegroundService` + Deep Link)

```xml
<!-- Jaringan -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

<!-- Lokasi -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

<!-- Foreground Service lokasi & sticky notification (Keputusan #5) -->
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_LOCATION" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

> **Catatan `ACCESS_BACKGROUND_LOCATION` (Android 11–15+):** Karena `LocationTrackingService` selalu **dimulai saat aplikasi sedang terbuka di foreground** (ketika user berada di `TrackerScreen` / menekan `Bagikan Lokasi`), Android **tidak** mewajibkan izin `ACCESS_BACKGROUND_LOCATION` agar service tetap berjalan saat app di-minimize atau layar mati! Izin `ACCESS_BACKGROUND_LOCATION` hanya diperlukan bila service dimulai dari background (mis. saat boot atau alarm).

### Deklarasi Activity (Deep Link & Orientation) & Service

```xml
<activity
    android:name=".MainActivity"
    android:exported="true"
    android:launchMode="singleTop"
    android:screenOrientation="portrait"
    android:windowSoftInputMode="adjustResize"
    android:enableOnBackInvokedCallback="false">

    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>

    <!-- Custom scheme: gpslive://?room=ABCD12 atau gpslive://join?room=ABCD12 -->
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="gpslive" />
    </intent-filter>

    <!-- App Link / Web URL: https://gps-live-tracker.vercel.app/?room=ABCD12 -->
    <!-- Catatan: android:autoVerify="true" membutuhkan file /.well-known/assetlinks.json di domain Vercel -->
    <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data
            android:scheme="https"
            android:host="gps-live-tracker.vercel.app" />
    </intent-filter>
</activity>

<service
    android:name=".service.LocationTrackingService"
    android:exported="false"
    android:foregroundServiceType="location" />
```

### Detail Lifecycle `LocationTrackingService`
1. **Notification Channel:** dibuat sekali di `GPSLiveApp.onCreate()` dengan ID `gpslive_tracking`, nama `"Pelacakan Lokasi Aktif"`, importance **`NotificationManager.IMPORTANCE_LOW`** (tidak bersuara/bergetar saat teks status berubah).
2. **Start Guard (Android 14+):** Hanya panggil `ContextCompat.startForegroundService()` jika izin `ACCESS_FINE_LOCATION` atau `ACCESS_COARSE_LOCATION` berstatus `PERMISSION_GRANTED`. Di `onStartCommand()` segera panggil:
   ```kotlin
   ServiceCompat.startForeground(
       this,
       NOTIFICATION_ID,
       notificationHelper.build(stateHolder.state.value),
       ServiceInfo.FOREGROUND_SERVICE_TYPE_LOCATION,
   )
   ```
   (Jika `Demo Mode` akibat izin ditolak, **jangan** jalankan `LocationTrackingService` — simulasi cukup berjalan in-process di `SessionController` agar tidak memicu `SecurityException`.)
3. **Dynamic Sticky Notification:** Di dalam service `onCreate()`, jalankan coroutine yang mengobservasi kombinasi `(roomId, offlineMode, sharingOn, connected)` dengan `distinctUntilChanged()` dan memperbarui notifikasi lewat `NotificationManager.notify(NOTIFICATION_ID, ...)` (`setOnlyAlertOnce(true)`, `setOngoing(true)`).
4. **Notification Action `"Hentikan"`:** `PendingIntent.getService(...)` dengan `ACTION_STOP_TRACKING` → memanggil `sessionController.performLogout()` (membersihkan presence Firebase, menghentikan GPS/kompas/network monitor, lalu `stopForeground(STOP_FOREGROUND_REMOVE)` & `stopSelf()`).
5. **Return Value `onStartCommand`:** Gunakan `START_NOT_STICKY` agar jika OS membunuh proses karena memori rendah (atau user melakukan Force Stop), service tidak restart kosong tanpa state room.

### WakeLock Layar (Saat Aplikasi Dibuka)
Di `TrackerScreen`:
```kotlin
val view = LocalView.current
DisposableEffect(Unit) {
    view.keepScreenOn = true
    onDispose { view.keepScreenOn = false }
}
```
Saat layar dimatikan oleh tombol power atau app di-minimize, `keepScreenOn` otomatis nonaktif sementara **`LocationTrackingService`** tetap menjaga pengiriman sinyal lokasi di background.

---

## 7. Konfigurasi Build Release & ProGuard / R8 (`proguard-rules.pro`)

Mengadaptasi aturan dari `app.json` ditambah kebutuhan Kotlinx Serialization & Firebase RTDB:

```proguard
# Stack trace deobfuscation
-keepattributes SourceFile,LineNumberTable
-keepattributes *Annotation*
-keepattributes Signature, InnerClasses, EnclosingMethod

# MapLibre Native SDK (sesuai aturan RN app.json; verifikasi saat release build)
-keep class org.maplibre.** { *; }
-dontwarn org.maplibre.**

# Firebase RTDB DataSnapshot POJO/DTO reflection
-keep class com.adynu.GPSLiveTrackerRN.data.firebase.MemberDto { *; }
-keepclassmembers class com.adynu.GPSLiveTrackerRN.data.firebase.MemberDto { *; }

# Kotlinx Serialization (umumnya otomatis dari library AAR, keep aman bila perlu)
-keepattributes RuntimeVisibleAnnotations,AnnotationDefault
-if @kotlinx.serialization.Serializable class **
-keepclassmembers class <1> {
    static <1>$Companion Companion;
}
```

### Konfigurasi Firebase (`google-services.json`)
- Berbeda dengan Expo yang memakai `EXPO_PUBLIC_FIREBASE_*` di `.env`, project Android Native membaca konfigurasi Firebase melalui plugin **`com.google.gms.google-services`** dan berkas **`app/google-services.json`**.
- **Wajib** memasukkan `google-services.json` ke `.gitignore` jika repository bersifat publik (atau injeksi via GitHub Actions Secrets saat CI).
