# PILOT-01 — Jaringan Rumah: Pahami, Gambar, Jelaskan

**Jalur:** Keamanan Siber & TI + Studi Umum + Menggambar & Seni Visual  
**Tingkat:** Pemula / mengaktifkan kembali kemampuan  
**Durasi:** 2 minggu  
**Perkiraan waktu:** 3–4 jam total, dibagi menjadi sesi pendek  
**Biaya:** Rp0; tidak perlu perangkat, langganan, atau API baru  
**Status:** Contoh untuk ditinjau pemilik — belum dikerjakan oleh peserta

> **Misi:** Pahami bagian dasar jaringan rumah, gambar hubungan antarperangkat, lalu jelaskan hasilnya dengan bahasa sendiri.

---

## 1. Mengapa modul ini dibuat?

Kita menggunakan Wi-Fi setiap hari, tetapi sering tidak tahu apa yang terjadi antara ponsel, router, dan internet. Modul ini memakai hal yang dekat dengan kehidupan sehari-hari untuk membangun pemahaman teknis.

Target dua minggu ini bukan menjadikanmu teknisi jaringan profesional. Targetnya adalah menghasilkan bukti kecil bahwa kamu mampu mengamati, memahami, menjelaskan, dan mendokumentasikan sebuah sistem.

Modul ini menguji apakah TRINITY dapat menggabungkan:
- materi teknis tanpa menenggelamkan pemula dalam istilah;
- matematika sederhana dan penalaran;
- menggambar sebagai kemampuan inti;
- hasil praktik yang berpotensi menjadi contoh portofolio dukungan TI;
- ritme belajar yang menghargai keterbatasan waktu, biaya, dan energi.

## 2. Hasil belajar

Setelah modul selesai, kamu diharapkan mampu:

1. Menjelaskan dengan bahasa sehari-hari apa itu jaringan rumah.
2. Mengenali peran router, perangkat pengguna, Wi-Fi, dan layanan internet.
3. Membedakan jaringan lokal (di dalam rumah) dengan internet yang lebih luas.
4. Menggambar peta jaringan sederhana dengan legenda dan hubungan yang jelas.
5. Menulis laporan pengamatan singkat yang menjaga privasi.
6. Menjelaskan batas peta: apa yang terlihat dan apa yang belum dapat dibuktikan.

**Ukuran keberhasilan:** orang lain yang juga pemula dapat memahami gambar dan penjelasanmu. Kamu juga jujur mencatat bagian yang belum dipahami.

## 3. Prasyarat dan alat

### Yang diperlukan
- Ponsel atau komputer yang terhubung ke jaringan rumah.
- Kertas dan pensil, atau aplikasi menggambar yang sudah tersedia.
- Waktu sekitar 25–40 menit per sesi.
- Izin dari pemilik atau penanggung jawab jaringan sebelum mengamati pengaturannya.

### Yang tidak diperlukan
- Membeli router, switch, kursus, atau buku.
- Memasang Wireshark, Kali Linux, atau alat pemindaian jaringan.
- Mengubah konfigurasi router.
- Memahami subnetting, terminal, atau istilah keamanan siber.

### Keselamatan dan privasi
- Amati hanya jaringan milik sendiri atau jaringan yang penggunaannya sudah diizinkan.
- Jangan menebak, menguji, atau membagikan kata sandi Wi-Fi.
- Jangan memublikasikan nama Wi-Fi (SSID), kata sandi, IP publik, alamat MAC, alamat rumah, halaman admin router, atau tangkapan layar yang belum disamarkan.
- Jangan memindai perangkat atau jaringan milik orang lain.
- Jika tidak yakin suatu pengamatan diizinkan, berhenti dan minta izin.
- Simpan peta lengkap secara pribadi. Untuk portofolio, gunakan label umum seperti Router A dan Perangkat 1.

## 4. Kosakata — bahasa sederhana terlebih dahulu

| Istilah | Penjelasan sederhana | Analogi |
|---|---|---|
| Jaringan (network) | Perangkat yang saling terhubung agar dapat berkomunikasi | Sekumpulan tempat yang dihubungkan jalan |
| Perangkat pengguna (client) | Ponsel, laptop, TV, atau perangkat yang memakai jaringan | Rumah atau tujuan |
| Router | Perangkat yang membantu mengarahkan lalu lintas data antarjaringan | Persimpangan lalu lintas |
| Wi-Fi | Cara nirkabel untuk menghubungkan perangkat ke jaringan lokal | Jalan tanpa kabel menuju router |
| Jaringan lokal (LAN) | Perangkat dan hubungan dalam satu lingkungan lokal | Jalan di dalam satu lingkungan |
| Internet | Jaringan sangat besar yang menghubungkan banyak jaringan | Dunia di luar lingkungan |
| Penyedia internet (ISP) | Perusahaan yang menyediakan koneksi internet | Pihak yang menyediakan jalan keluar |
| Peta jaringan | Gambar yang menunjukkan perangkat dan hubungan koneksinya | Peta jalan sederhana |

Analogi hanya alat bantu awal, bukan definisi teknis yang sempurna. Coba jelaskan juga bagian mana dari analogi tersebut yang tidak sepenuhnya tepat.

## 5. Sumber belajar gratis

Pilih satu sumber utama. Jangan membuka semua tautan sekaligus.

| Sumber | Kegunaan | Catatan akses |
|---|---|---|
| [Cisco Skills for All](https://skillsforall.com/) | Cari materi pengantar jaringan atau jalur Networking Basics untuk pemula | Materi belajar gratis; mungkin memerlukan akun; ketersediaan dapat berubah |
| [Drawabox](https://drawabox.com/) | Latihan tambahan mengendalikan garis dan membangun bentuk sederhana | Materi inti gratis; ada dukungan berbayar |
| [Katalog Sumber TRINITY](../../../05-Resources/RESOURCE-CATALOG.md) | Melihat sumber dan memahami perbedaan gratis dengan open-source | Dokumen internal repositori |

Jika materi tidak tersedia, meminta pembayaran, atau terlalu teknis, jangan dipaksakan. Gunakan tabel kosakata dan langkah praktik dalam modul ini, lalu catat kendalanya untuk ditinjau.

## 6. Rencana dua minggu

Jadwal ini saran, bukan aturan kaku. Sesuaikan dengan kuliah, seleksi, tugas, tidur, dan pemulihan. Jika satu sesi terlewat, lanjutkan dari langkah yang belum selesai. Tidak ada utang belajar.

### Minggu 1 — Memahami dan mengamati

#### Sesi 1: Pahami gambaran besarnya (25–35 menit)

**Mulai (5 menit)**
- Buka modul ini.
- Tulis satu pertanyaan: "Saat aku membuka situs dari ponsel, perangkat atau layanan apa yang membantu ponsel mencapai situs itu?"
- Jangan buru-buru mencari jawaban lengkap.

**Belajar (10–15 menit)**
- Baca tabel kosakata.
- Gunakan satu bagian pengantar dari Cisco Skills for All jika materinya mudah diakses dan dipahami.
- Tulis satu kalimat dengan bahasamu sendiri untuk menjelaskan router, Wi-Fi, dan internet.

**Periksa pemahaman (5–10 menit)**
- Jelaskan perbedaan Wi-Fi dan internet tanpa membaca tabel.
- Jika belum jelas, tandai istilah yang membingungkan. Jangan menyalin definisi yang lebih panjang.

**Bukti:** tiga penjelasan singkat dan satu pertanyaan yang masih terbuka.

#### Sesi 2: Amati jaringan rumah (25–35 menit)

**Sebelum mengamati**
- Pastikan sudah mendapat izin.
- Catat jenis perangkat saja, misalnya satu ponsel, satu laptop, satu TV pintar. Jangan mencatat nomor seri atau identitas perangkat.

**Amati**
- Kenali router atau titik akses Wi-Fi jika terlihat.
- Amati jenis perangkat yang terhubung secara nirkabel dan yang memakai kabel, jika ada.
- Jika modem dan router berada dalam satu perangkat, catat sebagai perangkat gabungan. Jangan menebak bagian dalamnya.

**Pikirkan**
- Hitung jenis perangkat yang diamati.
- Kelompokkan koneksi menjadi nirkabel dan kabel.
- Pisahkan hal yang benar-benar terlihat dari hal yang hanya kamu duga.

**Bukti:** daftar jenis perangkat yang disimpan pribadi, satu pengamatan, dan satu hal yang belum pasti.

### Minggu 2 — Menggambar, menjelaskan, dan mengevaluasi

#### Sesi 3: Gambar peta jaringan (30–40 menit)

Gunakan kertas dan pensil terlebih dahulu. Menggambar digital boleh, tetapi tidak wajib.

**Elemen minimum**
- Satu simbol internet/ISP atau label koneksi dari luar.
- Satu router atau modem-router gabungan.
- Dua atau lebih label perangkat umum jika memang ada.
- Garis hubungan yang menunjukkan jenis koneksi hanya jika diketahui.
- Legenda kecil yang menjelaskan simbol dan jenis garis.

**Langkah menggambar**
1. Gambar router sebagai bentuk utama.
2. Letakkan perangkat yang terhubung di sekelilingnya.
3. Hubungkan perangkat dengan router.
4. Gunakan garis utuh untuk kabel dan garis putus-putus untuk Wi-Fi hanya jika sesuai pengamatan.
5. Tambahkan legenda dan judul.
6. Periksa apakah pemula lain dapat memahami peta dalam 30 detik.

Jangan mengejar gambar yang indah. Tujuannya melatih pengamatan, kejelasan garis, penataan ruang, dan komunikasi visual.

**Bukti:** satu gambar kasar bertanggal dan satu versi yang diperbaiki.

#### Sesi 4: Tulis dan jelaskan (30–40 menit)

Buat laporan satu halaman memakai templat di bawah.

Lalu jelaskan selama 60–90 detik, secara lisan atau tertulis:
- Apa saja yang terhubung?
- Apa peran router dalam peta sederhana ini?
- Koneksi mana yang memakai Wi-Fi atau kabel?
- Informasi apa yang belum diketahui?
- Apa yang akan diperiksa terlebih dahulu jika satu perangkat tidak bisa terhubung?

Jangan mendiagnosis gangguan nyata tanpa bukti. Jawaban "aku belum tahu" adalah jawaban teknis yang sah.

**Bukti:** laporan aman untuk privasi, penjelasan dengan bahasa sendiri, dan daftar pertanyaan tersisa.

## 7. Hasil mini-project — Peta Jaringan Rumah dan Catatan Dukungan

Hasil akhir terdiri dari:

1. **Peta jaringan:** hanya menggunakan label umum.
2. **Catatan pengamatan:** hal yang benar-benar terlihat.
3. **Penjelasan sederhana:** 100–200 kata.
4. **Alur berpikir pemecahan masalah:** tiga pertanyaan awal yang aman, bukan pengujian invasif.
5. **Batas pengamatan:** hal yang tidak diperiksa atau belum dapat dibuktikan.

### Templat laporan

#### Laporan Pengamatan Jaringan Rumah

- **Tanggal:**
- **Ruang lingkup:** Jaringan sendiri / jaringan yang diamati dengan izin
- **Tujuan:** Latihan belajar pemula
- **Jenis perangkat yang diamati:**
- **Jenis koneksi:** Nirkabel / Kabel / Belum diketahui
- **Nama berkas peta jaringan:**
- **Hal yang sekarang kupahami:**
- **Hal yang belum jelas:**
- **Batas pengamatan:**
- **Pemeriksaan privasi selesai:** Ya / Tidak

#### Tiga pertanyaan awal yang aman saat koneksi bermasalah

1. Apakah perangkat terhubung ke jaringan Wi-Fi yang dimaksud?
2. Apakah masalah terjadi pada satu perangkat atau beberapa perangkat?
3. Apakah router menampilkan peringatan koneksi yang jelas, tanpa mengubah pengaturannya?

Pertanyaan ini hanya langkah pengamatan awal, bukan prosedur pemecahan masalah yang lengkap.

## 8. Latihan menggambar — bagian inti modul

Selesaikan dua sesi menggambar singkat, masing-masing 10–15 menit:

- **Gambar A:** latihan garis lurus, kotak sederhana, dan lingkaran di kertas.
- **Gambar B:** gambar ulang peta jaringan dengan jarak, label, dan legenda yang lebih jelas.

Simpan kedua versi. Gambar pertama menjadi titik awal; gambar kedua menunjukkan proses revisi. Jangan menilai kemajuan hanya dari keindahan. Nilai apakah gambar kedua lebih mudah dipahami.

Sumber tambahan: [Drawabox](https://drawabox.com/). Tidak perlu menamatkan seluruh rangkaian pelajarannya dalam pilot ini.

## 9. Protokol fokus dan energi

Bagian ini dirancang untuk mengurangi hambatan saat memulai. Ini bukan diagnosis atau pengganti penanganan kesehatan.

### Mulai lima menit

Jika sulit memulai:
1. Buka berkas ini.
2. Pasang pengatur waktu lima menit.
3. Baca satu istilah atau tulis satu label.
4. Setelah lima menit, pilih lanjut atau berhenti.

Memulai adalah target minimum yang sah pada hari berenergi rendah.

### Metode sesi pendek

- Belajar 20–25 menit.
- Istirahat 5 menit.
- Tampilkan hanya tugas yang sedang dikerjakan.
- Berhenti setelah sesi yang direncanakan. Jangan menambah beban untuk membayar sesi yang terlewat.

### Kondisi energi

| Kondisi | Misi |
|---|---|
| Hijau — energi cukup | Selesaikan satu sesi; sesi pendek kedua opsional jika waktu memungkinkan |
| Kuning — energi biasa | Kerjakan langkah terkecil yang berguna selama 10–20 menit |
| Merah — energi rendah | Mulai lima menit atau istirahat; tidak ada hukuman dan tidak ada utang |

Jika lelah atau lemas berlangsung terus-menerus, memburuk, atau mengganggu aktivitas sehari-hari, hentikan sementara rencana latihan dan cari saran kesehatan yang sesuai. Jangan menjadikan olahraga sebagai hukuman.

## 10. Disiplin sipil — format misi

Gunakan ritme operasional yang tenang:

1. **Briefing:** Apa satu tujuan hari ini?
2. **Persiapan:** Buka hanya sumber dan alat yang diperlukan.
3. **Pelaksanaan:** Kerjakan tugas terkecil yang sudah didefinisikan.
4. **SITREP:** Catat apa yang terjadi, apa yang diketahui, dan apa yang menghambat.
5. **AAR (evaluasi setelah kegiatan):** Apa yang berhasil? Apa yang membingungkan? Apa yang perlu diubah?
6. **Pemulihan:** Tutup sesi dan kembali ke kehidupan sehari-hari.

Tidak ada penghinaan, hukuman, olahraga paksa, pengurangan waktu tidur, atau kewajiban mengejar sesi yang tertinggal. Istirahat dan keselamatan adalah bagian dari kesiapan.

## 11. Hubungan dengan penghasilan dan karier

Mini-project ini melatih perilaku awal dukungan TI:
- mengamati sebelum mengubah pengaturan;
- memisahkan fakta dan asumsi;
- mendokumentasikan sistem dengan jelas;
- menjelaskan konsep teknis dalam bahasa biasa;
- menjaga privasi pengguna.

Laporan yang sudah disamarkan dapat menjadi satu contoh kecil portofolio setelah ditinjau. Namun, hasil ini **belum membuktikan kesiapan kerja**, kompetensi teknisi jaringan profesional, atau jaminan memperoleh penghasilan. Portofolio yang lebih kuat membutuhkan beberapa kasus pemecahan masalah, latihan lab yang aman, masukan, dan bukti kemampuan mandiri.

Tidak perlu membeli apa pun. Jangan mengeluarkan uang untuk sertifikat, API, atau perangkat demi modul ini.

## 12. Penilaian — tunjukkan pemahaman, bukan sekadar konsumsi materi

Beri nilai 0–4 untuk setiap kompetensi.

| Kompetensi | Bukti | Nilai |
|---|---|---|
| Menjelaskan jaringan, router, Wi-Fi, dan internet dengan bahasa sendiri | Penjelasan 60–90 detik | |
| Membedakan fakta pengamatan dan asumsi | Catatan pengamatan | |
| Menggambar peta jaringan yang mudah dibaca | Gambar bertanggal dan revisi | |
| Menyebutkan pertanyaan awal yang aman saat koneksi bermasalah | Catatan dukungan | |
| Mengenali batas pengamatan dan risiko privasi | Daftar pemeriksaan | |

### Rubrik 0–4

| Nilai | Arti |
|---:|---|
| 0 | Belum dicoba |
| 1 | Mengenali istilah, tetapi belum bisa menjelaskan atau mempraktikkan |
| 2 | Dapat menyelesaikan dengan banyak panduan |
| 3 | Dapat menyelesaikan sendiri dan menjelaskan alasannya |
| 4 | Dapat menyesuaikan metode, mengenali kasus khusus, dan menilai pilihan |

Nilai 2 adalah bukti belajar yang berguna untuk percobaan pertama. Targetkan nilai 3 sebelum menyatakan kompetensi inti sudah dapat dilakukan secara mandiri. Nilai 4 tidak wajib untuk modul pemula ini.

## 13. Latihan mengingat kembali

Jawab tanpa membuka modul:

1. Apakah Wi-Fi sama dengan internet? Jelaskan.
2. Apa peran router dalam gambaran sederhana ini?
3. Apa perbedaan fakta pengamatan dan asumsi?
4. Mengapa peta untuk portofolio publik harus memakai label umum?
5. Sebutkan satu hal yang tidak dapat dibuktikan oleh peta ini.

Jadwal pengulangan yang disarankan: setelah sesi, sekitar 1 hari, 7 hari, dan 30 hari. Jika jawaban salah, pelajari kembali konsep itu saja lalu coba lagi.

## 14. Evaluasi akhir

Catat hasil berikut:

- **Sesi yang dicoba:**
- **Waktu yang benar-benar digunakan:**
- **Tautan atau nama berkas hasil:**
- **Konsep yang paling dikuasai:**
- **Konsep yang paling membingungkan:**
- **Perbandingan hasil gambar:**
- **Kesesuaian beban:** Terlalu ringan / Pas / Terlalu berat
- **Kesesuaian sumber:** Jelas / Terlalu teknis / Tidak dapat diakses / Berbayar
- **Hal yang sekarang dapat kujelaskan atau lakukan tanpa bantuan:**
- **Hal yang masih membutuhkan panduan:**
- **Langkah berikutnya:** Ulangi / Revisi / Lanjut / Jeda

### Gerbang tinjauan pemilik

Jangan tandai pilot ini diterima sebelum pemilik meninjau:
- kejelasan bahasa dan tingkat kesulitan;
- ketepatan perkiraan waktu;
- beban bersama kuliah dan persiapan seleksi;
- integrasi latihan menggambar;
- kegunaan hubungan dengan portofolio/penghasilan;
- kemudahan akses sumber;
- keselamatan dan privasi;
- kemampuan Mika membimbing tanpa mengambil alih kendali.

**Status saat ini: BELUM DIJALANKAN — CONTOH UNTUK DITINJAU.**
