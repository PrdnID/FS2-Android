<div align="center">

# FIFA Street 2 untuk Android

**Port tidak resmi FIFA Street 2 (Xbox) ke Android lewat rekompilasi statis.**
Dibangun dengan PrdnXBE, Vulkan, dan SDL3.

![Dilihat](https://komarev.com/ghpvc/?username=PrdnID-FS2-Android&label=Dilihat&color=blue&style=for-the-badge)
![Unduh](https://img.shields.io/github/downloads/PrdnID/FS2-Android/total?label=Unduh&style=for-the-badge&color=brightgreen&v=3)
![Rilis](https://img.shields.io/github/v/release/PrdnID/FS2-Android?label=Rilis&style=for-the-badge&color=orange&v=3)

[![Unduh APK](https://img.shields.io/badge/UNDUH-APK-2ea44f?style=for-the-badge&logo=android&logoColor=white)](https://github.com/PrdnID/FS2-Android/releases) [![Lapor Bug](https://img.shields.io/badge/LAPOR-BUG-d73a4a?style=for-the-badge&logo=github&logoColor=white)](https://github.com/PrdnID/FS2-Android/issues)

</div>

---

## ❤️ Support Pengembang

<div align="center">

Proyek ini dikerjakan secara mandiri dan gratis. Kalau kamu terhibur dan ingin mendukung pengembangan selanjutnya, traktir pengembang lewat tautan di bawah ini. Dukungan sekecil apa pun sangat berarti.

[![Support Sociabuzz](https://img.shields.io/badge/Support-Sociabuzz-ff6b35?style=for-the-badge)](https://sociabuzz.com/prdnid)

Dukungan lain yang tidak kalah membantu: beri ⭐ pada repo ini, laporkan bug, dan bagikan hasil tes HP kamu.
</div>

---

## 📖 Tentang Proyek

Proyek ini membawa **FIFA Street 2** versi Xbox ke Android dengan teknik **rekompilasi statis**: kode game diterjemahkan ke kode native, bukan dijalankan lewat emulator penuh. Grafis memakai **Vulkan**, sedangkan input, audio, dan windowing memakai **SDL3**.

> ⚠️ Ini proyek **tidak resmi** dan tidak berafiliasi dengan EA, FIFA, Microsoft, atau pihak lain mana pun.

---

## 📋 Minimum Requirement

> ⚠️ Proyek masih tahap awal. Angka chipset, RAM, dan penyimpanan di bawah hanya perkiraan dan belum diuji.

| Komponen | Minimum | Disarankan |
| :--- | :---: | :---: |
| Android | 10&nbsp;(API&nbsp;29) | 12&nbsp;atau&nbsp;baru |
| Arsitektur | ARM64 | ARM64 |
| Grafis | Vulkan&nbsp;1.1 | Vulkan&nbsp;1.3 |
| RAM | 4&nbsp;GB | 6&nbsp;GB+ |
| Chipset&nbsp;MediaTek | Helio&nbsp;G99 | Dimensity&nbsp;8200 |
| Chipset&nbsp;Snapdragon | Snapdragon&nbsp;695 | Snapdragon&nbsp;888 |
| Chipset&nbsp;Google | - | Tensor&nbsp;G2 |
| Penyimpanan&nbsp;kosong | 2&nbsp;GB | 4&nbsp;GB |
| Kontrol | Layar&nbsp;sentuh | Gamepad&nbsp;BT&nbsp;/&nbsp;USB |

> Chipset di satu baris dinilai setara secara tenaga berdasarkan skor benchmark umum (Helio G99 ≈ Snapdragon 695; Tensor G2 ≈ Dimensity 8200 ≈ Snapdragon 888). Chipset yang lebih baru dari itu juga aman.

**Yang kamu butuhkan sendiri:**

- Disc **FIFA Street 2 untuk Xbox (original)** resmi milik pribadi (disc image `.iso`, atau `default.xbe` beserta folder-foldernya di folder `PrdnID/Street2`)
- **Region disc: NTSC-U/C** (Amerika Serikat dan Kanada)

| Region | Negara | Didukung |
| :--- | :--- | :---: |
| NTSC-U/C | AS&nbsp;dan&nbsp;Kanada | ✅&nbsp;Ya |
| PAL | Eropa&nbsp;dan&nbsp;Australia | ❌&nbsp;Belum |

> Cara mengenali disc: versi NTSC-U/C memakai logo rating **ESRB** (huruf "E") dan tertulis **NTSC**, sedangkan versi PAL memakai logo rating **PEGI** dan tertulis **PAL**. Disc dari region lain tidak dijamin berjalan.

---

## 📱 Hasil Test HP

Hasil di bawah dikirim oleh pengguna dan sudah ditinjau pengembang.

[![Kirim Tes Performa](https://img.shields.io/badge/Kirim%20Tes-Performa-2ea44f?style=for-the-badge)](https://github.com/PrdnID/FS2-Android/issues/new?template=hasil-test-hp.yml)

Klik tombol di atas, isi formulirnya, lalu kirim. Setelah disetujui pengembang, perangkat kamu otomatis masuk ke tabel ini. Butuh akun GitHub gratis.

**Keterangan warna FPS:**

| Badge | Arti |
| :---: | :--- |
| ![55-60 FPS](https://img.shields.io/badge/55--60%20FPS-brightgreen?style=flat-square) | Lancar |
| ![45-54 FPS](https://img.shields.io/badge/45--54%20FPS-yellowgreen?style=flat-square) | Cukup&nbsp;lancar |
| ![30-44 FPS](https://img.shields.io/badge/30--44%20FPS-yellow?style=flat-square) | Bisa&nbsp;dimainkan |
| ![20-29 FPS](https://img.shields.io/badge/20--29%20FPS-orange?style=flat-square) | Berat |
| ![Di bawah 20 FPS](https://img.shields.io/badge/%3C20%20FPS-red?style=flat-square) | Tidak&nbsp;layak&nbsp;main |
| ![Tidak jalan](https://img.shields.io/badge/TIDAK%20JALAN-lightgrey?style=flat-square) | Tidak&nbsp;berjalan |

<!-- TEST-HP:START -->

| Perangkat | Chipset | RAM | Android | Versi | Setelan | FPS | Catatan |
| :--- | :--- | :---: | :---: | :---: | :--- | :---: | :--- |

<!-- TEST-HP:END -->

---

## 🐞 Melapor Bug

Saat membuka issue, sertakan:

- Model perangkat, chipset, RAM, dan versi Android
- Versi aplikasi
- Langkah untuk mengulang masalah
- Log atau rekaman layar bila ada

---

## ⚖️ Legal

- Hak cipta port © PrdnID. Kode sumber tidak dibagikan.
- Repo ini **tidak berisi** file game, BIOS, atau aset berhak cipta apa pun.
- Kamu wajib memiliki **disc resmi** dan membuat dump sendiri secara sah.
- Tidak ada dukungan untuk pembajakan, dan permintaan berkas game tidak akan dilayani.
- FIFA Street adalah merek dagang pemiliknya masing-masing.

---

<div align="center">

Dibuat dengan ❤️ oleh [PrdnID](https://github.com/PrdnID)

[![Facebook](https://img.shields.io/badge/Facebook-N%20Yoga%20P-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/nandayogapradana.pradana)
[![Telegram](https://img.shields.io/badge/Telegram-PRDN%20ID-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/PrdnID)
[![Gmail](https://img.shields.io/badge/Gmail-Prdn%20Studios-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:Prdn.Studios@gmail.com)
</div>
