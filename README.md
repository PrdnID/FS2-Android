<div align="center">

**🇮🇩 Indonesia** · [🇬🇧 English](README.en.md)

# FIFA Street 2 untuk Android

**Port Android tidak resmi dari FIFA Street 2 (Xbox, USA), dibuat dan dioptimalkan di Pixel 7a (Mali-G710).**

Direcompile statis dengan [XboxXBE-Recomp](https://github.com/TGP482/XboxXBE-Recomp) · Vulkan · arm64-v8a · SDL3

[![Rilis terbaru](https://img.shields.io/github/v/release/PrdnID/FS2-Android?label=rilis&style=flat-square)](../../releases/latest)
[![Unduhan](https://img.shields.io/github/downloads/PrdnID/FS2-Android/total?label=unduhan&style=flat-square)](../../releases)
![pengunjung](https://visitor-badge.laobi.icu/badge?page_id=PrdnID.FS2-Android&left_text=pengunjung)
![Android 10+](https://img.shields.io/badge/Android-10%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![Vulkan 1.1](https://img.shields.io/badge/Vulkan-1.1-AC162C?style=flat-square&logo=vulkan&logoColor=white)

[![Support Pengembang](https://img.shields.io/badge/Support_Pengembang-faae2b?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://saweria.co/PrdnID)

[**⬇ Unduh APK terbaru**](../../releases/latest)

</div>

> [!IMPORTANT]
> Repo dan rilis ini **tidak berisi file game**. Kamu butuh ISO **FIFA Street 2 (USA) (En, Es)** milikmu sendiri.

## Screenshot

<table>
  <tr>
    <td align="center"><img src="menu.jpg" alt="Menu utama" width="100%"><br><sub>Menu utama</sub></td>
    <td align="center"><img src="match.jpg" alt="Pertandingan" width="100%"><br><sub>Pertandingan</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="setting.jpg" alt="Akses penyimpanan" width="100%"><br><sub>Peraturan Game</sub></td>
    <td align="center"><img src="credit.jpg" alt="Impor game" width="100%"><br><sub>Game Kredit</sub></td>
  </tr>
</table>

## Perangkat yang sudah diuji

| Perangkat | Prosesor | GPU | Resolusi / Grafik | FPS |
|:---|:---|:---|:---:|:---:|
| **Google Pixel 7a**<br><sub>Perangkat utama pengembangan</sub> | Google Tensor G2 | Mali-G710 MP7 | 1080p · Ultra | ![60 FPS](https://img.shields.io/badge/60_FPS-Lancar-2ea44f?style=flat-square) |
| **Samsung Galaxy A07** | MediaTek Helio G99 | Mali-G57 MC2 | 720p · Ultra | ![60 FPS](https://img.shields.io/badge/60_FPS-Lancar-2ea44f?style=flat-square) |
| **Samsung Galaxy A06** | MediaTek Helio G85 | Mali-G52 MC2 | 720p · Original | ![60 FPS](https://img.shields.io/badge/60_FPS-Lancar-2ea44f?style=flat-square) |
| **Realme Note 60** | Unisoc T612 | Mali-G57 MP1 | 720p · Ultra | ![60 FPS](https://img.shields.io/badge/60_FPS-Lancar-2ea44f?style=flat-square) |
| **Redmi 15C** | MediaTek Helio G81-Ultra | Mali-G52 MC2 | 720p · Ultra | ![60 FPS](https://img.shields.io/badge/60_FPS-Lancar-2ea44f?style=flat-square) |

**Arti warna FPS:**
![Lancar](https://img.shields.io/badge/46%E2%80%9360_FPS-Lancar-2ea44f?style=flat-square)
![Bisa dimainkan](https://img.shields.io/badge/30%E2%80%9345_FPS-Bisa_dimainkan-dbab09?style=flat-square)
![Tidak lancar](https://img.shields.io/badge/di_bawah_30_FPS-Tidak_lancar-d73a49?style=flat-square)

Perangkat lain belum diuji. Kalau kamu sudah mencobanya, bantu tambahkan ke tabel ini:

[![Laporkan hasil uji HP](https://img.shields.io/badge/Laporkan_hasil_uji_HP-1f6feb?style=for-the-badge)](../../issues/new?template=laporan-uji-hp.yml)

Formulirnya akan menanyakan tipe HP, prosesor, GPU, versi Android, resolusi, kualitas grafik, dan FPS yang kamu dapat.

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

- Belum ditemukan

Menemukan bug? Buka [Issues](../../issues) dan sertakan tipe HP, versi Android, versi aplikasi, dan langkah untuk mengulanginya.

## Lisensi dan catatan

GPL-3.0, lihat [LICENSE](LICENSE). Proyek penggemar, tidak berafiliasi dengan EA atau Microsoft. FIFA Street adalah merek dagang pemiliknya. Tidak ada file game yang didistribusikan.

Port oleh **Prdn-ID**.

## Kontak

[![Facebook](https://img.shields.io/badge/Facebook-Nanda_Yoga_Pradana-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/nandayogapradana.pradana)
[![Email](https://img.shields.io/badge/Email-Nandayogapradana%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:Nandayogapradana@gmail.com)
