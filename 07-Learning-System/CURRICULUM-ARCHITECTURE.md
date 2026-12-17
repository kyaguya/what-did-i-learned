# TRINITY — Arsitektur Kurikulum, Course, dan Modul

**Versi:** 1.0 · **Status:** Standar awal untuk pilot dan review  
**Inspirasi struktur:** [OSSU Computer Science](https://github.com/ossu/computer-science) — diadaptasi untuk sistem belajar multi-disiplin, bukan disalin sebagai degree curriculum.

## 1. Lapisan kurikulum

Sebuah track dapat menggunakan lapisan berikut sesuai sifat bidangnya:

| Lapisan | Tujuan | Contoh hasil |
|---|---|---|
| Prerequisites | Mengetahui fondasi dan entry requirement | Diagnostik singkat, prerequisite checklist |
| Intro / Orientation | Mengenal bidang, metode, istilah, dan kecocokan | Orientasi, demonstrasi, mini-task |
| Core / Foundation | Menguasai kompetensi esensial | Problem set, lab dasar, penjelasan konsep |
| Intermediate / Applied | Mengintegrasikan fondasi ke masalah nyata | Project kecil, design exercise, report |
| Advanced / Specialization | Memilih pendalaman setelah fondasi | Elective sequence, advanced lab |
| Capstone / Final Project | Mengonsolidasikan dan menunjukkan kompetensi | Proyek, portfolio, laporan, demonstrasi |
| Maintenance | Mempertahankan dan memperbarui kemampuan | Review, refresh, changelog, next mission |

Tidak semua track perlu urutan linear. Prasyarat wajib, disarankan, dan pembelajaran paralel harus dibedakan. Contohnya: bahasa Inggris teknis bisa berjalan bersamaan dengan kursus TI; advanced systems bisa memerlukan fisika dan matematika tertentu; drawing menilai skill visual lewat studi dan portfolio, bukan ujian tertulis saja.

## 2. Standar course/module card

Gunakan template ini untuk materi baru. Jangan mengisi bagian yang belum diketahui dengan tebakan; beri status TBD atau Needs Review.

| Field | Isi |
|---|---|
| ID dan judul | Identitas stabil dan nama modul |
| Track / subtrack | Bidang dan kategori |
| Status | Draft, curated, active, evidence submitted, reviewed, complete, revisit, retired |
| Level | Intro, foundation, intermediate, advanced |
| Tujuan belajar | 3–8 hasil yang bisa diamati |
| Prasyarat | Wajib, disarankan, concurrent, atau none |
| Estimasi usaha | Rentang jam, termasuk latihan; jelaskan asumsi |
| Sumber utama | Course, textbook, docs, video playlist, lab |
| Alternatif | Sumber tambahan atau pengganti bila sumber utama tidak tersedia |
| Akses dan lisensi | Free, freemium, paid, account/region; license separately |
| Unit | Topik dalam urutan dan alasan urutan |
| Assessment | Quiz, problem set, practical, design, critique, oral explanation |
| Evidence | Link ke hasil belajar yang bisa ditinjau |
| Rubric | Kriteria keberhasilan dan tingkat kompetensi |
| Mini-project | Penerapan kecil sebelum modul lanjutan |
| Gap / limitation | Materi yang tidak dicakup atau risiko outdated |
| Last checked / next review | Tanggal pemeriksaan sumber dan jadwal review |
| Next step | Modul berikutnya atau cabang pilihan |

## 3. Course sourcing rubric

Nilai 0–2 per kriteria: 0 tidak ada/tidak diketahui, 1 sebagian, 2 jelas dan memadai.

1. Learning outcomes dapat diamati dan diuji.
2. Pedagogi berisi penjelasan, contoh, latihan, feedback, dan progres.
3. Coverage sesuai kompetensi target dan tidak menyisakan gap besar tanpa catatan.
4. Prasyarat, level, dan urutan dijelaskan.
5. Akses realistis: biaya, akun, region, format, bahasa, accessibility.
6. Materi cukup mutakhir untuk bidang dan teknologi yang dipelajari.
7. Terdapat assessment, latihan, lab, atau proyek yang menghasilkan bukti.
8. Sumber dan instruktur dapat dipercaya serta klaim bisa diverifikasi.

| Skor | Keputusan |
|---:|---|
| 13–16 | Kandidat sumber utama; tetap lakukan gap review |
| 9–12 | Sumber pendamping atau perlu supplement |
| 0–8 | Orientasi/eksplorasi; jangan jadikan satu-satunya dasar mastery |

Skor ini membantu membandingkan, bukan otomatis memilih sumber. Kursus universitas, tutorial YouTube, dokumentasi resmi, buku, dan lab memiliki fungsi berbeda.

## 4. Assessment & competency gate

Assessment harus sesuai disiplin:
- CS/IT: problem solving, code, tests, debugging, explanation.
- Cybersecurity: authorized lab, threat model, log analysis, report, validation.
- Mathematics: solved problems, proof/explanation, transfer to new problem.
- Psychology: concept explanation, methods critique, literature evidence, ethical human-factors analysis.
- Electrical: circuit analysis, simulation, measurement, safety review.
- Mechanical: drawing/CAD, calculations, design constraints, test report.
- Robotics: kinematics/control reasoning, simulation, integration test, safety review.
- Drawing: dated studies, observation, construction, critique, revision, portfolio.

Gunakan skala kompetensi 0–4 yang ada di peta dependency. Course completion dan mastery adalah dua status berbeda:
- **Course complete:** materi dan assessment yang ditetapkan telah diselesaikan.
- **Competency demonstrated:** hasil dapat dilakukan/dijelaskan secara mandiri dengan bukti.
- **Revisit:** konsep melemah, gap ditemukan, atau materi/sumber berubah.

## 5. Progress tracker minimum

Simpan status yang benar-benar membantu, tidak membuat administrasi menjadi pekerjaan kedua:
- Track/module
- Status
- Planned effort / actual effort
- Start / last studied / completed date
- Assessment/evidence link
- Competency score
- Blocker
- Next small action
- Next review date

Status alur: planned → ready → active → evidence submitted → reviewed → complete  
Alternatif: revisit, blocked, retired.

Estimasi waktu adalah rentang kasar, bukan SLA. Perbarui berdasarkan waktu aktual dan tingkat kesulitan; jangan mengubahnya menjadi utang belajar atau alasan untuk begadang.

## 6. Capstone design

Capstone harus:
1. Menyatakan masalah, pengguna, dan tujuan.
2. Menjelaskan prasyarat dan kompetensi yang dipakai.
3. Menunjukkan proses desain/riset.
4. Memiliki test plan, rubrik, dan batas keselamatan/etika.
5. Menyediakan hasil yang dapat ditinjau: kode, CAD, laporan, gambar, dataset aman, simulasi, atau demonstrasi.
6. Mencatat kegagalan, batasan, dan pekerjaan berikutnya.
7. Tidak mengklaim degree equivalence, akreditasi, lisensi, atau sertifikasi profesional.

## 7. Template ringkas untuk membuat course

- ID / Nama modul:
- Track:
- Level:
- Status: Draft
- Effort estimate:
- Prerequisites: Required / Recommended / Concurrent
- Learning outcomes:
- Main source:
- Alternative sources:
- Access / license / language:
- Unit sequence:
- Practice / assessment:
- Evidence:
- Competency gate:
- Mini-project:
- Known gaps:
- Last checked / Next review:
- Next module:

## 8. Cara menerapkan

Mulai dengan satu pilot track, bukan migrasi massal. Buat 3–5 course/module card, gunakan beberapa minggu, cek apakah prasyarat dan effort estimate masuk akal, lalu revisi template sebelum menerapkannya ke semua bidang.
