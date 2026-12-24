# Fastream Deck

**Ubah HP menjadi panel tombol untuk PC Windows.** Putar efek suara, ganti scene OBS, atau buka aplikasi cukup dengan satu sentuhan, lewat Wi-Fi yang sama. Gratis untuk 6 tombol.

### [⬇ Unduh Fastream Deck](https://github.com/mefathurizkiii/fastream-deck/releases/latest)

Di bagian **Assets**, pilih:

| Perangkat | File |
|---|---|
| **PC Windows** (wajib) | `Fastream-Deck-Setup-….exe`, sekitar 120 MB |
| **HP Android** (opsional) | `Fastream-Deck-….apk`, kurang dari 1 MB |

> Tidak ingin memasang APK? Panel tombolnya juga bisa dibuka langsung di Chrome.

<img src="docs/gambar/editor.png" alt="Fastream Deck di PC dengan 15 tombol berwarna, dan potongan audio yang sedang diatur di bawahnya" width="760">

*Versi lengkap di PC, dengan tombol contoh.*

## Yang bisa dilakukan

- **Efek suara:** potong bagian yang ingin diputar, lalu atur volume, fade, dan pengulangannya.
- **Kontrol OBS Studio:** ganti scene, mulai siaran atau rekaman, dan mute audio.
- **Beberapa aksi sekaligus:** satu tombol dapat menjalankan beberapa langkah berurutan.
- **Aplikasi, website, dan shortcut keyboard:** semua bisa dijadikan tombol.
- **Performa PC:** pantau CPU, RAM, GPU, dan suhu GPU langsung dari HP.

## Versi gratis dan versi lengkap

| | Gratis | Dengan lisensi |
|---|---|---|
| **Grid** | 2 × 3 atau 3 × 2 (6 tombol) | Bebas, sampai 12 × 12 |
| **Halaman** | 1 | Sampai 100 |
| **Fitur** | Semua | Semua |

Untuk membeli lisensi, buka **Pengaturan → Lisensi**, lalu klik **Beli lewat WhatsApp**. Lisensi berlaku untuk satu PC. Jika Windows dipasang ulang, Kode PC berubah dan Anda perlu meminta kunci baru.

## Cara mulai

### 1. Pasang di PC

1. Unduh dan buka file `.exe`.
2. Jika muncul peringatan Windows, klik **Info selengkapnya → Tetap jalankan** (*More info → Run anyway*). Peringatan ini muncul karena aplikasi belum memiliki sertifikat penerbit. Pastikan file diunduh dari halaman ini. Jika **Smart App Control** aktif di Windows 11, pemasangan bisa diblokir tanpa pilihan tersebut. Mematikannya menurunkan perlindungan seluruh PC, jadi pertimbangkan dahulu.
3. Jika muncul jendela **Windows Firewall**, centang **Private networks**, lalu klik **Allow**. Tanpa izin ini, HP tidak dapat terhubung.

### 2. Hubungkan HP

Pastikan HP dan PC memakai Wi-Fi yang sama. Di PC, klik **Hubungkan Ponsel** sampai kode QR muncul. Setelah itu, pilih salah satu cara:

**Cara termudah: tanpa memasang aplikasi**
1. Pindai kode QR dengan kamera HP.
2. Buka tautannya di Chrome.

iPhone (iOS 14.5 ke atas) dapat memakai cara ini lewat Safari, tetapi belum diuji di iPhone sungguhan.

**Dengan aplikasi Android:** tampil layar penuh dan layar tetap menyala
1. Unduh dan buka file `.apk` di HP. Di PC, **Hubungkan Ponsel → Tampilkan kode unduhan** menampilkan kode QR-nya.
2. Jika diminta, izinkan pemasangan **aplikasi tidak dikenal**. Jika ditolak, lihat [APK tidak bisa dipasang?](#apk-tidak-bisa-dipasang)
3. Buka Fastream Deck, ketuk **Pindai kode QR**, lalu arahkan kamera ke layar PC.

### 3. Buat tombol pertama

Seret file audio ke dalam aplikasi di PC. Setiap file langsung menjadi satu tombol, dan perubahannya tampil di HP.

## APK tidak bisa dipasang?

**Cara paling mudah adalah memakai Chrome**, seperti langkah di atas. Jika tetap ingin memasang APK:

- **Muncul permintaan izin "aplikasi tidak dikenal":** ini normal. Izinkan untuk aplikasi yang Anda pakai membuka file APK (misalnya Chrome atau File).
- **Muncul pesan bahwa developer belum terverifikasi:** ikuti langkah di bawah.

### Tentang verifikasi developer Android

Google mulai mewajibkan aplikasi berasal dari developer terverifikasi. Fastream Deck belum terdaftar. Menurut panduan Google per 22 Desember 2026:

- Di Indonesia, sejak 30 September 2026 aturan ini berlaku untuk aplikasi dari **toko aplikasi tertentu**, seperti Google Play, Galaxy Store, dan GetApps. **APK yang diunduh langsung, seperti Fastream Deck, belum terkena.**
- Pada 2027, aturan ini akan diperluas ke semua aplikasi di perangkat Android resmi dengan Android 8 ke atas.

Jika HP Anda sudah menolak APK karena aturan ini, Google menyediakan pengaturan berikut. Prosesnya cukup sekali, tetapi perlu menunggu 24 jam:

1. Aktifkan **Opsi developer** di HP.
2. Buka **Setelan → Sistem → Opsi developer**.
3. Nyalakan **Izinkan aplikasi dari developer yang tidak terverifikasi**, lalu ikuti petunjuknya. HP akan memeriksa bahwa Anda tidak sedang diarahkan orang lain, lalu dimulai ulang.
4. Setelah 24 jam, buka kembali pengaturan tersebut, konfirmasi dengan sidik jari, wajah, atau PIN, lalu pilih masa berlakunya: **tujuh hari** atau **tanpa batas waktu**.
5. Buka kembali file APK, lalu ketuk **Tetap instal** saat peringatan muncul.

Setelah selesai, **Opsi developer** boleh dimatikan lagi, misalnya jika aplikasi bank menolak berjalan. Jika memilih tujuh hari, pengaturan ini perlu dinyalakan lagi untuk memasang APK versi baru setelah masa berlakunya habis. Nama dan letak menu dapat berbeda di tiap merek HP.

Pengaturan ini berlaku untuk semua aplikasi, bukan hanya Fastream Deck, jadi nyalakan hanya jika Anda memahami risikonya. **Jangan menyalakannya karena diminta orang lain lewat telepon atau chat.** Panduan resmi Google: [cara mengizinkan](https://support.google.com/android/answer/17588095?hl=id) dan [tentang verifikasi developer](https://support.google.com/android/answer/17065026?hl=id).

## HP tidak terhubung?

- Pastikan Fastream Deck sedang berjalan di PC.
- Pastikan HP dan PC memakai Wi-Fi yang sama.
- Jika PC pernah berganti jaringan, klik **Hubungkan Ponsel** dan pindai ulang kode QR.
- Jika memakai Chrome dan Wi-Fi tidak memiliki internet, matikan data seluler.

## Batas file dan tombol

Agar PC dan HP tetap lancar, file dan tombol memiliki batas berikut. File yang melewati batas ditolak saat ditambahkan, disertai penjelasannya.

| | Batas |
|---|---|
| **File audio** | 90 menit dan 1 GB |
| **Gambar untuk ikon** | 50 MB dan 64 megapiksel (misalnya 8000 × 8000) |
| **GIF untuk ikon** | 10 MB, 1024 × 1024 piksel, dan 1.000 frame |
| **Halaman** | 100 (versi gratis: 1) |
| **Multi-aksi** | 100 langkah dalam satu daftar |
| **Seluruh tombol dan langkah** | 5.000 |

- **Memotong klip dari rekaman panjang** tetap bisa. Pemutaran pertamanya memerlukan memori sementara yang besar: sekitar 3 GB untuk rekaman 1 jam, dan 4,5 GB untuk 90 menit. Jika memori PC terbatas, potong rekamannya terlebih dahulu.
- Audio surround (lebih dari 2 kanal) atau di atas 48 kHz memiliki batas waktu yang lebih pendek. Simpan ulang sebagai stereo 48 kHz jika ditolak.
- Jika jumlah halaman, tombol, atau langkah Anda sudah melewati batas sejak versi sebelumnya, semuanya tetap ada dan tetap dapat dipakai. Hanya penambahan baru yang ditolak.

## Kebutuhan sistem

- **PC:** Windows 10 atau 11, 64-bit
- **HP:** Android 7 ke atas
- **Kontrol OBS (opsional):** OBS Studio 28 ke atas

## Keamanan dan pembaruan

- HP terhubung langsung ke PC lewat jaringan Wi-Fi Anda, tanpa akun.
- **Gunakan hanya di Wi-Fi yang Anda percaya, misalnya di rumah.** Di tempat umum, kantor, atau kos, sambungkan PC ke hotspot HP Anda sendiri.
- Tekanan tombol dan isi panel terenkripsi sejak versi 0.1.35 (pada versi 0.1.27 dan sebelumnya belum). Aplikasi Android-nya juga memeriksa bahwa halaman benar-benar berasal dari PC Anda. Chrome dan Safari tidak dapat melakukan pemeriksaan ini. Penjelasan lengkapnya ada di [docs/KEAMANAN.md](docs/KEAMANAN.md).
- Jangan memperlihatkan kode QR saat siaran atau berbagi layar.
- Hanya HP yang memiliki kode pairing dari PC yang dapat terhubung. Jika muncul notifikasi HP yang tidak dikenal, klik **Reset kode pairing** di jendela **Hubungkan Ponsel**.
- Lisensi diperiksa di PC Anda sendiri. Untuk itu aplikasi hanya mengunduh daftar kunci yang dicabut dari GitHub; Kode PC dan kunci Anda tidak dikirim.
- Versi baru diunduh otomatis dan dipasang saat aplikasi ditutup. Aplikasi tidak pernah memulai ulang sendiri, jadi siaran tidak terganggu.

## Bantuan

- TikTok: [@fathurrizkiii](https://www.tiktok.com/@fathurrizkiii)
- Discord: [Fathurrizki](https://discord.com/users/1568381578617299049)

---

Riwayat versi ada di [CHANGELOG.md](CHANGELOG.md), dan ketentuan pemakaiannya di [LICENSE](LICENSE). Versi 0.1.35 dan sebelumnya berlisensi MIT.

Fastream Deck tidak berafiliasi dengan OBS Studio, Google, atau Microsoft.
