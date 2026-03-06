# WhatsApp Risk Alert

## Tujuan
Fitur ini mendeteksi indikasi keluhan pelanggan di WhatsApp, mengelompokkan temanya, menghitung tingkat risiko, lalu mengirim ringkasan ke tim terkait agar bisa merespons lebih cepat.

## Alur Singkat
1. **Deteksi pesan masuk**
   Pesan WhatsApp yang masuk diproses dan dinormalisasi (lowercase, buang simbol, rapikan spasi). Pesan internal (`fromMe`), pesan command (diawali `/`), dan pesan dari staff/admin diabaikan.
2. **Pencocokan aturan**
   Sistem mencocokkan kata kunci/regex per kategori, termasuk sinyal urgensi dan pertanyaan berulang.
3. **Immediate complain alert (opsional)**
   Jika kategori COMPLAIN terdeteksi dengan sinyal kuat, sistem mengirim alert langsung (tanpa menunggu agregasi).
4. **Pencatatan gap**
   Jika match, sistem menyimpan gap ke database.
5. **Agregasi berkala**
   Sistem mengumpulkan gap dalam jendela waktu tertentu (default 2 jam), memfilter kategori yang dikecualikan dari agregasi, menghitung severity, lalu mengirim alert WhatsApp.

## Format Alert (Bahasa Indonesia)
Contoh ringkasan yang dikirim:

```
*RINGKASAN RISIKO WHATSAPP*
Tingkat risiko: TAKE_ACTION
Periode: 2026-02-25 09:34:39 s.d 2026-02-25 11:34:39
Jumlah pesan indikasi keluhan: 2

Alasan tingkat risiko:
Gaps observed in 2h window
- High gap volume in last 2h: 2

Ringkasan:
Terdeteksi 2 indikasi keluhan dari 1 tema.

Contoh chat terkait:
1. Belum ada update ya? Masih menunggu kabar | 2026-02-25 10:12:05
```

## Komponen Utama
- **ExpectationGapDetector**: normalisasi pesan, matching keyword/regex, deteksi urgensi & pertanyaan berulang.
- **GapRecorder**: simpan gap dan snapshot window ke DB.
- **GapAggregator**: hitung ringkasan dan severity, lalu kirim alert.
- **SummaryFormatter**: format pesan ringkasan alert ke WhatsApp.
- **WhatsappAlertService**: kirim alert via messaging gateway.

## Konfigurasi
Konfigurasi utama ada di key `whatsapp_risk_detection`.
Sumber konfigurasi:
- `Yii::$app->params['whatsapp_risk_detection']`
- DB config `whatsapp_risk_detection` (jika tersedia)

Komponen penting:
- `aggregation.window_hours` (default 2 jam)
- `aggregation.excluded_categories` (default `['complain']`, kategori ini tidak ikut perhitungan agregasi)
- `severity` (aturan skor severity)
- `categories` (keyword/regex per kategori)
- `urgency` dan `repeated_question`

Default terbaru:
- `aggregation.excluded_categories` bernilai `['complain']` di `common/config/params.php`.
- Nilai ini juga disinkronkan ke DB config `system_configuration.name = whatsapp_risk_detection` melalui migration `console/migrations/m260305_150000_update_whatsapp_risk_detection_excluded_categories.php`.

Konfigurasi berbasis Intent (opsional):
- Intent dengan context `whatsapp_risk` dapat mengisi `categories`, `urgency`, atau `repeated_question`.

## Severity (Agregasi)
Severity dihitung dari **jumlah pesan unik** pada window agregasi **setelah** kategori pada `aggregation.excluded_categories` difilter, lalu dihitung ulang untuk jendela 1 jam dan 2 jam terakhir.

Definisi teknis:
- **Pesan unik**: dihitung dengan kunci `message_id`. Jika `message_id` kosong, fallback ke kombinasi `chat_id + detected_at + prefix body` (agar satu pesan yang memicu banyak kategori tetap dihitung 1x).
- **gapsIn2Hours**: jumlah pesan unik dengan `detected_at >= now - 2 jam`.
- **gapsIn1Hour**: jumlah pesan unik dengan `detected_at >= now - 1 jam`.
- **hasUrgentRequest**: `true` jika ada *pesan unik* dengan `urgent_flag = 1`.
- **Periode pada header alert (`Periode: ... s.d ...`)**: mengikuti `aggregation.window_hours` (default 2 jam).

Aturan penentuan level (urutan evaluasi):
1. **URGENT** jika `hasUrgentRequest = true` **atau** `gapsIn2Hours >= severity.urgent_gap_threshold` (default 3).
2. **FYI** jika `gapsIn1Hour == 1` **dan** `gapsIn2Hours == 1`.
3. **TAKE_ACTION** jika `gapsIn2Hours > 0` dan tidak memenuhi kondisi URGENT/FYI.
4. **NONE** jika tidak ada gap pada window.

Catatan: saat ini window agregasi dan evaluasi utama severity diselaraskan ke 2 jam.

Output severity ini menentukan target penerima alert.

## Severity (Immediate Complain Alert)
Jika kategori COMPLAIN terdeteksi, sistem akan mengecek **bobot sinyal tertinggi** pada pesan terakhir:
- **URGENT** jika bobot tertinggi >= 3
- **TAKE_ACTION** jika bobot tertinggi >= 2
- Tidak mengirim immediate alert jika bobot < 2

## Panduan QA: Cara Menghasilkan Semua Status
Catatan penting:
- Hindari kata-kata **urgency** (mis. "segera", "tolong cepat", "rush") jika ingin FYI/TAKE_ACTION di agregasi.
- Status agregasi dihitung dari **pesan unik** (bukan jumlah baris gap).
- Secara default, kategori `complain` dikecualikan dari agregasi (`aggregation.excluded_categories`), jadi pesan kategori ini tidak menambah hitungan severity agregasi.

### 1) Status FYI (Agregasi)
Syarat:
- Tepat **1 pesan unik** dalam 1 jam dan 2 jam terakhir.
- Tidak ada `urgent_flag`.

Contoh langkah:
1. Kirim 1 pesan: "Masih menunggu update ya."
2. Tunggu agregasi berjalan (window 2 jam).

Ekspektasi: severity **FYI**.

### 2) Status TAKE_ACTION (Agregasi)
Syarat:
- **2 pesan unik** dalam 2 jam terakhir (atau >0) dan **bukan** URGENT/FYI.
- Tidak ada `urgent_flag`.

Contoh langkah:
1. Kirim 2 pesan berbeda dalam 2 jam:
   - "Belum ada update ya?"
   - "Masih menunggu kabar."
2. Jangan gunakan kata urgency.

Ekspektasi: severity **TAKE_ACTION**.

### 3) Status URGENT (Agregasi)
Syarat (salah satu terpenuhi):
- Ada **pesan unik** dengan `urgent_flag = 1`.
- `gapsIn2Hours >= severity.urgent_gap_threshold` (default 3).

Contoh langkah:
1. Kirim pesan urgency: "Tolong cepat, ini urgent." → akan set `urgent_flag`.
   ATAU
2. Kirim ≥3 pesan unik dalam 2 jam.

Ekspektasi: severity **URGENT**.

### 4) Status NONE (Agregasi)
Syarat:
- Tidak ada gap pada window agregasi.

Contoh langkah:
1. Pastikan tidak ada pesan yang match kategori/urgency/repeated dalam window.
2. Jalankan agregasi.

Ekspektasi: tidak ada alert (severity NONE).

### 5) Immediate Complain Alert: TAKE_ACTION
Syarat:
- Kategori COMPLAIN terdeteksi.
- Bobot sinyal tertinggi **>= 2** dan **< 3**.

Contoh langkah:
1. Kirim 1 pesan dengan keyword COMPLAIN berbobot 2.
2. Pastikan tidak ada keyword bobot 3 pada pesan tersebut.

Ekspektasi: immediate alert **TAKE_ACTION**.

### 6) Immediate Complain Alert: URGENT
Syarat:
- Kategori COMPLAIN terdeteksi.
- Bobot sinyal tertinggi **>= 3**.

Contoh langkah:
1. Kirim 1 pesan dengan keyword COMPLAIN berbobot 3.

Ekspektasi: immediate alert **URGENT**.

## Routing Alert
Recipient ditentukan oleh:
- `complain_head_whatsapp` untuk severity URGENT
- `complain_lead_whatsapp` untuk severity TAKE_ACTION / FYI
- Jika config kosong, fallback ke tabel `whatsapp_risk_recipient` (status aktif)

## Penyimpanan Data
Tabel utama:
- `whatsapp_expectation_gap`
- `whatsapp_expectation_gap_summary`
- `whatsapp_expectation_gap_window`

Isi ringkasan (summary) juga disimpan sebagai JSON agar mudah audit.

## Menjalankan Agregasi Manual
Gunakan console command:
```
php yii whatsapp-risk/aggregate
```
Jika tidak ada gap pada window, output akan menampilkan:
```
No expectation gaps found in the aggregation window.
```

## Catatan Operasional
- Alert berisi contoh chat (maksimal 3, unik) agar tim mudah mencari sumber keluhan.
- `Jumlah pesan indikasi keluhan` memakai **jumlah pesan unik**, bukan jumlah baris gap.
- Agregasi akan mengabaikan kategori yang ada di `aggregation.excluded_categories` (default: `complain`).
- Pastikan `host_messaging_gateway` dan `internal_gateway_token` terisi agar pengiriman alert berjalan.
- Jika ingin menambah/ubah kategori, update konfigurasi `whatsapp_risk_detection` atau intent untuk context `whatsapp_risk`.
