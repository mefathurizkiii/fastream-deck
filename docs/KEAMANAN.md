# Keamanan koneksi PC dan HP

Dokumen ini menjelaskan apa yang dilindungi, apa yang tidak, dan alasannya. Berlaku mulai 0.1.28. Audit
terakhir: 22 Desember 2026, dengan kode pairing buatan di server uji.

## Ringkasan

| Ancaman di Wi-Fi yang sama | Aplikasi Android (APK 0.1.28+) | Chrome atau browser lain |
|---|---|---|
| Orang lain mencoba terhubung tanpa kode | Ditolak | Ditolak |
| **Pasif:** menyadap lalu lintas untuk mencuri kode | Kode tidak pernah dikirim | Kode tidak pernah dikirim |
| **Pasif:** membaca nama tombol, tekanan, scene OBS, statistik | Terenkripsi | Terenkripsi |
| **Pasif:** melihat gambar ikon | **Terlihat** | **Terlihat** |
| **Aktif:** mengubah atau menyisipkan tekanan tombol | Ditolak | Ditolak **selama halamannya asli** |
| **Aktif:** mengganti halaman atau JavaScript dari PC | Ditolak sebelum dijalankan | **Tidak terlindungi** |
| **Aktif:** memutus atau menahan koneksi | **Tidak dapat dicegah** | **Tidak dapat dicegah** |

"Aktif" berarti penyerang dapat mengubah lalu lintas, misalnya router yang dikuasai orang lain, titik akses
palsu, ARP spoofing, atau perangkat yang memakai alamat IP PC.

**Pairing tidak melindungi browser dari penyerang aktif.** Halaman dikirim lewat HTTP biasa. Penyerang yang
dapat mengubahnya dapat menyisipkan skrip yang membaca kode pairing tersimpan, lalu mengontrol PC kapan saja
sampai kode direset. HMAC, enkripsi WebSocket, dan CSP tidak menutup jalur ini, karena semuanya dijalankan
atau dikirim bersama halaman yang sudah diubah.

### Saran untuk pengguna

- Di rumah dengan Wi-Fi yang Anda percaya: Chrome dan aplikasi Android sama-sama boleh dipakai.
- Di Wi-Fi umum, kantor, kos, atau acara: pakai aplikasi Android, atau sambungkan PC ke hotspot HP Anda sendiri.
- Jika Chrome pernah dipakai di jaringan yang meragukan: pindah dahulu ke jaringan yang dipercaya, **hapus data
  situs** alamat PC di Chrome, klik **Reset kode pairing** di PC, lalu pindai QR yang baru. Menghapus data situs
  penting karena halaman palsu dapat tersimpan di cache dan muncul lagi di rumah.

## Asumsi

- PC, akun Windows, dan HP tidak dikuasai penyerang. Kode pairing tersimpan tanpa enkripsi di `config.json` dan
  di penyimpanan HP.
- QR hanya dilihat pemiliknya. **Jangan menampilkan QR saat siaran atau berbagi layar.** Siapa pun yang
  memindainya dan dapat menjangkau PC mendapat akses penuh.
- Installer dan APK berasal dari halaman rilis resmi.
- Semua HP memakai satu kode. Reset memutus semuanya.

Jaringan lokal **tidak** dianggap tepercaya untuk aplikasi Android. Untuk browser, jaringan lokal **harus**
dipercaya, dan itu batas teknis browser, bukan pilihan desain.

## Cara kerja

**Kode pairing.** 128 bit acak. Berpindah lewat QR atau tautan salinan, di belakang `#`, sehingga browser tidak
mengirimkannya ke jaringan. Menebaknya tidak praktis.

**WebSocket** (`src/shared/channel.ts`):

1. PC mengirim nilai acak. HP membalas dengan nilai acaknya sendiri, ID perangkat, dan
   `HMAC-SHA256(kode, "login|" + semuanya)`.
2. Keduanya menurunkan dua kunci (satu per arah) dari kode dan nilai yang sama.
3. Setelah itu semua pesan disegel dengan ChaCha20-Poly1305 (`@noble/ciphers`) dan nomor urut. Pesan yang diubah, diulang,
   dilompati, atau berasal dari sesi lain memutus koneksi.
4. Pesan tersegel pertama dari PC membuktikan bahwa PC juga mengetahui kodenya.

Setiap bukti memiliki tujuan (`login`, `to-pc`, `to-phone`, `file`, `ping`, `icon`), sehingga jawaban `/api/ping` atau
kunci ikon tidak dapat dipakai untuk masuk. Penyerang yang meneruskan login apa adanya hanya mendapat koneksi yang
tidak dapat dibaca atau ditulisnya.

**Halaman di aplikasi Android** (`VerifiedFetch.java`): setiap file diminta dengan tantangan acak, dan PC menandatangani
alamat, jenis, kebijakan (CSP), dan isi file dengan kode pairing. WebView hanya menerima file yang tanda tangannya
cocok. File dari alamat lain ditolak. Jika tidak cocok, muncul layar **PC tidak dapat diverifikasi**.

`TekanApp.token()` tetap memberikan kode ke halaman dan terlihat oleh semua frame. Yang melindunginya adalah
aturan di atas: skrip yang tidak ditandatangani PC tidak pernah berjalan di WebView itu.

**Cleartext tetap diizinkan** di APK karena PC tidak memiliki sertifikat dan alamat IP-nya dapat berubah.
Android tidak dapat membatasinya ke rentang IP lokal. Keaslian diperiksa sendiri oleh aplikasi.

**Situs lain di browser** (`src/main/webGuard.ts`):

- Host harus alamat IP, nama tanpa titik, atau akhiran lokal (`.local`, `.lan`, `.home`, `.internal`, `.localdomain`,
  `.home.arpa`). Nama publik yang diarahkan ke PC (DNS rebinding) ditolak.
- WebSocket hanya menerima Origin halaman itu sendiri. Program non-browser tidak mengirim Origin dan tetap harus login.
- CSP melarang skrip sisipan, koneksi ke tempat lain, dan penempatan di dalam frame.

Pemeriksaan ini menahan **situs lain**, bukan penyerang di jaringan: program apa pun dapat memalsukan Host dan Origin,
dan penyerang aktif dapat menghapus CSP.

## Temuan audit 22 Desember 2026

### Bug yang dapat dieksploitasi (sudah diperbaiki)

| Tingkat | Temuan | Syarat | Perbaikan |
|---|---|---|---|
| Tinggi | APK mengirim **kode pairing utuh** di alamat (`/?t=`) jika jawaban pemeriksaan adalah HTTP 401. Perangkat apa pun di alamat PC yang membalas 401 mendapat kodenya, tanpa JavaScript | Memakai IP PC, atau penyerang aktif | Jalur lama dihapus; jawaban yang tidak benar menghentikan koneksi |
| Tinggi | APK menjalankan halaman yang diubah di jalan, dan halaman itu dapat meminta kode lewat `TekanApp.token()` | Penyerang aktif | Setiap file diverifikasi |
| Tinggi | Setelah login, WebSocket tidak dilindungi. Penyerang tanpa kode dapat menekan tombol dan membaca isinya | Penyerang aktif (membaca: pasif) | Enkripsi dan pemeriksaan tiap pesan |
| Sedang | Setelah **Reset kode pairing**, klien yang mengabaikan penutupan masih dapat menekan tombol (terbukti 1,5 detik kemudian; pustakanya menunggu sampai 30 detik) | Pernah memiliki kode | Pesan langsung diabaikan; koneksi diputus setelah 1 detik |
| Rendah | Permintaan WebSocket ke alamat `//` menyebabkan error internal di proses utama dan koneksinya tertinggal | Siapa pun di jaringan | Alamat tidak valid dijawab 400 |

### Hardening (tidak ditemukan cara mengeksploitasinya)

- Host dan Origin diperiksa. Sebelumnya situs lain dapat membuka WebSocket, tetapi tetap tidak dapat login.
- CSP, larangan frame, dan header sejenis.
- Kode di alamat (`?t=`) tidak lagi diterima untuk WebSocket, ikon, dan pemeriksaan.
- APK tidak lagi menyimpan salinan kode di `localStorage`.

### Batas yang diterima

- **Browser dan penyerang aktif**, seperti dijelaskan di atas.
- Gambar ikon dan file halaman dikirim tanpa enkripsi. ID perangkat acak terlihat saat login. Waktu dan ukuran
  pesan juga terlihat, sehingga penyadap dapat menebak kapan tombol ditekan.
- Tidak ada *forward secrecy*: orang yang merekam lalu lintas lalu mendapatkan kodenya dapat membaca rekaman itu.
- Penyerang dapat memutus koneksi, atau menahan pesan sebentar. Tekanan yang terlambat lebih dari 2 detik umumnya dibuang.
- Halaman yang sudah terbuka sebelum PC diperbarui masih memakai koneksi lama tanpa enkripsi sampai dimuat ulang, dan
  menampilkan permintaan untuk itu.
- **APK 0.1.27 dan sebelumnya tetap rentan** walaupun PC sudah diperbarui. APK harus dipasang ulang.

## Mengapa Chrome tidak dapat dilindungi sepenuhnya

| Pilihan | Hasil |
|---|---|
| Sertifikat buatan sendiri di PC | Setiap HP menampilkan peringatan keamanan, dan pengguna dibiasakan melewatinya. Merusak alur QR |
| Sertifikat resmi untuk domain yang mengarah ke IP lokal | Aman, tetapi membutuhkan domain, layanan daring untuk sertifikat, dan internet saat pairing |
| Halaman HTTPS di internet yang terhubung ke PC | Bergantung pada izin jaringan lokal Chrome. [Dokumentasi Chrome](https://developer.chrome.com/blog/local-network-access) menyebut pengecualian untuk `fetch`, tetapi belum memastikan `ws://`. Tidak berfungsi tanpa internet dan belum tentu didukung browser lain |
| Memeriksa halaman dengan JavaScript, SRI, atau CSP | Tidak membantu: pemeriksanya ikut dapat diganti |
| Service worker untuk menyimpan halaman asli | Browser hanya mengizinkannya lewat HTTPS |

Jika perlindungan penuh untuk browser dibutuhkan nanti, pilihan yang paling masuk akal adalah domain dengan sertifikat
resmi. Itu menambah biaya dan ketergantungan pada layanan luar, jadi perlu keputusan tersendiri.
