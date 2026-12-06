# Spaced Repetition --- Retensi Ilmu Berbasis Praktik

> Sistem pengulangan untuk mengingat konsep dan mempertahankan kemampuan
> teknis melalui *active recall*, praktik ulang, dan evaluasi.

## 1. Tujuan

Spaced repetition di Second Brain bukan sekadar membaca catatan berulang
kali. Tujuannya adalah melatih kemampuan mengambil kembali informasi
dari ingatan dan menerapkannya tanpa terlalu bergantung pada tutorial.

Sistem dasar yang digunakan adalah **1--7--30**: - **Hari ke-1:** recall
awal setelah mempelajari topik. - **Hari ke-7:** praktik ulang setelah
jeda. - **Hari ke-30:** uji retensi dan transfer pemahaman.

Jadwal ini adalah titik awal yang sederhana. Jika materi masih sulit,
ulangi lebih cepat; jika sudah lancar, beri jarak lebih panjang.

## 2. Apa yang perlu diulang?

Prioritaskan hal yang: - menjadi prasyarat untuk materi berikutnya; -
sering digunakan dalam lab atau proyek; - sebelumnya sering terlupakan
atau salah; - berisiko jika dilakukan tanpa pemahaman; - membutuhkan
kemampuan prosedural, bukan hanya hafalan.

Contoh: - Linux: permission, proses, service, dan troubleshooting. -
Networking: subnetting, routing, DNS, dan packet flow. - Programming:
parsing, debugging, dan penggunaan Git. - Defensive security: membaca
log, menulis detection rule, dan triage alert. - DevSecOps: Docker,
secret handling, dan pipeline checks. - Matematika: logika, modulo,
probabilitas, dan statistik dasar.

## 3. Siklus pengulangan 1--7--30

  -----------------------------------------------------------------------
  Waktu                   Metode                  Pertanyaan penguji
  ----------------------- ----------------------- -----------------------
  Hari 1                  Jelaskan ulang tanpa    Apa konsepnya? Mengapa
                          catatan; kerjakan       langkah ini diperlukan?
                          latihan kecil           

  Hari 7                  Bangun ulang            Bisakah saya
                          konfigurasi/skrip dari  melakukannya tanpa
                          awal                    tutorial?

  Hari 30                 Selesaikan soal atau    Bisakah konsep ini
                          skenario baru           diterapkan dalam
                                                  konteks berbeda?
  -----------------------------------------------------------------------

### Hari ke-1 --- Recall

1.  Tutup catatan dan tutorial.
2.  Tulis atau ucapkan apa yang masih diingat.
3.  Kerjakan satu latihan singkat.
4.  Buka catatan untuk memeriksa kekurangan.
5.  Catat bagian yang belum dapat dijelaskan.

### Hari ke-7 --- Rebuild

1.  Mulai dari kondisi awal atau lingkungan lab bersih.
2.  Ulangi konfigurasi atau implementasi.
3.  Catat langkah yang terlupa dan kesalahan yang muncul.
4.  Bandingkan hasil dengan target.
5.  Perbarui catatan hanya jika ada pemahaman baru.

### Hari ke-30 --- Transfer

1.  Kerjakan soal acak atau skenario yang sedikit berbeda.
2.  Gabungkan materi lama dengan materi baru (*interleaving*).
3.  Jelaskan alasan pemilihan solusi.
4.  Catat batas pemahaman dan topik yang perlu dipelajari kembali.

## 4. Template catatan pengulangan

Salin bagian berikut untuk setiap topik penting:

``` markdown
## Review: [Nama Topik]

- Tanggal belajar:
- Domain:
- Sumber/catatan utama:
- Bukti praktik:

### Recall — Hari 1
- Apa yang masih saya ingat?
- Apa yang dapat saya kerjakan tanpa melihat catatan?
- Bagian yang terlupa:

### Rebuild — Hari 7
- Apakah saya berhasil mengulang praktik?
- Kesalahan yang muncul:
- Perbaikan:

### Transfer — Hari 30
- Latihan/skenario baru:
- Apakah saya dapat menerapkan konsep pada konteks berbeda?
- Bagian yang perlu dipelajari ulang:

### Kesimpulan
- [ ] Perlu pengulangan lebih cepat
- [ ] Cukup dipertahankan dengan review berkala
- [ ] Siap digunakan sebagai prasyarat materi berikutnya
```

## 5. Penilaian retensi sederhana

Gunakan skala 0--3. Nilai berdasarkan kemampuan yang benar-benar
ditunjukkan.

  ------------------------------------------------------------------------
                          Skor Arti                  Tindakan
  ---------------------------- --------------------- ---------------------
                             0 Tidak ingat atau      Pelajari ulang konsep
                               tidak dapat memulai   dasar

                             1 Ingat sebagian, masih Ulangi dalam 1--2
                               perlu panduan         hari

                             2 Dapat menyelesaikan   Ulangi dalam sekitar
                               dengan sedikit        7 hari
                               bantuan               

                             3 Dapat menjelaskan dan Lanjutkan ke review
                               mempraktikkan mandiri berikutnya atau
                                                     konteks baru
  ------------------------------------------------------------------------

Skor bukan ukuran kecerdasan. Ini hanya alat untuk menentukan langkah
belajar berikutnya.

## 6. Pengulangan berbasis lab

Untuk keterampilan teknis, utamakan tindakan daripada membaca ulang.

  -----------------------------------------------------------------------
  Domain                              Contoh active recall
  ----------------------------------- -----------------------------------
  Linux                               Buat user, atur permission, periksa
                                      service, baca log

  Networking                          Gambar alur paket dan lakukan
                                      troubleshooting

  Git                                 Buat branch, commit, merge, dan
                                      selesaikan konflik di repo latihan

  Python                              Tulis ulang parser kecil tanpa
                                      menyalin

  SOC                                 Analisis sampel log dan jelaskan
                                      alasan alert

  DevSecOps                           Bangun ulang container dan periksa
                                      konfigurasi

  Cryptography                        Jelaskan perbedaan hashing dan
                                      encryption melalui eksperimen aman
  -----------------------------------------------------------------------

**Aturan keselamatan:** semua pengujian keamanan dilakukan pada sistem
sendiri, lab terisolasi, atau platform yang secara eksplisit memberikan
izin.

## 7. Review mingguan dan soal acak

Setiap akhir pekan: - pilih minimal satu soal atau tantangan dari fase
sebelumnya; - coba kerjakan tanpa membuka solusi; - catat apa yang
berhasil dan apa yang masih membingungkan; - masukkan topik yang belum
kuat ke daftar review berikutnya.

Platform latihan yang dapat digunakan sesuai topik: -
[OverTheWire](https://overthewire.org/) -
[picoCTF](https://picoctf.org/) - [PortSwigger Web Security
Academy](https://portswigger.net/web-security) - [Blue Team Labs
Online](https://blueteamlabs.online/)

## 8. Prinsip agar sistem tidak menjadi beban

-   Tidak semua detail perlu diulang dengan interval yang sama.
-   Ulangi konsep fundamental dan keterampilan yang sering digunakan.
-   Satu sesi review singkat lebih baik daripada menunda karena ingin
    sesi sempurna.
-   Jika jadwal kuliah padat, lakukan versi minimum: 10--15 menit
    recall.
-   Jangan mengubah review menjadi kegiatan menyalin catatan.
-   Jika gagal, itu sinyal untuk mengubah metode atau memperkecil
    langkah, bukan alasan untuk menghapus progres.

**Ukuran keberhasilan:** semakin sering mampu menjelaskan, membangun
ulang, dan menerapkan konsep tanpa bergantung pada tutorial.
