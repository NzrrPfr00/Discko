<p align="center">
  <img src="./docs/assets/discko-banner.svg" alt="Discko: Offline Android DAP" width="480" />
</p>

<p align="center">
  <a href="https://github.com/NzrrPfr00/Discko/releases/latest/download/Discko.apk">
    <img src="./docs/assets/download-discko.svg" alt="Download Discko APK v0.1.0-beta.1" width="420" />
  </a>
</p>

<p align="center">
  <sub><a href="https://github.com/NzrrPfr00/Discko/releases/latest">Release notes &amp; SHA-256</a> · <a href="./docs/PANDUAN.md">Panduan Pakai (Manual)</a> · Android 12+ · ~5.7 MB · Gratis</sub>
</p>

---

**Kenalin, Discko.**

Proyek ini berawal dari satu ide simpel: HP Android lama di rumah sebenernya masih bisa dipakai jadi pemutar musik lokal yang layak, tanpa perlu beli DAP baru. Gratis, tanpa iklan dan akun, dan jalan **100% offline** (internet cuma dipakai opsional kalau mau narik lirik).

## Tampilan di HP

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./docs/assets/screenshots/home-dark.png" alt="Discko Home Dark" width="260" /><br />
      <sub><b>Home (OLED Dark)</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="./docs/assets/screenshots/now-playing-dark.png" alt="Discko Now Playing" width="260" /><br />
      <sub><b>Now Playing</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./docs/assets/screenshots/lyrics-dark.png" alt="Discko Synced Lyrics" width="260" /><br />
      <sub><b>Synced Lyrics</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="./docs/assets/screenshots/equalizer-dark.png" alt="Discko 10-Band EQ & AutoEQ" width="260" /><br />
      <sub><b>10-Band EQ &amp; AutoEQ</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./docs/assets/screenshots/usb-peq-dark.png" alt="Discko USB Hardware PEQ" width="260" /><br />
      <sub><b>USB Hardware PEQ</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="./docs/assets/screenshots/home-light.png" alt="Discko Home Light" width="260" /><br />
      <sub><b>Home (Warm Cream)</b></sub>
    </td>
  </tr>
</table>

<p align="center">
  <sub>Tangkapan layar asli dari Samsung Galaxy S10e (Android 12, layar 360dp).</sub>
</p>

## Cara Kerja Jalur Audionya

<p align="center">
  <img src="./docs/assets/discko-signal-path.svg" alt="Discko Audio Signal Path" width="420" />
</p>

## Yang udah bisa dicoba di `v0.1.0-beta.1`

- **Library lokal bersih.** Support `FLAC`, `WAV`, `ALAC`, `AIFF`, `MP3`, `M4A`, `AAC`, `OPUS`, dan `OGG`. Suara notif, ringtone, dan rekaman otomatis disaring keluar.
- **Badge kualitas jujur.** Label `HI-RES` cuma muncul untuk file lossless yang terverifikasi `>16-bit` atau `>48 kHz`. Selain itu ditulis `LOSSLESS` atau `LOSSY`.
- **UI monokrom + tombol 3D keycap.** Kontras tinggi, simpel, dan punya tema OLED Pitch Black serta Warm Cream.
- **Mode Disc muter (OLED AOD).** Dilengkapi anti-burn-in buat layar OLED dan auto-sleep buat layar LCD.
- **EQ dobel.** 10-band software EQ + import AutoEQ `.txt`, plus native USB Hardware PEQ langsung ke chip dongle DAC.

## Keterbatasan di Beta Ini

Discko masih beta awal, jadi belum sempurna. Di luar sana sudah banyak pemutar musik open-source yang jauh lebih matang. App ini dibuat sebagai alternatif eksperimen buat pecinta musik lokal.

- **Bit-Perfect USB** baru jalan di **Android 14+** (saat software EQ mati). Di Android 12 dan 13, audio tetap lewat mixer OS.
- **USB Hardware PEQ** baru dites fisik 1:1 di **Hi-MAX CB1200AU**. Dongle lain tetap bisa dicoba, tapi diberi label `EKSPERIMENTAL` dan peringatan dulu sebelum *flash*.

## Rencana menuju `v0.2.0`

- **Lebih personal:** pilihan tema tampilan (*app skin*) dan model *deck player* yang bisa diganti di Now Playing.
- **Mode AOD baru:** tampilan **kaset muter** dan **iPod ClickWheel** mendampingi mode Disc yang sudah ada.
- **Transisi lagu:** opsi **crossfade standar** (bisa dimatikan) sebelum eksperimen *automix*.
- **Cakupan DAC lebih luas:** pengujian fisik lebih banyak dongle USB PEQ berdasarkan masukan pengguna.

Silakan download dan coba betanya. Kalau ketemu bug atau mau request fitur, tulis aja di [Issues](https://github.com/NzrrPfr00/Discko/issues). Semoga kalian suka sama versi beta ini, dan semoga nanti masih tertarik buat nyobain versi 1.0-nya.

---

## Cara Pakai Singkat

1. **Install APK:** unduh `Discko.apk`, izinkan instal dari sumber tidak dikenal, lalu berikan izin akses audio/media lokal.
2. **Library rapi:** folder HP ada di **`Di Perangkat`**, sedangkan **`Playlist`** murni buatanmu (tahan lama tile playlist untuk `Ganti Nama` / `Hapus Playlist`).
3. **Gestur cepat:** geser Mini Player kiri/kanan (ganti lagu) atau ke atas (buka Now Playing), dan geser lagu ke kanan di daftar untuk **Putar Berikutnya**.
4. **EQ & USB PEQ:** atur 10-band EQ / import AutoEQ `.txt` di Now Playing, atau colok dongle DAC lalu izinkan akses USB untuk Hardware PEQ.
5. **Mode Disc:** tekan **`Disc`** di Now Playing untuk tampilan piringan OLED AOD.

**Butuh langkah lengkap, FAQ, dan tips aman?**  
👉 [**Baca Panduan Pakai Lengkap (`PANDUAN.md`)**](./docs/PANDUAN.md)

## Kompatibilitas USB Hardware PEQ

Discko hanya menulis **register EQ HID**, **tidak** melakukan update firmware, DFU, atau operasi bootloader.

| Status | Chipset / Perangkat |
| :--- | :--- |
| **Terverifikasi fisik** | **Hi-MAX CB1200AU** (`0x3302:0x12CA`), read-back 1:1 cocok dengan Squiglink / WalkPlay |
| **Eksperimental** | Dongle WalkPlay lain, FiiO / JadeAudio / Snowsky (`JA11`, `KA15`, `KA17`, dll.), Moondrop `FreeDSP` / `ECHO-B` (write-only), KT Micro (`KT02H20`) |

> Selalu kecilin volume dulu saat mencoba dongle baru.

## Kredit

- Referensi protokol USB HID PEQ terinspirasi dari [`jeromeof/devicePEQ`](https://github.com/jeromeof/devicePEQ).
- Lirik online opsional didukung oleh [LRCLIB](https://lrclib.net/).

---

## Dukung Discko

<p align="center">
  <a href="https://trakteer.id/nzrr00">
    <img src="./docs/assets/discko-donate-mascot.svg" alt="Dukung Discko lewat Trakteer" width="420" />
  </a>
</p>
