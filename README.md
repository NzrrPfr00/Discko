<p align="center">
  <img src="./docs/assets/discko-banner.svg" alt="Discko — Offline Android DAP" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/NzrrPfr00/Discko/releases/latest/download/Discko.apk">
    <img src="./docs/assets/download-discko.svg" alt="Download Discko APK v0.1.0-beta.1" width="460" />
  </a>
</p>

<p align="center">
  <sub><a href="https://github.com/NzrrPfr00/Discko/releases/latest">Release notes &amp; SHA-256 checksum</a> · Android 12+ (API 31+) · Signed APK (~5.7 MB) · Gratis &amp; Tanpa Iklan</sub>
</p>

---

**Kenalin, Discko.** 🎧

Iseng-iseng berawal dari satu pertanyaan: *ngapain maksa beli DAP mahal kalau HP Android lama masih bisa disulap jadi pemutar musik lokal yang niat?* Dari situ lah proyek ini jalan — tanpa iklan, tanpa akun, tanpa langganan, dan **100% bisa jalan offline** (internet cuma dipakai opsional kalau mau narik lirik).

## Tampilan di HP

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./docs/assets/screenshots/home-dark.png" alt="Discko Home Dark" width="240" /><br />
      <sub><b>Home (OLED Dark)</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="./docs/assets/screenshots/now-playing-dark.png" alt="Discko Now Playing" width="240" /><br />
      <sub><b>Now Playing</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="./docs/assets/screenshots/lyrics-dark.png" alt="Discko Synced Lyrics" width="240" /><br />
      <sub><b>Synced Lyrics</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="./docs/assets/screenshots/equalizer-dark.png" alt="Discko 10-Band EQ & AutoEQ" width="240" /><br />
      <sub><b>10-Band EQ &amp; AutoEQ</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="./docs/assets/screenshots/usb-peq-dark.png" alt="Discko USB Hardware PEQ" width="240" /><br />
      <sub><b>USB Hardware PEQ</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="./docs/assets/screenshots/home-light.png" alt="Discko Home Light" width="240" /><br />
      <sub><b>Home (Warm Cream)</b></sub>
    </td>
  </tr>
</table>

<p align="center">
  <sub>Tangkapan layar asli dari Samsung Galaxy S10e (Android 12, layar 360dp).</sub>
</p>

## Cara Kerja Jalur Audionya

<p align="center">
  <img src="./docs/assets/discko-signal-path.svg" alt="Discko Audio Signal Path" width="100%" />
</p>

## Yang udah bisa langsung kamu coba di `v0.1.0-beta.1`

- **Semua file lokal masuk, sampah nggak.** Support `FLAC`, `WAV`, `ALAC`, `AIFF`, `MP3`, `M4A`, `AAC`, `OPUS`, sampai `OGG`. Suara notif & rekaman nggak bakal ikut nyasar ke library.
- **No gimik `HI-RES` palsu.** Badge `HI-RES` cuma nyala kalau file lossless-nya beneran `>16-bit` atau `>48 kHz`. Selain itu ditulis jujur: `LOSSLESS` atau `LOSSY`.
- **UI monokrom + tombol 3D keycap.** Bukan player musik generik yang tampilannya gitu-gitu aja — simpel, kontras, dan enak dipencet.
- **Mode Disc muter (OLED AOD).** Bikin meja kerjamu makin hidup — udah ada anti-burn-in buat OLED dan auto-sleep buat layar LCD.
- **EQ dobel.** 10-band software EQ + import AutoEQ `.txt`, **plus** native USB Hardware PEQ langsung ke chip dongle DAC.

## Biar nggak salah ekspektasi — ini bagian jujurnya

Discko masih **beta awal**. Ya, jelas belum sempurna, dan saya tahu banget di luar sana udah banyak music player open-source yang jauh lebih matang. Ini murni ruang eksperimen alternatif yang semoga pas di selera sebagian orang.

- **Bit-Perfect USB** baru jalan di **Android 14+** (kalau EQ software mati). Android 12–13 tetap lewat mixer OS.
- **USB Hardware PEQ** baru dites fisik 1:1 di **Hi-MAX CB1200AU**. Dongle lain tetap bisa dicoba, tapi dikasih label `EKSPERIMENTAL` dan peringatan dulu sebelum *flash*.

## Rencana & Visi menuju `v0.2.0`

- **Lebih personal:** pilihan beberapa tema tampilan (*app skin*) dan model *deck player* yang bisa diganti-ganti di Now Playing.
- **Mode AOD baru:** tambahan tampilan **kaset muter** dan **iPod ClickWheel** buat nemenin mode Disc yang udah ada.
- **Transisi lagu:** opsi **crossfade standar** (bisa dimatiin biar tetap murni) sebagai langkah awal sebelum eksperimen *automix*.
- **Cakupan DAC makin luas:** dukungan & pengujian fisik lebih banyak dongle USB PEQ berdasarkan feedback pengguna.

Kalau penasaran, silakan download dan cobain betanya. Ketemu bug atau punya ide aneh? Langsung lempar aja di [Issues](https://github.com/NzrrPfr00/Discko/issues) — feedback kalian nentuin bentuk app ini ke depannya. **Semoga suka sama versi betanya, dan semoga nanti masih tertarik buat nyobain versi 1.0-nya!**

---

## Kompatibilitas USB Hardware PEQ

Discko hanya menulis **register EQ HID** — **tidak** melakukan update firmware, DFU, atau operasi bootloader.

| Status | Chipset / Perangkat |
| :--- | :--- |
| **Terverifikasi fisik** | **Hi-MAX CB1200AU** (`0x3302:0x12CA`) — read-back 1:1 cocok dengan Squiglink / WalkPlay |
| **Eksperimental** | Dongle WalkPlay lain, FiiO / JadeAudio / Snowsky (`JA11`, `KA15`, `KA17`, dll.), Moondrop `FreeDSP` / `ECHO-B` (write-only), KT Micro (`KT02H20`) |

> Selalu kecilin volume dulu saat mencoba dongle baru.

## Kredit

- Referensi protokol USB HID PEQ terinspirasi dari [`jeromeof/devicePEQ`](https://github.com/jeromeof/devicePEQ).
- Lirik online opsional didukung oleh [LRCLIB](https://lrclib.net/).
