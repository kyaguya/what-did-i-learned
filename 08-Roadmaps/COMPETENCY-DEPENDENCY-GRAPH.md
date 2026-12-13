# TRINITY — Peta Ketergantungan Kompetensi

**Versi:** 1.0 · **Status:** Model awal untuk ditinjau

Peta ini adalah panduan prasyarat, bukan jadwal sekolah yang kaku. Panah berarti “umumnya terbantu oleh / memerlukan kompetensi sebelumnya”. Panah tidak berarti setiap pembelajar harus menyelesaikan semua simpul sebelum mulai berlatih.

## 1. Keamanan Siber dan TI — peta fondasi

```mermaid
flowchart TD
    A[Dasar Komputer] --> B[Sistem Operasi]
    A --> C[Dasar Jaringan]
    A --> D[Dasar Pemrograman]
    B --> E[Administrasi Sistem]
    C --> F[Layanan dan Protokol Jaringan]
    D --> G[Algoritma dan Struktur Data]
    D --> H[Otomasi Python]
    E --> I[Keamanan Sistem]
    F --> J[Keamanan Jaringan]
    G --> K[Dasar Perangkat Lunak dan Web]
    K --> L[Keamanan Aplikasi]
    H --> M[Penguraian Log dan Otomasi]
    I --> N[Operasi Blue Team]
    J --> N
    M --> N
    L --> O[Rekayasa Perangkat Lunak Aman]
    E --> P[Virtualisasi dan Kontainer]
    P --> Q[Dasar Infrastruktur dan Cloud]
    Q --> R[Keamanan Cloud]
    O --> S[DevSecOps]
    N --> T[Rekayasa Deteksi dan Respons Insiden]
```

### Cabang spesialisasi

| Cabang | Fondasi yang disarankan | Catatan |
| --- | --- | --- |
| Blue Team / SOC | Sistem operasi, jaringan, log, dasar keamanan | Bangun keterampilan triase dan investigasi menggunakan telemetri laboratorium. |
| Rekayasa Deteksi | Operasi tim defensif, format kejadian, skrip, statistika dasar | Mutu deteksi memerlukan pengujian dan penyetelan. |
| DFIR | Sistem operasi, sistem berkas, jaringan, log, penanganan bukti | Jaga integritas bukti dan dokumentasikan metode. |
| Keamanan Aplikasi | Pemrograman, web, HTTP, basis data, autentikasi | Berlatih pada aplikasi yang sengaja dibuat rentan dan kode milik sendiri. |
| Pengujian Penetrasi | Jaringan, sistem operasi, skrip, web, dasar keamanan | Hanya dalam ruang lingkup yang memiliki izin. |
| Keamanan Cloud | Jaringan, Linux, identitas, virtualisasi, konsep cloud | Pelajari dasar satu platform cloud sebelum membandingkan penyedia. |
| DevSecOps | Rekayasa perangkat lunak, Git, CI/CD, kontainer, infrastruktur | Integrasikan pemeriksaan keamanan ke alur pengembangan dan pengiriman. |
| Analisis Malware | Internal OS, pemrograman, dasar assembly, debugging, operasi laboratorium aman | Cabang tingkat lanjut; isolasi sampel dan ikuti prosedur penanganan aman. |
| Rekayasa Balik | C, assembly, arsitektur komputer, debugging | Kumpulan keterampilan tingkat lanjut tersendiri; bukan prasyarat semua pekerjaan keamanan. |
| Rekayasa Kriptografi | Matematika diskrit, teori bilangan, peluang, pemrograman | Gunakan pustaka kriptografi mapan; jangan membuat kriptografi produksi sendiri. |
| GRC / Risiko | Prinsip keamanan, konteks bisnis, penulisan, analisis risiko | Pemrograman mendalam bukan prasyarat universal. |
| Intelijen Ancaman | Jaringan, konsep keamanan, riset, penulisan analitis | Evaluasi sumber dan pernyataan tingkat keyakinan sangat penting. |
| Keamanan OT / IoT | Jaringan, sistem tertanam, elektronika, rekayasa keselamatan | Memerlukan kesadaran keselamatan khusus bidang. |
| Keamanan AI/ML | Pemrograman, dasar ML, keamanan perangkat lunak, pemodelan ancaman | Spesialisasi opsional, bukan bagian wajib dari fondasi inti. |

## 2. Studi Umum — matematika dan literasi

```mermaid
flowchart TD
    A[Aritmetika dan Kepekaan Bilangan] --> B[Aljabar dan Fungsi]
    B --> C[Logika, Himpunan, dan Relasi]
    B --> D[Geometri dan Trigonometri]
    C --> E[Matematika Diskrit]
    E --> F[Kombinatorika]
    E --> G[Teori Bilangan]
    G --> H[Aritmetika Modular]
    H --> I[Pengenalan Kriptografi]
    E --> J[Pembuktian dan Penalaran Abstrak]
    J --> K[Aljabar Abstrak]
    K --> L[Medan Hingga]
    L --> M[Konsep Kriptografi Lanjutan]
    B --> N[Kalkulus]
    B --> O[Peluang dan Statistika]
    O --> P[Analisis Data]
    O --> Q[Penalaran Risiko dan Anomali]
    N --> R[STEM dan Optimasi yang Lebih Luas]
```

Kemampuan membaca bahasa Inggris, menulis, dan melakukan riset berjalan berdampingan dengan semua jalur. Kemampuan tersebut mendukung dokumentasi, evaluasi sumber, laporan teknis, dan komunikasi; bukan gerbang yang harus “diselesaikan” sebelum belajar bidang teknis.

## 3. Menggambar dan Seni Visual

```mermaid
flowchart TD
    A[Observasi dan Perbandingan Visual] --> B[Kontrol Garis dan Elips]
    B --> C[Bentuk 2D]
    C --> D[Konstruksi Bentuk 3D]
    D --> E[Perspektif dan Pemahaman Ruang]
    A --> F[Proporsi dan Pengukuran]
    D --> G[Cahaya dan Nilai Gelap-Terang]
    F --> H[Gesture dan Proporsi Figur]
    H --> I[Anatomi Sederhana]
    F --> J[Konstruksi Kepala]
    J --> K[Fitur Wajah dan Ekspresi]
    I --> L[Konstruksi Karakter]
    K --> L
    E --> M[Lingkungan dan Komposisi]
    G --> N[Rendering dan Warna]
    L --> O[Desain Karakter dan Lembar Referensi]
    N --> O
```

## 4. Proyek lintas jalur

| Proyek | Keterampilan siber/TI | Keterampilan studi umum | Keterampilan visual |
| --- | --- | --- | --- |
| Dasbor pemantauan jaringan | Jaringan, Python, log, visualisasi | Statistika, interpretasi data, penulisan teknis | Tata letak, hierarki, keterbacaan grafik |
| Laporan insiden keamanan | Analisis kejadian, penanganan bukti | Penulisan Inggris/Indonesia, logika, evaluasi sumber | Diagram dan komunikasi visual yang jelas |
| Buku catatan belajar kriptografi | Python, penggunaan pustaka aman | Matematika diskrit, teori bilangan, aritmetika modular | Diagram dan ilustrasi penjelas |
| Lembar referensi karakter | Pengelolaan berkas/versi dan alur aset | Proporsi, pengukuran, kritik terstruktur | Anatomi, ekspresi, kostum, konsistensi |

## 5. Gerbang kompetensi

Gunakan rubrik 0–4 untuk setiap kompetensi:
- **0:** belum dicoba;
- **1:** mengenali istilah tetapi belum dapat menjelaskan atau melakukan;
- **2:** dapat melakukan dengan banyak arahan;
- **3:** dapat melakukan secara mandiri dan menjelaskan alasan;
- **4:** dapat menyesuaikan, memecahkan masalah, dan mengevaluasi kompromi.

Sebuah prasyarat dianggap cukup kuat untuk modul berikutnya pada tingkat 3, kecuali modul tersebut secara eksplisit menentukan gerbang lain. Simpan tautan bukti di catatan belajar.

## 6. Aturan pemeliharaan peta

- Tambahkan hubungan hanya jika hubungan prasyaratnya dapat dipertanggungjawabkan.
- Tandai hubungan sebagai wajib, disarankan, atau membantu dalam metadata modul jika perbedaannya penting.
- Jangan membuat satu jalur linear raksasa untuk spesialisasi yang tidak saling berkaitan.
- Izinkan pembelajaran paralel jika pembelajar memiliki fondasi yang diperlukan.
- Tinjau ulang peta setelah proyek praktik menunjukkan prasyarat yang hilang atau tidak diperlukan.
