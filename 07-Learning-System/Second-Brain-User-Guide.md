# Panduan Menggunakan Second Brain

> Panduan operasional untuk mengelola catatan, roadmap belajar,
> pengulangan materi, proyek, dan evaluasi mingguan secara konsisten.

## 1. Apa fungsi Second Brain?

Second Brain adalah sistem eksternal untuk menyimpan pengetahuan yang
ingin digunakan kembali. Fungsinya bukan menggantikan proses berpikir
atau menjadi tempat menumpuk semua tautan.

Gunakan sistem ini untuk: - menyimpan konsep dan hasil belajar; -
mencatat solusi dari masalah teknis; - menghubungkan materi lintas
bidang; - merencanakan pengulangan; - mengevaluasi progres; - menemukan
kembali informasi saat dibutuhkan.

**Prinsip:** simpan hal yang berguna untuk dipahami, dilakukan,
diajarkan, atau dijadikan referensi.

## 2. Pembagian peran: Second Brain vs repository proyek

Pisahkan knowledge base dari ruang kerja proyek.

### Second Brain

Berisi: - catatan konsep dan rangkuman belajar; - tutorial pribadi dan
troubleshooting; - roadmap dan rencana review; - ringkasan whitepaper; -
indeks proyek dan tautan repository; - pelajaran yang diperoleh dari
proyek.

### Repository proyek

Berisi: - source code dan konfigurasi; - issue, milestone, dan
changelog; - dokumentasi teknis yang melekat pada implementasi; - test,
bukti pengujian, dan instruksi deployment; - whitepaper proyek atau
dokumen desain; - license dan aturan kontribusi bila relevan.

### Pola yang disarankan

``` text
Second-Brain/
├── README.md
├── 01-Foundations/
├── 02-Cybersecurity/
├── 03-SOC-SIEM-SOAR/
├── 04-DevSecOps/
├── 05-Mathematics/
├── 06-Academic/
├── 07-Learning-System/
│   ├── Roadmap.md
│   ├── Spaced-Repetition.md
│   ├── Weekly-Review.md
│   └── Second-Brain-User-Guide.md
└── 08-Project-Index/
    └── Projects.md
```

`08-Project-Index` bukan tempat menyimpan seluruh source code proyek.
Isinya hanya indeks, status, ringkasan, dan tautan.

Contoh repository proyek terpisah:

``` text
AKIMIKA/                 # Repository privat
├── README.md
├── docs/
│   └── whitepaper/
└── src/

Mini-SOC-Lab/            # Repository tersendiri
├── README.md
├── docs/
│   └── whitepaper/
├── src/
├── tests/
└── lab/
```

Nama folder dan struktur di atas adalah contoh. Sesuaikan dengan
arsitektur aktual setiap proyek.

## 3. Aturan privasi proyek

Tidak semua proyek harus publik.

  -----------------------------------------------------------------------
  Jenis proyek            Lokasi                  Publikasi
  ----------------------- ----------------------- -----------------------
  Proyek privat seperti   Repository khusus       Privat sesuai kebutuhan
  AKIMIKA                                         

  Mini SOC Lab untuk      Repository khusus       Dapat publik setelah
  portofolio                                      pemeriksaan keamanan

  Catatan belajar umum    Second Brain            Sesuai pilihan pemilik

  Whitepaper              Repository proyek       Mengikuti klasifikasi
                          dan/atau salinan        proyek
                          ringkas di Second Brain 
  -----------------------------------------------------------------------

Sebelum mempublikasikan repository, periksa: - tidak ada API key, token,
password, private key, atau `.env`; - tidak ada data pribadi atau log
sensitif; - tidak ada alamat IP, domain, atau konfigurasi internal yang
tidak boleh dibagikan; - tidak ada materi pihak ketiga yang melanggar
lisensi; - instruksi lab tidak mendorong pengujian tanpa izin.

## 4. Whitepaper sebagai dokumen utama proyek

Whitepaper menjelaskan **mengapa proyek dibuat, masalah apa yang
diselesaikan, bagaimana pendekatannya, apa hasilnya, dan apa
dampaknya**.

Struktur whitepaper yang dapat digunakan:

1.  Abstract / Executive Summary
2.  Background and Problem Statement
3.  Objectives and Scope
4.  Requirements and Use Cases
5.  Architecture and Design
6.  Methodology and Implementation
7.  Testing and Evaluation
8.  Results and Impact
9.  Limitations, Risks, and Ethical Considerations
10. Future Work
11. References and Appendices

### Menulis bagian impact dengan jujur

Pisahkan tiga hal:

-   **Expected impact:** dampak yang diharapkan sebelum atau selama
    pengembangan.
-   **Observed impact:** dampak yang benar-benar diamati dan memiliki
    bukti.
-   **Limitations:** hal yang belum diuji, belum tercapai, atau masih
    memiliki keterbatasan.

Contoh indikator Mini SOC Lab: - jumlah sumber log yang berhasil
dikumpulkan; - tingkat keberhasilan parsing; - hasil deteksi pada
dataset/skenario uji; - false positive dan false negative jika dapat
diukur; - waktu dari event masuk sampai alert dibuat; - penggunaan CPU,
RAM, dan storage; - kemudahan instalasi ulang berdasarkan dokumentasi.

Jangan mengklaim sistem mencegah serangan nyata jika pengujian hanya
dilakukan pada simulasi.

## 5. Alur harian: Capture → Clarify → Organize → Use

### A. Capture --- tangkap informasi

Saat menemukan hal penting, simpan catatan singkat: - apa yang
ditemukan; - sumbernya; - mengapa hal itu penting; - pertanyaan yang
masih belum terjawab.

Jangan berhenti belajar hanya untuk merapikan format.

### B. Clarify --- pahami

Setelah sesi belajar: - tulis ulang dengan bahasa sendiri; - tandai
bagian yang belum dipahami; - pisahkan fakta, asumsi, dan pertanyaan; -
tambahkan contoh atau analogi jika membantu.

### C. Organize --- tempatkan

Masukkan catatan ke domain yang paling sesuai. Jika satu topik
berhubungan dengan beberapa bidang, gunakan tautan internal daripada
menggandakan isi.

Contoh: - konsep subnetting disimpan di Networking; - penerapannya pada
analisis log dapat ditautkan dari SOC; - jadwal review dicatat di
Spaced-Repetition.

### D. Use --- gunakan kembali

Pengetahuan baru bernilai saat dipakai: - ulangi konfigurasi; - kerjakan
soal; - buat mini-project; - bantu penyelesaian PBL; - perbaiki
dokumentasi proyek.

## 6. Alur belajar mingguan

### Sebelum belajar

1.  Buka `Roadmap.md`.
2.  Tentukan fase dan satu topik utama.
3.  Pilih hasil konkret yang ingin dicapai.
4.  Siapkan lingkungan lab dan sumber belajar.

### Setelah belajar

1.  Tulis ringkasan dengan bahasa sendiri.
2.  Catat satu atau lebih hal yang masih membingungkan.
3.  Simpan bukti praktik, misalnya konfigurasi atau hasil pengujian.
4.  Masukkan topik penting ke jadwal 1--7--30.

### Akhir pekan

1.  Isi `Weekly-Review.md`.
2.  Periksa review yang jatuh tempo di `Spaced-Repetition.md`.
3.  Evaluasi target dan beban minggu berjalan.
4.  Tentukan maksimal tiga prioritas untuk minggu berikutnya.
5.  Sisakan ruang istirahat.

## 7. Cara menggunakan Weekly-Review.md

Buat satu salinan baru setiap minggu. Jangan menimpa review minggu
sebelumnya.

Contoh penamaan: - `Weekly-Review-2026-W50.md` -
`Weekly-Review-2026-W51.md`

Langkah pengisian:

1.  **Identitas minggu:** isi rentang tanggal, fase roadmap, dan fokus.
2.  **Ringkasan:** tulis apa yang benar-benar dikerjakan, bukan yang
    hanya direncanakan.
3.  **Bukti:** catat hasil konkret seperti lab, commit, konfigurasi,
    atau laporan.
4.  **Evaluasi belajar:** beri skor 0--3 berdasarkan kemampuan aktual.
5.  **Spaced repetition:** tandai review 1, 7, dan 30 hari yang sudah
    dilakukan.
6.  **Proyek/PBL:** pisahkan kontribusi pribadi, pekerjaan tim, dan
    hambatan eksternal.
7.  **Waktu dan energi:** periksa apakah rencana sesuai kapasitas.
8.  **Wins dan blockers:** ambil pelajaran dari keberhasilan maupun
    kegagalan.
9.  **Minggu berikutnya:** pilih maksimal tiga prioritas yang dapat
    diukur.
10. **Kesimpulan:** tulis satu pelajaran dan satu perbaikan.

### Contoh target yang baik

Kurang jelas: \> Belajar networking.

Lebih jelas: \> Membuat lab dua subnet, mengonfigurasi routing, lalu
menguji konektivitas dan mendokumentasikan tiga jenis kegagalan.

Target sebaiknya menyebut tindakan dan hasil yang bisa diperiksa.

## 8. Cara mengelola Spaced Repetition

Setiap topik penting mendapatkan jadwal: - hari pertama setelah
belajar; - hari ketujuh; - hari ketiga puluh.

Pada setiap review, uji ingatan sebelum membuka catatan. Untuk
keterampilan teknis, bangun ulang konfigurasi atau skrip. Jika gagal,
pecah materi menjadi bagian yang lebih kecil dan jadwalkan pengulangan
lebih cepat.

Jangan memasukkan setiap detail kecil ke sistem. Pilih pengetahuan yang
menjadi fondasi, sering dipakai, atau mudah terlupakan.

## 9. Rutinitas minimum saat sibuk

Ketika tugas kuliah atau PBL menumpuk, jangan memaksakan sistem penuh.

Cukup lakukan: - satu sesi belajar atau praktik singkat; - satu langkah
penting untuk tugas/proyek; - 10 menit recall materi lama; - catatan
singkat tentang apa yang harus dilanjutkan; - istirahat.

Konsistensi jangka panjang lebih penting daripada mengejar checklist
sempurna.

## 10. Aturan pemeliharaan Second Brain

-   Gunakan satu sumber utama untuk setiap catatan agar tidak banyak
    duplikasi.
-   Beri judul yang mudah dicari.
-   Cantumkan tanggal dan sumber untuk informasi yang cepat berubah.
-   Bedakan catatan sementara dengan dokumentasi yang sudah
    diverifikasi.
-   Jangan menyimpan rahasia, kredensial, atau data sensitif.
-   Arsipkan catatan usang; jangan buru-buru menghapus konteks yang
    masih berguna.
-   Tinjau struktur folder hanya ketika benar-benar menghambat
    pencarian.
-   Hindari menghabiskan lebih banyak waktu mengatur sistem daripada
    belajar.

## 11. Checklist memulai

-   [ ] Letakkan `Roadmap.md`, `Spaced-Repetition.md`,
    `Weekly-Review.md`, dan panduan ini di folder `07-Learning-System/`.
-   [ ] Sesuaikan fase roadmap dengan kalender kuliah aktual.
-   [ ] Buat satu catatan untuk topik yang sedang dipelajari.
-   [ ] Tentukan satu mini-project atau bukti praktik.
-   [ ] Jadwalkan review hari ke-1, ke-7, dan ke-30.
-   [ ] Lakukan Weekly Review pertama di akhir minggu.
-   [ ] Buat indeks proyek terpisah dari source code proyek.

------------------------------------------------------------------------

**Second Brain bukan tujuan akhir. Ia adalah alat bantu agar pengetahuan
lebih mudah ditemukan, diuji, dan digunakan untuk membangun sesuatu yang
nyata.**
