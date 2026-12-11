<div align="center">

# FIFA Street 2 untuk Android

**Port Android tidak resmi dari FIFA Street 2 (Xbox, USA), dibuat dan dioptimalkan di Pixel 7a (Mali-G710).**

Direcompile statis dengan [XboxXBE-Recomp](https://github.com/TGP482/XboxXBE-Recomp) · Vulkan · arm64-v8a · SDL3

[![Rilis terbaru](https://img.shields.io/github/v/release/PrdnID/FS2-Android?label=rilis&style=flat-square)](../../releases/latest)
[![Unduhan](https://img.shields.io/github/downloads/PrdnID/FS2-Android/total?label=unduhan&style=flat-square)](../../releases)
![Android 10+](https://img.shields.io/badge/Android-10%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![Vulkan 1.1](https://img.shields.io/badge/Vulkan-1.1-AC162C?style=flat-square&logo=vulkan&logoColor=white)

[**⬇ Unduh APK terbaru**](../../releases/latest)

</div>

> [!IMPORTANT]
> Repo dan rilis ini **tidak berisi file game**. Kamu butuh ISO **FIFA Street 2 (USA) (En, Es)** milikmu sendiri.

## Screenshot

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/menu.png" alt="Menu utama" width="100%"><br><sub>Menu utama dengan D-pad sentuh</sub></td>
    <td align="center"><img src="docs/screenshots/match.png" alt="Pertandingan" width="100%"><br><sub>Pertandingan dengan kontrol sentuh dan overlay FPS</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/storage.png" alt="Akses penyimpanan" width="100%"><br><sub>Akses penyimpanan</sub></td>
    <td align="center"><img src="docs/screenshots/import.png" alt="Impor game" width="100%"><br><sub>Impor file game</sub></td>
  </tr>
</table>

## Perangkat yang sudah diuji

| Perangkat | Chipset | Resolusi | Kualitas | FPS |
|---|---|---|---|---|
| Google Pixel 7a | Tensor G2 (Mali-G710) | 1080p | Ultra | 60 |
| Samsung Galaxy A07 | Helio G99 | 720p | Ultra | 60 |

Pixel 7a adalah perangkat utama tempat port ini dikembangkan dan dioptimalkan. Perangkat lain belum diuji; kalau kamu mencobanya, laporkan hasilnya lewat [Issues](../../issues) (tipe HP, versi Android, resolusi, dan lancar atau tidak).

## Persyaratan

| | |
|---|---|
| Android | 10 (API 29) atau lebih baru |
| Prosesor | arm64-v8a (64-bit) |
| GPU | Mendukung **Vulkan 1.1** |
| Layar | Sentuh (landscape). Gamepad dan keyboard opsional |
| Penyimpanan | Ruang kosong seukuran ISO, ditambah seukuran ISO lagi bila memakai tombol **Impor game** (file disalin) |
| Izin | Akses ke semua file (Android 11+) atau izin penyimpanan (Android 10) |
| Game | **FIFA Street 2 (USA) (En, Es)** untuk Xbox, `default.xbe` SHA-1 `9c59ced6a2e361ba7130bb0dbfdb9106026574d5` |
| Internet | Hanya untuk cek pembaruan (opsional) |

## Pasang

1. Unduh `FIFAStreet2-<versi>.apk` dari halaman [Releases](../../releases/latest), lalu pasang (izinkan "pasang dari sumber ini" bila diminta).
2. Buka aplikasi dan izinkan akses penyimpanan.
3. Siapkan game, pilih salah satu:
   - **Impor game** di dialog pertama: pilih file ISO, aplikasi menyalinnya ke folder game, atau
   - salin ISO ke `/storage/emulated/0/PrdnID/FifaStreet2/` (juga `PrdnID/FifaStreet2` di kartu SD).
4. Mulai game. Di layar judul, sentuh layar setelah tulisan **TAP TO PLAY** muncul.

## Update

Pasang APK versi baru **langsung di atas** versi lama, tanpa uninstall. Pengaturan dan save tetap ada. Aplikasi juga mengecek rilis baru saat dibuka (dan lewat menu Pengaturan) lalu menampilkan daftar perubahan.

Build lama yang ditandatangani dengan kunci berbeda harus di-uninstall **sekali**. Setelah itu semua pembaruan bisa langsung menimpa.

## Kontrol dan pengaturan

- **Sentuh:** tombol A, X, Y, B bertema kaca, stik kiri yang otomatis sprint bila digeser jauh, tombol geser SKILL 4 arah (D-pad + L), tombol replay, dan D-pad di menu.
- **Gamepad dan keyboard:** dikenali otomatis lewat SDL.
- **Pengaturan** (ikon gerigi): grafis (kualitas, resolusi, lebar antarmuka, gaya warna, penghitung FPS), suara, dan sentuh.

## Masalah yang diketahui

- Framerate bisa tidak stabil di sebagian adegan (replay, GameBreaker), terutama di perangkat yang lebih lemah dari yang diuji di atas.
- Beberapa baris pengaturan warisan dari proyek asal sengaja disembunyikan atau tidak berfungsi.

Menemukan bug? Buka [Issues](../../issues) dan sertakan tipe HP, versi Android, versi aplikasi, dan langkah untuk mengulanginya.

## Lisensi dan catatan

GPL-3.0, lihat [LICENSE](LICENSE). Proyek penggemar, tidak berafiliasi dengan EA atau Microsoft. FIFA Street adalah merek dagang pemiliknya. Tidak ada file game yang didistribusikan.

Port oleh **Prdn-ID**.
