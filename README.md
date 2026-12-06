Berikut versi `README.md` yang sudah dirapikan sintaks Markdown-nya (tabel yang tadinya menyatu sudah diperbaiki, *code block* dan *heading* sudah distandarkan, serta link daftar isi sudah aktif) agar langsung tampil bersih saat di-push ke GitHub:

```markdown
# 🧠 Personal Knowledge Base — Learning & Technical Roadmap

> *A personal knowledge repository for continuous learning, technical experimentation, and project development.*

Repository ini merupakan pusat dokumentasi dan pengelolaan pengetahuan pribadi yang mencakup **Git**, **Linux**, **Cybersecurity**, **SOC/SIEM**, **SOAR**, **DevSecOps**, **Matematika**, serta **strategi pembelajaran akademik**. 

Tujuan utamanya bukan sekadar mengumpulkan catatan, tetapi membangun sistem belajar yang terstruktur, dapat dipraktikkan, dievaluasi, dan dikembangkan menjadi proyek nyata.

---

## 📌 Table of Contents
- [Overview](#-overview)
- [Knowledge Domains](#-knowledge-domains)
- [Technical Documentation](#%EF%B8%8F-technical-documentation)
  - [1. Git Multi-Account Management](#1-git-multi-account-management-via-ssh)
  - [2. AKIMIKA — Custom SIEM/SOAR](#2-akimika--custom-siemsoar)
  - [3. Mathematics & Academic Roadmap](#3-mathematics--academic-roadmap)
  - [4. Learning Retention & Time Management](#4-learning-retention--time-management)
- [14-Month Learning Roadmap](#%EF%B8%8F-14-month-learning-roadmap)
- [Learning Philosophy](#-learning-philosophy)
- [Repository Goals](#-repository-goals)
- [Learning Resources](#-learning-resources)
- [Documentation Status](#-documentation-status)
- [License](#-license)

---

## 🎯 Overview

**Personal Knowledge Base (Second Brain)** dirancang sebagai tempat penyimpanan pengetahuan yang terus berkembang (*living documentation*). Isi dan strukturnya dapat berubah mengikuti perkembangan kemampuan dan kebutuhan pembelajaran.

**Fokus Pengembangan:**
- Membangun fondasi teknis di bidang IT dan Cybersecurity.
- Mendokumentasikan eksperimen dan implementasi teknis.
- Menghubungkan teori akademik dengan praktik industri.
- Mengembangkan proyek *open-source* dan *personal projects*.
- Menerapkan sistem retensi ilmu agar pengetahuan tidak mudah terlupakan.

---

## 🗂️ Knowledge Domains

| Domain | Fokus Pembelajaran |
| :--- | :--- |
| **Git & GitHub** | Version Control, SSH, Multi-Account |
| **Linux & Networking** | System Administration, Network Security |
| **Cybersecurity** | Blue Team, Red Team, Threat Intelligence |
| **SOC & SIEM** | Log Collection, Detection Engineering |
| **SOAR** | Security Automation, Incident Response |
| **DevSecOps** | Secure Development & Deployment |
| **Mathematics** | Discrete Mathematics, Calculus, Statistics |
| **Programming** | Python, Automation, Scripting |
| **Academic Roadmap** | Course Mapping & Project-Based Learning |
| **Knowledge Management** | Second Brain, Spaced Repetition |

---

## ⚙️ Technical Documentation

### 1. Git Multi-Account Management via SSH

**Objective:** Mengelola beberapa akun GitHub dalam satu perangkat tanpa konflik autentikasi.

**Permasalahan yang diselesaikan:**
- Memisahkan akun GitHub utama dan akun kedua.
- Menggunakan SSH key berbeda untuk setiap akun.
- Menghindari konflik identitas *commit*.
- Mengelola repository publik maupun privat secara terpisah.

#### SSH Configuration Example (`~/.ssh/config`)
```text
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

Host github-second
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_second
    IdentitiesOnly yes

```

#### Setup Commands

```bash
# 1. Generate SSH Key baru
ssh-keygen -t ed25519 -C "email_akun_kedua@example.com" -f ~/.ssh/id_ed25519_second

# 2. Configure Repository Remote menggunakan alias host
git remote add origin git@github-second:username_kedua/nama-repo.git

# 3. Configure Local Commit Identity
git config user.name "Username Akun Kedua"
git config user.email "email_akun_kedua@example.com"

```

> **Important Notes:**
> * SSH key publik (`.pub`) harus didaftarkan ke akun GitHub yang sesuai.
> * Gunakan `ssh -T git@github-second` untuk menguji autentikasi.
> * Identitas *commit* berbeda dari identitas autentikasi SSH.
> * **Jangan pernah** mengunggah *private key* ke repository.
> 
> 

---

### 2. AKIMIKA — Custom SIEM/SOAR

**Objective:** Mengembangkan sistem monitoring dan automasi keamanan berbasis Python yang dapat berkembang dari *log collector* menjadi ekosistem pertahanan siber.

#### Core Architecture

```text
Cyber Range / Local Lab
          |
          v
    Log Collection
          |
          v
    Event Processing
          |
          v
    Threat Detection
          |
          v
 Threat Intelligence
          |
          v
  Alert & Correlation
          |
          v
      AKIMIKA
          |
          v
   SOAR Automation
          |
          v
 Incident Response

```

#### Planned Features

| Component | Description |
| --- | --- |
| **Log Collector** | Mengumpulkan log dari berbagai sumber |
| **SIEM Engine** | Memproses dan menganalisis *event* |
| **Threat Intelligence** | Memperkaya data menggunakan sumber eksternal |
| **Alert Management** | Mengelola notifikasi dan prioritas insiden |
| **SOAR Engine** | Mengotomatisasi respons keamanan |
| **Database** | Penyimpanan *event* menggunakan SQLite |
| **Integrity Layer** | Mendeteksi manipulasi data melalui *hash chaining* |

#### Threat Intelligence Integration

* **VirusTotal** — Analisis reputasi IP, domain, dan *file hash*.
* **AbuseIPDB** — Pemeriksaan reputasi alamat IP.
* **AlienVault OTX** — Threat Intelligence berbasis komunitas.

#### Interactive SOAR

Mengembangkan sistem interaksi dua arah melalui *webhook* dan bot:

```text
Security Alert
      |
      v
Discord / Web Interface
      |
      v
Analyst Approval
      |
      v
SOAR Playbook
      |
      v
Firewall / Cloudflare API
      |
      v
Execution & Audit Log

```

**Contoh tindakan otomatis:**

* Memblokir IP berbahaya.
* Mengelola *firewall* menggunakan `UFW` atau `iptables`.
* Memperbarui *Cloudflare security rules*.
* Menjalankan *playbook* respons insiden.

> ⚠️ **Security Warning:** Setiap tindakan yang mengubah konfigurasi keamanan harus melewati validasi, autentikasi, otorisasi, dan mekanisme persetujuan (*approval*). Hindari eksekusi perintah arbitrer melalui *webhook*.

#### Anti-Alert Fatigue

Strategi mengurangi notifikasi berlebihan:

* *Event deduplication* & *rate limiting*.
* *Alert grouping*.
* *Time-window correlation* (contoh: jendela waktu 5 menit).
* Prioritas berdasarkan tingkat ancaman.

#### Log Integrity — Tamper-Evident

Menggunakan **SHA-256 hash chaining** untuk mendeteksi perubahan pada catatan insiden:

```python
current_hash = SHA256(previous_hash + current_event)

```

*Catatan: Hash chaining membantu mendeteksi manipulasi, tetapi tidak menjamin keamanan apabila penyerang dapat mengubah seluruh database beserta rantai hash. Pertimbangkan penyimpanan checkpoint atau salinan audit di lokasi terpisah.*

#### Testing Environment

Seluruh eksperimen dilakukan dalam lingkungan terisolasi:

* Local Cyber Range & Isolated Virtual Machines.
* Docker Containers.
* Simulated Attack Scenarios & Controlled Red Team vs Blue Team Exercises.

---

### 3. Mathematics & Academic Roadmap

**Objective:** Menghubungkan materi matematika dan mata kuliah akademik dengan kebutuhan praktis Cybersecurity.

#### Mathematics Mapping

| Mathematical Foundation | Technical Application |
| --- | --- |
| **Discrete Mathematics** | Cryptography, Boolean Algebra, Logic |
| **Number Theory** | Modular Arithmetic, RSA Concepts |
| **Bitwise Operations** | XOR, Binary Operations |
| **Calculus** | Continuous Modeling, Rate of Change |
| **Statistics** | Anomaly Detection, Data Analysis |
| **Probability** | Risk Analysis, Machine Learning |

#### Academic Course Mapping

* **Discrete Mathematics → Applied Cryptography**
* **Materi Prioritas:** Logika matematika, himpunan dan relasi, teori bilangan, aritmetika modulo, *Boolean algebra*, dan operasi bit.
* **Praktik:** Python `hashlib`, Python `cryptography`, OpenSSL, TLS, AES, dan RSA.


* **Calculus → Statistics & Probability → AI for Cybersecurity**
* **Materi Prioritas:** Fungsi dan limit, turunan dan integral, distribusi probabilitas, statistik deskriptif, analisis data, dan dasar Machine Learning.
* **Praktik:** Analisis pola trafik jaringan, deteksi anomali, analisis dataset keamanan, dan eksperimen model Machine Learning.


* **General Academic Subjects (MKU)**
* Pendidikan Pancasila, Pendidikan Kewarganegaraan, Bahasa Indonesia, Bahasa Inggris, Pendidikan Agama, Fisika Dasar, Kewirausahaan, Metodologi Penelitian, serta Hukum dan Etika Siber.



*(Catatan: Pemetaan ini merupakan roadmap belajar mandiri, bukan pengganti kurikulum resmi atau jaminan urutan mata kuliah).*

---

### 4. Learning Retention & Time Management

**Objective:** Membangun sistem pembelajaran jangka panjang yang menjaga retensi ilmu sekaligus mengakomodasi kegiatan akademik dan Project-Based Learning (PBL).

#### Learning Principles

1. **80:20 Learning Principle:** Memprioritaskan materi fundamental yang memberikan dampak besar terhadap kemampuan praktik.
2. **First 20 Hours:** Fokus pada penguasaan dasar sebelum mengejar materi lanjutan (memahami konsep utama, mencoba implementasi sederhana, menyelesaikan mini project, dan mengevaluasi pemahaman).
3. **Interleaving Learning:** Menggabungkan kemampuan dari fase pembelajaran sebelumnya ke fase baru agar pengetahuan lama tetap aktif digunakan:
```text
Python Scripting ➔ Log Parsing ➔ Linux Administration ➔ Docker Environment ➔ Security Monitoring

```



#### Spaced Repetition — 1-7-30

| Interval | Activity |
| --- | --- |
| **Day 1** | Mengulang praktik tanpa melihat catatan |
| **Day 7** | Mengimplementasikan kembali konsep |
| **Day 30** | Menguji pemahaman secara mandiri |

*Tambahan: Kerjakan minimal satu soal acak setiap akhir pekan menggunakan platform seperti **picoCTF** atau **OverTheWire**, lalu evaluasi kesalahan dan dokumentasikan solusinya.*

---

## 🗓️ 14-Month Learning Roadmap

Estimasi pembelajaran mandiri dengan durasi sekitar **2–3 jam per hari**:

| Phase | Main Focus | Expected Outcome |
| --- | --- | --- |
| **Phase 0** | Fundamental & Programming | Python, Git, Linux Basics |
| **Phase 1** | Networking & Cybersecurity | Network Analysis & Security Fundamentals |
| **Phase 2** | Infrastructure & DevSecOps | Docker, Automation, Secure Infrastructure |
| **Phase 3** | SOC, SIEM & SOAR | Monitoring, Detection & Incident Response |

#### Execution Strategy

* **Senin–Kamis:** Belajar mandiri dan pengembangan proyek.
* **Jumat–Sabtu:** Sinkronisasi dan pengerjaan PBL.
* **Minggu:** Review, evaluasi, dan *spaced repetition*.

#### PBL Integration

Fitur yang dikembangkan secara mandiri dapat dijadikan solusi teknis untuk kebutuhan proyek kelompok di kampus, seperti:

* *Log monitoring* untuk proyek infrastruktur.
* *Python automation* untuk administrasi sistem.
* *Security assessment* untuk aplikasi kelompok.
* *Dashboard monitoring* untuk demonstrasi proyek.

---

## 🧭 Learning Philosophy

1. **Understand, Don't Memorize** — Memahami konsep lebih penting daripada menghafal sintaks.
2. **Learn by Building** — Setiap materi sebisa mungkin memiliki implementasi nyata.
3. **Document Everything** — Kesalahan, eksperimen, dan solusi merupakan bagian dari proses belajar.
4. **Practice Consistently** — Konsistensi lebih penting daripada belajar secara berlebihan dalam waktu singkat.
5. **Connect the Dots** — Menghubungkan matematika, programming, networking, dan cybersecurity.
6. **Build, Break, Fix, Repeat** — Belajar melalui eksperimen dalam lingkungan yang aman.

---

## 🚀 Repository Goals

* [ ] Membangun Second Brain yang terstruktur.
* [ ] Menguasai Git dan Linux secara praktis.
* [ ] Memperkuat fondasi matematika dan programming.
* [ ] Mengembangkan **AKIMIKA** sebagai proyek SIEM/SOAR.
* [ ] Membangun Cyber Range pribadi.
* [ ] Menguasai dasar DevSecOps dan Cloud Security.
* [ ] Mengintegrasikan Threat Intelligence.
* [ ] Membangun portofolio proyek Cybersecurity.
* [ ] Menghubungkan pembelajaran akademik dengan proyek nyata.

---

## 📚 Learning Resources

| Platform | Purpose |
| --- | --- |
| **GitHub** | Version Control & Collaboration |
| **OverTheWire** | Linux & Security Challenges |
| **picoCTF** | Cybersecurity Practice |
| **OWASP** | Application Security |
| **MIT OpenCourseWare** | Academic Foundations |
| **Python Documentation** | Python Reference |
| **Docker Documentation** | Containerization |

---

## 📝 Documentation Status

<sub>Last updated: December 6, 2026</sub>

Repository ini akan terus diperbarui seiring bertambahnya pengetahuan, eksperimen, dan pengalaman.

> *"The goal is not to know everything. The goal is to keep learning, building, and improving."*

---

## 📄 License

Dokumentasi dan catatan personal dalam repository ini dapat menggunakan lisensi yang ditentukan oleh pemilik repository. Implementasi, kode, dan materi pihak ketiga tetap mengikuti lisensi aslinya.

**Learn → Build → Experiment → Document → Improve**



<sub>One step at a time. One system at a time.</sub>

```

### Beberapa perbaikan utama yang sudah dilakukan:
1. **Format Tabel Markdown:** Tabel pada bagian *Knowledge Domains*, *Planned Features*, *Mathematics Mapping*, *Spaced Repetition*, *14-Month Roadmap*, dan *Learning Resources* yang sebelumnya rusak (teks menyatu tanpa pemisah `|`) sudah diperbaiki agar terender rapi di GitHub.
2. **Syntax Highlighting:** Menambahkan label bahasa (`bash`, `python`, `text`) pada setiap *code block* agar warnanya muncul saat dibaca di GitHub.
3. **Link Daftar Isi (*Anchor Links*):** Menambahkan tautan aktif pada *Table of Contents* agar bisa langsung diklik menuju bagian terkait.
4. **Task List Interaktif:** Mengubah daftar *Repository Goals* menjadi *checkbox* (`- [ ]`) agar progresnya bisa dicentang langsung di tampilan GitHub.

```