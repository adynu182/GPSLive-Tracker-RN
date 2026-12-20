# 03 — Design System & Panduan UI (Fleksibel Material 3)

Dokumen ini menjadi **referensi visual** seluruh token warna, tipografi, dimensi, ikon, gaya peta, aset gambar, serta anatomi ke-2 layar, 11 komponen UI, dan **sticky notification `ForegroundService`** dari `GPSLive-Tracker-RN`.

> **Catatan Keputusan #2:** Desain di Kotlin/Jetpack Compose **tidak wajib pixel-perfect 1:1** dengan RN — tim bebas menyesuaikan komponen, elevasi, dan spacing agar terasa lebih natural dengan Material 3 Android, selama **identitas warna, kemudahan penggunaan, dan seluruh fitur lengkap** tetap hadir (termasuk merapikan duplikasi `ConnectionBadge` + `No Signal`, menambah ikon salin kode room, serta memastikan emoji marker tidak terpotong).

---

## 1. Palet Warna (Color Tokens)

### 1.1 Theme Light & Dark (`src/theme.ts`)

| Token | Light Mode (Hex / ARGB) | Dark Mode (Hex / ARGB) | Penggunaan Utama |
|---|---|---|---|
| `background` | `#e5e6e8` (`0xFFE5E6E8`) | `#111a1a` (`0xFF111A1A`) | Latar `JoinScreen`, `TrackerScreen`, tab container, input |
| `card` | `#ffffff` (`0xFFFFFFFF`) | `#1e2c2c` (`0xFF1E2C2C`) | Card `JoinScreen`, chip header, label marker, Toast card |
| `text` | `#1a2524` (`0xFF1A2524`) | `#e5e6e8` (`0xFFE5E6E8`) | Teks utama, ikon aksi |
| `muted` | `#6b7a7c` (`0xFF6B7A7C`) | `#8fa6a4` (`0xFF8FA6A4`) | Subtitle, placeholder, label sekunder, member offline |
| `primary` | `#247066` (`0xFF247066`) | `#2b9a9d` (`0xFF2B9A9D`) | Logo, tab aktif, tombol utama, kode room, picking hint, border toast info |
| `border` | `#d1d5db` (`0xFFD1D5DB`) | `#2e4040` (`0xFF2E4040`) | Garis batas kartu, input, divider, chip, tombol |
| `toolbarBg` | `rgba(255,255,255,0.92)` (`0xEBFFFFFF`) | `rgba(18,28,28,0.94)` (`0xF0121C1C`) | `TopHeader`, `MembersList`, `MapControls`, `BottomBar`, `Toolbar`, `bottomSheet` |
| `overlay` | `rgba(0,0,0,0.45)` (`0x73000000`) | `rgba(0,0,0,0.70)` (`0xB3000000`) | Token overlay (modal/scrim jika dipakai) |
| `toastBg` | `#1a2524` (`0xFF1A2524`) | `#e5e6e8` (`0xFFE5E6E8`) | Token tema (catatan: komponen `Toast.tsx` saat ini memakai `card`) |
| `toastText` | `#e5e6e8` (`0xFFE5E6E8`) | `#1a2524` (`0xFF1A2524`) | Token tema (catatan: komponen `Toast.tsx` saat ini memakai `text`) |
| `badgeOffline` | `#ef4444` (`0xFFEF4444`) | `#f87171` (`0xFFF87171`) | `ConnectionBadge`, pip `No Signal`, border kiri toast error |

### 1.2 Alpha Tint yang Digunakan di Komponen

| Konteks | Rumus RN | Nilai Alpha Kotlin (`Color.copy(alpha = ...)`) |
|---|---|---|
| Emoji terpilih (`JoinScreen`) | `C.primary + '30'` | `0x30 / 255f` (`~0.188f`) |
| Chip info rute (`BottomBar`) | `C.primary + '20'` | `0x20 / 255f` (`~0.125f`) |
| Tombol Nav Mode aktif (`MapControls`) | `C.primary + '20'` | `0x20 / 255f` (`~0.125f`) |
| Tombol Sharing / Route / Label-off aktif (`Toolbar`) | `C.primary + '20'` | `0x20 / 255f` (`~0.125f`) |
| Tombol Anggota saat panel terbuka (`TopHeader`) | `C.primary + '22'` | `0x22 / 255f` (`~0.133f`) |
| Pill Anggota sedang diikuti (`MembersList`) | `m.color + '33'` | `0x33 / 255f` (`~0.200f`) |
| Pill Anggota normal (`MembersList`) | `m.color + '14'` | `0x14 / 255f` (`~0.078f`) |
| Pill `FollowIndicator` | `C.primary + 'EE'` | `0xEE / 255f` (`~0.933f`) |
| Tombol `✕` di `FollowIndicator` | `rgba(255,255,255,0.25)` | `0.25f` |

### 1.3 Palet Warna Anggota (`src/constants.ts`)

| Index | Hex | ARGB |
|---|---|---|
| 0 (Default / Fallback) | `#247066` | `0xFF247066` |
| 1 | `#187a7d` | `0xFF187A7D` |
| 2 | `#2b9a9d` | `0xFF2B9A9D` |
| 3 | `#1f7b7f` | `0xFF1F7B7F` |
| 4 | `#0f4c4a` | `0xFF0F4C4A` |
| 5 | `#3da49d` | `0xFF3DA49D` |
| 6 | `#5bb5b0` | `0xFF5BB5B0` |
| 7 | `#7fc6c1` | `0xFF7FC6C1` |

### 1.4 Warna Semantik & Peta

| Peran | Hex | Penggunaan |
|---|---|---|
| Online / Good GPS / Toast Success | `#22c55e` | Pip `onlineCount`, dot status `MembersList`, badge akurasi `< 20 m`, border kiri toast success |
| Medium GPS | `#f59e0b` | Badge akurasi `20–59 m` |
| Poor GPS / Destination Pin | `#ef4444` | Badge akurasi `>= 60 m`, background pin tujuan rute |
| Offline Member / Inactive | `#9ca3af` | Bubble & badge `MemberMarker` offline, dot status `MembersList` offline |
| Route Polyline (OSRM) | `#4a90d9` | Garis rute (`line-width = 6`, `line-opacity = 0.85`, `cap/join = round`) |
| Nav Mode Arrow | `#b00a0a` | Ikon panah navigasi diri sendiri (`size = 40dp`) |
| Nav Mode Arrow Shadow | `#68d04b` | Warna bayangan panah navigasi |
| Adaptive Icon Background | `#ffffff` | Background adaptive icon launcher |

---

## 2. Gaya Peta (MapLibre Styles)

| Tema | URL OpenFreeMap | Catatan |
|---|---|---|
| `light` | `https://tiles.openfreemap.org/styles/liberty` | Ikut sistem saat first launch, lalu tersimpan jika diubah manual (Keputusan #3) |
| `dark` | `https://tiles.openfreemap.org/styles/fiord` | Berganti dinamis saat toggle tema / sistem (bila belum ada override) |

- **Kompas bawaan MapLibre:** nonaktif (`false`).
- **Scale bar bawaan MapLibre:** nonaktif (`false`).
- **Kamera awal:** `lng = 106.827`, `lat = -6.175` (Jakarta), `zoom = 14.0`, `maxZoom = 20.0`.

---

## 3. Tipografi

Project RN menggunakan **system default font** (di Android: **Roboto**). Pemetaan `fontWeight`:

| Weight RN | Compose `FontWeight` |
|---|---|
| `'600'` | `FontWeight.SemiBold` |
| `'700'` | `FontWeight.Bold` |
| `'800'` | `FontWeight.ExtraBold` |
| `'900'` | `FontWeight.Black` |

| Elemen | Ukuran | Weight | Letter Spacing | Transform / Lainnya |
|---|---|---|---|---|
| Logo Emoji (`JoinScreen`) | `28.sp` | Normal | — | — |
| App Name (`GPS Live`) | `26.sp` | `ExtraBold` | `0.3.sp` | — |
| Subtitle | `14.sp` | Normal | — | — |
| Tab Text | `13.sp` | `Bold` | — | — |
| Section Label | `12.sp` | `SemiBold` | `0.5.sp` | `UPPERCASE` |
| Room Code Besar | `28.sp` | `Black` | `6.sp` | — |
| Regenerate Hint | `11.sp` | Normal | — | — |
| TextInput (`JoinScreen`) | `16.sp` | `SemiBold` | — | — |
| Emoji Picker Item | `22.sp` | Normal | — | — |
| Primary Button (`Bagikan Lokasi`) | `17.sp` | `ExtraBold` | — | `#FFFFFF` |
| Offline Button | `14.sp` | `Bold` | — | — |
| Divider / Footer | `12.sp` | Normal | — | — |
| Room Chip Code (`TopHeader`) | `14.sp` | `Black` | `2.sp` | — |
| Room Chip Text (`Offline Nav`) | `13.sp` | `Bold` | — | — |
| Offline Pip (`No Signal`) | `11.sp` | `Bold` | — | `#FFFFFF` |
| Member Toggle Total | `14.sp` | `ExtraBold` | — | — |
| Online Pip | `11.sp` | `Bold` | — | `#FFFFFF` |
| ConnectionBadge | `13.sp` | `Bold` | — | `#FFFFFF` |
| MembersList Title / Pill Name | `13.sp` | `Bold` | — | `maxLines = 1` |
| MembersList Avatar Num | `11.sp` | `ExtraBold` | — | `#FFFFFF` |
| MembersList Count / Chevron | `11.sp` | `Bold` | — | — |
| Marker Emoji / Badge / Label | `20.sp` / `9.sp` / `11.sp` | Normal / `ExtraBold` / `Bold` | — | `maxLines = 1` |
| FollowIndicator | `14.sp` | `Bold` | — | `#FFFFFF` |
| Picking Hint | `14.sp` | `Bold` | — | `#FFFFFF` |
| MapControls `＋` / `－` | `18.sp` | `ExtraBold` | — | `lineHeight = 22.sp` |
| BottomBar Chip Label / Value | `13.sp` | `SemiBold` / `ExtraBold` | — | — |
| Toolbar GPS Text | `12.sp` | `Bold` | — | — |
| Toast Title / Subtitle | `13.sp` / `12.sp` | `Bold` / Normal | — | — |

---

## 4. Pemetaan Ikon (`MaterialCommunityIcons` → Android Vector Drawable)

> **Tips Paritas 1:1:** Seluruh ikon di RN berasal dari **Material Design Icons (MDI / `MaterialCommunityIcons`)**. Untuk kemiripan bentuk 100%, unduh XML Vector Drawable resmi dari Pictogrammers (`pictogrammers.com/library/mdi`) dan simpan ke `res/drawable/ic_mdi_*.xml`, daripada mengandalkan `Icons.Outlined.*` bawaan Material yang bentuknya bisa sedikit berbeda.

| Nama `MaterialCommunityIcons` | Lokasi | Ukuran | Warna | Nama Drawable Kotlin |
|---|---|---|---|---|
| `share-variant-outline` | `TopHeader` | `18.dp` | `C.primary` | `ic_mdi_share_variant_outline` |
| `content-copy` *(baru — Keputusan #6)* | `TopHeader` & `JoinScreen` | `16–18.dp` | `C.primary` | `ic_mdi_content_copy` |
| `compass-outline` | `MapControls` | `22.dp` | `C.text` | `ic_mdi_compass_outline` |
| `navigation-variant` | `MapControls` (Nav ON) | `22.dp` | `C.text` | `ic_mdi_navigation_variant` |
| `navigation-variant-outline` | `MapControls` (Nav OFF) | `22.dp` | `C.text` | `ic_mdi_navigation_variant_outline` |
| `navigation` | `MemberMarker` (Nav Self) | `40.dp` | `#b00a0a` | `ic_mdi_navigation` |
| `car` | `BottomBar` (route chip) & `Toolbar` (idle) | `14.dp` / `24.dp` | `C.text` | `ic_mdi_car` |
| `map-marker` | `Toolbar` (route picking) | `24.dp` | `C.text` | `ic_mdi_map_marker` |
| `close` | `Toolbar` (route active) | `24.dp` | `C.text` | `ic_mdi_close` |
| `access-point` | `Toolbar` (sharing ON) | `24.dp` | `C.text` | `ic_mdi_access_point` |
| `access-point-network-off` | `Toolbar` (sharing OFF) | `24.dp` | `C.text` | `ic_mdi_access_point_network_off` |
| `eye-outline` | `Toolbar` (Fit All) | `24.dp` | `C.text` | `ic_mdi_eye_outline` |
| `label-outline` | `Toolbar` (labels ON) | `24.dp` | `C.text` | `ic_mdi_label_outline` |
| `label-off-outline` | `Toolbar` (labels OFF) | `24.dp` | `C.text` | `ic_mdi_label_off_outline` |
| `weather-sunny` | `Toolbar` (light mode) | `24.dp` | `C.text` | `ic_mdi_weather_sunny` |
| `weather-night` | `Toolbar` (dark mode) | `24.dp` | `C.text` | `ic_mdi_weather_night` |
| `logout` | `Toolbar` | `24.dp` | `C.text` | `ic_mdi_logout` |

### Daftar Emoji UI yang Dipertahankan
- Logo JoinScreen: `📍`
- Tab Buat / Gabung: `✨`, `🔗`
- Hint regenerate: `🔄`
- Avatar pilihan (`EMOJIS`): `🧑`, `👩`, `🧔`, `👦`, `👧`, `🧑‍💻`, `🧑‍🎤`, `🧑‍🚀`, `🦊`, `🐱`
- Header / Status / Pin: `🛩️`, `📡`, `👥`, `🎯`, `📍`, `🏁`, `⚠️`
- Simbol teks: `＋`, `－`, `✕`, `▲`, `▼`

---

## 5. Inventaris Aset Gambar (`assets/` → `res/`)

| File Sumber | Dimensi | Ukuran | Tujuan di Project Android Kotlin |
|---|---|---|---|
| `assets/icon.png` | `1024 × 1024 px` | 726 KB | Legacy launcher icon (`res/mipmap-*/ic_launcher.png` & `ic_launcher_round.png`) |
| `assets/adaptive-icon.png` | `1024 × 1024 px` | 1.26 MB | Adaptive icon foreground (`res/mipmap-anydpi-v26/ic_launcher.xml`, background `#ffffff`) |
| `assets/splash-icon.png` | `1024 × 1024 px` | 907 KB | Android 12+ Splash Screen icon (`windowSplashScreenAnimatedIcon`) |
| `assets/splash.png` | `1284 × 2778 px` | 517 KB | Referensi splash penuh lama (tidak wajib untuk Android 12+ Splash API) |
| `assets/favicon.png` | `48 × 48 px` | 5 KB | Hanya untuk web (tidak dipakai Android native) |

> **Catatan Visual:** `icon.png`, `adaptive-icon.png`, dan `splash-icon.png` menampilkan ilustrasi peta bulat dengan pin lokasi merah, ikon grup oranye-merah, kompas hitam-biru-merah, dan panah navigasi merah di atas latar putih.

---

## 6. Spesifikasi Layout Layar & Komponen

### 6.1 Layar 1: `JoinScreen` (`app/index.tsx`)

```text
+------------------------------------------+  <- background: C.background (full screen)
|  (scroll padding: 20dp, bottom: 40dp)    |
|               (marginTop: 20dp)          |
|                 [ 📍 ]                   |  <- logoCircle: 64dp, radius 32dp, bg C.primary, elevation 6dp
|                GPS Live                  |  <- 26sp ExtraBold, marginTop 12dp
|          Berbagi lokasi real-time        |  <- 14sp C.muted, marginTop 4dp
|               (marginBottom: 28dp)       |
|  +------------------------------------+  |  <- Card: radius 20dp, pad 20dp, border 1dp C.border, elevation 4dp
|  | [ ✨ Buat Room ] [ 🔗 Gabung Room ] |  |  <- tabs: bg C.background, radius 12dp, pad 4dp, mb 20dp
|  |                                    |  |     tab: padV 10dp, radius 10dp, active bg C.primary
|  | KODE ROOM KAMU                     |  |  <- label: 12sp SemiBold uppercase, mb 6dp
|  | + - - - - - - - - - - - - - - - +  |  |  <- roomCodeBox: dashed border 2dp C.primary, radius 12dp, pad 16dp
|  | |       A B 2 C 9 K  [copy]     |  |  |  <- 28sp Black, letterSpacing 6sp + ikon salin kecil (Keputusan #6)
|  | |   🔄 ketuk untuk generate baru |  |  |  <- 11sp C.muted, mt 4dp
|  | + - - - - - - - - - - - - - - - +  |  |
|  | (Tab Gabung: TextInput radius 12dp)|  |  <- border 1dp C.border, padH 14dp, padV 12dp, 16sp SemiBold
|  |                                    |  |
|  | NAMA KAMU                          |  |  <- section mb 16dp
|  | [ Masukkan nama...               ] |  |  <- border 1dp C.border, radius 12dp, padH 14dp, padV 12dp
|  |                                    |  |
|  | PILIH AVATAR                       |  |
|  | [🧑] [👩] [🧔] [👦] [👧] ...  --> |  |  <- Horizontal LazyRow; item 46×46dp, radius 12dp, mr 8dp, border 2dp
|  |                                    |  |     selected: bg primary(0.188f), border C.primary
|  | [        Bagikan Lokasi          ] |  |  <- primaryBtn: radius 14dp, padV 16dp, mb 12dp, elevation 4dp
|  |                                    |  |
|  | -------------- atau -------------- |  |  <- dividerRow: marginV 12dp, line 1dp C.border, text padH 10dp
|  | [     Mode Navigasi Offline      ] |  |  <- offlineBtn: radius 14dp, padV 13dp, border 1dp C.border
|  +------------------------------------+  |
|  Lokasi hanya dibagikan selama sesi aktif|  <- 12sp C.muted, center, mt 4dp
+------------------------------------------+
```

**Detail Khusus Compose:**
- Gunakan `Modifier.imePadding()` + `verticalScroll(rememberScrollState())` sebagai pengganti `KeyboardAvoidingView`.
- Tambahkan `statusBarsPadding()` & `navigationBarsPadding()` secukupnya agar konten tidak tertutup bar sistem.
- Kotak kode room memakai border **dashed** (`PathEffect.dashPathEffect(floatArrayOf(12f, 8f), 0f)` via `drawBehind`).
- Saat `loading == true`: tampil `CircularProgressIndicator` putih (`size ~22dp`, `strokeWidth ~2.5dp`) menggantikan teks `"Bagikan Lokasi"`, dan tombol `enabled = false` dengan `alpha = 0.6f`.

### 6.2 Layar 2: `TrackerScreen` (`app/tracker.tsx`)

Urutan **Z-Index** (dari paling bawah ke paling atas):

```text
Z=0  : AppMapView (full-screen MapLibre + RouteLayer GeoJSON)
Z=1  : MemberMarkerOverlay (projected Compose markers + destination pin)
Z=10 : BottomSheet (posisi bottom: 0, left: 0, right: 0)
       - bg: C.toolbarBg, top radius: 20dp, elevation: 10dp, paddingBottom: max(insets.bottom, 12dp)
       - [BottomBar] (minHeight 52dp, padV 8dp, padH 12dp, borderTop 1dp C.border)
       - [Toolbar]   (padH 14dp, padV 10dp, borderTop 1dp C.border, gap 10dp)
Z=15 : MapControls (posisi left: 14dp, bottom: 120dp + insets.bottom)
Z=19 : MembersList panel overlay (saat panelOpen == true)
       - posisi top: max(insets.top, 16dp) + 56dp, left: 12dp, right: 12dp
       - radius 16dp, border 1dp C.border, elevation 10dp
Z=20 : TopHeader (posisi top: 0, left: 0, right: 0)
       - bg: C.toolbarBg, minHeight: 56dp + paddingTop max(insets.top, 16dp), padH 14dp, padB 10dp
       - borderBottom hairline C.border, elevation 8dp
Z=20 : PickingHint (saat routeMode == 'picking')
       - posisi bottom: 160dp + insets.bottom, horizontal center
       - bg: C.primary, radius 20dp, padH 20dp, padV 10dp, elevation 5dp
Z=20 : FollowIndicator (saat followedUid != null)
       - posisi top: max(insets.top, 16dp) + 150dp, horizontal center
       - bg: C.primary(0.933f), radius 20dp, padV 8dp, padH 16dp, gap 10dp, elevation 6dp
Z=100: ConnectionBadge (saat !connected)
       - posisi top: 0, left: 0, right: 0, bg: C.badgeOffline, statusBarsPadding(), padV 6dp, padH 14dp
       - (Keputusan #2: direkomendasikan cukup 1 banner ini saja tanpa pip "No Signal" duplikat di TopHeader)
Z=Top: Global ToastHost (root MainActivity)
       - topOffset = max(insets.top, 16dp) + 56dp + 8dp
```

### 6.3 Detail Dimensi Referensi Komponen & Sticky Notification

| Komponen | Dimensi & Styling Referensi |
|---|---|
| **`TopHeader`** | `roomChip`: radius `20dp`, border `1dp`, padH `12dp`, padV `6dp`, gap `6dp`, termasuk **ikon salin kecil** (`content-copy`, `16–18dp`, area sentuh min `32dp`) di samping kode room (Keputusan #6). `shareBtn`: `32×32dp`, circle (`16dp`), border `1dp`. `memberBtn`: radius `20dp`, border `1dp`, padH `12dp`, padV `6dp`, gap `6dp`. `onlinePip`: radius `8dp`, padH `5dp`, padV `1dp`. *(Pip `No Signal` opsional dihapus agar tidak dobel dengan `ConnectionBadge`.)* |
| **`Sticky Notification` (`LocationTrackingService`)** | Channel `IMPORTANCE_LOW`, `setOngoing(true)`, `setOnlyAlertOnce(true)`, small icon monokrom vector (`ic_stat_location` — wajib transparan putih di Android!), accent color `#247066`, judul `"GPS Live aktif"` / `"Navigasi Offline aktif"`, teks status dinamis (room / jeda / offline / lokal), tap membuka `TrackerScreen`, 1 action button `"Hentikan"`. |
| **`MembersList`** | Outer: radius `16dp`, border `1dp`, padBottom `6dp`. Header row: padH `14dp`, padV `8dp`. `countBadge`: radius `10dp`, padH `7dp`, padV `1dp`. Scroll row: padH `12dp`, padV `4dp`, gap `8dp`. `pillCard`: radius `20dp`, border `1.5dp`, padH `10dp`, padV `6dp`, gap `7dp`. `avatar`: `24×24dp` circle. `statusDot`: `8×8dp` circle, border `1.5dp` `#fff`, posisi `bottom: -1dp, right: -1dp`. |
| **`MemberMarker`** | Normal: `bubble` `30×30dp` circle, border `3dp`, elevation `5dp`, emoji `20sp` (offline `alpha = 0.55f`). `badge`: `18×18dp` circle, border `1.5dp` `#fff`, posisi `top: -4dp, right: -4dp`, teks `9sp ExtraBold`. `label`: `marginTop: 3dp`, padH `8dp`, padV `3dp`, radius `8dp`, elevation `2dp`, bg `C.card`. **Catatan Android:** pastikan `includeFontPadding = false` dan uji visual apakah emoji `20sp` terpotong di dalam `30dp` dengan border `3dp`; jika perlu perbesar inner box atau pakai `clip = false`. Nav Mode Self: `44×44dp`, ikon `navigation` `40dp` warna `#b00a0a`, shadow `#68d04b`. |
| **`RouteLayer` Dest Pin** | Lingkaran `32×32dp`, bg `#ef4444`, border `2dp` `#ffffff`, elevation `4dp`, emoji `📍` `16sp`. |
| **`MapControls`** | Card vertikal: radius `14dp`, border `1dp`, elevation `5dp`, bg `C.toolbarBg`. Tiap tombol: `60×50dp` dengan ripple effect. Divider horizontal: lebar `70%`, tinggi `1dp`, warna `C.border`. |
| **`BottomBar`** | Tinggi min `52dp`, padV `8dp`, padH `12dp`, borderTop `1dp`. Chip: radius `20dp`, border `1dp`, padH `12dp`, padV `7dp`, gap `6dp`. Dot warna anggota: `8×8dp` circle. Gap antar chip: `8dp`. |
| **`Toolbar`** | padH `14dp`, padV `10dp`, borderTop `1dp`, gap `10dp`. `gpsBadge`: radius `20dp`, border `1.5dp` warna akurasi, padH `10dp`, padV `5dp`, gap `5dp`, dot `8×8dp`. Tombol aksi: `40×40dp`, radius `12dp`, gap `6dp` (tombol logout `marginStart: 4dp`). State aktif: bg `C.primary.copy(alpha = 0.125f)`. |
| **`FollowIndicator`** | Radius `20dp`, padV `8dp`, padH `16dp`, gap `10dp`, elevation `6dp`. Tombol `✕`: lingkaran `24×24dp`, bg putih `25%`, teks `12sp ExtraBold`. |
| **`ToastHost`** | Card radius `14dp`, bg `C.card`, border `1dp` `C.border`, **border kiri aksen tebal `5dp`** (`C.primary` / `#22c55e` / `C.badgeOffline`), minHeight `48dp`, padV `8dp`, padH `14dp`, elevation `6dp`, durasi tampil default ~`4000 ms` (paritas `react-native-toast-message`), animasi slide-down + fade. |
