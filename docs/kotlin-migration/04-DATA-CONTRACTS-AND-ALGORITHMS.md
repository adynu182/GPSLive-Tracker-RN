# 04 — Kontrak Data, API & Algoritma Eksak

Dokumen ini menjadi *single source of truth* untuk seluruh skema Firebase Realtime Database, endpoint OSRM, key DataStore, model state, konstanta waktu/jarak, dan pseudocode algoritma yang harus diimplementasikan **identik** di Kotlin agar 100% interoperable dengan aplikasi React Native / PWA yang sudah ada.

---

## 1. Kontrak Firebase Realtime Database (RTDB)

### 1.1 Struktur Path & Schema JSON

```text
rooms/
  {roomId}/                  # contoh: "AB2C9K" (4–10 char uppercase A-Z0-9)
    members/
      {memberId}/            # 8 char random base36, contoh: "k7f29q1z"
        name:     String     # max 30 char (sudah di-trim)
        emoji:    String     # salah satu emoji dari AppConstants.EMOJIS
        color:    String     # hex "#RRGGBB"
        sharing:  Boolean    # true = aktif membagikan lokasi
        lat:      Double?    # null jika belum mendapat GPS fix
        lng:      Double?    # null jika belum mendapat GPS fix
        ts:       Long       # ServerValue.TIMESTAMP (epoch ms dari server)
        joinedAt: Long       # ServerValue.TIMESTAMP saat pertama join
        deviceId: String     # 16 char base36 persisten per perangkat
```

Path sistem tambahan:
- `.info/connected` → `Boolean` (status koneksi real-time klien ke server RTDB).

### 1.2 Pemetaan DTO Kotlin (`MemberDto.kt`)

> **Penting:** Firebase Android SDK membutuhkan constructor tanpa argumen dan property mutable (atau `@PropertyName` default value) untuk deserialisasi `DataSnapshot.getValue(MemberDto::class.java)`.

```kotlin
@Keep
data class MemberDto(
    var name: String? = null,
    var emoji: String? = null,
    var color: String? = null,
    var sharing: Boolean? = null,
    var lat: Double? = null,
    var lng: Double? = null,
    var ts: Long? = null,
    var joinedAt: Long? = null,
    var deviceId: String? = null,
)
```

### 1.3 Operasi & Timeout Jaringan

| Operasi | Path RTDB | Payload / Aksi | Timeout | Perilaku Saat Gagal/Timeout |
|---|---|---|---|---|
| **Cek nama & warna eksisting** | `rooms/{roomId}/members` | `get()` sekali | **`6000 ms`** | Non-kritis: log warning, tetap lanjut ke tulis presence |
| **Tulis presence awal / reconnect** | `rooms/{roomId}/members/{myId}` | `setValue(mapOf(..., "ts" to ServerValue.TIMESTAMP, "joinedAt" to (myJoinedAt ?: ServerValue.TIMESTAMP)))` + `onDisconnect().removeValue()` | **`10000 ms`** | **Wajib anti-*ghost user*:** panggil `removeValue()` tanpa ditunggu (fire-and-forget), lepas WakeLock, rollback `myId`/`roomId`, return error |
| **Update koordinat GPS** | `rooms/{roomId}/members/{myId}` | `updateChildren(mapOf("lat" to lat, "lng" to lng, "ts" to ServerValue.TIMESTAMP))` | Fire-and-forget | Di-guard ketat: `if (offlineMode || myId == null || roomId == null) return` |
| **Toggle sharing** | `rooms/{roomId}/members/{myId}/sharing` | `setValue(next)` | Fire-and-forget | Guard `if (offlineMode)` |
| **Hapus presence saat logout** | `rooms/{roomId}/members/{myId}` | `removeValue()` | **`5000 ms`** | Abaikan error/timeout (mengandalkan `onDisconnect()`) |
| **Observe members** | `rooms/{roomId}/members` | `ValueEventListener` via `callbackFlow` | Streaming | Lepas listener di `awaitClose { ref.removeEventListener(listener) }` |
| **Observe koneksi** | `.info/connected` | `ValueEventListener` via `callbackFlow` | Streaming | Saat berubah `false -> true`, panggil ulang `writeMyPresence` |

### 1.4 Pola Anti-*Ghost User* (Wajib Dipertahankan!)

Di Firebase RTDB SDK, membatalkan *wait* dengan `withTimeoutOrNull(10_000)` **tidak membatalkan** antrean tulis lokal di SDK jika perangkat sedang offline. Begitu koneksi pulih nanti, `setValue()` yang tadi gagal timeout tetap akan dikirim dan menciptakan anggota hantu (*ghost member*).

**Solusi eksak (port dari `src/session.ts`):**
```kotlin
try {
    withTimeout(10_000L) {
        myRef.setValue(payload).await()
    }
    myRef.onDisconnect().removeValue()
} catch (e: Exception) {
    // Firebase menjamin urutan antrean FIFO per client:
    // jika setValue() di atas akhirnya terkirim saat online kembali,
    // removeValue() ini otomatis menyusul tepat sesudahnya.
    myRef.removeValue() // fire-and-forget, tanpa timeout
    throw e
}
```

### 1.5 Guard Snapshot Pertama (`isFirstSnapshot`)
```kotlin
var isFirstSnapshot = true
// Di dalam callback onDataChange:
val wasFirst = isFirstSnapshot
isFirstSnapshot = false

// Deteksi keluar (uid ada di currentMembers tapi tidak ada di snapshot baru)
// -> jika uid != myId: pushToast("${m.emoji} ${m.name} keluar"), hapus dari members & lastKnownPositions

// Deteksi masuk (uid tidak ada di currentMembers && uid != myId)
// -> hanya jika !wasFirst: pushToast("${m.emoji} ${m.name} bergabung!")
```

### 1.6 Rekomendasi Firebase Security Rules (Catatan Keamanan)
Karena project RN tidak menyertakan file rules di repository dan tidak memakai Firebase Auth, berikut baseline minimum yang direkomendasikan saat meninjau Firebase Console:
```json
{
  "rules": {
    "rooms": {
      "$roomId": {
        "members": {
          "$memberId": {
            ".read": true,
            ".write": true,
            ".validate": "!newData.exists() || (newData.hasChildren(['name', 'emoji', 'color', 'sharing']) && newData.child('name').isString() && newData.child('name').val().length <= 30)"
          }
        }
      }
    }
  }
}
```
> **Catatan:** Untuk produksi berskala besar, pertimbangkan Firebase Anonymous Auth agar `.write` dapat dibatasi ke `auth.uid == $memberId`.

---

## 2. Kontrak API OSRM (Routing)

### 2.1 Request
- **Method:** `GET`
- **Base URL:** `https://router.project-osrm.org/route/v1/driving`
- **Full URL:**
  ```text
  https://router.project-osrm.org/route/v1/driving/{fromLng},{fromLat};{toLng},{toLat}?overview=full&geometries=geojson
  ```
- **PERHATIAN Urutan Koordinat:** OSRM selalu memakai **`longitude,latitude`** (bukan `lat,lng`)!
- **Timeout HTTP (rekomendasi Kotlin):** `connectTimeout = 10_000 ms`, `requestTimeout = 10_000 ms`.

### 2.2 Response DTO (`@Serializable`)

```kotlin
@Serializable
data class OsrmResponse(
    val code: String = "",
    val routes: List<OsrmRoute> = emptyList(),
)

@Serializable
data class OsrmRoute(
    val distance: Double = 0.0, // meter
    val duration: Double = 0.0, // detik
    val geometry: OsrmGeometry? = null,
)

@Serializable
data class OsrmGeometry(
    val type: String = "LineString",
    val coordinates: List<List<Double>> = emptyList(), // [[lng, lat], ...]
)
```

### 2.3 Aturan State & Threshold Routing

| Konstanta | Nilai Eksak | Fungsi |
|---|---|---|
| `RECALC_MIN_DIST_M` | `150.0` meter | Jarak minimum perpindahan untuk memicu hitung ulang rute |
| `RECALC_MIN_MS` | `35_000L` ms | Interval minimum untuk memicu hitung ulang rute |
| `ARRIVED_DIST_M` | `40.0` meter | Ambang sampai tujuan → reset ke `idle` + toast `"🏁 Sampai tujuan!"` |
| Single in-flight guard | `AtomicBoolean` / `Mutex` | Abaikan request baru jika ada request OSRM sedang berjalan |

**Logika `maybeRecalculateRoute()`:**
1. Keluar jika `routeMode != ACTIVE`, `routeDest == null`, atau `myLat/myLng == null`.
2. Jika `routeLastCalc != null`:
   - `moved = haversine(last.lat, last.lng, myLat, myLng)`
   - `elapsed = now - last.time`
   - Keluar jika `moved < 150.0 && elapsed < 35_000L`.
3. Panggil `requestRoute(myLat, myLng, dest.lat, dest.lng)`.
4. Setelah response datang, **cek ulang** `if (state.routeMode != ACTIVE) return` (antisipasi user membatalkan rute saat request masih berjalan).

---

## 3. Penyimpanan Lokal (DataStore Preferences)

Mempertahankan nama key yang identik dengan `AsyncStorage` (`src/storage.ts`):

| Key | Tipe | Default | Dihapus Saat Logout? | Keterangan |
|---|---|---|---|---|
| `lokasi_name` | `String` | `""` (`null`) | **Tidak** | Pre-fill input nama di `JoinScreen` |
| `lokasi_emoji` | `String` | `"🧑"` | **Tidak** | Pre-fill avatar emoji di `JoinScreen` |
| `lokasi_color` | `String` | `null` | **Tidak** | Divalidasi `safeColor()`; saat ini hanya disimpan (lihat quirk Q6) |
| `lokasi_room` | `String` | `""` | **Ya** (`remove`) | Kode room terakhir yang dipakai |
| `lokasi_device_id` | `String` | Dibuat sekali: `genId() + genId()` | **Tidak** | Identitas perangkat permanen (16 char base36) untuk cek duplikat nama |
| `lokasi_theme` | `String?` | `null` → ikut sistem Android (`UI_MODE_NIGHT_MASK`) | **Tidak** | `"light"` atau `"dark"` **hanya setelah user toggle manual** (Keputusan #3); dimuat sebelum render pertama |

---

## 4. Model State Utama (`SessionState`)

Padanan langsung Zustand store (`src/state.ts`):

```kotlin
data class SessionState(
    // User
    val myId: String? = null,
    val myName: String? = null,
    val myEmoji: String = "🧑",
    val myColor: String = AppConstants.COLORS.first(),

    // Room
    val roomId: String? = null,
    val sharingOn: Boolean = true,
    val offlineMode: Boolean = false,
    val myJoinedAt: Long? = null,

    // GPS
    val myLat: Double? = null,
    val myLng: Double? = null,
    val myHeading: Float? = null, // derajat 0..360
    val mySpeed: Float = 0f,      // m/s
    val accuracyStr: String = "–",
    val accuracyLevel: AccuracyLevel = AccuracyLevel.POOR,

    // Map
    val firstFix: Boolean = true,
    val navMode: Boolean = false,
    val appTheme: ThemeMode = ThemeMode.LIGHT,

    // Follow
    val followedUid: String? = null,

    // Route
    val routeMode: RouteMode = RouteMode.IDLE,
    val routeDest: RouteDest? = null,
    val routeInfo: RouteInfo? = null,
    val routeLastCalc: RouteLastCalc? = null,
    val routeCoordinates: List<LatLngPoint> = emptyList(),

    // Members
    val members: Map<String, MemberData> = emptyMap(),
    val memberNumbers: Map<String, Int> = emptyMap(),
    val lastKnownPositions: Map<String, LastKnownPosition> = emptyMap(),

    // UI
    val connected: Boolean = true,
    val membersCollapsed: Boolean = false,
    val showLabels: Boolean = true,
    val isSessionActive: Boolean = false,
    val hasExplicitThemeOverride: Boolean = false,
    val pendingDeepLinkRoom: String? = null, // dari Intent gpslive:// atau https://.../?room= (Keputusan #7)

    // Toast
    val toastQueue: List<ToastItem> = emptyList(),
    val toastTopOffsetDp: Int = 40,
)
```

> Saat `reset()` (logout): kembalikan ke `SessionState(appTheme = current.appTheme, hasExplicitThemeOverride = current.hasExplicitThemeOverride)` agar preferensi tema tidak hilang.

---

## 5. Spesifikasi Algoritma Eksak

### 5.1 Kode Room, ID & Validasi Warna (`src/constants.ts`)

```kotlin
const val ROOM_CODE_ALPHABET = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789" // 32 char, tanpa I/O/0/1
const val ROOM_CODE_LENGTH = 6
private val HEX_COLOR_REGEX = Regex("^#[0-9a-fA-F]{6}$")

fun genRoomCode(): String = buildString(ROOM_CODE_LENGTH) {
    repeat(ROOM_CODE_LENGTH) {
        append(ROOM_CODE_ALPHABET[Random.nextInt(ROOM_CODE_ALPHABET.length)])
    }
}

fun sanitizeRoomCode(raw: String?, maxLen: Int = 10): String =
    raw.orEmpty().uppercase().replace(Regex("[^A-Z0-9]"), "").take(maxLen)
// Catatan: TextField JoinScreen menggunakan maxLen = 6

fun genId(): String {
    val chars = "0123456789abcdefghijklmnopqrstuvwxyz"
    return buildString(8) { repeat(8) { append(chars[Random.nextInt(chars.length)]) } }
}

fun safeColor(c: String?): String =
    if (c != null && HEX_COLOR_REGEX.matches(c)) c else AppConstants.COLORS.first()

fun pickRandomColor(usedColors: Collection<String> = emptyList()): String {
    val usedSet = usedColors.toSet()
    val available = AppConstants.COLORS.filter { it !in usedSet }
    val pool = available.ifEmpty { AppConstants.COLORS }
    return pool[Random.nextInt(pool.size)]
}
```

### 5.2 Haversine Distance & Initial Bearing

```kotlin
private const val EARTH_RADIUS_M = 6_371_000.0

fun haversine(lat1: Double, lng1: Double, lat2: Double, lng2: Double): Double {
    val r = Math.PI / 180.0
    val dLat = (lat2 - lat1) * r
    val dLng = (lng2 - lng1) * r
    val sinLat = sin(dLat / 2.0)
    val sinLng = sin(dLng / 2.0)
    val x = sinLat * sinLat + cos(lat1 * r) * cos(lat2 * r) * sinLng * sinLng
    return EARTH_RADIUS_M * 2.0 * atan2(sqrt(x), sqrt(1.0 - x))
}

fun computeBearing(lat1: Double, lng1: Double, lat2: Double, lng2: Double): Float {
    val r = Math.PI / 180.0
    val y = sin((lng2 - lng1) * r) * cos(lat2 * r)
    val x = cos(lat1 * r) * sin(lat2 * r) - sin(lat1 * r) * cos(lat2 * r) * cos((lng2 - lng1) * r)
    return (((atan2(y, x) * 180.0) / Math.PI) + 360.0).rem(360.0).toFloat()
}
```

### 5.3 Algoritma Heading Dual-Source + Hysteresis (`src/gps.ts`)

| Konstanta | Nilai Eksak | Keterangan |
|---|---|---|
| `GPS_TIME_INTERVAL_MS` | `2000L` ms | Interval request `FusedLocationProviderClient` |
| `GPS_MIN_DISTANCE_M` | `0f` | Tidak filter jarak pada provider |
| `MOVING_SPEED_ENTER` | `0.5f` m/s | Ambang masuk mode bergerak (percaya GPS course) |
| `MOVING_SPEED_EXIT` | `0.2f` m/s | Ambang turun ke mode diam (kembali ke kompas) |
| `MIN_DISTANCE_FOR_BEARING` | `3.0` m | Abaikan jitter GPS saat menghitung bearing manual |
| `HEADING_SMOOTHING` | `0.5f` | Faktor exponential smoothing melingkar (0..1) |

```kotlin
class HeadingTracker {
    private var isMoving = false
    private var lastFix: LatLngPoint? = null
    private var smoothedHeading: Float? = null

    fun resolveTravelHeading(lat: Double, lng: Double, osBearing: Float?): Float? {
        var heading: Float? = osBearing?.takeIf { it >= 0f }
        val prev = lastFix
        if (heading == null && prev != null) {
            if (haversine(prev.lat, prev.lng, lat, lng) >= 3.0) {
                heading = computeBearing(prev.lat, prev.lng, lat, lng)
            }
        }
        lastFix = LatLngPoint(lat, lng)
        return heading
    }

    fun updateMovingState(speedMps: Float): Boolean {
        if (!isMoving && speedMps > 0.5f) {
            isMoving = true
            smoothedHeading = null // jangan blend dengan sudut kompas lama
        } else if (isMoving && speedMps < 0.2f) {
            isMoving = false
        }
        return isMoving
    }

    fun smoothCircular(nextDeg: Float): Float {
        val current = smoothedHeading ?: return nextDeg.also { smoothedHeading = nextDeg }
        val diff = (((nextDeg - current + 180f) % 360f) + 360f) % 360f - 180f
        val smoothed = (current + diff * 0.5f + 360f) % 360f
        smoothedHeading = smoothed
        return smoothed
    }

    fun isCurrentlyMoving(): Boolean = isMoving

    fun reset() {
        isMoving = false
        lastFix = null
        smoothedHeading = null
    }
}
```
- **Saat kompas mengirim sudut baru:** jika `isCurrentlyMoving() == true`, **abaikan**. Jika diam, perbarui `myHeading = compassDeg` (di Android gunakan `SensorManager.TYPE_ROTATION_VECTOR` → `getRotationMatrixFromVector` → `getOrientation` → azimuth dalam derajat `0..360°`).

### 5.4 Demo Mode (Simulated GPS Saat Izin Ditolak)
- Titik awal: `lat = -6.2 + (Random.nextDouble() - 0.5) * 0.02`, `lng = 106.8 + (Random.nextDouble() - 0.5) * 0.02`.
- Interval: `3000 ms` (tick pertama langsung dijalankan tanpa jeda).
- Langkah per tick: `lat += (Random.nextDouble() - 0.5) * 0.0004`, `lng += (Random.nextDouble() - 0.5) * 0.0004`.
- `accuracy = 15f`, `speed = 0.8f` m/s.
- `heading`: jika ada posisi sebelumnya, `((atan2(dLng, dLat) * 180 / PI) + 360) % 360`.

### 5.5 Smoothing Posisi Marker (`useSmoothedPosition.ts`)
- Durasi: **`MARKER_ANIMATION_DURATION_MS = 1500L` ms** (dibagi bersama durasi `easeTo` kamera saat Nav Mode).
- Kurva: **ease-out cubic** → `eased = 1f - (1f - t).pow(3)`.
- Fix pertama langsung ditempatkan tanpa animasi.
- Jika update baru masuk saat animasi berjalan, titik awal (`from`) diambil dari **posisi layar terinterpolasi saat itu** (`displayed`), bukan target lama.
- Implementasi Kotlin: gunakan `withFrameNanos` dalam `LaunchedEffect(targetLat, targetLng)` (tanpa mengalokasikan object per-frame yang tidak perlu).

### 5.6 Penomoran Anggota (`recomputeMemberNumbers`)
```kotlin
fun computeMemberNumbers(members: Map<String, MemberData>): Map<String, Int> =
    members.entries
        .sortedWith(compareBy<Map.Entry<String, MemberData>> { it.value.joinedAt ?: 0L }.thenBy { it.key })
        .mapIndexed { index, entry -> entry.key to (index + 1) }
        .toMap()
```

### 5.7 Bounding Box *Fit All* (`MapView.tsx`)
1. Kumpulkan semua titik dari `lastKnownPositions.values` + `(myLat, myLng)` jika tidak null.
2. Jika kosong → jangan gerakkan kamera.
3. Cari `minLat`, `maxLat`, `minLng`, `maxLng`.
4. Minimum delta `0.001°` (~100 m):
   ```kotlin
   val minDelta = 0.001
   if (maxLat - minLat < minDelta) {
       val mid = (minLat + maxLat) / 2.0
       minLat = mid - minDelta / 2.0
       maxLat = mid + minDelta / 2.0
   }
   if (maxLng - minLng < minDelta) {
       val mid = (minLng + maxLng) / 2.0
       minLng = mid - minDelta / 2.0
       maxLng = mid + minDelta / 2.0
   }
   ```
5. `CameraUpdateFactory.newLatLngBounds(bounds, leftPx, topPx, rightPx, bottomPx)` dengan konversi dp → px dari `{ top = 80.dp, bottom = 160.dp, left = 50.dp, right = 50.dp }`, durasi **`800 ms`**.

### 5.8 Format Jarak, Durasi & Share Sheet
```kotlin
fun fmtDist(meters: Double): String =
    if (meters < 1000.0) "${meters.roundToInt()} m"
    else String.format(Locale.US, "%.1f km", meters / 1000.0)

fun fmtDuration(seconds: Double): String =
    if (seconds < 3600.0) "${(seconds / 60.0).roundToInt()} menit"
    else {
        val hours = floor(seconds / 3600.0).toInt()
        val mins = ((seconds % 3600.0) / 60.0).roundToInt()
        "$hours jam $mins menit"
    }

fun buildShareText(code: String): String =
    "Gabung sesi GPS Live bareng aku!\nKode room: $code\nLink: https://gps-live-tracker.vercel.app/?room=$code"
// Intent.EXTRA_SUBJECT = "GPS Live — Kode Room"

/** Parse parameter ?room= dari Intent deep link (Keputusan #7). */
fun parseRoomDeepLink(uri: Uri?): String? {
    if (uri == null) return null
    val raw = uri.getQueryParameter("room") ?: return null
    val sanitized = sanitizeRoomCode(raw, maxLen = 6)
    return sanitized.takeIf { it.isNotEmpty() }
}
```

### 5.9 Aturan Penentuan Tema Saat Start (Keputusan #3)
```kotlin
fun resolveInitialTheme(savedTheme: String?, isSystemDark: Boolean): ThemeMode =
    when (savedTheme) {
        "dark" -> ThemeMode.DARK
        "light" -> ThemeMode.LIGHT
        else -> if (isSystemDark) ThemeMode.DARK else ThemeMode.LIGHT
    }
```
- Jika `savedTheme == null` (instalasi pertama), **dan** user mengubah dark/light mode di Pengaturan Android lalu membuka ulang app, tema otomatis ikut menyesuaikan sampai user menekan tombol toggle tema manual di `Toolbar`.

### 5.10 Aturan `handleGPSPosition` Saat `sharingOn == false` (Keputusan #4)
```kotlin
// 1. Selalu update heading, mySpeed, accuracyStr, dan accuracyLevel
// 2. Return lebih awal jika !state.sharingOn (bekukan myLat/myLng lokal & jangan tulis ke Firebase)
if (!state.sharingOn) return
// 3. Update myLat, myLng, members[myId] lokal
// 4. Jika online (!offlineMode && myId != null && roomId != null): writeLocation(lat, lng)
// 5. Panggil routeController.maybeRecalculateRoute()
```
