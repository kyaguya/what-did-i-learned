# TRINITY × OSSU Computer Science — Perbandingan dan Adaptasi

**Referensi eksternal:** [OSSU Computer Science](https://github.com/ossu/computer-science)  
**Tanggal pemeriksaan:** 17 Desember 2026  
**Status:** Analisis dan adaptasi awal untuk TRINITY; bukan endorsement atau klaim kesetaraan gelar.

## 1. Ringkasan OSSU

OSSU menyusun pendidikan mandiri ilmu komputer menggunakan materi daring. Kurikulumnya ditujukan untuk fondasi CS yang luas, bukan hanya persiapan kerja. Struktur utamanya:
- Prerequisites
- Intro CS
- Core CS
- Advanced CS
- Final Project

Core CS memiliki kelompok wajib seperti programming, math, CS tools, systems, theory, security, applications, dan ethics. Advanced CS menjadi jalur elektif; pembelajar dianjurkan menyelesaikan Core dan memilih satu area untuk diperdalam. OSSU menyertakan prasyarat, estimasi durasi/usaha, dan kriteria pemilihan kursus seperti akses terbuka untuk pendaftaran, penyelenggaraan berkala/self-paced, mutu pengajaran, serta kesesuaian dengan panduan kurikulum CS. Final project menjadi bukti konsolidasi dan demonstrasi kemampuan.

OSSU menyebut estimasi sekitar dua tahun pada kira-kira 20 jam per minggu sebagai kemungkinan, bukan jaminan. Kurikulum dapat dikerjakan sendiri atau bersama komunitas; progres bisa dicatat dan sumber diperiksa kembali karena course spreadsheet dapat tertinggal dari repo/website.

## 2. Perbandingan

| Aspek | OSSU Computer Science | TRINITY saat ini | Peluang adaptasi |
|---|---|---|---|
| Tujuan | Fondasi CS yang luas dan setara cakupan studi undergraduate CS; bukan sekadar career training | Knowledge base multi-track untuk belajar, skill, seni, sains, engineering, dan kehidupan | Definisikan tujuan setiap track dan hindari klaim gelar/akreditasi |
| Struktur | Prerequisites → Intro → Core → Advanced electives → Final project | Folder disiplin, roadmap, peta prasyarat, modul, proyek | Tambahkan arsitektur kurikulum bertingkat pada tiap track |
| Core vs elective | Core CS sebagian besar wajib; Advanced CS berbasis spesialisasi pilihan | Peta kompetensi luas; belum konsisten membedakan essential, optional, dan specialization | Tandai kompetensi wajib untuk jalur tertentu, pilihan, dan spesialisasi |
| Prasyarat | Prasyarat eksplisit untuk kursus dan level | Dependency graph sudah ada, tetapi belum selalu terhubung ke unit/course | Setiap modul punya prerequisite, concurrent/recommended, dan entry check |
| Pemilihan sumber | Kursus dipilih berdasarkan akses, mutu pedagogi, frekuensi, dan standar kurikulum; buku menjadi alternatif saat kursus tak memadai | Resource catalog mencatat fokus, akses, lisensi, latihan, dan tanggal pemeriksaan | Tambahkan rubric quality, completeness, accessibility, update status, and learning outcomes |
| Beban dan durasi | Estimasi minggu dan jam per minggu, plus timeline tracker | Roadmap 24 bulan dan contoh alokasi mingguan, belum berupa estimasi per course/module | Estimasi range jam, aktual, tanggal mulai/selesai, dan revisi ETA |
| Assessment | Kursus/assignment/exam, lalu final project untuk konsolidasi | Rubrik kompetensi 0–4, latihan, mini-project, artefak bukti | Tetapkan assessment minimum per modul dan capstone per track |
| Komunitas | Discord, GitHub issues, diskusi dan dukungan learner | Sistem personal dengan review dan AI helper; komunitas bukan asumsi wajib | Tambahkan opsi peer review/community, tanpa membuatnya mandatory |
| Cakupan | Fokus CS; general education non-CS diasumsikan sudah dimiliki | Multi-domain: Cyber/IT, General Studies/Psychology, Drawing, Engineering, language, POS | Jangan menyalin struktur CS ke semua bidang secara mentah |
| Output | Curriculum completion + final project dan peer-reviewed evidence | Demonstrable skills, labs, research notes, portfolios, applied-project links | Buat capstone yang lintas track namun terpisah dari repositori proyek |

## 3. Apa yang sebaiknya diadopsi

### A. Curriculum architecture
Untuk setiap track, susun:
1. **Prerequisites** — kompetensi yang perlu ada sebelum mulai.
2. **Intro / Orientation** — pengenalan bidang, cara kerja, dan proyek kecil untuk menguji minat.
3. **Core / Foundation** — materi esensial yang dibutuhkan untuk kompetensi track tersebut.
4. **Intermediate / Applied** — latihan terintegrasi, lab, design tasks, dan evaluasi.
5. **Advanced / Specialization** — elektif yang dipilih setelah fondasi cukup.
6. **Capstone / Final Project** — proyek yang mengonsolidasikan kompetensi dan menunjukkan hasil.
7. **Maintenance / Continuing Learning** — review, update, dan rencana pengembangan setelah capstone.

Tahapan ini merupakan pola yang bisa diadaptasi, bukan urutan linear yang wajib untuk semua topik. Track seni, psikologi, engineering, dan bahasa perlu assessment serta prasyarat yang sesuai disiplin masing-masing.

### B. Course / module card
Setiap kursus atau modul idealnya memuat:
- ID, judul, bidang, dan status (draft/curated/active/retired).
- Learning outcomes yang terukur.
- Level dan estimasi effort dalam rentang jam.
- Prasyarat wajib, disarankan, dan topik yang dapat dipelajari paralel.
- Sumber utama dan alternatif; akses, lisensi, bahasa, serta tanggal pemeriksaan.
- Urutan unit dan tugas.
- Assessment: quiz/problem set/lab/design exercise/report.
- Passing evidence atau rubrik kompetensi.
- Mini-project/capstone contribution.
- Known gaps, update notes, dan next review date.

### C. Course quality rubric
Nilai tiap sumber 0–2 per dimensi; skor bukan pengganti penilaian manusia:
- **Learning outcomes:** jelas dan dapat diuji.
- **Pedagogy:** penjelasan, contoh, latihan, feedback, dan progres bertahap.
- **Coverage:** cakupan materi sesuai kompetensi yang ditargetkan.
- **Prerequisites:** tingkat dan prasyarat dijelaskan.
- **Accessibility:** dapat diakses secara realistis; bahasa, akun, biaya, region, dan format diperiksa.
- **Currency:** materi relevan untuk konsep/tools yang berubah cepat.
- **Evidence:** tugas, praktikum, problem set, atau proyek menghasilkan bukti belajar.
- **Trustworthiness:** penerbit, instruktur, referensi, dan klaim dapat ditinjau.

Interpretasi:
- **13–16:** kandidat sumber utama, tetap cek gap.
- **9–12:** sumber pendamping atau perlu supplement.
- **0–8:** sumber orientasi/eksplorasi; jangan dijadikan satu-satunya dasar kompetensi.

Jangan menilai sumber hanya dari popularitas, jumlah views, universitas/brand, atau sertifikat.

### D. Progress & timeline
Catat progres pada level course/module, bukan hanya centang playlist:
- planned → ready → active → evidence submitted → reviewed → complete / revisit.
- planned effort dan actual effort (jam).
- start date, last activity, completion date.
- assessment result dan link evidence.
- blocker dan next small action.
- ETA diperbarui dari real progress, bukan dianggap kepastian.

### E. Capstone dan bukti
Setiap track utama perlu satu atau lebih contoh capstone yang dapat dipilih:
- CS/Software: aplikasi atau sistem dengan tests, design notes, dan README.
- Cybersecurity: lab aman, threat model, detection/investigation report, dan validation.
- Electrical: circuit/sensor prototype atau simulasi, perhitungan, measurement notes, safety review.
- Mechanical: CAD/design, calculations, manufacturing constraints, and test/validation report.
- Robotics: simulation or low-power robot, control/perception evidence, test plan, safety constraints.
- Psychology: literature review, research-method critique, ethical non-clinical study or human-factors/usability analysis.
- Drawing: dated portfolio studies, construction, observation, revision, and finished work.

Capstone bukan klaim lisensi profesional, degree equivalence, atau engineering certification.

## 4. Apa yang jangan disalin mentah

- OSSU mengasumsikan general education non-CS telah dipelajari; TRINITY justru menyediakan General Studies, Psychology, bahasa, dan visual art.
- OSSU fokus pada satu disiplin degree-style; TRINITY harus menjaga interdisipliner dan personal operating system.
- Estimasi 20 jam/minggu OSSU tidak boleh dijadikan kewajiban atau target universal TRINITY. Jadwal disesuaikan dengan kuliah, pekerjaan, seleksi, kesehatan, dan kapasitas.
- Tidak semua disiplin cocok dengan course-only learning. Drawing dan engineering memerlukan praktik, feedback, pengujian, dan artefak.
- Menuntaskan course tidak otomatis membuktikan mastery. Gunakan assessment dan evidence.
- TRINITY tidak boleh mengklaim setara gelar, akreditasi, atau sertifikasi dari OSSU atau universitas.

## 5. Implementasi yang direkomendasikan di TRINITY

1. Jadikan dokumen ini panduan arsitektur, bukan kurikulum baru yang memaksa.
2. Tambahkan [Curriculum Architecture](../07-Learning-System/CURRICULUM-ARCHITECTURE.md) sebagai standar template track/course/module.
3. Pilotkan format tersebut pada satu jalur CS/IT yang relevan dengan kebutuhan belajar saat ini.
4. Setelah pilot terbukti mudah dipakai, adaptasi ke Cybersecurity, Psychology, Drawing, Electrical, Mechanical, dan Robotics.
5. Jangan membuat ratusan course card sekaligus. Satu track pilot dan beberapa modul berkualitas lebih baik daripada katalog besar tanpa latihan.
6. Tinjau sumber dan kurikulum secara berkala; tandai link atau course yang deprecated/outdated sebelum menggantinya.

## 6. Sumber
- [OSSU Computer Science — repository dan kurikulum](https://github.com/ossu/computer-science)
- [OSSU Curriculum Guidelines](https://github.com/ossu/computer-science/blob/master/CURRICULAR_GUIDELINES.md)
- [OSSU FAQ](https://github.com/ossu/computer-science/blob/master/FAQ.md)

Analisis ini merangkum pola struktur OSSU dan memetakan adaptasi yang masuk akal untuk TRINITY. Tidak menyalin isi kursus atau mengklaim afiliasi dengan OSSU.
