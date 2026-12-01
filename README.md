# DynaiSpace Releases

```text
  ╔═══════════════════════════════════════════════════════════════════╗
  ║                                                                   ║
  ║     ██████╗   ██╗   ██╗ ███╗   ██╗ ██╗   ██╗                    ║
  ║     ██╔══██╗  ╚██╗ ██╔╝ ████╗  ██║ ██║   ██║                    ║
  ║     ██║  ██║   ╚████╔╝  ██╔██╗ ██║ ██║   ██║                    ║
  ║     ██║  ██║    ╚██╔╝   ██║╚██╗██║ ╚██╗ ██╔╝                    ║
  ║     ██████╔╝     ██║    ██║ ╚████║  ╚████╔╝                     ║
  ║     ╚═════╝      ╚═╝    ╚═╝  ╚═══╝   ╚═══╝                      ║
  ║                                                                   ║
  ║   D Y N A I S P A C E   ·   Everything works better together.      ║
  ╚═══════════════════════════════════════════════════════════════════╝
```

Repo distribusi resmi **DynaiSpace** — ekosistem produktivitas dan work management
yang menyatukan pekerjaan, dokumen, tools, organisasi, dan AI dalam satu ruang kerja.
Rilis terbaru selalu tersedia di [`releases/latest`](../../releases/latest).

## Tentang aplikasi

DynaiSpace adalah aplikasi Flutter untuk Windows dan Android. Modul yang sudah aktif:

- **Work Reports / Inspeksi** — laporan inspeksi dengan foto, grid PDF A4, dan tanda tangan digital (TTD/stempel).
- **SLA Evidence** — evidence bulanan dengan 11 point tetap, upload foto (pilih file, paste, drag & drop), dan PDF siap cetak.
- **Workspace** — beranda dengan `+ New`, recent work dari data nyata, master data (unit, lokasi, PIC, staff), verifikasi dokumen, tema Light/Dark/System, dan pilihan bahasa **Indonesia / English**.

Modul **Projects**, **Tasks**, **Documents**, dan **Dynai AI** saat ini ditandai *coming soon*.

Fitur lama tetap dipertahankan: penyimpanan foto lokal berbasis hash, rotasi, pengurutan,
pemulihan foto, preview PDF, print, dan mekanisme update otomatis.

## Unduh

| Platform | File | Keterangan |
|---|---|---|
| Windows | `dynaispace-0.5.3.msix` | Package MSIX, publisher `CN=dhyminho`, identity `com.dhyminho.dynaispace` |
| Windows | `dynaispace.cer` | Sertifikat self-signed untuk mempercayai MSIX |
| Android | `dynaispace-0.5.3.apk` | APK release, ditandatangani keystore resmi |

## Cara install Windows (MSIX)

1. Unduh `dynaispace-0.5.3.msix` **dan** `dynaispace.cer` dari rilis terbaru.
2. Buka `dynaispace.cer` → **Install Certificate** → pilih **Local Machine** → lanjut.
3. Pilih **Place all certificates in the following store** → **Trusted Root Certification Authorities**, lalu selesaikan. Ulangi untuk store **Trusted People** jika diminta.
4. Buka `dynaispace-0.5.3.msix` dan klik **Install**.
5. Setelah terpasang, aplikasi bernama **DynaiSpace** tersedia di Start Menu.

Catatan: sertifikat ini self-signed dan diterbitkan oleh `CN=dhyminho`. Hanya install sertifikat yang berasal dari repo ini.

## Cara install Android (APK)

1. Unduh `dynaispace-0.5.3.apk` ke perangkat.
2. Izinkan instalasi dari sumber yang tidak dikenal untuk browser/file manager yang dipakai (Settings → Security/Privacy → Install unknown apps).
3. Buka file APK dan pilih **Install**.

## Update otomatis

Aplikasi memeriksa GitHub Releases repo ini saat startup (Windows & Android), lalu menawarkan unduhan aset `.msix` atau `.apk` bila ada versi lebih baru. Pengecekan manual tersedia lewat tombol **Cek Update** di sidebar. Jika offline, pengecekan diabaikan tanpa mengganggu penggunaan aplikasi.

## Riwayat rilis

Lihat [semua rilis](../../releases). Versi saat ini: **v0.5.3-alpha+1**.
