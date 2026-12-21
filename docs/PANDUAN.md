# Panduan Pakai Discko (`v0.1.0-beta.1`)

Halo, selamat datang di manual book singkat **Discko**. Panduan ini dibuat supaya kamu bisa langsung pakai semua fitur utama Discko tanpa bingung, termasuk tips aman kalau kamu mainan USB DAC & Hardware PEQ.

> **Info cepat:** Discko gratis, tanpa iklan, tanpa akun, dan **100% offline**. Internet cuma dipakai kalau kamu menyalakan **Lirik Online (LRCLIB)**.

## Daftar Isi

1. [Instalasi & Persiapan Awal](#1-instalasi--persiapan-awal)
2. [Folder (`Di Perangkat`) vs `Playlist`](#2-folder-di-perangkat-vs-playlist)
3. [Memahami Label Kualitas Audio](#3-memahami-label-kualitas-audio)
4. [Kontrol Gestur & Focus Wheel](#4-kontrol-gestur--focus-wheel)
5. [Lirik Sinkron (Offline & Online)](#5-lirik-sinkron-offline--online)
6. [Mode `Disc Display` (OLED AOD)](#6-mode-disc-display-oled-aod)
7. [10-Band Software EQ & Import AutoEQ `.txt`](#7-10-band-software-eq--import-autoeq-txt)
8. [USB Hardware PEQ (Dongle DAC)](#8-usb-hardware-peq-dongle-dac)
9. [Bit-Perfect USB (Android 14+)](#9-bit-perfect-usb-android-14)
10. [Tema, Aksen & Pengaturan](#10-tema-aksen--pengaturan)
11. [Tanya Jawab Singkat (FAQ)](#11-tanya-jawab-singkat-faq)

---

## 1. Instalasi & Persiapan Awal

**Syarat perangkat:** Android 12 (API 31) atau lebih baru.

1. Download file **`Discko.apk`** (~5.7 MB) dari halaman [Releases](https://github.com/NzrrPfr00/Discko/releases/latest).
2. Buka file APK yang sudah terunduh. Kalau Android meminta izin **"Instal aplikasi tidak dikenal"**, aktifkan dulu untuk browser atau file manager yang kamu pakai.
3. Setelah terpasang, buka **Discko** dan berikan izin akses file audio/media lokal.
4. Tunggu beberapa detik sampai Discko selesai memindai lagu di perangkatmu. Suara notifikasi, ringtone, dan rekaman suara otomatis disaring keluar.

> **Tips:** Karena file beta ini dipasang di luar Play Store, Android kadang menampilkan peringatan Play Protect. Pastikan kamu hanya mengunduh APK dari halaman resmi repo `NzrrPfr00/Discko`.

---

## 2. Folder (`Di Perangkat`) vs `Playlist`

Di tab Library, Discko memisahkan dua hal ini dengan tegas:

- **`Di Perangkat`**: menampilkan folder musik fisik yang ada di penyimpanan HP-mu. Kamu bisa mengurutkannya lewat tombol **`Urutkan Folder`** (nama, jumlah lagu, dan opsi naik/turun).
- **`Playlist`**: murni playlist buatanmu sendiri. Kalau kamu belum membuat playlist, tab ini memang kosong dan tidak otomatis terisi folder HP.

### Mengelola Playlist
- **Mengurutkan daftar playlist:** tekan **`Urutkan Playlist`**.
- **Ganti nama atau hapus playlist:** tahan lama (*long-press*) tile playlist di tab Library, lalu pilih **`Ganti Nama`** atau **`Hapus Playlist`**.
- **Di dalam halaman playlist** (lewat menu `⋮`):
  - **`Urutkan`**: urutkan isi lagu berdasarkan kriteria yang tersedia.
  - **`Geser Urutan`**: ubah urutan lagu secara manual.
  - **`Simpan Preset Urutan`**: simpan urutan kustom supaya bisa dipakai ulang.
  - **`Ganti Nama`** & **`Hapus Playlist`**: kelola playlist langsung dari halamannya.
  - Kolom **`Cari`**: cari lagu spesifik di dalam playlist panjang.

---

## 3. Memahami Label Kualitas Audio

Discko tidak asal menempelkan logo `HI-RES` ke semua file `.flac`. Label yang tampil selalu berdasarkan kualitas asli file:

| Label | Arti |
| :--- | :--- |
| **`HI-RES`** | File lossless terverifikasi di atas **16-bit** (misal 24-bit) atau di atas **48 kHz** (misal 96 kHz). |
| **`LOSSLESS`** | File lossless standar kualitas CD (**16-bit / 44.1 kHz** atau **48 kHz**). |
| **`LOSSY`** | Format terkompresi seperti `MP3`, `M4A`, `AAC`, `OPUS`, atau `OGG`. |

Kalau kamu menemukan file FLAC yang hanya diberi label **`LOSSLESS`**, berarti isi header audionya memang 16-bit/44.1-48 kHz, bukan rusak.

---

## 4. Kontrol Gestur & Focus Wheel

Biar pemakaian satu tangan di HP lebih enak, beberapa gestur cepat sudah aktif secara bawaan:

- **Mini Player:**
  - Geser **kiri / kanan** untuk ganti ke lagu berikutnya atau sebelumnya.
  - Geser **ke atas** untuk membuka layar **Now Playing**.
- **Layar Now Playing:**
  - Geser **ke bawah** di area header untuk menutup kembali ke halaman sebelumnya.
- **Daftar Lagu (Library & Playlist):**
  - Geser baris lagu **ke kanan** untuk memasukkan lagu ke antrean **"Putar Berikutnya"** (tidak menghapus lagu).
- **`Focus Wheel`:**
  - Bisa dinyalakan/dimatikan lewat **Pengaturan** untuk pengalaman scroll daftar lagu ala dial dengan getaran haptic ringan.

---

## 5. Lirik Sinkron (Offline & Online)

1. Saat lagu diputar, buka layar **Now Playing** lalu pindah ke tab/panel lirik.
2. Discko memprioritaskan lirik yang sudah **tertanam di dalam file audio** (misal tag lirik pada file FLAC).
3. Kalau belum ada lirik dan kamu mau mencari lirik sinkron dari internet, nyalakan toggle **`Lirik Online (LRCLIB)`** di menu **Pengaturan**.
4. Kalau lagu benar-benar tidak punya data lirik, layar akan menampilkan pesan **`Lirik belum ditemukan`**.

> **Catatan privasi:** Fitur lirik online bersifat **opsional** dan hanya mencari berdasarkan judul/artis/durasi lagu ke [LRCLIB](https://lrclib.net/).

---

## 6. Mode `Disc Display` (OLED AOD)

Mode ini mengubah layar HP-mu jadi tampilan piringan musik yang berputar, cocok dipakai saat HP ditaruh di meja sambil mendengarkan musik.

1. Dari layar **Now Playing**, tekan tombol **`Disc`**.
2. Layar akan masuk ke mode tampilan piringan berputar.
3. Discko otomatis menjalankan perlindungan **anti-burn-in** untuk layar OLED dan fitur **auto-sleep** untuk layar LCD (bisa disesuaikan di menu **Pengaturan**).

*(Mode tampilan AOD tambahan seperti kaset muter dan iPod ClickWheel direncanakan untuk rilis `v0.2.0`.)*

---

## 7. 10-Band Software EQ & Import AutoEQ `.txt`

1. Buka menu **Equalizer** dari layar **Now Playing**.
2. Untuk penyetelan manual, aktifkan EQ lalu geser slider **10-band** sesuai selera.
3. Kalau kamu punya preset dari Squiglink atau AutoEQ untuk IEM/headphone tertentu:
   - Siapkan file preset berformat **`.txt`** (format `Preamp` + `Filter` standar AutoEQ).
   - Pilih opsi import file `.txt` di panel Equalizer, lalu pilih filenya dari penyimpanan HP.
   - Discko otomatis membaca dan menerapkannya ke kurva EQ.

> **Penting:** Jika kamu memakai Android 14+ dan ingin jalur **Bit-Perfect USB** aktif, pastikan **software EQ dalam keadaan mati**.

---

## 8. USB Hardware PEQ (Dongle DAC)

Fitur ini memungkinkan Discko menulis profil Parametric EQ langsung ke **register EQ HID** di dalam chip dongle USB DAC, jadi EQ tetap nempel di perangkat kerasnya.

> **Keamanan:** Discko **hanya** menulis register EQ HID. Discko **tidak** melakukan update firmware, DFU, atau operasi bootloader. Meski begitu, **selalu kecilkan volume ke level rendah** sebelum mencoba dongle baru.

### Cara Pakai
1. Colokkan dongle USB DAC yang mendukung PEQ ke HP.
2. Saat Android memunculkan popup permintaan akses USB untuk Discko, tekan **Izinkan / OK**.
3. Buka panel **USB PEQ** dari Equalizer atau Library.
4. Baca profil aktif dari dongle dulu sebagai patokan awal.
5. Ubah filter PEQ atau import kurva AutoEQ `.txt`, lalu tulis ke DAC.

### Status Kompatibilitas Saat Ini
- **Terverifikasi fisik 1:1:** **Hi-MAX CB1200AU** (`0x3302:0x12CA`), hasil baca balik (*read-back*) cocok dengan Squiglink / WalkPlay.
- **Eksperimental:** Dongle WalkPlay lain, FiiO / JadeAudio / Snowsky (`JA11`, `KA15`, `KA17`, dll.), Moondrop `FreeDSP` / `ECHO-B` (write-only), KT Micro (`KT02H20`). Dongle di daftar ini akan menampilkan label `EKSPERIMENTAL` dan peringatan sebelum menulis.

Jika dongle milikmu belum ada atau hasilnya aneh, silakan laporkan tipe dongle dan chipset-nya lewat [Issues](https://github.com/NzrrPfr00/Discko/issues).

---

## 9. Bit-Perfect USB (Android 14+)

Toggle **`Bit-Perfect USB`** ada di menu **Pengaturan**, tetapi perilakunya bergantung pada versi Android HP-mu:

- **Android 14+ (API 34+):** Saat **USB DAC terhubung** dan **software EQ mati**, Discko dapat meminta jalur Bit-Perfect sehingga audio melewati limiter/resampler sistem.
- **Android 12 dan 13 (API 31-33):** Sistem Android standar tidak menyediakan API Bit-Perfect publik, jadi audio tetap lewat mixer OS meskipun pakai USB DAC.

---

## 10. Tema, Aksen & Pengaturan

Di tab **Pengaturan**, kamu bisa mengatur beberapa hal dasar sesuai selera:

- **Tema:** pilih antara **OLED Pitch Black** (hemat daya di layar OLED) atau **Warm Cream** (nyaman buat ruangan terang).
- **Warna Aksen:** pilih preset warna aksen atau atur spektrum warna sendiri.
- **Focus Wheel & Haptic:** atur preferensi scroll roda dan getarannya.
- **Disc Display:** atur perilaku mode AOD piringan.
- **Lirik Online (LRCLIB):** nyalakan/matikan pencarian lirik dari internet.
- **`Reset Riwayat Dengar`:** hapus statistik lagu yang pernah diputar di perangkat lokal.

---

## 11. Tanya Jawab Singkat (FAQ)

**T: Kenapa ada file audio di HP saya yang tidak muncul di Discko?**  
Discko otomatis menyaring file pendek seperti notifikasi, ringtone, dan rekaman suara. Pastikan file musikmu berada di folder musik normal dan dalam format yang didukung (`FLAC`, `WAV`, `ALAC`, `AIFF`, `MP3`, `M4A`, `AAC`, `OPUS`, `OGG`).

**T: Kenapa file `.flac` saya tertulis `LOSSLESS`, bukan `HI-RES`?**  
Label `HI-RES` hanya muncul kalau file lossless tersebut benar-benar lebih dari 16-bit atau lebih dari 48 kHz. File FLAC 16-bit / 44.1 kHz tetap lossless kualitas CD, jadi diberi label `LOSSLESS`.

**T: Kenapa tombol `Bit-Perfect USB` tidak bisa mengubah output jadi bit-perfect di HP saya?**  
Cek dua hal: pastikan HP memakai **Android 14+**, dan pastikan **software EQ sedang mati**. Di Android 12-13, output tetap melewati mixer OS.

**T: Apakah Discko butuh koneksi internet untuk memutar musik?**  
Tidak. Pemutaran musik, EQ, USB PEQ, dan mode `Disc Display` jalan **100% offline**.

**T: Saya menemukan bug atau punya saran fitur, lapor ke mana?**  
Langsung tulis di tab [Issues](https://github.com/NzrrPfr00/Discko/issues) di repo ini. Sertakan tipe HP, versi Android, dan nama dongle DAC (kalau terkait audio/PEQ).

---

Kalau Discko cocok di HP-mu dan mau ikut mendukung pengembangannya, kamu bisa mampir ke [Trakteer](https://trakteer.id/nzrr00). Kembali ke [halaman utama](../README.md).
