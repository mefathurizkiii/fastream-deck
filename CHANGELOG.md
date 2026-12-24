# Catatan perubahan Fastream Deck

Sebelum 0.1.22 aplikasi ini bernama **Tekan**.

Versi PC (installer) dan app Android (APK) selalu bernomor sama. Halaman di HP selalu ikut versi
PC; APK hanya perlu dipasang ulang kalau catatannya menyebut perubahan di app Android.

## 0.2.2 — 24 Desember 2026 (ponsel posisi tegak)

- **Ponsel, posisi tegak: tombol jauh lebih besar.** Grid yang lebar disusun ulang agar memenuhi layar, misalnya 3 × 5
  menjadi 5 baris × 3 kolom. Urutannya tetap sama, dari kiri ke kanan. Posisi landscape dan tampilan di PC tidak berubah.
- Ponsel: tombol layar penuh kini mengikuti posisi ponsel, tidak lagi selalu memutar layar ke landscape. Pesan yang
  meminta ponsel diputar sudah tidak ada.
- APK tidak berubah selain nomor versinya.

## 0.2.1 — tidak dirilis terpisah, termasuk di 0.2.2 (ikon, warna, dan langkah awal yang lebih mudah)

- **84 ikon bawaan** untuk tombol, di **Tampilan → Pilih ikon**, dengan pencarian. Gambar sendiri tetap dapat dipakai.
- Tombol audio baru langsung memiliki **warna** yang berbeda dari tombol lain di halaman itu, dan **ikon** yang sesuai
  dengan namanya (misalnya "Ketawa"). Stream, Rekam, scene, dan aksi OBS lainnya juga memiliki warna masing-masing.
- Nama file dirapikan saat menjadi label: "vine-boom-sound-effect_1.mp3" menjadi "Vine boom 1".
- Tombol yang sudah ada tidak berubah: warna, ikon, dan labelnya tetap. Hanya simbol aksinya kini memiliki isian tipis.
- **Klik sekali** pada aksi di panel kanan langsung membuat tombol di slot yang dipilih, atau di slot kosong berikutnya.
  Sebelumnya perlu klik dua kali atau diseret. Tombol yang sudah ada tidak pernah tertimpa.
- Slot kosong memiliki tanda **+**.
- **Hubungkan Ponsel** kini dapat menampilkan kode QR untuk mengunduh aplikasi Android.
- Saat jendela ditutup untuk pertama kali, Windows memberi tahu bahwa Fastream Deck tetap berjalan di dekat jam, beserta
  cara menutupnya.
- Bagian bawah huruf g, j, p, dan y pada label tidak lagi terpotong.
- Empat warna di pilihan warna sedikit lebih gelap, sehingga label putih lebih mudah dibaca.
- APK tidak berubah selain nomor versinya.

## 0.2.0 — 23 Desember 2026 (versi gratis dan lisensi)

- **Versi gratis menjalankan 6 tombol di satu halaman**, dengan semua fitur. Grid-nya 2 × 3 (mendatar) atau 3 × 2
  (tegak). Dengan lisensi, grid dapat diatur bebas sampai 12 × 12 dan halaman dapat ditambah.
- Jika tombol Anda lebih banyak, **tidak ada yang dihapus**. Tombol lainnya diberi gembok di PC, tidak tampil di ponsel,
  dan berjalan lagi setelah lisensi diaktifkan. Tombol bergembok dapat dipindahkan ke slot yang gratis.
- Pengaturan memiliki bagian baru, **Lisensi**: Kode PC, tombol ke WhatsApp penjual, dan tempat menempel kunci (boleh
  seluruh pesan dari penjual). Lisensi berlaku untuk satu PC dan diperiksa tanpa internet.
- Jika masa aktif lisensi habis saat aplikasi sedang dipakai, semua tombol tetap berjalan sampai aplikasi ditutup, paling
  lama 12 jam.
- Sudah memakai Fastream Deck sebelum versi ini? Hubungi penjual lewat bagian Lisensi untuk meminta kunci gratis.
- Mulai versi ini Fastream Deck memakai ketentuan pemakaian sendiri (`LICENSE`), bukan lagi lisensi MIT. Versi 0.1.35 dan
  sebelumnya tidak berubah.
- APK tidak berubah selain nomor versi dan teks ketentuannya.

## 0.1.35 — 23 Desember 2026 (dialog dan label)

- **Pengaturan** kini memiliki daftar bagian di sisi kiri: Grid, Audio, OBS, Koneksi, Performa PC, Aplikasi, Pembaruan,
  dan Library. Tombol **Pembaruan siap** dan **Atur koneksi OBS** langsung membuka bagiannya.
- **Hubungkan Ponsel** memisahkan cara "Dengan aplikasi Android" dan "Tanpa aplikasi". Tombol **Reset kode pairing**
  lebih kecil.
- Jika file audio rusak, tombol **Ganti file** yang ditonjolkan, bukan **Putar potongan**.
- Label tombol: kata yang panjang dipotong per suku kata ("Pemberitahu-an"), dan label di atas gambar diberi dasar tipis
  agar tetap terbaca di gambar yang terang. Berlaku di editor dan di ponsel.
- Ponsel, posisi tegak: status OBS tampil satu baris penuh di atas enam angka performa.
- Layar kesalahan di editor dan di ponsel menonjolkan tombol muat ulang. Teks teknisnya ada di bagian **Detail**.
- APK tidak berubah selain nomor versinya.

## 0.1.34 — tidak dirilis terpisah, termasuk di 0.1.35 (editor dengan keyboard)

- Editor dapat dipakai tanpa mouse. **Tab** berpindah antarbagian, dan lingkaran oranye menunjukkan posisi saat ini
  (hanya tampil saat memakai keyboard):
  - Grid: tombol panah memilih, **Enter** membuka pengaturan tombol, dan tombol Menu atau **Shift+F10** membuka menunya.
  - Tab halaman: panah kiri dan kanan berpindah halaman, **F2** mengganti nama.
  - Daftar aksi: panah atas dan bawah, lalu **Enter** untuk memasang aksi ke slot yang dipilih.
  - Jendela Pengaturan dan Hubungkan Ponsel: fokus tetap di dalam jendela. Sebelas pilihan di Pengaturan kini dapat
    dicapai dengan Tab dan diubah dengan **Spasi**.
- **Spasi** menekan tombol yang dicapai dengan Tab. Setelah memakai mouse, Spasi tetap memutar audio dari kursor seperti
  sebelumnya, dan semua pintasan lain tidak berubah.
- **Esc** menutup menu klik kanan dalam sekali tekan (sebelumnya dua kali). Esc di menu dan jendela kecil tidak lagi
  melepas pilihan tombol.
- Melewati kolom waktu atau angka tanpa mengubahnya tidak lagi menambah langkah Urungkan.
- APK dan halaman ponsel tidak berubah selain nomor versinya.

## 0.1.33 — tidak dirilis terpisah, termasuk di 0.1.35 (editor lebih tenang)

- Editor: tiga langkah petunjuk hanya tampil di halaman yang masih kosong. Di halaman yang sudah berisi tombol, panel
  bawah hanya menampilkan tempat untuk menaruh file audio. Ukuran deck tidak berubah.
- Editor: saat slot kosong dipilih, 15 aksi dikelompokkan seperti di panel kanan (Soundboard, Sistem, OBS, Lanjutan).
- Editor: warna oranye kini hanya untuk yang sedang dipilih atau aktif dan untuk tombol utama. Ikon aksi, nomor langkah,
  dan tautan berwarna netral.
- Editor: garis tepi lebih sedikit, ukuran sudut seragam, dan scrollbar lebih gelap dan tipis.
- APK dan halaman ponsel tidak berubah selain nomor versinya.

## 0.1.32 — tidak dirilis terpisah, termasuk di 0.1.35 (kejelasan saat siaran)

- Ponsel: saat koneksi ke PC terputus, tombol diredupkan dan status OBS serta angka performa yang lama tidak lagi
  ditampilkan. Tombol pindah halaman tetap terang karena tetap berfungsi.
- **LIVE**, **REC**, **JEDA**, **MUTE**, dan **PREVIEW** tampil sebagai pita selebar tombol dengan huruf seukuran
  label, di ponsel dan di editor. Sebelumnya tanda merah kecil sulit terlihat di atas tombol merah.
- Ponsel, posisi landscape: panel performa PC tidak lagi membuat tombol menjadi jauh lebih kecil. Di layar 740×360,
  tombol pada grid 3×5 kini 104 px (sebelumnya 56 px). Di layar yang sangat pendek, panel dapat digulir.
- Ponsel: waktu siaran di panel performa tidak lagi terpotong setelah lebih dari satu jam.
- Ponsel: pesan "Belum terhubung ke PC…" hilang sendiri setelah 4 detik, dan kini juga muncul saat **Stop** ditekan
  tanpa koneksi.
- APK tidak berubah selain nomor versinya.

## 0.1.31 — tidak dirilis terpisah, termasuk di 0.1.35 (teks dan kerapian)

- Tanda pada tombol OBS kini berbahasa Indonesia: **TERSEMBUNYI**, **JEDA**, **AKTIF**, dan **NONAKTIF**
  (sebelumnya HIDDEN, PAUSE, ON, dan OFF). LIVE, REC, MUTE, dan PREVIEW tetap, sama seperti di OBS.
- Saat OBS belum terhubung, pilihan scene dan source yang tersimpan ditandai "OBS belum terhubung", bukan
  lagi "tidak ada di OBS".
- Multi-aksi tidak lagi menyebut nama lama aplikasi. Petunjuk tombol Undo dan Redo menjadi **Urungkan** dan
  **Ulangi**.
- Ponsel: pesan di bagian atas layar memakai lebar layar, sehingga lebih mudah dibaca dalam posisi tegak.
- Editor: jendela kecil **Tampilan** (ikon dan warna) terbuka di samping tombolnya, sehingga **Putar potongan**
  tetap terlihat.
- Editor: penjelasan fade out tampil sebagai teks saat fade out dipakai, bukan hanya saat kursor diarahkan ke
  tanda ⓘ.
- Editor: grafik di rincian performa PC tidak lagi melewati bingkainya.
- APK tidak berubah selain nomor versinya.

## 0.1.30 — tidak dirilis terpisah, termasuk di 0.1.35 (tampilan)

- Ponsel, posisi landscape: tombol **Stop** selalu terlihat utuh. Sebelumnya, dengan banyak halaman atau
  di layar yang pendek, tombol ini terdorong keluar layar. Jika tingginya tidak cukup, titik halaman
  disembunyikan; nomor halaman, panah, dan geser tetap ada.
- Editor: grid besar tidak lagi menutupi panel di bawahnya. Jika tidak muat, grid dapat digulir dan tab
  halaman tetap di tempatnya. Grid yang muat tidak berubah.
- Editor: di jendela yang sempit, status OBS tidak lagi menutupi tombol Redo saat siaran atau merekam. Nama
  scene disembunyikan sementara, dan tombol **Pembaruan siap** menjadi ikon.
- APK tidak berubah selain nomor versinya.

## 0.1.29 — tidak dirilis terpisah, termasuk di 0.1.35 (keamanan alat build)

- Alat untuk membangun aplikasi diperbarui, sehingga `npm audit` tidak lagi melaporkan kerentanan (sebelumnya
  10 paket: 5 tinggi, 5 sedang). Paket tersebut hanya dipakai saat membangun installer dan tidak pernah
  ikut terpasang di PC pengguna.
- Tidak ada perubahan pada aplikasi: isi installer sama dengan 0.1.28 selain nomor versinya.
- Membangun dari kode sumber sekarang memerlukan Node.js 22.22.2, 24.15, atau 26 ke atas.

## 0.1.28 — tidak dirilis terpisah, termasuk di 0.1.35 (keamanan koneksi)

- Koneksi antara HP dan PC sekarang terenkripsi. Sebelumnya orang yang menguasai jaringan Wi-Fi dapat
  membaca isi panel dan menyisipkan tekanan tombol tanpa mengetahui kode pairing.
- App Android: halaman dari PC diperiksa keasliannya sebelum dijalankan. Jika tidak cocok, muncul layar
  **PC tidak dapat diverifikasi**.
- App Android: kode pairing tidak pernah lagi dikirim lewat jaringan. Sebelumnya perangkat lain yang memakai
  alamat IP PC dapat memancing aplikasi untuk mengirimkannya.
- **Reset kode pairing** langsung menghentikan semua ponsel, termasuk yang mengabaikan pemutusan.
- PC menolak permintaan dari situs web lain dan permintaan dengan alamat yang tidak valid.
- Chrome tetap tidak dapat melindungi Anda di jaringan yang dikuasai orang lain. Penjelasannya ada di
  `docs/KEAMANAN.md`.
- **Perbarui PC terlebih dahulu, lalu pasang ulang APK** (langsung di atas versi lama; pairing tetap
  tersimpan). APK baru memerlukan PC versi 0.1.28. Halaman yang sedang terbuka di HP perlu dimuat ulang sekali.

## 0.1.27 — 22 Desember 2026 (batas file dan pengaturan)

- Batas file dan tombol sekarang jelas dan diperiksa **sebelum** file disalin atau dibuka; daftarnya
  ada di README. Sebelumnya MP3 berdurasi 4 jam (hanya 58 MB) memakai lebih dari 6 GB memori, juga di
  latar belakang saat aplikasi dibuka, lalu gagal dengan pesan bahwa filenya rusak.
- Potongan dari rekaman panjang tetap berfungsi sampai 90 menit. Beberapa rekaman panjang yang
  ditekan bersamaan kini dibuka satu per satu, sehingga kebutuhan memorinya tidak bertumpuk.
- File audio yang rusak menampilkan pesan di panel; sebelumnya panel terus menampilkan "Memuat
  waveform…". Gambar dan GIF yang rusak atau terpotong ditolak saat ditambahkan.
- Pengaturan lama yang melewati batas tetap utuh dan dapat dipakai. File pengaturan yang terlalu besar
  untuk dibuka dengan aman (di atas 20 MB atau 20.000 tombol dan langkah) disimpan sebagai
  `config.oversized-….json`, tidak ditimpa.
- Halaman yang banyak tidak lagi menutupi panel di PC atau mendorong tombol Stop keluar layar di HP:
  di atas 10 halaman, HP menampilkan nomor halaman sebagai pengganti titik.
- Versi OBS kini tampil di Pengaturan dan di status OBS; sebelumnya tidak pernah terbaca.
- Petunjuk pemasangan APK di README mengikuti panduan Google terbaru tentang verifikasi developer.
- APK tidak perlu dipasang ulang.

## 0.1.26 — 22 Desember 2026 (perbaikan pemindai QR di Android)

- App Android: tombol **Pindai kode QR** tidak lagi menutup aplikasi ("Fastream Deck terus
  berhenti"). Semua APK sebelumnya kekurangan satu komponen yang dibutuhkan pemindai, sehingga
  pairing hanya bisa dilakukan dengan menempel tautan.
- App Android: contoh tautan di layar Hubungkan ke PC mengikuti bentuk tautan yang sekarang
  (`/#t=`).
- **APK perlu dipasang ulang** (langsung di atas versi lama; pairing tetap tersimpan).

## 0.1.25 — 21 Desember 2026 (pembaruan otomatis)

- Pembaruan otomatis dari GitHub Releases: Fastream Deck memeriksa versi baru 20 detik setelah
  dibuka dan setiap 4 jam, mengunduhnya di latar belakang, lalu menampilkan tombol **Pembaruan siap**
  di bilah atas. **Mulai ulang & perbarui** (Pengaturan → Pembaruan, atau menu tray) memasangnya
  sekarang; jika tidak, pembaruan dipasang saat aplikasi ditutup. Aplikasi tidak pernah memulai
  ulang sendiri.
- Pengaturan → Pembaruan: status pemeriksaan terakhir dan tombol **Periksa pembaruan**.
- Nama installer sekarang `Fastream-Deck-Setup-<versi>.exe` (tanpa spasi).
- Versi 0.1.24 dan sebelumnya perlu dipasang manual sekali ke versi ini.
- APK tidak perlu dipasang ulang.

## 0.1.24 — 21 Desember 2026

- Notifikasi Windows (ponsel baru terhubung, alamat IP PC berubah, pemberitahuan pengaturan) kini
  berjudul Fastream Deck; sebelumnya masih Tekan.
- Versi development memakai ID aplikasi sendiri, sehingga tidak lagi membuat ikon taskbar aplikasi
  yang terpasang berubah menjadi ikon Electron.
- APK tidak perlu dipasang ulang.

## 0.1.23 — 21 Desember 2026 (rilis publik pertama)

- Rilis pertama di GitHub. Kode berlisensi MIT.
- Lisensi pihak ketiga disertakan: `THIRD-PARTY-NOTICES.md` di folder instalasi, dan di dalam APK.
  APK perlu dipasang ulang (hanya berisi file lisensi baru).

## 0.1.22 — 21 Desember 2026 (ganti nama)

- Nama aplikasi berubah dari **Tekan** menjadi **Fastream Deck**: jendela, tray, notifikasi,
  installer, shortcut, halaman HP, dan app Android. APK perlu dipasang ulang (nama app di HP).
- Yang sengaja tetap memakai nama lama supaya update dan pairing aman: folder data
  `%APPDATA%\Tekan`, ID aplikasi `app.tekan.deck` (Windows dan Android), dan data pairing di HP.
- Folder screenshot OBS yang baru: Gambar → Fastream Deck Screenshots (screenshot lama tetap di
  folder Tekan Screenshots).
- Nama file APK sekarang `Fastream-Deck-<versi>.apk`.

## 0.1.21 — 21 Desember 2026 (alat build)

- Alat build diperbarui: vite 8 (Rolldown), electron-vite 6, @vitejs/plugin-react 6. Tidak ada
  perubahan fitur; APK tidak perlu dipasang ulang.
- Kerentanan alat build turun dari 16 menjadi 13; yang kritis (vite) sudah hilang. Sisanya ada di
  electron-builder dan baru bisa diperbaiki di electron-builder 27 (masih alpha).

## 0.1.20 — 21 Desember 2026 (audit release)

- `Tekan.exe` lebih tertutup: tidak bisa dipakai sebagai Node.js, `NODE_OPTIONS` dan `--inspect`
  diabaikan, dan isi paket aplikasinya diperiksa saat dibuka (Electron fuses).
- Installer mencantumkan publisher "Tekan" dan copyright.
- App Android: nomor versi internal memakai rumus baru yang tetap naik sampai patch 999, dan APK
  ditandatangani dengan skema v2 + v3 (kunci bisa dirotasi kalau suatu saat diperlukan).
  APK perlu dipasang ulang.
- Tes otomatis: `npm test` (pairing, server HP, impor audio, penyimpanan pengaturan).
- electron-builder 26.18.1.

## 0.1.19 — 21 Desember 2026 (audit performa APK)

- HP yang app-nya di background, layarnya mati, atau tab browsernya tersembunyi tidak lagi dikirimi
  update setiap detik. Saat kembali, HP langsung mendapat keadaan terbaru.
- PC berhenti mengumpulkan statistik, memantau aplikasi, dan menanyai OBS kalau tidak ada editor
  atau HP yang sedang melihat.

## 0.1.18 — 21 Desember 2026 (audit error handling & recovery)

- Pesan rusak atau terlalu besar dari jaringan tidak lagi memicu error di Tekan; koneksinya saja
  yang ditutup.
- Error tak terduga dicatat ke file log dan diberitahukan sekali, tanpa dialog yang menutupi layar.
- File log di `%APPDATA%\Tekan\logs` (Pengaturan → Buka folder log).
- Gagal menyimpan pengaturan diberitahukan dan dicoba ulang otomatis; `config.json` yang rusak
  dipulihkan dari cadangan dan diberitahukan.
- Layar "terjadi kesalahan" dengan tombol muat ulang di editor dan halaman HP.
- Petunjuk pindai ulang kode QR kalau HP lama terputus.
- Tombol "Buka aplikasi" untuk file `.bat`/`.cmd` dengan argumen kembali berfungsi.
- App Android: tautan tempelan dengan tanda baca di ujung diterima; halaman yang gagal dimuat
  sebagian dicoba ulang otomatis. APK perlu dipasang ulang.

## 0.1.17 — 21 Desember 2026 (audit compatibility)

- App Android tetap tersambung ke PC lewat Wi-Fi tanpa internet; menolak WebView yang terlalu lama.
  APK perlu dipasang ulang.
- Ukuran jendela editor menyesuaikan layar kecil atau skala tampilan besar.
- Peringatan kalau hotkey dikirim ke aplikasi yang berjalan sebagai administrator.
- Tampilan tombol di HP juga benar di browser lama; petunjuk untuk iPhone/Safari.
- Pesan jelas untuk OBS versi 27 ke bawah; WAV ADPCM ditolak saat impor.

## 0.1.16 — 21 Desember 2026 (audit security)

- Kode pairing tidak lagi dikirim lewat jaringan (login memakai tantangan HMAC). APK perlu
  dipasang ulang.
- Editor dan mesin audio berjalan di sandbox Chromium.
- Notifikasi saat ponsel baru terhubung.

## 0.1.15 — 21 Desember 2026

- App Android pertama (`Tekan-0.1.15.apk`): halaman HP layar penuh, pairing lewat kode QR.

## 0.1.0 – 0.1.14 — 20–21 Desember 2026

- Versi awal Tekan, disusul audit UI, bahasa, audio, fungsional & edge case, performa, dan
  stabilitas.
