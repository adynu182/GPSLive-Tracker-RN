# Dokumentasi Persiapan Rebuild — GPSLive Tracker ke 100% Kotlin

Dokumen ini berisi hasil analisa menyeluruh terhadap codebase **GPSLive Tracker (React Native / Expo)** dan cetak biru lengkap untuk membangun ulang aplikasi tersebut menjadi **100% Native Kotlin (Android / Jetpack Compose)** dengan **paritas penuh terhadap seluruh fitur dan perilaku inti**, serta fleksibilitas desain native Material 3 dan peningkatan kapabilitas Android (`ForegroundService`, sticky notification, copy room code, system theme default, dan deep link).

> **Catatan Ruang Lingkup:** Tidak ada kode project RN yang diubah. Seluruh berkas di folder `docs/kotlin-migration/` murni berupa dokumen analisis, PRD, spesifikasi desain, kontrak data/algoritma, dan rencana implementasi teknis sebagai fondasi pembuatan repository Kotlin baru.
> **Status Keputusan:** Seluruh 7 keputusan terbuka sudah **difinalisasi** (20 Desember 2026) — lihat ringkasan di bawah dan detailnya di [01-PRD.md](./01-PRD.md#7-keputusan-produk--teknis-final).

## Ringkasan Keputusan Final

| # | Topik | Keputusan Final |
|---|---|---|
| 1 | Package / Application ID & Firebase | **`com.adynu.GPSLiveTrackerRN`** (project Firebase sama dengan RN agar interoperable) |
| 2 | Desain Visual | **Fleksibel Kotlin / Compose** (tidak wajib pixel-perfect 1:1; terpenting semua fitur lengkap & UX rapi) |
| 3 | Tema Saat First Open | **Mengikuti tema sistem Android** sampai user mengubahnya secara manual (lalu dipersist di DataStore) |
| 4 | GPS Saat `sharingOn == false` | **Tetap membekukan posisi lokal di peta** seperti RN |
| 5 | Background Location | **Langsung bangun `ForegroundService` (`location`)** + **sticky notification** saat layar mati / app di-minimize |
| 6 | Salin Kode Room | **Tambahkan ikon salin kecil** di samping kode room |
| 7 | Deep Link / Intent | **Aktifkan auto-buka tab Gabung Room & isi kode otomatis** dari Intent (`gpslive://` & `https://gps-live-tracker.vercel.app/?room=...`) |

---

## Daftar Dokumen

| No | Dokumen | Isi Utama |
|---|---|---|
| 0 | [README.md](./README.md) | Indeks dokumentasi, ringkasan hasil analisa project RN, audit kode mati, dan daftar quirk/bug RN |
| 1 | [01-PRD.md](./01-PRD.md) | Product Requirements Document: tujuan, ruang lingkup v1, user journey, FR-01 s/d FR-18 (termasuk FGS, copy kode, deep link), NFR, teks UI Bahasa Indonesia, keputusan final |
| 2 | [02-ARCHITECTURE-AND-TECH-STACK.md](./02-ARCHITECTURE-AND-TECH-STACK.md) | Arsitektur MVVM + UDF + ForegroundService, pemetaan library RN → Kotlin, `libs.versions.toml`, strategi MapLibre, DI, permission, deep link, R8/ProGuard |
| 3 | [03-DESIGN-SYSTEM-AND-UI-SPEC.md](./03-DESIGN-SYSTEM-AND-UI-SPEC.md) | Referensi desain & peningkatan Material 3 fleksibel: palet warna Light/Dark + system theme default, tipografi, ikon (+ copy icon), layout layar & notifikasi sticky FGS |
| 4 | [04-DATA-CONTRACTS-AND-ALGORITHMS.md](./04-DATA-CONTRACTS-AND-ALGORITHMS.md) | Schema Firebase RTDB & lifecycle anti-*ghost user*, kontrak API OSRM, key DataStore (nullable theme), deep link parser, state schema, dan rumus/algoritma eksak |
| 5 | [05-IMPLEMENTATION-ROADMAP.md](./05-IMPLEMENTATION-ROADMAP.md) | Milestone implementasi Fase 0–7 (termasuk FGS + sticky notification & deep link), pemetaan file RN → Kotlin, test matrix diperluas, risiko teknis & mitigasi |

---

## Ringkasan Eksekutif Project Sumber (React Native / Expo)

| Atribut | Nilai di Project Sumber |
|---|---|
| Nama Aplikasi | `GPSLive Tracker` (judul UI di JoinScreen: `GPS Live`) |
| Package / Application ID | `com.adynu.GPSLiveTrackerRN` |
| Versi | `1.0.0` |
| Orientasi | `portrait` |
| URL Scheme | `gpslive` |
| Stack Sumber | Expo `~57.0.34`, React Native `0.86.3`, React `19.2.3`, TypeScript `~6.0.3`, Expo Router `~57.0.32`, Zustand `^5.1.0` |
| Backend Real-time | Firebase Realtime Database (`firebase ^12.19.0`) |
| Peta | MapLibre (`@maplibre/maplibre-react-native ^11.5.2`) dengan style OpenFreeMap (`liberty` & `fiord`) |
| Routing | OSRM Public API (`https://router.project-osrm.org/route/v1/driving`) |
| Sensor & Lokasi | `expo-location` (GPS + magnetometer compass + simulated fallback mode) |
| Penyimpanan Lokal | `@react-native-async-storage/async-storage` |
| Jumlah Layar Aktif | **2 layar**: `JoinScreen` (`app/index.tsx`) dan `TrackerScreen` (`app/tracker.tsx`) |
| Jumlah Komponen UI | **11 komponen** di `components/` |
| Jumlah Modul Core | **12 modul** di `src/` |

---

## Fitur Utama yang Dianalisa

1. **Manajemen Room:** Buat room (kode acak 6 karakter tanpa `I/O/0/1`, bisa *regenerate*) atau gabung room (input uppercase alfanumerik, validasi 4–6 karakter).
2. **Identitas & Validasi:** Input nama (maks 30 karakter, cek duplikat *case-insensitive* per room dengan pengecualian `deviceId` yang sama), pilih avatar dari 10 emoji, warna anggota diberikan acak otomatis (menghindari tabrakan warna dalam satu room).
3. **Mode Navigasi Offline:** Masuk ke layar peta tanpa Firebase, tanpa room, dan tanpa mengirim koordinat ke server.
4. **Sinkronisasi Real-time (Firebase RTDB):** Presence online/offline (`onDisconnect().remove()`), anti-*ghost user* saat timeout offline, deteksi gabung/keluar anggota (dengan *guard* snapshot pertama), pelacakan `lastKnownPositions` anggota offline selama masih di room, dan *forced reconnect* via `ConnectivityManager`.
5. **GPS & Kompas Dual-Source:** Update tiap `2s` (`distanceInterval = 0`), *hysteresis* kecepatan (`> 0.5 m/s` masuk mode bergerak, `< 0.2 m/s` kembali ke kompas), fallback *bearing* dari dua titik GPS (jarak `>= 3 m`), *circular exponential smoothing* (`0.5`), dan fallback **Mode Demo (Jakarta)** jika izin lokasi ditolak.
6. **Animasi Pergerakan Halus:** Interpolasi posisi marker *ease-out cubic* berdurasi `1500 ms` yang disinkronkan dengan `easeTo` kamera saat mode navigasi.
7. **Peta Interaktif MapLibre:** Light (`liberty`) & Dark (`fiord`) mode persisten, kontrol Zoom In/Out (`±1.2`), Reset Kompas (zoom `15`, bearing `0`, pitch `0`), Nav Mode (zoom `18`, pitch `45°`, rotasi sesuai arah gerak, marker panah merah), Fit All (dengan `minDelta = 0.001°`), dan Follow Member (batal otomatis saat peta digeser).
8. **Navigasi Rute OSRM:** Pilih titik tujuan dengan ketuk peta (`picking`), tampilkan polyline biru `#4a90d9` dan pin merah `#ef4444`, chip jarak & estimasi durasi, auto-recalc (`>= 150 m` atau `>= 35 s`), dan deteksi sampai tujuan (`< 40 m`).
9. **Kontrol Sesi & UI:** Toggle sharing lokasi, toggle label nama marker, toggle tema Light/Dark persisten, share kode room & tautan web via Android Share Sheet, panel daftar anggota collapsible di header, bottom bar chip jarak antar anggota, banner offline + pip `No Signal`, sistem antrian Toast FIFO global, wake lock layar aktif, dan konfirmasi dialog logout.

---

## Audit Kode Mati (Tidak Perlu Di-port ke Kotlin)

Bagian berikut ditemukan di repo RN namun **tidak aktif / tidak dipakai**:

| File / Simbol | Temuan | Rekomendasi untuk Kotlin |
|---|---|---|
| `App.tsx` | Sisa template default Expo; `index.ts` memuat `expo-router/entry` | Jangan di-port |
| `src/road-snap.ts` | *No-op passthrough*; road snap di-*drop* di v1 | Jangan dibuat dulu; catat sebagai opsi v2 (OSRM `/nearest`) |
| `src/constants.ts` → `MAX_TRAIL = 40` | Didefinisikan tapi tidak ada polyline trail yang dirender | Jangan di-port kecuali fitur trail masuk roadmap v2 |
| `src/firebase-write.ts` → `writeSharing()` | Tidak dipanggil; `session.ts` menulis `sharing` langsung | Satukan dalam `RoomRepository` |
| `src/room.ts` → `copyRoomCode()` | Ada fungsi clipboard tetapi tidak ada tombol UI yang memanggilnya | **Diaktifkan di Kotlin** sesuai Keputusan #6 (ikon salin kecil di samping kode room) |
| `src/storage.ts` → `getSavedRoomCode()` | Tidak dipanggil di layar manapun | Opsional; simpan `lokasi_room` sesuai kontrak bila ingin auto-fill nanti |
| `src/theme.ts` → `getCurrentTheme()` | Tidak dipanggil; default awal selalu `'light'` | **Diaktifkan di Kotlin** sesuai Keputusan #3 (ikuti tema sistem Android saat belum ada preferensi tersimpan) |
| `src/state.ts` → `isFollowFlying` | Di-set `true` di `tracker.tsx`, tidak pernah dibaca atau di-reset | Hapus dari UI state Kotlin jika tidak dibutuhkan |
| `src/session.ts` → `haversine()` | Duplikat dari `src/constants.ts` | Konsolidasikan menjadi 1 util `GeoMath.haversine()` |
| Import/style tak terpakai | `Animated` di `TopHeader.tsx`, `Pressable` di `MemberMarker.tsx`, `compassIcon` di `MapControls.tsx`, `btnIcon` di `Toolbar.tsx` | Tidak relevan di Compose |

---

## Temuan Quirk / Bug Kecil di Project RN (Penting untuk Keputusan Build Kotlin)

| # | Lokasi RN | Perilaku Saat Ini di RN | Rekomendasi di Kotlin |
|---|---|---|---|
| Q1 | `app/index.tsx` (pre-fill emoji) | `loadUserData()` hanya mengisi state lokal `emoji`, **tidak** meng-update `useStore.myEmoji`. Jika user tidak mengetuk emoji lagi, `startTracking()` memakai `'🧑'` default. | **Perbaiki** — ViewModel langsung memuat `myEmoji` tersimpan ke `UiState`. |
| Q2 | `components/MapView.tsx` (camera follow) | Dependency `useEffect` kamera tidak menyertakan `members`, sehingga mengikuti member lain yang bergerak tidak memicu `flyTo` ulang kecuali `myLat`/`myLng`/`myHeading` ikut berubah. | **Perbaiki** — observasi koordinat member yang sedang di-follow via `Flow`/`LaunchedEffect(followedUid, followedLat, followedLng)`. |
| Q3 | `components/ConnectionBadge.tsx` & `TopHeader.tsx` | Saat offline, **dua** indikator tampil sekaligus: banner merah full-width di `top: 0` (tanpa padding status bar!) **dan** pip `No Signal` di dalam `TopHeader`. | **Keputusan #2 (desain fleksibel):** rapikan menjadi **satu** indikator offline yang bersih dan menghormati `statusBarsPadding()` (tanpa tumpang tindih). |
| Q4 | `app.json` vs `src/gps.ts` (background location) | `app.json` mendeklarasikan `ACCESS_BACKGROUND_LOCATION` & `FOREGROUND_SERVICE_LOCATION`, namun kode JS hanya memakai foreground tracking + `keep-awake`. | **Keputusan #5:** langsung implementasikan **`LocationTrackingService` (`ForegroundService` tipe `location`)** + **sticky ongoing notification** di v1.0 agar tracking tetap aktif saat layar mati / app di-minimize. |
| Q5 | `app.json` (`scheme: "gpslive"`) | Deep link `gpslive` dan URL share `https://gps-live-tracker.vercel.app/?room=CODE` ada, tetapi tidak ada parser deep link di `app/index.tsx`. | **Keputusan #7:** aktifkan parser Intent deep link di `MainActivity` untuk auto-buka tab Gabung Room & pre-fill kode. |
| Q6 | `src/storage.ts` (`KEY_COLOR`) | `lokasi_color` disimpan dan dibaca di `storage.ts`, namun tidak pernah dipakai karena warna selalu dipilih acak oleh `pickRandomColor()`. | Tetap simpan untuk kompatibilitas skema bila perlu, atau tandai opsional di `UserPreferencesRepository`. |
| Q7 | `src/gps.ts` (`sharingOn == false`) | Saat sharing dimatikan, `handleGPSPosition()` return lebih awal sebelum update `myLat`/`myLng` lokal — artinya posisi lokal di peta ikut membeku dan routing tidak diperbarui. | **Keputusan #4:** **pertahankan persis seperti RN** (tetap bekukan posisi lokal saat sharing OFF). |
| Q8 | `app/tracker.tsx` (`handleToggleRoute`) | Jika `myLat == null`, ketuk tombol rute diam saja tanpa feedback toast. | Pertahankan paritas atau beri toast info `"Menunggu sinyal GPS..."`. |
| Q9 | `components/MapView.tsx` (`onPress` & `routeMode`) | Tidak ada indikator loading saat OSRM sedang menghitung rute, dan tidak ada validasi offline sebelum memanggil OSRM (hanya toast gagal setelah fetch error). | Tambahkan timeout HTTP wajar (mis. 10 detik) dan pertahankan pesan toast error eksak. |
| Q10 | `src/constants.ts` vs `app/index.tsx` | `sanitizeRoomCode()` memotong hingga 10 karakter, sementara `TextInput` JoinScreen membatasi `maxLength={6}` dan generator membuat 6 karakter. | Batasi UI input maksimal 6 karakter dan pertahankan fungsi sanitasi util. |
