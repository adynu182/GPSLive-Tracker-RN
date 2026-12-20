# 01 — Product Requirements Document (PRD)

**Produk:** GPSLive Tracker (Android Native — 100% Kotlin Rebuild)
**Application ID:** `com.adynu.GPSLiveTrackerRN`
**Versi Target:** `1.0.0` (Paritas Fitur Penuh + ForegroundService, Copy Room Code, System Theme, & Deep Link)
**Tanggal Dokumen:** 20 Desember 2026 (Diperbarui dengan keputusan final)
**Referensi Sumber:** Repository `GPSLive-Tracker-RN`

---

## 1. Tujuan & Latar Belakang

Membangun ulang aplikasi **GPSLive Tracker** dari React Native/Expo menjadi aplikasi **100% Kotlin Native Android (Jetpack Compose)** dengan:
- **100% paritas fitur** (seluruh alur online, offline, real-time presence, GPS/kompas/demo mode, smoothing, navigasi rute OSRM, sharing, tema, toast queue, wake lock).
- **Desain native Kotlin/Material 3 yang fleksibel** — mempertahankan identitas visual (palet hijau-teal, peta OpenFreeMap, struktur 2 layar) dengan kebebasan merapikan UI/UX khas Android native tanpa wajib pixel-perfect 1:1 dengan RN.
- **Peningkatan kapabilitas native Android langsung di v1.0:**
  - `ForegroundService` bertipe `location` + **sticky notification** agar pelacakan tetap aktif saat layar mati atau aplikasi di-minimize.
  - Tema awal otomatis mengikuti **tema sistem Android** saat pertama dibuka.
  - **Ikon salin kecil** di samping kode room.
  - **Deep Link / Intent handler** untuk auto-buka tab Gabung Room & pre-fill kode.
  - Perbaikan *quirk* kecil RN (Q1 emoji pre-fill, Q2 follow kamera target bergerak).

### Target Ruang Lingkup

**Termasuk (In-Scope v1.0):**
- Seluruh 2 layar aktif: `JoinScreen` dan `TrackerScreen`, termasuk seluruh aksi komponen UI.
- Kompatibilitas skema **Firebase Realtime Database** dan `applicationId` (`com.adynu.GPSLiveTrackerRN`) yang sama persis agar klien Kotlin dapat berada dalam room yang **sama** dan saling melacak dengan klien RN / PWA.
- Kompatibilitas endpoint peta (**OpenFreeMap**) dan routing (**OSRM**) yang sama persis.
- **`LocationTrackingService`** (`ForegroundService` bertipe `location`) + **sticky ongoing notification** saat sesi aktif (online maupun offline nav).
- **Copy kode room** via ikon salin kecil + feedback toast.
- **Deep link Intent** (`gpslive://` & `https://gps-live-tracker.vercel.app/?room=...`).
- Dukungan Android Portrait, Edge-to-Edge (`WindowInsets`), dan R8/ProGuard release build.

**Tidak Termasuk (Out-of-Scope v1.0):**
- Fitur *road snapping* (sudah di-*drop* di RN v1).
- Fitur *trail polyline* riwayat perjalanan (`MAX_TRAIL = 40` tidak aktif di RN v1).
- Autentikasi akun pengguna (login/register/Firebase Auth).
- Start tracking otomatis setelah *device reboot* (`BOOT_COMPLETED`).
- Versi iOS (fokus 100% Android Kotlin; arsitektur modul disiapkan bersih).

---

## 2. Persona & User Journey

### Persona Utama
1. **Koordinator Grup / Konvoi:** Membuat room baru, membagikan kode room atau tautan ke anggota via WhatsApp/aplikasi chat, memantau semua anggota lewat *Fit All* atau panel daftar anggota.
2. **Anggota Grup:** Memasukkan kode room dari koordinator, mengisi nama & memilih emoji, membagikan lokasi secara real-time, mengetuk chip/anggota untuk mengikuti (*follow*), atau mematikan sharing sementara.
3. **Pengguna Solo / Offline Nav:** Ingin menggunakan peta OpenFreeMap, kompas/nav mode, dan routing tanpa membuat room atau mengirim lokasi ke server.

### Alur Pengguna (User Journey)

```mermaid
flowchart TD
    A[Buka Aplikasi] --> B[Muat Preferensi Tema dari DataStore saat Splash]
    B --> C[JoinScreen: Pre-fill Nama & Emoji Tersimpan]
    C --> D{Pilih Aksi}
    D -->|Tab Buat Room| E[Tampil Kode Acak 6 Char; Bisa Ketuk untuk Regenerate]
    D -->|Tab Gabung Room| F[Input Kode 4-6 Char Uppercase Alfanumerik]
    E --> G[Ketuk 'Bagikan Lokasi']
    F --> G
    G --> H[Validasi Kode & Nama + Cek Duplikat Nama di Firebase]
    H -->|Gagal / Timeout| I[Tampilkan Toast Error & Tetap di JoinScreen]
    H -->|Berhasil| J[Tulis Presence + Pasang onDisconnect + Listener]
    J --> K[TrackerScreen — Mode Online]
    D -->|Ketuk 'Mode Navigasi Offline'| L[TrackerScreen — Mode Offline]
    K --> M[GPS / Kompas Aktif; Jika Izin Ditolak -> Mode Demo Jakarta]
    L --> M
    M --> N[Interaksi: Peta, Nav Mode, Follow, Fit All, Rute OSRM, Share, Tema, Toggle Sharing/Label]
    N --> O[Ketuk Logout -> Dialog Konfirmasi]
    O -->|Ya, Keluar| P[Hentikan GPS/Listener/WakeLock, Hapus Node Firebase, Reset State]
    P --> C
```

---

## 3. Kebutuhan Fungsional (Functional Requirements)

### FR-01: Inisialisasi & Tema Mengikuti Sistem Android (Tanpa *Flash*)
- Aplikasi **wajib** memuat preferensi tema (`light` / `dark` / `null` jika belum pernah dipilih) dari penyimpanan lokal **sebelum** frame pertama `JoinScreen` ditampilkan agar tidak terjadi kedipan tema yang salah saat *cold start*.
- Jika user **belum pernah** mengubah tema secara manual (`lokasi_theme` tidak ada di DataStore), tema **otomatis mengikuti tema sistem Android** (`Configuration.UI_MODE_NIGHT_MASK == UI_MODE_NIGHT_YES` → `dark`, selain itu `light`).
- Begitu user mengetuk tombol toggle tema di `Toolbar`, pilihan tersebut (`light` atau `dark`) disimpan ke DataStore dan menjadi override persisten untuk sesi-sesi berikutnya.

### FR-02: JoinScreen — Tab Buat Room & Gabung Room
- Menyediakan 2 tab: **`✨ Buat Room`** (default aktif) dan **`🔗 Gabung Room`**.
- Tab **Buat Room**:
  - Menampilkan kode room acak **6 karakter** dari alfabet `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` (tanpa karakter ambigu `I`, `O`, `0`, `1`).
  - Mengetuk kotak kode menghasilkan kode acak baru (*regenerate*).
- Tab **Gabung Room**:
  - Input teks dengan placeholder `"Contoh: ABCD12"`.
  - Otomatis uppercase, hanya menerima `A-Z` dan `0-9`, dibatasi maksimal **6 karakter**.
- **Acceptance Criteria:**
  - Kode yang dihasilkan tidak pernah mengandung `I`, `O`, `0`, atau `1`.
  - Beralih tab mempertahankan state kode masing-masing (kode generate tidak berubah kecuali diketuk ulang).

### FR-03: JoinScreen — Nama, Avatar Emoji & Pre-fill
- Input nama maksimal **30 karakter**, placeholder `"Masukkan nama..."`, `autoCorrect = false`.
- Daftar horizontal **10 emoji** yang dapat digeser: `🧑`, `👩`, `🧔`, `👦`, `👧`, `🧑‍💻`, `🧑‍🎤`, `🧑‍🚀`, `🦊`, `🐱`. Emoji terpilih memiliki latar tint primary dan border primary.
- Saat layar dibuka, `name` dan `emoji` ter-isi otomatis dari DataStore jika sebelumnya pernah disimpan (**memperbaiki quirk Q1 RN** sehingga `myEmoji` di state langsung tersinkron).
- **Acceptance Criteria:**
  - Jika user menyimpan nama `"Budi"` dan emoji `"🦊"` lalu menutup & membuka app, mengetuk `"Bagikan Lokasi"` langsung menggunakan `"Budi"` dan `"🦊"` tanpa harus mengetuk emoji ulang.

### FR-04: Validasi & Bergabung ke Room Online
- Saat mengetuk **`Bagikan Lokasi`**:
  1. Tombol masuk state *loading* (indikator spinner putih, tombol dinonaktifkan).
  2. Cek ketersediaan konfigurasi Firebase; jika tidak siap → toast error `"⚠️ Firebase belum siap..."`.
  3. Validasi kode room tidak kosong → `"⚠️ Masukkan kode room dulu!"`.
  4. Validasi kode room minimal 4 karakter → `"⚠️ Kode room minimal 4 karakter!"`.
  5. Validasi nama (setelah `trim()`) tidak kosong → `"⚠️ Masukkan nama kamu dulu!"`.
  6. Lakukan pembacaan `rooms/{roomId}/members` sekali dengan **timeout 6000 ms**:
     - Jika ada member dengan nama sama (*case-insensitive*) **dan** `deviceId` berbeda → return error `"⚠️ Nama sedang aktif digunakan di room ini!"`.
     - Kumpulkan semua `color` yang sudah dipakai untuk dihindari saat `pickRandomColor(usedColors)`.
     - Jika pembacaan gagal/timeout (non-kritis), lanjutkan ke proses tulis presence.
  7. Buat `myId` baru (8 char acak base36), pilih warna acak dari palet 8 warna (`usedColors` dihindari jika memungkinkan), simpan `myName`, `myEmoji`, `myColor`, `roomId` ke DataStore.
  8. Jalankan `startSession()`:
     - Aktifkan WakeLock layar (`view.keepScreenOn = true` selama `TrackerScreen` tampil).
     - Tulis node presence lengkap ke `rooms/{roomId}/members/{myId}` dengan **timeout 10000 ms**.
     - Jika gagal/timeout: lepaskan WakeLock, **kirim `remove()` fire-and-forget** untuk `myId` (mencegah *ghost user* saat antrean offline terkirim nanti), rollback `myId = null` & `roomId = null`, tampilkan toast error `"⚠️ Tidak ada koneksi internet. Coba lagi."`.
     - Jika sukses: pasang `onDisconnect().remove()`, pasang listener `members`, listener `.info/connected`, dan listener jaringan OS (`ConnectivityManager`).
     - Set `isSessionActive = true` → navigasi `replace` ke `TrackerScreen`.
- **Acceptance Criteria:**
  - Tidak ada *spinner* menggantung selamanya saat perangkat benar-benar offline.
  - Tidak ada *ghost member* yang muncul di perangkat lain saat koneksi pulih setelah percobaan join gagal akibat timeout.
  - Dua perangkat berbeda tidak dapat memakai nama sama (mis. `"Andi"` vs `"andi"`), tetapi perangkat yang sama (`deviceId` identik) diperbolehkan.

### FR-05: Mode Navigasi Offline
- Mengetuk **`Mode Navigasi Offline`** langsung mengaktifkan sesi lokal tanpa validasi nama/kode dan tanpa koneksi Firebase:
  - `myId` baru acak, `roomId = null`, `myName = "Saya"`, `myColor` acak dari seluruh palet, `offlineMode = true`, `sharingOn = true`.
  - Daftar `members` hanya berisi diri sendiri.
  - WakeLock aktif, langsung pindah ke `TrackerScreen`.
- Pada UI `TrackerScreen` mode offline:
  - Chip kiri header menampilkan `🛩️ Offline Nav` (bukan kode room & tanpa tombol share).
  - Tombol toggle daftar anggota (kanan header) disembunyikan.
  - Tombol toggle sharing di Toolbar disembunyikan.
  - Tidak ada operasi tulis Firebase sama sekali (`writeLocation`, `toggleSharing`, `performLogout`).

### FR-06: Sinkronisasi Real-time Anggota & Status Koneksi
- Listener `rooms/{roomId}/members`:
  - **Snapshot pertama** tidak memicu toast `"bergabung!"` untuk anggota yang sudah lebih dulu berada di room.
  - Snapshot berikutnya memicu toast FIFO `"${emoji} ${name} bergabung!"` untuk setiap `uid != myId` baru.
  - Anggota yang hilang dari snapshot (`uid != myId`) memicu toast FIFO `"${emoji} ${name} keluar"`, dihapus dari `members` dan `lastKnownPositions`.
  - Setiap koordinat valid disimpan ke `lastKnownPositions` sehingga fitur *Fit All* tetap mencakup anggota yang sedang mematikan sharing / sementara tanpa koordinat baru.
  - Validasi hex warna dengan regex `^#[0-9a-fA-F]{6}$`, fallback ke `#247066`.
  - Penomoran anggota diurutkan ascending berdasarkan `joinedAt`, *tie-break* lexicographical `uid` (`1, 2, 3...`).
- Listener `.info/connected`:
  - Saat berubah dari `false` → `true`, lakukan *re-write* presence lengkap + pasang ulang `onDisconnect().remove()`.
- Monitor jaringan OS (`ConnectivityManager.NetworkCallback`):
  - Jika OS melaporkan jaringan aktif + tervalidasi (`NET_CAPABILITY_INTERNET` & `NET_CAPABILITY_VALIDATED`) sementara status Firebase masih `connected == false`, panggil `FirebaseDatabase.goOnline()` secara eksplisit.
- Indikator Offline:
  - Menampilkan **status offline yang jelas dan tidak saling bertumpuk** (banner `"📡 Offline — mencoba sambung kembali…"` dengan `statusBarsPadding()` — desain fleksibel Material 3, menggantikan duplikasi banner + pip `No Signal` yang sebelumnya bertumpuk di RN).

### FR-07: Tracking GPS, Kompas & Mode Demo
- Saat `TrackerScreen` masuk komposisi, minta izin lokasi (`ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`).
- Jika izin **diberikan**:
  - Jalankan `FusedLocationProviderClient` dengan `PRIORITY_HIGH_ACCURACY`, interval `2000 ms`, `minUpdateDistanceMeters = 0f`.
  - Jalankan listener kompas (`SensorManager`: Rotation Vector / Accelerometer + Magnetometer) sebagai fallback heading saat diam.
  - Terapkan logika *hysteresis* kecepatan dan *circular exponential smoothing* heading (detail di [04-DATA-CONTRACTS-AND-ALGORITHMS.md](./04-DATA-CONTRACTS-AND-ALGORITHMS.md#5-algoritma-heading-dual-source--hysteresis)).
- Jika izin **ditolak**:
  - Aktifkan **Mode Demo (Simulasi GPS)** di sekitar Jakarta (`lat -6.2 ± 0.01`, `lng 106.8 ± 0.01`), update setiap `3000 ms`, langkah acak `±0.0002°`, akurasi `15 m`, kecepatan `0.8 m/s`.
- Badge akurasi GPS di Toolbar:
  - `accuracy < 20 m`: **good** (`#22c55e`)
  - `20 <= accuracy < 60 m`: **medium** (`#f59e0b`)
  - `accuracy >= 60 m`: **poor** (`#ef4444`)
  - Format: `±{round(accuracy)} m` (awal: `–`).
- Perlindungan *session generation* (`AtomicInteger` / coroutine `Job` cancellation) agar tidak ada callback usang saat layar ditutup & dibuka kembali dengan cepat.
- Saat `sharingOn == false`: **pertahankan perilaku RN** — callback GPS tetap memperbarui badge akurasi, `mySpeed`, dan heading (saat diam/bergerak), lalu berhenti lebih awal sehingga **posisi lokal (`myLat`, `myLng`) ikut membeku di peta** dan tidak menulis koordinat ke Firebase maupun memicu hitung ulang rute.
- Saat `TrackerScreen` di-minimize atau layar mati (**selama belum logout**): pelacakan GPS & pengiriman ke Firebase **TETAP berjalan** melalui `LocationTrackingService` (`ForegroundService`, lihat FR-16). Listener lokasi/kompas baru dihentikan penuh saat sesi berakhir (`performLogout()` atau tombol aksi *"Hentikan"* di notifikasi).

### FR-08: Peta Interaktif MapLibre & Animasi Marker
- Style URL OpenFreeMap mengikuti `appTheme`:
  - Light: `https://tiles.openfreemap.org/styles/liberty`
  - Dark: `https://tiles.openfreemap.org/styles/fiord`
- Posisi awal kamera: Jakarta (`lat = -6.175`, `lng = 106.827`), zoom `14`, `maxZoom = 20`. Kompas bawaan dan scale bar bawaan peta **disembunyikan**.
- Fix GPS pertama memindahkan kamera via `flyTo` (`800 ms`) ke posisi saya, lalu `firstFix = false`.
- **Marker Anggota:**
  - Pergerakan marker diinterpolasi *ease-out cubic* selama `1500 ms` dari posisi visual saat ini ke target baru (tidak melompat).
  - Status online (`sharing && lat != null`): bubble berwarna `member.color`, emoji penuh.
  - Status offline (`!sharing || lat == null`): bubble & badge berwarna `#9ca3af`, emoji `opacity = 0.55`, teks label warna `muted`.
  - Badge angka urutan member di sudut kanan atas bubble.
  - Label nama di bawah bubble tampil jika `showLabels == true`.
  - Khusus diri sendiri saat `navMode == true`: berubah menjadi ikon panah navigasi merah (`#b00a0a`) dengan efek bayangan hijau (`#68d04b`).
- **Kontrol Peta (`MapControls` — kiri bawah):**
  - Zoom In (`＋`): `min(zoom + 1.2, 20)`, animasi `300 ms`.
  - Zoom Out (`－`): `max(zoom - 1.2, 1)`, animasi `300 ms`.
  - Reset Kompas: zoom ke `15`, `bearing = 0`, `pitch = 0`, animasi `400 ms`.
  - Toggle Nav Mode: saat aktif, zoom ke `18` (`500 ms`), lalu kamera `easeTo` (`1500 ms`) mengikuti posisi saya dengan `bearing = myHeading ?: 0`, `pitch = 45°`.

### FR-09: Follow Member & Fit All
- Mengetuk chip anggota di `BottomBar` atau pill anggota di `MembersList`:
  - Jika anggota belum punya `lat` → tidak melakukan apa-apa.
  - Jika sedang mengikuti `uid` yang sama → batalkan follow (`followedUid = null`).
  - Jika berbeda → set `followedUid = uid`, kamera `flyTo` (`800 ms`) ke posisi anggota tersebut (**memperbaiki quirk Q2 RN** agar kamera tetap mengikuti pergerakan terbaru anggota).
- Saat mengikuti anggota, tampil pill **`FollowIndicator`**: `"{emoji} Mengikuti {name}"` dengan tombol `✕` untuk batal.
- Menggeser peta secara manual oleh pengguna otomatis membatalkan `followedUid`.
- Tombol **Fit All** (`eye-outline`): mengumpulkan seluruh koordinat dari `lastKnownPositions` + `(myLat, myLng)`, menerapkan batas delta minimum `0.001°` (~100 m), dan memanggil `fitBounds` dengan padding `{ top: 80, bottom: 160, left: 50, right: 50 }` dan durasi `800 ms`.

### FR-10: Navigasi Rute OSRM
- Tombol rute di Toolbar memiliki 3 state:
  - `idle` (ikon mobil): ketuk saat `myLat != null` → masuk `picking`.
  - `picking` (ikon pin): tampil pill petunjuk `"📍 Ketuk peta untuk pilih tujuan"`. Ketuk tombol lagi → batal kembali ke `idle`. Ketuk peta → simpan `routeDest`, masuk `active`, panggil API OSRM.
  - `active` (ikon `close`): tampil polyline rute (`#4a90d9`, width `6dp`, opacity `0.85`, round cap/join) dan pin tujuan bulat merah (`#ef4444`, border putih `2dp`, emoji `📍`). `BottomBar` berganti menjadi chip ringkasan rute: `"Menuju tujuan"` + `"{dist} · {duration}"`. Ketuk tombol lagi → hapus rute dan kembali ke `idle`.
- Auto-recalculate saat update GPS ketika `routeMode == active`: hanya panggil ulang jika jarak berpindah `>= 150 m` **atau** waktu berlalu `>= 35000 ms`, dan tidak ada request lain yang sedang berjalan (*single in-flight guard*).
- Jika `route.distance < 40 m`: otomatis bersihkan rute (`idle`) dan tampilkan toast `"🏁 Sampai tujuan!"`.
- Penanganan error:
  - Exception jaringan / JSON → toast `"⚠️ Gagal menghitung rute — coba lagi"`.
  - `code != "Ok"` atau `routes` kosong → toast `"⚠️ Rute ke titik itu tidak ditemukan"`.

### FR-11: Berbagi Kode Room
- Mengetuk tombol share di `TopHeader` membuka Android Share Sheet (`Intent.ACTION_SEND`, `text/plain`) dengan:
  - Title/Subject: `GPS Live — Kode Room`
  - Message:
    ```
    Gabung sesi GPS Live bareng aku!
    Kode room: {code}
    Link: https://gps-live-tracker.vercel.app/?room={code}
    ```

### FR-12: Panel Daftar Anggota & Bottom Bar
- **TopHeader:** tombol kanan `👥 {totalCount}` + pip hijau `{onlineCount}` (jika `> 0`) + panah `▲/▼`. Membuka/menutup panel overlay **`MembersList`** di bawah header.
- **MembersList:** header `"Anggota"` + badge jumlah + toggle collapse internal (`▼/▲`). List horizontal pill kartu berisi: avatar lingkaran angka (opacity `0.5` saat offline) + dot status (`#22c55e` online / `#9ca3af` offline) + `"{emoji} {name}{ (Me)}{ 🎯}"`. Highlight border & background tint warna anggota saat sedang di-follow.
- **BottomBar:**
  - Saat `routeMode == active` dan `routeInfo != null`: tampil chip info rute.
  - Selain itu jika `myLat == null`: disembunyikan.
  - Jika ada anggota lain yang `lat != null && sharing != false`: list horizontal chip jarak (`dot warna`, `"{emoji} {name}"`, `fmtDist(distance)`), ketuk untuk follow.
  - Jika tidak ada: tampil teks `"Belum ada anggota lain di peta..."`.

### FR-13: Toolbar Aksi & Preferensi
Urutan dari kiri ke kanan di `Toolbar`:
1. Badge akurasi GPS (dot warna + `accuracyStr`).
2. Toggle Sharing (disembunyikan saat `offlineMode == true`). Menulis boolean `sharing` ke Firebase *fire-and-forget*.
3. Toggle Rute (`car` / `map-marker` / `close`).
4. Fit All (`eye-outline`).
5. Toggle Label Nama Marker (`label-outline` / `label-off-outline`). Default `true`.
6. Toggle Tema (`weather-sunny` saat light / `weather-night` saat dark) — **langsung tersimpan ke DataStore** agar bertahan setelah logout/restart.
7. Logout (`logout`).

### FR-14: Sistem Antrian Toast FIFO Global
- Hanya ada **satu** host Toast di level root aplikasi.
- Pesan masuk ke antrian FIFO (`toastQueue`); pesan ke-2 baru tampil setelah pesan ke-1 selesai menghilang agar notifikasi beruntun (mis. 2 member keluar bersamaan) tidak saling menimpa.
- Posisi vertikal (`toastTopOffset`) dinamis mengikuti layar aktif:
  - `JoinScreen`: `max(insets.top, 16dp) + 8dp`.
  - `TrackerScreen`: `max(insets.top, 16dp) + 56dp + 8dp` (di bawah `TopHeader`).
- 3 varian gaya: `info` (border kiri `primary`), `success` (border kiri `#22c55e`), `error` (border kiri `badgeOffline`).

### FR-15: Logout & Konfirmasi
- Mengetuk tombol Logout menampilkan `AlertDialog` konfirmasi:
  - Judul: `"Keluar"`
  - Pesan: `"Yakin ingin keluar dari sesi ini?"`
  - Tombol batal: `"Batal"`
  - Tombol destruktif: `"Keluar"`
- Saat dikonfirmasi (atau saat aksi `"Keluar"` pada notifikasi *sticky* ditekan):
  1. Lepas semua listener Firebase & network callback.
  2. Hentikan **`LocationTrackingService`** (`stopForeground` + hapus sticky notification + `stopSelf()`) beserta GPS, kompas, dan simulasi.
  3. Lepas WakeLock layar (`keepScreenOn = false`).
  4. Jika mode online (`roomId != null && myId != null`): hapus `rooms/{roomId}/members/{myId}` dengan **timeout 5000 ms** (error/timeout diabaikan karena `onDisconnect` menjadi jaring pengaman).
  5. Hapus `lokasi_room` dari DataStore (nama, emoji, deviceId, dan tema override **tetap tersimpan**).
  6. Reset seluruh state kecuali `appTheme`.
  7. Navigasi `replace` kembali ke `JoinScreen`.

### FR-16: Background Tracking (`ForegroundService` + Sticky Notification)
- Ketika sesi dimulai (mode online maupun navigasi offline) dan izin lokasi (`FINE` atau `COARSE`) **sudah diberikan**, aplikasi menjalankan **`LocationTrackingService`** dengan `android:foregroundServiceType="location"`.
- Minta izin runtime **`POST_NOTIFICATIONS`** (Android 13+ / API 33+) agar sticky notification terlihat di status bar/shade. Jika `POST_NOTIFICATIONS` ditolak, `ForegroundService` tetap berjalan sesuai kebijakan Android, namun beri informasi ringan (toast info) bahwa status notifikasi tidak ditampilkan.
- **Perilaku saat app di-minimize atau layar mati:** GPS (`FusedLocationProviderClient`), kompas (opsional saat layar mati), perhitungan *auto-recalc* rute, dan sinkronisasi Firebase **tetap aktif berjalan**.
- **Isi Sticky Notification (`IMPORTANCE_LOW`, `setOngoing(true)`, `setOnlyAlertOnce(true)`):**
  - Judul: `"GPS Live aktif"` (online) / `"Navigasi Offline aktif"` (offline nav).
  - Teks dinamis mengikuti state:
    - Online & sharing ON: `"Mengirim sinyal lokasi ke room {roomId}"`
    - Online & sharing OFF: `"Berbagi lokasi di room {roomId} sedang dijeda"`
    - Online & terputus internet: `"Offline — mencoba sambung kembali ({roomId})"`
    - Mode Offline Nav: `"Melacak lokasi secara lokal di perangkat"`
  - Ketuk notifikasi: membuka kembali `MainActivity` langsung ke `TrackerScreen` (`FLAG_ACTIVITY_SINGLE_TOP`).
  - Tombol aksi notifikasi: `"Hentikan"` (menjalankan `performLogout()` untuk menghentikan service, melepas GPS, menghapus presence Firebase, dan membersihkan notifikasi).
- **Guard Keamanan Android 14+:** Jika izin lokasi ditolak (Demo Mode), **jangan** memanggil `startForeground(..., FOREGROUND_SERVICE_TYPE_LOCATION)` agar tidak melempar `SecurityException`; jalankan simulasi GPS di dalam proses aplikasi saja.

### FR-17: Ikon Salin Kode Room (Clipboard)
- Sediakan **ikon salin kecil** (`content-copy`, ukuran visual ~`16–18dp`, area sentuh minimal `32–40dp`) di samping kode room pada:
  - **`TopHeader`** (di samping chip kode room aktif, mode online).
  - **`JoinScreen`** tab *Buat Room* (pojok kanan / samping kode room yang di-generate, tetap memungkinkan ketuk kotak untuk *regenerate*).
- Mengetuk ikon salin menyalin kode room ke clipboard sistem Android (`ClipData.newPlainText("Kode Room", code)`) dan menampilkan toast `"📋 Kode room disalin!"` (pada Android 13+ clipboard overlay bawaan OS juga mungkin muncul).

### FR-18: Deep Link / Intent Auto-Join
- Mendukung 2 format URI Intent:
  1. Custom scheme: `gpslive://?room=ABCD12` atau `gpslive://join?room=ABCD12`
  2. Link web share: `https://gps-live-tracker.vercel.app/?room=ABCD12`
- Menangani **cold start** (`MainActivity.onCreate`) dan **warm start** (`MainActivity.onNewIntent`, `launchMode="singleTop"`).
- Saat parameter `room` valid setelah sanitasi (`A-Z0-9`, uppercase, potong maks 6 char, non-empty):
  - Jika **belum ada sesi aktif**: otomatis beralih ke tab **`Gabung Room`** dan mengisi input kode room dengan nilai tersebut (user tinggal memeriksa nama/emoji dan menekan `Bagikan Lokasi`).
  - Jika **sedang berada dalam sesi aktif**: jangan paksa keluar dari sesi aktif; tampilkan toast info `"Keluar dari sesi saat ini untuk gabung ke room {code}"`.

---

## 4. Kebutuhan Non-Fungsional (NFR)

| ID | Kategori | Persyaratan |
|---|---|---|
| NFR-01 | **Performa UI** | Animasi marker & kamera berjalan mulus 60 FPS pada perangkat kelas menengah (`minSdk 24`–`26+`). Tidak boleh ada operasi I/O atau JSON parsing di Main Thread. |
| NFR-02 | **Keandalan Offline** | Tidak ada `suspend` call jaringan tanpa timeout (`6s` cek nama, `10s` presence awal, `5s` hapus saat logout, `10s` OSRM). Anti-*ghost user* wajib lulus uji offline → online. |
| NFR-03 | **Penggunaan Sumber Daya** | Selama sesi aktif (foreground/minimized), `LocationTrackingService` menjaga tracking tetap hidup dengan `IMPORTANCE_LOW` notification dan `FusedLocationProviderClient` interval `2s`. Saat logout / aksi *"Hentikan"*, seluruh listener Firebase, GPS, sensor kompas, service, dan WakeLock wajib dilepas 100%. |
| NFR-04 | **Keamanan & Sanitasi** | Validasi hex warna dari Firebase (`^#[0-9a-fA-F]{6}$`). Kredensial Firebase disuplai lewat `google-services.json` (bukan di-hardcode di Git publik). Pastikan `FOREGROUND_SERVICE_TYPE_LOCATION` hanya dijalankan jika izin lokasi granted. Evaluasi Firebase RTDB Security Rules (lihat [04-DATA-CONTRACTS-AND-ALGORITHMS.md](./04-DATA-CONTRACTS-AND-ALGORITHMS.md#16-rekomendasi-firebase-security-rules-catatan-keamanan)). |
| NFR-05 | **Kompatibilitas OS** | Mendukung `minSdk = 24` (Android 7.0), `targetSdk` & `compileSdk` mengikuti requirement Compose BOM terbaru (`37` — atau sesuaikan ke versi SDK yang terpasang di Android Studio saat build). Mendukung Edge-to-Edge `WindowInsets` (Android 15/16+). |
| NFR-06 | **Ukuran & Rilis** | Release build menggunakan R8 minification (`isMinifyEnabled = true`) dan `isShrinkResources = true` dengan aturan keep MapLibre & Kotlinx Serialization. |
| NFR-07 | **Lokalisasi / Bahasa** | 100% teks UI dalam Bahasa Indonesia sesuai string sumber RN (ditempatkan di `res/values/strings.xml`). |
| NFR-08 | **Aksesibilitas** | Target sentuh minimum `40dp × 40dp` (Toolbar), `60dp × 50dp` (MapControls). Semua `IconButton` wajib memiliki `contentDescription` Bahasa Indonesia. |

---

## 5. Katalog Copy / String UI Eksak (Bahasa Indonesia)

| Layar / Komponen | Elemen | Teks Eksak |
|---|---|---|
| JoinScreen | Logo & Judul | `GPS Live` / `Berbagi lokasi real-time` |
| JoinScreen | Tab 1 / Tab 2 | `✨ Buat Room` / `🔗 Gabung Room` |
| JoinScreen | Label Buat Room | `Kode room kamu` / `🔄 ketuk untuk generate baru` |
| JoinScreen | Label Gabung Room | `Masukkan kode room` / placeholder: `Contoh: ABCD12` |
| JoinScreen | Label Nama | `Nama kamu` / placeholder: `Masukkan nama...` |
| JoinScreen | Label Avatar | `Pilih avatar` |
| JoinScreen | Tombol Utama | `Bagikan Lokasi` |
| JoinScreen | Divider / Offline | `atau` / `Mode Navigasi Offline` |
| JoinScreen | Footer | `Lokasi hanya dibagikan selama sesi aktif` |
| TopHeader | Chip Offline Nav | `Offline Nav` |
| TopHeader | Offline Pip | `No Signal` |
| ConnectionBadge | Banner Offline | `📡 Offline — mencoba sambung kembali…` |
| MembersList | Header | `Anggota` |
| MembersList | Suffix Diri / Follow | ` (Me)` / ` 🎯` |
| FollowIndicator | Label | `{emoji} Mengikuti {name}` |
| TrackerScreen | Picking Hint | `📍 Ketuk peta untuk pilih tujuan` |
| BottomBar | Info Rute | `Menuju tujuan` / `{dist} · {duration}` |
| BottomBar | Empty State | `Belum ada anggota lain di peta...` |
| Alert Logout | Title / Msg / Buttons | `Keluar` / `Yakin ingin keluar dari sesi ini?` / `Batal` / `Keluar` |
| Format Durasi | < 1 jam / >= 1 jam | `{n} menit` / `{h} jam {m} menit` |
| Toast | Join / Leave / Arrived | `{emoji} {name} bergabung!` / `{emoji} {name} keluar` / `🏁 Sampai tujuan!` |
| Toast | Copy / Deep Link Active | `📋 Kode room disalin!` / `Keluar dari sesi saat ini untuk gabung ke room {code}` |
| Toast Error | Validasi & Jaringan | `⚠️ Masukkan kode room dulu!`, `⚠️ Kode room minimal 4 karakter!`, `⚠️ Masukkan nama kamu dulu!`, `⚠️ Nama sedang aktif digunakan di room ini!`, `⚠️ Tidak ada koneksi internet. Coba lagi.`, `⚠️ Gagal menghitung rute — coba lagi`, `⚠️ Rute ke titik itu tidak ditemukan` |
| Notification | Channel Name | `Pelacakan Lokasi Aktif` |
| Notification | Judul Online / Offline | `GPS Live aktif` / `Navigasi Offline aktif` |
| Notification | Teks Online (ON) | `Mengirim sinyal lokasi ke room {roomId}` |
| Notification | Teks Online (Jeda) | `Berbagi lokasi di room {roomId} sedang dijeda` |
| Notification | Teks Offline Jaringan | `Offline — mencoba sambung kembali ({roomId})` |
| Notification | Teks Offline Nav | `Melacak lokasi secara lokal di perangkat` |
| Notification | Action Button | `Hentikan` |

---

## 6. Matriks Paritas Fitur (RN v1.0 → Kotlin v1.0)

| Fitur | RN v1.0 | Kotlin v1.0 | Catatan |
|---|---|---|---|
| Buat & regenerate kode room 6 char | ✅ | ✅ | Alfabet eksak tanpa `I/O/0/1` |
| Gabung room uppercase 4–6 char | ✅ | ✅ | Sanitasi real-time |
| Pre-fill nama & emoji tersimpan | ⚠️ Bug Q1 | ✅ | Diperbaiki: langsung ke ViewModel state |
| Validasi duplikat nama per `deviceId` | ✅ | ✅ | Timeout `6s` non-blocking |
| Warna acak tanpa tabrakan di room | ✅ | ✅ | Palet 8 warna identik |
| Mode Navigasi Offline | ✅ | ✅ | 100% lokal, tanpa Firebase |
| Firebase presence + `onDisconnect` | ✅ | ✅ | Schema identik (interoperable dgn RN) |
| Anti-*ghost user* saat timeout | ✅ | ✅ | `remove()` fire-and-forget pasca timeout |
| `ConnectivityManager` → `goOnline()` | ✅ | ✅ | Pengganti `NetInfo` |
| GPS 2s + Compass fallback + Hysteresis | ✅ | ✅ | Parameter identik |
| Demo Mode Jakarta (jika izin ditolak) | ✅ | ✅ | Interval `3s`, radius `±0.01°` |
| Marker smoothing ease-out cubic 1500ms | ✅ | ✅ | Sinkron dengan kamera Nav Mode |
| Follow Member + drag-to-cancel | ⚠️ Bug Q2 | ✅ | Diperbaiki: re-track saat target bergerak |
| Nav Mode (pitch 45°, bearing, zoom 18) | ✅ | ✅ | Marker panah merah dengan shadow hijau |
| Fit All (online + offline `lastKnown`) | ✅ | ✅ | `minDelta = 0.001°`, padding eksak |
| Rute OSRM + auto-recalc + arrival | ✅ | ✅ | `150m` / `35s` / `< 40m` |
| Share room code & link web | ✅ | ✅ | Android `ACTION_SEND` Intent |
| Toggle sharing / label / tema persisten | ✅ | ✅ | DataStore Preferences |
| Antrian Toast FIFO global | ✅ | ✅ | Single root overlay + dynamic topOffset |
| WakeLock layar aktif (saat di layar) | ✅ | ✅ | `view.keepScreenOn = true` saat di `TrackerScreen` |
| Konfirmasi Logout + timeout 5s | ✅ | ✅ | `AlertDialog` Material 3 + stop `ForegroundService` |
| **Background Tracking (`ForegroundService` + sticky notification)** | ❌ | ✅ | Keputusan #5 — jalan saat layar mati / app di-minimize |
| **Tema awal mengikuti sistem Android** | ❌ | ✅ | Keputusan #3 — override manual dipersist di DataStore |
| **Ikon salin kode room** | ❌ (util saja) | ✅ | Keputusan #6 — tersedia di `JoinScreen` & `TopHeader` |
| **Deep link Intent auto-buka Gabung Room** | ❌ | ✅ | Keputusan #7 — `gpslive://` & `https://.../?room=` |
| Road snap / Trail polyline | ❌ | ❌ (v2) | Di luar scope v1.0 |

---

## 7. Keputusan Produk & Teknis Final

Seluruh keputusan terbuka telah dikonfirmasi pengguna pada 20 Desember 2026:

1. **Application ID & Project Firebase:** Gunakan **`com.adynu.GPSLiveTrackerRN`** dan project Firebase yang **sama** dengan aplikasi RN agar kedua klien dapat bergabung di room yang sama.
2. **Fleksibilitas Desain:** Desain **tidak wajib pixel-identical 1:1** dengan RN — memanfaatkan fleksibilitas Jetpack Compose / Material 3 selama seluruh fitur lengkap (termasuk merapikan duplikasi `ConnectionBadge` + `No Signal` menjadi satu indikator bersih dengan `statusBarsPadding()`).
3. **Default Tema Instalasi Pertama:** **Mengikuti tema sistem Android** yang sedang aktif (`UI_MODE_NIGHT_MASK`). Pilihan manual user melalui toggle tema disimpan di DataStore sebagai override persisten.
4. **Perilaku GPS Saat `sharingOn == false`:** **Tetap membekukan posisi lokal di peta** persis seperti RN (hanya update badge akurasi, kecepatan, dan heading; return lebih awal sebelum update `myLat`/`myLng` atau kirim ke Firebase).
5. **Tracking di Background:** **Langsung implementasikan `LocationTrackingService` (`ForegroundService` bertipe `location`)** di v1.0 agar pelacakan tetap berjalan saat layar mati atau aplikasi di-minimize, lengkap dengan **sticky ongoing notification** yang memberi tahu pengguna bahwa aplikasi masih aktif mengirimkan sinyal lokasi.
6. **Tombol Salin Kode Room:** **Tambahkan ikon salin kecil** di samping kode room (`JoinScreen` & `TopHeader`).
7. **Deep Link `gpslive://` / App Link `?room=`:** **Aktifkan** auto-buka tab *Gabung Room* dan pre-fill kode room dari Intent (mendukung *cold start* & *warm start*).
