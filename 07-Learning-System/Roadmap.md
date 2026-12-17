# TRINITY — Peta Jalan Belajar Utama

**Versi:** 2.0 · **Rentang perencanaan:** 24 bulan · **Status:** Peta jalan dinamis

> Tiga jalur, satu sistem belajar. Ini adalah rencana eksplorasi dan pembangunan kompetensi yang fleksibel, bukan tenggat atau janji untuk menguasai semua disiplin.

## 1. Gambaran sistem

| Jalur | Alokasi awal | Hasil utama |
| --- | ---: | --- |
| Keamanan Siber dan Teknologi Informasi | 60% | Fondasi TI yang luas, literasi keamanan, praktikum, dan spesialisasi terpilih. |
| Studi Umum | 20% | Matematika, logika, bahasa Inggris, sains, statistika, dan berpikir kritis. |
| Menggambar dan Seni Visual | 20% | Memulihkan fondasi visual dan mengembangkan keterampilan karakter/ilustrasi. |

Alokasi ini hanya titik awal. Sesuaikan dalam evaluasi mingguan berdasarkan energi, beban, dan kebutuhan proyek saat ini. Sesi yang terlewat tidak menciptakan utang belajar.

Untuk mengubah peta bidang menjadi kurikulum yang dapat ditelusuri, gunakan [Arsitektur Kurikulum](CURRICULUM-ARCHITECTURE.md): prerequisites → intro → core/foundation → applied → elective specialization → capstone → maintenance. Ini pola adaptif, bukan urutan wajib bagi semua track. Lihat [perbandingan OSSU dan adaptasi TRINITY](../08-Roadmaps/OSSU-COMPARISON-AND-TRINITY-IMPROVEMENTS.md) sebelum mengadopsi struktur course degree-style.

## 2. Peta eksplorasi 24 bulan

| Periode | Keamanan Siber dan TI | Studi Umum | Menggambar dan Seni Visual | Bukti |
| --- | --- | --- | --- | --- |
| Bulan 1–3 · Pemulihan fondasi | Dasar komputer, Windows/Linux, Git, dasar Python, pengenalan jaringan | Aritmetika, penyegaran aljabar, logika, membaca teks teknis berbahasa Inggris | Kontrol garis, elips, observasi, bentuk dasar | Inventaris sistem, utilitas Python, latihan subnet, catatan gambar 30 hari |
| Bulan 4–6 · Rekayasa inti TI | Jaringan, administrasi Linux/Windows, pemrograman, algoritma, SQL, web, virtualisasi, kontainer | Fungsi, geometri, dasar matematika diskrit, literasi menulis dan riset | Perspektif, konstruksi 3D, komposisi, nilai gelap-terang, gesture | Lab jaringan terisolasi, aplikasi berbasis basis data, studi perspektif |
| Bulan 7–9 · Fondasi keamanan | Prinsip keamanan, pemodelan ancaman, autentikasi/otorisasi, konsep kriptografi, pengelolaan kerentanan, keamanan web/jaringan | Teori bilangan, aritmetika modular, dasar peluang/statistika | Proporsi figur, gesture, anatomi sederhana, konstruksi kepala | Model ancaman, tinjauan konfigurasi aman, catatan aritmetika modular, studi figur |
| Bulan 10–12 · Keamanan defensif dan aplikasi | Log, pemantauan, konsep SIEM, respons insiden, aturan deteksi, pemrograman aman, OWASP, dasar forensik | Statistika, penulisan teknis, evaluasi sumber secara kritis | Fitur wajah, ekspresi, rambut, pakaian, alur kerja digital | Lab pemantauan lokal, laporan insiden, latihan pemrograman aman, studi karakter |
| Bulan 13–18 · Infrastruktur dan rekayasa | Fondasi komputasi awan, IAM, layanan direktori, DevSecOps, CI/CD, keamanan kontainer, otomasi, intelijen ancaman | Aljabar linear dan kalkulus jika berguna, peluang lebih mendalam, sains/ekonomi pilihan | Warna, pencahayaan, material, rendering, penceritaan visual | Lab infrastruktur yang diperkuat, pipeline keamanan, studi ilustrasi selesai |
| Bulan 19–24 · Spesialisasi dan portofolio | Pilih satu atau dua cabang setelah mencoba fondasi: Blue Team, AppSec, Cloud, DFIR, pengujian penetrasi berizin, rekayasa keamanan, atau jalur lain yang beralasan | Lanjutkan matematika menuju kriptografi atau arah STEM lain; perkuat menulis dan riset | Desain karakter, lembar referensi, portofolio, persiapan produksi avatar jika dipilih | Satu atau dua proyek substansial, laporan teknis, portofolio gambar |

Urutan ini sengaja dibuat luas pada awalnya. Jangan mencoba semua cabang sekaligus. Topik tingkat lanjut seperti analisis malware, rekayasa balik, pengembangan eksploit, keamanan OT, dan keamanan AI/ML merupakan spesialisasi opsional dengan prasyarat masing-masing.

## 3. Peta kompetensi Keamanan Siber dan TI

### Fondasi inti

1. Perangkat keras dan arsitektur komputer: CPU, memori, penyimpanan, proses, hak akses, proses boot.
2. Sistem operasi: Windows, Linux, sistem berkas, pengguna, izin, layanan, log.
3. Jaringan: TCP/IP, Ethernet, pengalamatan, subnetting, routing, DNS, DHCP, HTTP(S), TLS.
4. Pemrograman: Python, skrip shell, dasar C dan JavaScript jika relevan.
5. Rekayasa perangkat lunak: Git, pengujian, debugging, API, basis data, pengembangan aman.
6. Infrastruktur: virtualisasi, kontainer, identitas, konsep cloud, pencadangan, pemantauan.
7. Fondasi keamanan: kerahasiaan, integritas, ketersediaan, pemodelan ancaman, risiko, kontrol, privasi, konsep kriptografi.

### Cabang keamanan yang perlu dikenal

| Cabang | Ruang lingkup |
| --- | --- |
| Blue Team / Operasi Keamanan | Pemantauan, triase, penguatan sistem, investigasi, respons |
| SOC / SIEM / Rekayasa Deteksi | Pipeline kejadian, korelasi, mutu peringatan, pengujian deteksi |
| Keamanan Jaringan | Kontrol jaringan, segmentasi, IDS/IPS, analisis protokol |
| Keamanan Endpoint / Sistem | Penguatan OS, telemetri endpoint, konfigurasi, pembaruan |
| Keamanan Aplikasi | Desain aman, tinjauan kode, keamanan web/API, pengujian |
| Pengujian Penetrasi / Red Team | Penilaian berizin, simulasi lawan, pelaporan |
| Forensik Digital dan Respons Insiden | Pengambilan, penjagaan, analisis bukti, penanganan insiden |
| Intelijen Ancaman / Threat Hunting | Riset, analisis intelijen, pencarian ancaman berbasis hipotesis |
| Keamanan Cloud | Identitas cloud, jaringan, beban kerja, konfigurasi, pemantauan |
| DevSecOps / Keamanan Produk | SDLC aman, CI/CD, rantai pasok, keamanan kontainer dan infrastruktur |
| Manajemen Identitas dan Akses | Autentikasi, otorisasi, federasi, akses istimewa |
| Rekayasa Kriptografi | Penggunaan primitif, protokol, dan pengelolaan kunci kriptografi secara benar |
| Analisis Malware / Rekayasa Balik | Analisis statis/dinamis, debugging, biner, dan internal OS |
| Riset Kerentanan | Analisis akar masalah, perbaikan aman, pengungkapan terkoordinasi |
| GRC / Arsitektur Keamanan / Privasi | Tata kelola, risiko, kepatuhan, arsitektur, perlindungan data |
| Keamanan Seluler | Keamanan aplikasi dan platform Android/iOS |
| Keamanan IoT / Embedded / OT | Firmware, perangkat, protokol industri, batasan keselamatan |
| Keamanan AI/ML | Keamanan dan ketahanan sistem berbasis pembelajaran mesin; cabang spesialis opsional |

Ini adalah peta bidang, bukan daftar tugas wajib. Seseorang dapat bekerja di bidang keamanan tanpa menjadi ahli di setiap cabang.

## 4. Kurikulum Studi Umum

### Urutan matematika

1. Aritmetika, pecahan, rasio, persentase, pangkat, akar, logaritma.
2. Aljabar, persamaan, pertidaksamaan, fungsi, grafik.
3. Geometri dan trigonometri.
4. Logika, himpunan, relasi, pembuktian, aljabar Boolean.
5. Matematika diskrit dan kombinatorika.
6. Peluang dan statistika.
7. Teori bilangan: bilangan prima, keterbagian, FPB, algoritma Euclid.
8. Aritmetika modular, kekongruenan, invers.
9. Aljabar linear dan kalkulus untuk STEM dan pengolahan data yang lebih luas.
10. Aljabar abstrak dan medan hingga jika dibutuhkan untuk kriptografi tingkat lanjut.

Jalur kriptografi: aritmetika → aljabar → logika/matematika diskrit → teori bilangan → aritmetika modular → peluang → aljabar abstrak/medan hingga → protokol dan konsep implementasi kriptografi. Gunakan pustaka kriptografi yang sudah mapan dalam sistem nyata; jangan menciptakan kriptografi produksi sendiri.

### Bidang pengetahuan lainnya

- Bahasa Inggris: membaca teks teknis, kosakata, mendengarkan, menulis, berbicara.
- Bahasa Indonesia: menjelaskan, berargumentasi, membuat laporan, dan menulis teknis dengan jelas.
- Literasi ilmiah: metode ilmiah, pengukuran, ketidakpastian, dan bukti.
- Fisika: mekanika, listrik, gelombang, dan elektronika sesuai kebutuhan.
- Kimia dan biologi: literasi sains dasar.
- Statistika dan berpikir kritis: pengambilan sampel, bias, korelasi, sebab-akibat, ketidakpastian.
- Ekonomi dan keuangan pribadi: anggaran, bunga, inflasi, pajak, dan risiko.
- Sejarah, kewarganegaraan, hukum, etika, komunikasi, dan keterampilan hidup praktis.

Utamakan matematika, bahasa Inggris, dan literasi riset terlebih dahulu. Tambahkan mata pelajaran lain berdasarkan minat dan kebutuhan praktik.

## 5. Kurikulum Menggambar dan Seni Visual

1. Observasi, keyakinan dalam membuat garis, elips, dan koordinasi mata-tangan.
2. Bentuk dasar dan bentuk 3D: kotak, silinder, bola, rotasi.
3. Perspektif, komposisi, dan pemahaman ruang.
4. Cahaya, bayangan, pengelompokan nilai gelap-terang, dan observasi material.
5. Gesture, proporsi figur, dan anatomi sederhana.
6. Konstruksi kepala, fitur wajah, ekspresi, rambut, dan pakaian.
7. Teori warna, melukis digital, rendering, dan hierarki visual.
8. Desain karakter, siluet, bahasa bentuk, kostum, dan lembar referensi.
9. Pengembangan portofolio dan arah visual pribadi.

Jangan terburu-buru masuk ke desain karakter sebelum berlatih konstruksi dan observasi. Simpan karya bertanggal agar perkembangan dapat dibandingkan secara jujur.

## 6. Proyek dan bukti praktik

| Proyek | Kompetensi yang dilatih | Bukti |
| --- | --- | --- |
| Inventaris TI rumah dan peta jaringan | Perangkat keras, OS, jaringan, dokumentasi | Inventaris, topologi, catatan konfigurasi |
| Penganalisis log Python | Python, berkas, parsing, pengujian | Kode sumber, kasus uji, contoh keluaran |
| Lab jaringan dan Linux terisolasi | Administrasi, routing, penguatan sistem | Penyiapan yang dapat diulang dan laporan validasi |
| Lab pemantauan keamanan lokal | Log, deteksi, triase, pelaporan | Kejadian sintetis/lab, aturan deteksi, laporan insiden |
| Aplikasi web aman | Pemrograman, basis data, autentikasi, keamanan aplikasi | Model ancaman, pengujian, catatan perbaikan |
| Buku catatan kriptografi | Teori bilangan, aritmetika modular, pemrograman | Soal terselesaikan dan demonstrasi pustaka yang aman |
| Dasbor dan komunikasi visual | Data, statistika, desain antarmuka | Dasbor, alasan pemilihan grafik, catatan kemudahan penggunaan |
| Portofolio gambar | Observasi, bentuk, anatomi, desain | Studi bertanggal dan lembar referensi akhir |

Simpan kode sumber proyek besar dan spesifikasi privat di repositori masing-masing. Repositori pembelajaran ini sebaiknya menautkan artefak pembelajaran publik tanpa membocorkan detail proyek privat.

## 7. Ritme mingguan

Contoh minggu belajar 12–14 jam:

- Keamanan Siber dan TI: sekitar 7–8 jam.
- Studi Umum: sekitar 2–3 jam.
- Menggambar: sekitar 2–3 jam.
- Evaluasi dan dokumentasi: dimasukkan ke alokasi di atas atau dilakukan dalam sesi mingguan singkat.

Gunakan sesi fokus daripada memaksakan ketiga jalur setiap hari. Sisihkan satu evaluasi mingguan untuk menyesuaikan beban minggu berikutnya.

## 8. Penilaian

Gunakan skala kompetensi 0–4:

| Skor | Arti |
| ---: | --- |
| 0 | Belum dicoba |
| 1 | Mengenali istilah tetapi belum dapat menjelaskan atau melakukan |
| 2 | Dapat melakukan dengan banyak arahan |
| 3 | Dapat melakukan secara mandiri dan menjelaskan alasan |
| 4 | Dapat menyesuaikan, memecahkan masalah, dan mengevaluasi kompromi |

Sebuah topik siap dilanjutkan ketika hasil belajar yang diwajibkan sudah dibuktikan, biasanya pada tingkat 3. Lampirkan bukti: kode, catatan praktikum, soal yang diselesaikan, laporan, diagram, atau gambar bertanggal.

Gunakan [Pengulangan Berkala](Spaced-Repetition.md) dan [Evaluasi Mingguan](Weekly-Review.md) untuk meninjau pengetahuan.

## 9. Aturan sumber dan keselamatan

Gunakan [Katalog Sumber Belajar Gratis dan Sumber Terbuka](../05-Resources/RESOURCE-CATALOG.md) sebagai indeks awal. Akses gratis tidak selalu berarti sumber terbuka; periksa lisensi perangkat lunak dan materi belajar secara terpisah.

Semua pengujian keamanan harus dilakukan pada sistem milik sendiri atau laboratorium yang secara eksplisit memberikan izin. Isolasi sistem rentan dan dokumentasikan ruang lingkup, pembersihan, serta keterbatasan.

## 10. Dokumen sistem terkait

- [Kontrak Kerja Agen AI](../00-System/TRINITY-AI-Agent-Contract.md)
- [Peta Ketergantungan Kompetensi](../08-Roadmaps/COMPETENCY-DEPENDENCY-GRAPH.md)
- [Katalog Sumber Belajar](../05-Resources/RESOURCE-CATALOG.md)
- [Panduan Pengguna Second Brain](Second-Brain-User-Guide.md)
- [Pengulangan Berkala](Spaced-Repetition.md)
- [Evaluasi Mingguan](Weekly-Review.md)
