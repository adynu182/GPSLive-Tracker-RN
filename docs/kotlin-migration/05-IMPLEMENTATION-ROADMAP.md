# 05 — Rencana Implementasi Teknis, Pemetaan File & Test Plan

Dokumen ini menjabarkan tahapan eksekusi pembangunan ulang project **100% Kotlin Android** secara terstruktur, pemetaan file 1:1 dari project RN, strategi pengujian, mitigasi risiko, dan setup CI/CD.

---

## 1. Pemetaan File-ke-File (RN/TS → Kotlin Android)

| File Sumber (RN) | File Target (Kotlin) | Catatan |
|---|---|---|
| `app.json`, `eas.json` | `app/build.gradle.kts`, `AndroidManifest.xml`, `proguard-rules.pro` | Konfigurasi SDK, permission, R8 |
| `app/_layout.tsx` | `MainActivity.kt`, `AppNavHost.kt`, `ToastHost.kt` | Splash gate theme load (system default), Deep Link parser, Edge-to-Edge, single Toast host |
| `app/index.tsx` | `ui/screens/join/JoinScreen.kt`, `JoinViewModel.kt` | Termasuk fix Q1 pre-fill emoji, ikon salin kode room, & auto-tab dari deep link |
| `app/tracker.tsx` | `ui/screens/tracker/TrackerScreen.kt`, `TrackerViewModel.kt` | Observasi state service, kamera, logout dialog, WakeLock foreground |
| *(baru — Keputusan #5)* | `service/LocationTrackingService.kt`, `TrackingNotificationHelper.kt` | `ForegroundService` tipe `location` + sticky notification dinamis & aksi `"Hentikan"` |
| `src/constants.ts` | `core/constants/AppConstants.kt`, `core/math/GeoMath.kt`, `core/util/RoomCodeUtil.kt`, `Formatters.kt` | Tambah `parseRoomDeepLink`; buang `MAX_TRAIL` & satukan `haversine` |
| `src/theme.ts` | `core/ui/theme/Theme.kt` | Palet Light/Dark + `resolveInitialTheme()` ikut sistem Android + Map style URLs |
| `src/state.ts` | `domain/model/*.kt`, `domain/state/SessionStateHolder.kt` | Ganti counters dengan `SharedFlow<MapCameraCommand>` + `pendingDeepLinkRoom` |
| `src/storage.ts` | `data/preferences/UserPreferencesRepository.kt` | Jetpack DataStore dengan 6 key eksak (`lokasi_theme` nullable = ikut sistem) |
| `src/firebase.ts` | `di/FirebaseModule.kt` + `app/google-services.json` | Package `com.adynu.GPSLiveTrackerRN` cocok dengan project Firebase RN |
| `src/firebase-write.ts` | Digabung ke `data/firebase/FirebaseRoomRepository.kt` | Buang `writeSharing` yang unused |
| `src/room.ts` | Bagian room code di `JoinViewModel.kt` + `core/util/ShareHelper.kt` + `ClipboardHelper.kt` | **`copyRoomCode()` diaktifkan** (Keputusan #6) |
| `src/session.ts` | `@Singleton` `SessionController.kt`, `RouteController.kt`, `NetworkMonitor.kt`, `OsrmRoutingService.kt` | Di-scope `@Singleton` agar hidup bersama `LocationTrackingService` |
| `src/gps.ts` | `@Singleton` `LocationTracker.kt`, `HeadingTracker.kt` | Tetap hidup saat app di-minimize; bekukan posisi lokal saat `sharingOn == false` |
| `src/useSmoothedPosition.ts` | `core/math/PositionSmoother.kt` | `withFrameNanos` ease-out cubic `1500 ms` |
| `src/wakelock.ts` | `DisposableEffect` `view.keepScreenOn = true` di `TrackerScreen.kt` | Tanpa permission tambahan |
| `src/road-snap.ts` | *Tidak di-port di v1* | No-op di RN; roadmap v2 |
| `components/MapView.tsx` | `ui/components/AppMapView.kt` | `AndroidView(MapView)` + lifecycle + `RouteLayer` |
| `components/MemberMarker.tsx` | `ui/components/MemberMarkerOverlay.kt` | Projected Compose overlay via `graphicsLayer` |
| `components/RouteLayer.tsx` | Native `GeoJsonSource` + `LineLayer` di `AppMapView.kt` + pin merah di overlay | Re-attach otomatis saat `setStyle` |
| `components/TopHeader.tsx` | `ui/components/TopHeader.kt` | Room chip, share, `No Signal`, member toggle |
| `components/MembersList.tsx` | `ui/components/MembersList.kt` | Header collapsible + horizontal pill list |
| `components/ConnectionBadge.tsx` | `ui/components/ConnectionBadge.kt` | Tambahkan `statusBarsPadding()` (cek Q3) |
| `components/FollowIndicator.tsx` | `ui/components/FollowIndicator.kt` | Pill cyan-teal + tombol batal `✕` |
| `components/MapControls.tsx` | `ui/components/MapControls.kt` | `+`, `-`, compass, nav mode |
| `components/BottomBar.tsx` | `ui/components/BottomBar.kt` | Route info chip / empty / horizontal distance chips |
| `components/Toolbar.tsx` | `ui/components/Toolbar.kt` | GPS badge + 6 tombol aksi |
| `components/Toast.tsx` | `ui/components/ToastHost.kt`, `domain/state/ToastQueueController.kt` | Single FIFO host dengan `toastTopOffsetDp` |
| `assets/*.png` | `res/mipmap-*`, `res/drawable/` | Launcher, adaptive icon, splash icon |
| `.eas/workflows/build.yml` | `.github/workflows/android-build.yml` | Build debug/release APK otomatis |

---

## 2. Roadmap Implementasi Bertahap

### Fase 0 — Persiapan & Inisialisasi Repo Baru
**Target:** Project Android Kotlin siap kompilasi dan terhubung Firebase.
1. Seluruh keputusan di [01-PRD.md](./01-PRD.md#7-keputusan-produk--teknis-final) sudah final (`com.adynu.GPSLiveTrackerRN`, system theme, FGS + sticky notification, copy icon, deep link).
2. Buat repository Android baru (`GPSLive-Tracker-Kotlin`) dengan Compose Empty Activity template dan `applicationId = "com.adynu.GPSLiveTrackerRN"`.
3. Setup `gradle/libs.versions.toml` sesuai [02-ARCHITECTURE-AND-TECH-STACK.md](./02-ARCHITECTURE-AND-TECH-STACK.md#5-contoh-gradlelibsversionstoml-versi-terverifikasi).
4. Konfigurasi `AndroidManifest.xml` (permission lokasi + `FOREGROUND_SERVICE_LOCATION` + `POST_NOTIFICATIONS`, intent-filter deep link `gpslive://` & `https://gps-live-tracker.vercel.app`, `<service>`), `google-services.json` (tambahkan ke `.gitignore`), `proguard-rules.pro`.
5. Salin & konversi aset launcher/adaptive/splash icon (`assets/*.png`), buat **small icon notifikasi monokrom** `res/drawable/ic_stat_location.xml`, dan unduh Vector Drawable MDI (`res/drawable/ic_mdi_*.xml`, termasuk `ic_mdi_content_copy`).
6. Ekstrak seluruh string Bahasa Indonesia ke `res/values/strings.xml`.
- **Exit Criteria:** `./gradlew assembleDebug` sukses dan menampilkan app kosong dengan ikon & splash GPSLive Tracker.

### Fase 1 — Core Utilities, Theme (System Default) & Preferences
**Target:** Pondasi logika murni dan penyimpanan lokal selesai + teruji unit test.
1. Implementasi `AppConstants`, `GeoMath`, `RoomCodeUtil` (termasuk `parseRoomDeepLink`), `Formatters`, `ShareHelper`, `ClipboardHelper`.
2. Implementasi `Theme.kt` (`LightColors`, `DarkColors`, dan `resolveInitialTheme()`) serta `UserPreferencesRepository` (DataStore 6 key dengan `lokasi_theme` nullable).
3. Implementasi `SessionStateHolder`, `ToastQueueController`, dan seluruh domain model.
4. Setup `GPSLiveApp` (registrasi `NotificationChannel` `IMPORTANCE_LOW`) dan `MainActivity` (`SplashScreen.setKeepOnScreenCondition` menunggu tema termuat + parser deep link di `onCreate` & `onNewIntent`).
5. Tulis unit test untuk `GeoMath`, `RoomCodeUtil`, `parseRoomDeepLink`, `resolveInitialTheme`, `Formatters`, `computeMemberNumbers`, dan `ToastQueueController`.
- **Exit Criteria:** Semua unit test core lulus; instalasi pertama otomatis mengikuti tema sistem Android tanpa *flash*.

### Fase 2 — Layer Data Firebase & Network Monitor
**Target:** Koneksi real-time Firebase stabil dan bebas *ghost user*.
1. Implementasi `MemberDto` dan `FirebaseRoomRepository` (`checkExistingMembers`, `writePresence`, `removePresence`, `updateLocation`, `setSharing`, `observeMembers`, `observeConnected`, `goOnline`).
2. Implementasi `NetworkMonitor` (`ConnectivityManager.NetworkCallback` → `Flow<Boolean>`).
3. Implementasi `SessionController` (`startTracking`, `startOfflineNav`, `performLogout`, `toggleSharing`) termasuk:
   - Timeout `6s` cek nama (non-blocking).
   - Timeout `10s` tulis presence awal + fire-and-forget `removeValue()` anti-*ghost user*.
   - `isFirstSnapshot` guard untuk toast kedatangan.
   - `goOnline()` saat OS online namun Firebase masih offline.
   - Timeout `5s` hapus presence saat logout.
- **Exit Criteria:** Dapat join/leave room dan terlihat real-time bersama klien RN/PWA yang sudah ada (uji interoperabilitas lintas platform!).

### Fase 3 — GPS, Kompas, `ForegroundService` & Sticky Notification
**Target:** Pelacakan lokasi akurat dan **tetap berjalan saat app di-minimize / layar mati**.
1. Implementasi `HeadingTracker` + unit test (enter `0.5 m/s`, exit `0.2 m/s`, bearing jarak `>= 3 m`, wrap-around `355° → 5°`).
2. Implementasi `@Singleton LocationTracker` (`FusedLocationProviderClient` 2s high accuracy, `SensorManager` compass, serta Demo Mode Jakarta 3s saat izin ditolak). Pastikan saat `sharingOn == false`, posisi lokal tetap dibekukan sesuai Keputusan #4.
3. Implementasi `TrackingNotificationHelper` (teks dinamis online / jeda / offline jaringan / offline nav + tap buka app + action `"Hentikan"`).
4. Implementasi `LocationTrackingService` (`@AndroidEntryPoint`, `ServiceCompat.startForeground` bertipe `FOREGROUND_SERVICE_TYPE_LOCATION`, `START_NOT_STICKY`, guard izin lokasi agar tidak crash di Demo Mode).
5. Integrasikan runtime permission launcher (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, serta `POST_NOTIFICATIONS` untuk API 33+).
- **Exit Criteria:** Saat app di-minimize atau layar dikunci, sticky notification tampil dan koordinat terus terkirim ke Firebase; tombol `"Hentikan"` di notifikasi menghentikan service & menghapus presence bersih.

### Fase 4 — OSRM Routing Service
**Target:** Kalkulasi rute, auto-recalc, dan deteksi sampai tujuan bekerja akurat.
1. Setup Ktor `HttpClient` (`ktor-client-android`, `ContentNegotiation`, `HttpTimeout` 10s).
2. Implementasi `OsrmDtos` & `OsrmRoutingService`.
3. Implementasi `RouteController` (guard single in-flight, threshold `150 m` / `35 s`, arrival `< 40 m`, toast error eksak).
4. Tulis unit test parsing GeoJSON & logika threshold recalc/arrival.
- **Exit Criteria:** Memanggil OSRM dari koordinat Jakarta mengembalikan koordinat `LineString`, jarak, dan durasi yang valid.

### Fase 5 — UI `JoinScreen` & Global `ToastHost`
**Target:** Layar masuk 100% identik secara visual & fungsional.
1. Bangun `ToastHost` (3 varian gaya, border kiri tebal `5dp`, FIFO queue, dynamic `toastTopOffsetDp`).
2. Bangun `JoinViewModel` & `JoinScreen` (logo, judul, tab segmented, dashed room code box **dengan ikon salin kecil**, input uppercase 6 char, input nama 30 char, horizontal emoji picker, tombol primary loading state, divider, tombol offline nav, footer).
3. Pastikan pre-fill nama & emoji langsung masuk ke `JoinViewModel` state (fix Q1) dan **`pendingDeepLinkRoom`** otomatis mengaktifkan tab `Gabung Room` + mengisi input kode (Keputusan #7).
4. Setup `AppNavHost` transisi `JoinRoute ↔ TrackerRoute` berbasis `isSessionActive`.
- **Exit Criteria:** Perbandingan visual berdampingan (*side-by-side screenshot*) `JoinScreen` RN vs Kotlin identik di Light & Dark mode.

### Fase 6 — `TrackerScreen`, MapLibre & Semua Overlay
**Target:** Layar tracker 100% identik secara visual & interaktif.
1. Bangun `AppMapView` (`AndroidView(MapView)` + lifecycle forwarding + OpenFreeMap Light/Dark style switching + `GeoJsonSource`/`LineLayer` untuk rute + re-attach layer saat `OnStyleLoaded`).
2. Bangun `PositionSmoother` (`1500 ms` ease-out cubic) & `MemberMarkerOverlay` (projection ke screen px via `graphicsLayer`, bubble + badge + label + nav arrow merah + destination pin merah).
3. Implementasi seluruh kamera command (`FlyTo`, `EaseTo`, `ZoomIn`, `ZoomOut`, `ResetCompass`, `NavZoom`, `FitAll` dengan `minDelta = 0.001°`), drag-to-cancel follow, dan **perbaikan Q2** (follow target bergerak terus diikuti kamera).
4. Bangun `TopHeader` (termasuk **ikon salin kecil** di samping kode room), `MembersList`, `ConnectionBadge` (1 indikator offline bersih dgn `statusBarsPadding()`), `FollowIndicator`, `MapControls`, `BottomBar`, `Toolbar`, `PickingHint`, dan `AlertDialog` logout.
5. Pasang `view.keepScreenOn = true` via `DisposableEffect`.
- **Exit Criteria:** Seluruh alur online, offline, nav mode, follow, fit all, route OSRM, tema, label, sharing, dan share sheet berfungsi identik dengan RN pada perangkat fisik.

### Fase 7 — QA, Release Build (R8/ProGuard) & CI
**Target:** APK rilis teroptimasi dan siap distribusi.
1. Uji release build dengan `isMinifyEnabled = true` & `isShrinkResources = true` (verifikasi tidak ada crash MapLibre, Firebase `MemberDto`, maupun Kotlinx Serialization).
2. Jalankan seluruh test matrix manual di Bagian 3.
3. Buat workflow GitHub Actions `.github/workflows/android-build.yml` (pengganti `.eas/workflows/build.yml`) yang menjalankan unit test + `assembleDebug` / `assembleRelease` dengan injeksi `google-services.json` via secret.
- **Exit Criteria:** APK release terinstal & lolos seluruh skenario kritis tanpa crash atau ANR.

---

## 3. Strategi Pengujian (Test Matrix)

### 3.1 Unit Tests (Otomatis — JUnit4 + Coroutines Test + Turbine)
- `RoomCodeUtil`: alfabet tidak pernah memuat `I, O, 0, 1`; panjang tepat 6; sanitasi uppercase & strip simbol; `safeColor` fallback hex invalid; `pickRandomColor` menghindari `usedColors` & fallback saat penuh.
- `GeoMath`: akurasi `haversine` (Jakarta Monas ↔ Bundaran HI); `computeBearing` arah utara/timur/selatan/barat; `HeadingTracker` hysteresis (`0.4 -> false`, `0.6 -> true`, `0.3 -> tetap true`, `0.1 -> false`), wrap-around smoothing (`355°` ↔ `5°` melewati `0°`, bukan `180°`).
- `Formatters`: `fmtDist` (`999` → `"999 m"`, `1000` → `"1.0 km"`, `2450` → `"2.5 km"`); `fmtDuration` (`90` → `"2 menit"`, `3700` → `"1 jam 2 menit"`).
- `computeMemberNumbers`: urutan `joinedAt` ascending + tie-break `uid`.
- `RouteController`: tidak memanggil ulang jika `< 150 m && < 35 s`; memanggil ulang jika salah satu terlampaui; reset & toast saat `< 40 m`; mengabaikan hasil jika user batal rute saat in-flight.
- `ToastQueueController`: 3 `pushToast()` sinkron berurutan tersimpan semua di queue FIFO (tidak saling menimpa).

### 3.2 Uji Integrasi & Manual Kritis (Wajib Sebelum Rilis)

| ID | Skenario Uji | Ekspektasi |
|---|---|---|
| T01 | Cold start dengan tema gelap tersimpan | Langsung tampil dark mode tanpa *flash* terang |
| T02 | JoinScreen pre-fill nama & emoji tersimpan, langsung ketuk `Bagikan Lokasi` | Masuk room dengan emoji tersimpan (tidak reset ke `🧑`) |
| T03 | Join room offline (mode pesawat) | Spinner berhenti setelah ~`10s`, toast error tampil, matikan mode pesawat → **tidak ada ghost member** di HP lain |
| T04 | Interoperabilitas: 1 HP Kotlin + 1 HP RN di room yang sama | Keduanya saling melihat marker, warna, emoji, status sharing, toast join/leave secara real-time |
| T05 | 2 perangkat berbeda join dengan nama sama (`"Budi"` vs `"budi"`) | Ditolak dengan toast duplikat nama; perangkat yang sama diizinkan |
| T06 | Masuk room yang sudah berisi 3 orang | Tidak muncul 3 toast `"bergabung!"` pada snapshot pertama |
| T07 | 2 anggota keluar bersamaan | 2 toast `"keluar"` tampil berurutan FIFO satu per satu |
| T08 | Matikan internet saat di TrackerScreen, lalu nyalakan lagi | Muncul banner offline & `No Signal`; saat online kembali auto-reconnect + presence tertulis ulang |
| T09 | Tolak izin lokasi saat masuk TrackerScreen | Mode Demo Jakarta aktif otomatis (`±15 m`, bergerak tiap `3s`) |
| T10 | Berjalan / simulasi bergerak (`> 0.5 m/s`) di Nav Mode | Peta zoom `18`, pitch `45°`, berputar halus sesuai arah gerak, marker jadi panah merah |
| T11 | Follow member lain yang bergerak, lalu geser peta manual | Kamera mengikuti pergerakan member; langsung berhenti mengikuti saat peta digeser |
| T12 | Fit All saat 1 member sedang `sharing = false` | Bounding box tetap mencakup `lastKnownPositions` member tersebut |
| T13 | Pilih rute → ketuk peta → ganti tema Light↔Dark | Polyline biru tetap ter-render ulang di atas style peta baru (`liberty` ↔ `fiord`) |
| T14 | Logout saat offline | Tetap berhasil kembali ke `JoinScreen` setelah ≤ `5s` (tidak macet) |
| T15 | Release APK (R8 ON) | Tidak ada `ClassNotFoundException` / crash deserialisasi Firebase atau render MapLibre |
| T16 | Cek tombol back & rotasi layar | Tetap portrait; tombol kembali dari `TrackerScreen` memicu konfirmasi logout |
| T17 | Cold start instalasi baru dengan Android Dark Mode aktif → lalu toggle manual ke Light | Awalnya langsung dark mode; setelah toggle manual, restart tetap light mode |
| T18 | Minimize app & kunci layar selama 2 menit saat di room online | Sticky notification tampil & perangkat lain tetap menerima update lokasi `2s` |
| T19 | Tekan tombol `"Hentikan"` pada sticky notification | Service & GPS berhenti, notifikasi hilang, node Firebase terhapus |
| T20 | Ketuk ikon salin kode room di `JoinScreen` dan `TopHeader` | Kode tersalin ke clipboard & toast `"📋 Kode room disalin!"` tampil |
| T21 | Buka link `gpslive://?room=ab12cd` (cold start & warm start) | Tab `Gabung Room` otomatis terbuka dengan input terisi `AB12CD`; saat sesi aktif tampil toast info tanpa menutup sesi |
| T22 | Matikan toggle sharing lalu berpindah lokasi | Posisi lokal di peta membeku (tidak bergerak) & tidak menulis ke Firebase |

---

## 4. Risiko Teknis & Mitigasi

| Risiko | Dampak | Mitigasi |
|---|---|---|
| **Bug / glitch backend Vulkan MapLibre `13.8.0` di perangkat Android lama** | Layar peta hitam atau crash GPU | Uji di minimal 2 perangkat (baru & lama); siapkan fallback artifact `org.maplibre.gl:android-sdk-opengl:13.8.0`. |
| **Lag marker overlay saat zoom/pan cepat** | Jitter visual marker | Gunakan `Modifier.graphicsLayer { translationX/Y }` (tanpa relayout) dan cache anchor offset. |
| **Emoji terpotong di dalam bubble `30dp` Android (`MemberMarker`)** | Tampilan avatar terpotong di atas/bawah | Matikan `includeFontPadding = false`, `clip = false`, dan uji khusus emoji ZWJ (`🧑‍💻`, `🧑‍🎤`, `🧑‍🚀`). |
| **R8 menghapus properti `MemberDto` atau class MapLibre** | Data member terbaca `null` / crash release | Pasang `@Keep` di `MemberDto` + rules MapLibre, wajib uji APK `release` (bukan hanya `debug`). |
| **OSRM Public Demo Server rate-limit / downtime** | Gagal menghitung rute sementara | Tangani timeout `10s` & error toast ramah; isolasi `OsrmRoutingService` agar mudah diganti self-hosted OSRM / Valhalla nanti. |
| **Custom layer rute hilang saat ganti tema peta** | Polyline tidak terlihat setelah toggle tema | Selalu pasang ulang `GeoJsonSource` & `LineLayer` di dalam callback `Style.OnStyleLoaded` setiap `setStyle()` selesai. |
| **Tidak ada Firebase Auth di RTDB** | Potensi manipulasi data room jika URL bocor | Dokumentasikan keterbatasan ini; pertimbangkan penambahan Firebase Anonymous Auth pada rilis berikutnya. |
| **Android 14+ `ForegroundService` crash `SecurityException` saat izin lokasi ditolak** | Crash fatal ketika masuk Demo Mode | Cek `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` sebelum memanggil `startForegroundService()`; jalankan Demo Mode in-process tanpa `ForegroundService`. |
| **OEM agresif (Xiaomi/OPPO/Vivo) membunuh `ForegroundService` saat layar mati** | Update lokasi berhenti setelah beberapa menit | Gunakan `IMPORTANCE_LOW` sticky notification, edukasi user untuk menyetel Battery = Unrestricted bila perlu di panduan FAQ/README. |
| **App Link `https://gps-live-tracker.vercel.app/?room=` tidak langsung membuka app (fallback ke browser)** | Klik tautan web membuka Chrome alih-alih app | Tambahkan file `/.well-known/assetlinks.json` berisi SHA-256 signing certificate app di deployment Vercel; custom scheme `gpslive://` tetap selalu langsung membuka app. |
| **Perbedaan `compileSdk 37` / AGP `9.x` dengan Android Studio lokal** | Error sync Gradle awal | Cek versi Android Studio & SDK terpasang sebelum memulai; jika belum SDK 37, pin ke Compose BOM stabil terakhir yang cocok dengan SDK lokal. |
