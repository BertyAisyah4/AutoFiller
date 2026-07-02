# NAMEKEUN

NAMEKEUN adalah ekstensi browser lokal/offline untuk membantu autofill teks melalui menu klik kanan. Project ini dibuat sederhana, anonim, dan tanpa koneksi ke layanan eksternal.

## Fitur

- Autofill dari menu klik kanan / context menu.
- Generator nama Indonesia:
  - Full Name
  - First Name
  - Middle Name
  - Last Name
- Database lokal:
  - 100 nama depan Indonesia
  - 100 nama tengah Indonesia
  - 100 nama belakang Indonesia
- Static text dinamis:
  - Bisa tambah row baru
  - Bisa edit label/menu
  - Bisa edit isi/value
  - Bisa hapus row
- Bekerja offline.
- Tidak memakai akun, subscription, premium, telemetry, backend, atau uninstall popup.
- Mendukung field umum:
  - `input`
  - `textarea`
  - `contenteditable`

## Struktur Project

```text
NAMEKEUN/
├── manifest.json
├── background.js
├── content.js
├── options.html
├── options.js
├── popup.html
├── popup.js
├── names.js
└── icons/
```

Penjelasan file utama:

- `manifest.json`  
  Konfigurasi ekstensi Chrome/Edge Manifest V3.

- `background.js`  
  Membuat context menu, menangani klik menu, generate data, lalu mengirim perintah autofill ke tab aktif.

- `content.js`  
  Menerima perintah dari background script dan mengisi field yang sedang aktif/ditargetkan.

- `names.js`  
  Berisi database nama Indonesia lokal untuk first, middle, dan last name.

- `options.html` / `options.js`  
  Halaman pengaturan untuk mengelola static text dinamis.

- `popup.html` / `popup.js`  
  Popup sederhana untuk akses cepat ke halaman options.

## Cara Install

1. Download dan extract ZIP project.
2. Buka browser Chrome/Edge.
3. Masuk ke:

   ```text
   chrome://extensions
   ```

   atau di Edge:

   ```text
   edge://extensions
   ```

4. Aktifkan **Developer mode**.
5. Klik **Load unpacked**.
6. Pilih folder yang langsung berisi file `manifest.json`.
7. Reload tab website/form yang ingin digunakan.

## Cara Pakai

1. Klik kanan pada field input, textarea, atau area teks yang bisa diedit.
2. Pilih menu **NAMEKEUN**.
3. Pilih generator yang ingin dipakai:
   - Full Name
   - First Name
   - Middle Name
   - Last Name
   - Static text custom yang sudah dibuat
4. Field akan otomatis terisi.

## Mengatur Static Text

1. Klik icon ekstensi NAMEKEUN.
2. Buka **Options**.
3. Tambahkan/edit/hapus static row sesuai kebutuhan.
4. Klik **Save**.
5. Reload tab target jika context menu belum berubah.

Contoh static row:

| Label | Value |
|---|---|
| pwd | password-demo-123 |
| note | testing lokal |
| kota | Bandung |

Label akan muncul di menu klik kanan. Value adalah teks yang akan dimasukkan ke field.

## Catatan Teknis

NAMEKEUN menggunakan Manifest V3 dan context menu API. Saat item menu dipilih, background script mengirim pesan ke content script pada frame yang sesuai. Content script kemudian mengisi field aktif dan memicu event `input` serta `change`, supaya form modern tetap mendeteksi perubahan value.

Autofill dilakukan secara lokal di sisi browser. Tidak ada request jaringan untuk generate data.

## Privasi

Project ini dirancang offline:

- Tidak ada login.
- Tidak ada akun.
- Tidak ada telemetry.
- Tidak ada analytics.
- Tidak ada backend.
- Tidak ada update URL eksternal.
- Tidak ada uninstall URL ke website pihak mana pun.

Static text disimpan di storage lokal browser melalui `chrome.storage.local`.

## Troubleshooting

### Extension gagal load: `Manifest file is missing or unreadable`

Pastikan folder yang dipilih saat **Load unpacked** adalah folder yang langsung berisi `manifest.json`, bukan folder parent hasil extract.

### Menu muncul tapi field tidak terisi

Coba langkah berikut:

1. Reload halaman target.
2. Klik langsung pada field, lalu klik kanan lagi.
3. Pastikan halaman bukan halaman internal browser seperti `chrome://...`.
4. Buka `chrome://extensions`, cek bagian **Errors** pada NAMEKEUN.

### Static row sudah diedit tapi menu belum berubah

1. Klik **Save** di Options.
2. Reload tab target.
3. Jika masih belum berubah, reload ekstensi dari `chrome://extensions`.

## Batasan

- Tidak berjalan di halaman internal browser seperti `chrome://extensions`, `chrome://settings`, atau Chrome Web Store.
- Beberapa website dengan sandbox/iframe ketat mungkin perlu reload halaman setelah extension di-load.
- Tidak ditujukan untuk melewati proteksi login, payment, anti-fraud, atau sistem pihak ketiga.

## Lisensi

Gunakan bebas untuk kebutuhan lokal, personal lab, debugging, dan pengujian form milik sendiri.



Isinya sudah mencakup:

deskripsi project NAMEKEUN
fitur
struktur file
cara install
cara pakai
static text dynamic row
privasi/offline
troubleshooting
batasan penggunaan
tanpa identitas pembuat.
yang siap copas + unik
