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
Thought for a couple of seconds

Siap bang, ini versi README.md siap copas, anonim, lebih unik, dan cocok buat project GitHub/local repo.

# NAMEKEUN

**NAMEKEUN** adalah extension browser ringan untuk autofill data nama Indonesia dan teks custom secara offline.

Project ini dibuat sederhana: klik kanan di kolom input, pilih data yang mau dimasukkan, lalu nilai langsung masuk ke field aktif. Tidak perlu akun, tidak perlu server, tidak perlu koneksi internet.

---

## Fitur Utama

- Autofill lewat klik kanan / context menu
- Generator nama Indonesia:
  - Full Name
  - First Name
  - Middle Name
  - Last Name
- Database lokal:
  - 100 nama depan
  - 100 nama tengah
  - 100 nama belakang
- Static text dinamis:
  - Bisa tambah row
  - Bisa edit label
  - Bisa edit value
  - Bisa hapus row
- Berjalan offline sepenuhnya
- Tidak ada login
- Tidak ada telemetry
- Tidak ada subscription
- Tidak ada popup website saat uninstall
- Tidak ada backend eksternal

---

## Cara Install

1. Download atau extract folder project.
2. Buka browser Chromium-based:
   - Chrome
   - Edge
   - Brave
   - Chromium
3. Masuk ke:

```text
chrome://extensions
Aktifkan Developer mode.
Klik Load unpacked.
Pilih folder project yang langsung berisi file:
manifest.json
Extension siap digunakan.
Cara Pakai
Buka halaman yang memiliki input form.
Klik kanan pada kolom input.
Pilih menu NAMEKEUN.
Pilih salah satu generator:
Full Name
First Name
Middle Name
Last Name

Atau pilih static text custom yang sudah dibuat dari menu options.

Contoh output:

Ahmad Ramadhan Saputra
Dewi Maharani Lestari
Rizky Pradana Wijaya
Intan Lestari Fitriani
Static Text Dinamis

NAMEKEUN menyediakan static text yang bisa diatur sendiri.

Contoh penggunaan:

pwd
alamat
kode_test
catatan
nomor_dummy
domain_local

Setiap static row memiliki:

Label  -> nama yang muncul di context menu
Value  -> teks yang akan dimasukkan ke field

Contoh:

Label: pwd
Value: TestPassword123

Setelah disimpan, menu klik kanan akan menampilkan:

NAMEKEUN -> pwd

Saat dipilih, field akan otomatis diisi:

TestPassword123
Struktur Project

Struktur umum extension:

NAMEKEUN/
├── manifest.json
├── background.js
├── content.js
├── data.js
├── options.html
├── options.js
├── popup.html
├── popup.js
├── icons/
│   ├── icon16.png
│   ├── icon32.png
│   ├── icon48.png
│   └── icon128.png
└── README.md

Penjelasan singkat:

manifest.json   Konfigurasi utama extension
background.js   Context menu dan command handler
content.js      Logic autofill ke input aktif
data.js         Database nama Indonesia
options.html    Halaman pengaturan static text
options.js      Logic tambah/edit/hapus static row
popup.html      Popup sederhana extension
popup.js        Logic popup jika diperlukan
icons/          Asset icon extension
Cara Kerja Singkat

Alur autofill:

User klik kanan di input
        ↓
Pilih menu NAMEKEUN
        ↓
background.js menentukan generator
        ↓
value dibuat dari database lokal / static row
        ↓
content.js mengisi field aktif
        ↓
event input/change dikirim agar form modern ikut membaca perubahan

Extension mendukung:

input
textarea
contenteditable
Privasi

NAMEKEUN berjalan secara lokal.

Extension ini tidak:

mengirim data ke server
membaca akun pengguna
memakai analytics
memakai telemetry
memakai sistem subscription
membuka website eksternal saat uninstall

Semua data static text disimpan di storage lokal browser.

Troubleshooting
Menu NAMEKEUN tidak muncul

Coba langkah ini:

Reload halaman target.
Pastikan extension aktif.
Pastikan halaman bukan halaman internal browser seperti:
chrome://
edge://
chrome-extension://

Browser biasanya membatasi extension di halaman internal.

Autofill tidak masuk ke kolom

Coba:

Klik langsung ke input dulu.
Klik kanan di dalam input.
Pilih menu NAMEKEUN.
Reload tab target setelah install/update extension.

Beberapa halaman dengan iframe atau form custom perlu reload tab agar content script aktif.

Static row tidak muncul di klik kanan

Coba:

Buka Options NAMEKEUN.
Tambah atau edit row.
Klik Save.
Reload halaman target.
Klik kanan ulang di input.
Batasan

Extension ini dibuat untuk kebutuhan autofill lokal dan testing form.

Tidak ditujukan untuk:

penyalahgunaan akun
bypass sistem login
bypass anti-fraud
spam
scraping agresif
aktivitas yang melanggar aturan platform pihak ketiga

Gunakan untuk testing, debugging, input dummy, form lokal, dan workflow pribadi yang sah.

Catatan Development

Project ini sengaja dibuat minimal agar mudah dibaca, dimodifikasi, dan diaudit.

Tidak ada dependency eksternal.

Tidak perlu build tool.

Cukup edit file JavaScript/HTML/CSS lalu reload extension dari:

chrome://extensions
License

Free to use, modify, and learn from.

No warranty.
Use responsibly.
