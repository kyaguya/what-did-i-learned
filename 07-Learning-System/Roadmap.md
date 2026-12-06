# Roadmap Belajar Mandiri Rekayasa Keamanan Siber

> **Tujuan:** membangun fondasi sistem, jaringan, keamanan siber, dan
> kemampuan rekayasa secara bertahap; menghubungkan pembelajaran
> akademik dengan praktik, mini-project, dan proyek kampus.

-   **Horizon:** estimasi 8--14 bulan
-   **Waktu belajar:** 2--3 jam per hari, sekitar 15--20 jam per minggu
-   **Rasio awal:** 80% praktik dan 20% teori
-   **Prinsip:** pahami konsep, praktikkan, dokumentasikan, lalu uji
    kembali

Roadmap ini adalah peta belajar mandiri, bukan jadwal kaku atau
pengganti kurikulum resmi. Durasi tiap fase dapat berubah mengikuti
kalender kuliah, PBL, tingkat kesulitan, dan hasil evaluasi.

## 1. Cara membaca roadmap

Setiap fase memiliki lima unsur:

1.  **Cakupan:** topik dan mata kuliah yang berkaitan.
2.  **Target kemampuan:** hal yang seharusnya bisa dilakukan, bukan
    sekadar dibaca.
3.  **Praktik:** lab, latihan, atau mini-project untuk membuktikan
    pemahaman.
4.  **Bukti belajar:** catatan, konfigurasi, kode, diagram, atau
    laporan.
5.  **Exit criteria:** syarat sebelum berpindah atau memperluas fokus.

Jangan menganggap fase selesai hanya karena durasi telah habis. Gunakan
bukti praktik dan kemampuan menjelaskan konsep sebagai indikator.

## 2. Peta fase pembelajaran

  ---------------------------------------------------------------------------
  Fase             Cakupan                       Estimasi Fokus dan sumber
                   kurikulum                              latihan
  ---------------- ---------------- --------------------- -------------------
  **1 --- Fondasi  Administrasi                2--3 bulan Linux terminal
  Sistem &         Sistem Komputer,                       (OverTheWire:
  Jaringan**       Jaringan                               Bandit), TCP/IP,
                   Komputer, Dasar                        routing, switching
                   Windows,                               (Cisco Networking
                   Interkoneksi                           Academy), layanan
                   Jaringan                               dan hardening dasar
                                                          Windows/Linux

  **2 ---          SOC Essential,              2--3 bulan Analisis log dan
  Defensive        Pertahanan                             investigasi insiden
  Security &       Jaringan, Dasar                        (LetsDefend, Blue
  DevOps**         Web, DevOps,                           Team Labs Online),
                   DevSecOps,                             firewall, IDS,
                   Keamanan Basis                         Docker, keamanan
                   Data                                   CI/CD

  **3 ---          Pengujian                   3--4 bulan OWASP Top 10
  Offensive        Aplikasi Web,                          (PortSwigger Web
  Security**       Peretasan Etis,                        Security Academy),
                   Keamanan                               lab jaringan/sistem
                   Perangkat                              (TryHackMe, Hack
                   Bergerak,                              The Box), IAM dan
                   Keamanan Cloud                         dasar keamanan
                                                          aplikasi mobile

  **4 ---          Forensik                    2--4 bulan Akuisisi bukti
  Forensik, IoT &  Digital,                               digital, analisis
  AI**             Keamanan IoT, AI                       memori/disk,
                   untuk Keamanan                         keamanan
                   Siber, Audit &                         firmware/protokol
                   ISO 27001                              IoT, ML untuk
                                                          deteksi anomali,
                                                          NIST, ISO 27001, UU
                                                          PDP
  ---------------------------------------------------------------------------

**Catatan durasi:** total rentang fase jika dijumlahkan adalah sekitar
9--14 bulan. Estimasi 8--14 bulan dapat dipakai sebagai horizon
perencanaan yang fleksibel, bukan janji penyelesaian. Sisakan ruang
untuk jeda, pengulangan, dan beban akademik.

## 3. Target dan praktik per fase

### Fase 1 --- Fondasi Sistem & Jaringan

**Target kemampuan** - Menggunakan terminal Linux untuk navigasi,
manipulasi file, permission, proses, dan layanan dasar. - Menjelaskan
model TCP/IP, subnetting, DNS, DHCP, routing, switching, dan alur
paket. - Melakukan konfigurasi jaringan sederhana dan memeriksa
konektivitas. - Menerapkan hardening dasar pada sistem Windows/Linux di
lingkungan sendiri.

**Mini-project** - Bangun lab dua atau lebih mesin virtual yang
terisolasi. - Dokumentasikan skema IP, routing, layanan, aturan
firewall, dan hasil pengujian konektivitas. - Buat checklist hardening
dasar dan catat perubahan sebelum/sesudah.

**Bukti belajar** - Diagram jaringan, konfigurasi, perintah
troubleshooting, dan laporan singkat.

**Exit criteria** - Dapat menjelaskan alur koneksi dari aplikasi ke
jaringan. - Dapat melakukan troubleshooting dasar dengan pendekatan
berurutan. - Dapat mengulang konfigurasi lab dari catatan sendiri.

### Fase 2 --- Defensive Security & DevOps

**Target kemampuan** - Membaca dan memfilter log sistem/aplikasi. -
Mengidentifikasi event mencurigakan dan menyusun kronologi sederhana. -
Menjelaskan fungsi firewall, IDS, SIEM, dan dasar incident response. -
Menjalankan aplikasi dalam container dan memahami risiko konfigurasi. -
Memahami titik pemeriksaan keamanan dalam CI/CD.

**Mini-project** - Buat pipeline sederhana: kumpulkan log → parsing →
simpan → deteksi rule dasar → tampilkan alert. - Jalankan komponen lab
di Docker bila sesuai kemampuan perangkat. - Tambahkan dokumentasi
skenario, hasil deteksi, false positive, dan keterbatasan.

**Bukti belajar** - Sampel log sintetis/lab, rule deteksi, diagram alur,
hasil pengujian, dan laporan insiden.

**Exit criteria** - Dapat menjelaskan mengapa suatu event dianggap
mencurigakan. - Dapat menelusuri alert kembali ke event sumber. - Dapat
menerangkan keterbatasan rule dan kemungkinan false positive.

### Fase 3 --- Offensive Security

**Target kemampuan** - Memahami metodologi pengujian keamanan dan ruang
lingkup izin. - Menguji kerentanan web umum di lab yang memang
disediakan untuk latihan. - Memahami dasar enumerasi, validasi temuan,
dan pelaporan. - Memahami prinsip keamanan cloud, IAM, dan aplikasi
mobile.

**Mini-project** - Pilih satu aplikasi latihan legal seperti lab
PortSwigger. - Dokumentasikan scope, hipotesis, langkah reproduksi,
dampak, bukti, dan mitigasi. - Buat laporan temuan yang dapat dipahami
pengembang.

**Bukti belajar** - Laporan pengujian, bukti lab yang tidak memuat
rahasia, dan rekomendasi mitigasi.

**Exit criteria** - Dapat membedakan temuan tervalidasi dari dugaan. -
Dapat menjelaskan dampak dan mitigasi tanpa hanya menyebut nama
kerentanan. - Seluruh pengujian dilakukan pada sistem sendiri atau
lingkungan yang secara eksplisit mengizinkan pengujian.

### Fase 4 --- Forensik, IoT & AI

**Target kemampuan** - Memahami prinsip preservasi bukti dan chain of
custody. - Mengenali artefak dasar pada disk, memori, dan log. -
Memahami permukaan serangan perangkat IoT dan firmware. - Mengolah
dataset dan mengevaluasi pendekatan deteksi anomali sederhana. -
Mengenali kerangka tata kelola seperti NIST dan ISO 27001 serta konteks
UU PDP.

**Mini-project** - Gunakan dataset forensik atau dataset keamanan yang
disediakan untuk latihan. - Buat analisis eksploratif dan baseline
deteksi anomali. - Catat asumsi, kualitas data, metrik evaluasi, false
positive, dan keterbatasan.

**Bukti belajar** - Notebook/skrip, catatan analisis, hasil evaluasi,
dan laporan ringkas.

**Exit criteria** - Dapat menjelaskan metode, asumsi, dan keterbatasan
analisis. - Dapat membedakan indikasi dari kesimpulan yang didukung
bukti. - Dapat menyampaikan hasil teknis secara bertanggung jawab.

## 4. Jalur matematika dan kriptografi

Matematika dipelajari sebagai fondasi untuk memahami sistem dan
keamanan, bukan sebagai daftar rumus yang harus dihafal.

  -----------------------------------------------------------------------
  Materi                  Kegunaan teknis         Praktik yang disarankan
  ----------------------- ----------------------- -----------------------
  Matematika diskrit      Logika, himpunan,       Truth table, operasi
                          relasi, Boolean algebra bit, logika rule
                                                  deteksi

  Teori bilangan & modulo Fondasi konsep          Eksperimen aritmetika
                          kriptografi kunci       modulo sederhana
                          publik                  

  Kalkulus                Perubahan kontinu dan   Fungsi, turunan,
                          pemodelan               integral melalui
                                                  visualisasi

  Statistika &            Analisis data dan       Statistik deskriptif,
  probabilitas            anomali                 distribusi,
                                                  probabilitas

  Aljabar linear dasar    Representasi data dan   Vektor, matriks,
                          ML                      operasi dasar
  -----------------------------------------------------------------------

**Kalkulus dan statistika:** gunakan 3Blue1Brown (*Essence of Calculus*)
dan Khan Academy sebagai sumber belajar konsep.

**Kriptografi terapan:** prioritaskan pemahaman penggunaan yang benar
atas TLS, hashing SHA-256, AES, dan RSA melalui dokumentasi serta
eksperimen aman. Jangan merancang algoritma kriptografi sendiri untuk
penggunaan nyata. Pahami bahwa hashing bukan enkripsi dan AES/RSA
memiliki kegunaan yang berbeda.

## 5. Strategi mingguan: kuliah, PBL, dan belajar mandiri

Pola awal dari rencana belajar:

  -----------------------------------------------------------------------
  Hari                    Fokus                   Panduan
  ----------------------- ----------------------- -----------------------
  Senin--Kamis            Belajar mandiri + PBL   Sekitar 2 jam fokus
                          ringan                  mandiri dan maksimal 1
                                                  jam untuk mengecek
                                                  progres/tugas kecil PBL

  Jumat                   Sinkronisasi PBL        2--3 jam untuk
                                                  koordinasi, integrasi
                                                  pekerjaan, dan
                                                  menyelesaikan hambatan;
                                                  batasi rapat sekitar
                                                  30--45 menit bila
                                                  memungkinkan

  Sabtu                   Eksekusi PBL            3--4 jam untuk
                                                  pekerjaan teknis atau
                                                  laporan yang
                                                  membutuhkan fokus

  Minggu                  Istirahat / eksplorasi  Tidak wajib mengejar
                          bebas                   deadline; CTF santai,
                                                  merapikan catatan, atau
                                                  istirahat total
  -----------------------------------------------------------------------

Sesuaikan pola tersebut dengan jadwal kuliah dan kapasitas aktual. Jika
minggu sedang padat, pertahankan versi minimum: satu sesi belajar fokus,
satu sesi PBL yang penting, dan review singkat.

**Prinsip integrasi PBL** - Selaraskan topik belajar mandiri dengan
kebutuhan PBL bila relevan. - Ambil tanggung jawab teknis yang memang
ingin dikembangkan. - Tetap komunikasikan pembagian tugas; jangan
mengasumsikan pekerjaan administratif selalu bisa dialihkan. - Jangan
memasukkan kode, data, atau sistem pribadi ke proyek kelompok tanpa
persetujuan tim.

## 6. Sistem praktik dan evaluasi

Untuk setiap topik, gunakan siklus berikut:

1.  **Learn:** pelajari konsep inti dan istilah.
2.  **Explain:** jelaskan ulang dengan bahasa sendiri.
3.  **Build:** buat latihan atau mini-project.
4.  **Break safely:** uji batas dan skenario gagal di lab terisolasi.
5.  **Fix:** perbaiki dan dokumentasikan.
6.  **Recall:** ulangi pada hari ke-1, ke-7, dan ke-30.
7.  **Review:** tentukan apakah perlu pengulangan, pendalaman, atau
    lanjut.

Gunakan `Spaced-Repetition.md` untuk jadwal pengulangan dan
`Weekly-Review.md` untuk evaluasi mingguan.

## 7. Proyek, whitepaper, dan portofolio

Proyek bukan folder besar di dalam Second Brain. Setiap proyek memiliki
ruang kerja/repository tersendiri sesuai tingkat privasi dan kebutuhan
kolaborasi.

Second Brain berfungsi sebagai **indeks pengetahuan**: - menyimpan
catatan konsep dan pembelajaran; - menyimpan ringkasan atau tautan ke
whitepaper; - mencatat status dan dampak proyek; - menghubungkan materi
belajar dengan implementasi.

Repository proyek terpisah menyimpan kode, issue, konfigurasi,
pengujian, dokumentasi operasional, dan whitepaper yang sesuai.

**Whitepaper proyek** sebaiknya menjelaskan: - masalah dan konteks; -
tujuan serta ruang lingkup; - pendekatan dan arsitektur; - metode
implementasi dan evaluasi; - hasil, keterbatasan, risiko; - dampak atau
nilai guna yang diharapkan/terukur; - rencana pengembangan.

Untuk proyek privat seperti AKIMIKA, whitepaper dan repository dapat
tetap privat. Untuk proyek portofolio seperti Mini SOC Lab, repository
terpisah dapat dipublikasikan jika aman dan tidak memuat rahasia, data
sensitif, atau konfigurasi berbahaya. Sertakan whitepaper atau ringkasan
desain di repository proyek tersebut.

**Dampak (impact)** tidak boleh sekadar klaim promosi. Bedakan: -
*Expected impact:* manfaat yang ditargetkan sebelum evaluasi. -
*Observed impact:* hasil yang benar-benar diamati dan didukung bukti. -
*Limitations:* hal yang belum berhasil atau belum diuji.

## 8. Kriteria kemajuan

Nilai kemajuan berdasarkan bukti, bukan jumlah halaman yang dibaca.

-   [ ] Saya dapat menjelaskan konsep dengan bahasa sendiri.
-   [ ] Saya dapat mengulang praktik tanpa menyalin langkah.
-   [ ] Saya dapat menyelesaikan latihan/mini-project.
-   [ ] Saya dapat menjelaskan kesalahan dan cara memperbaikinya.
-   [ ] Saya mendokumentasikan hasil dan keterbatasan.
-   [ ] Saya menjadwalkan pengulangan 1--7--30.
-   [ ] Saya menghubungkan materi ini dengan topik atau proyek lain.

## 9. Referensi belajar

-   [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/)
-   [Cisco Networking Academy](https://www.netacad.com/)
-   [LetsDefend](https://letsdefend.io/)
-   [Blue Team Labs Online](https://blueteamlabs.online/)
-   [PortSwigger Web Security
    Academy](https://portswigger.net/web-security)
-   [TryHackMe](https://tryhackme.com/)
-   [Hack The Box](https://www.hackthebox.com/)
-   [3Blue1Brown](https://www.3blue1brown.com/)
-   [Khan Academy](https://www.khanacademy.org/)

------------------------------------------------------------------------

**Prinsip utama:** belajar untuk memahami, praktik untuk membuktikan,
dokumentasi untuk mengingat, dan evaluasi untuk berkembang.
