# 🧠 Personal Knowledge Base — Learning & Technical Roadmap

> **A personal knowledge repository for continuous learning, technical experimentation, and project development.**

Repository ini merupakan pusat dokumentasi dan pengelolaan pengetahuan pribadi yang mencakup Git, Linux, Cybersecurity, SOC/SIEM, SOAR, DevSecOps, matematika, serta strategi pembelajaran akademik.

Tujuan utamanya bukan sekadar mengumpulkan catatan, tetapi membangun sistem belajar yang terstruktur, dapat dipraktikkan, dievaluasi, dan dikembangkan menjadi proyek nyata.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Knowledge Domains](#-knowledge-domains)
- [Technical Documentation](#-technical-documentation)
  - [Git Multi-Account Management](#1-git-multi-account-management-via-ssh)
  - [AKIMIKA — Custom SIEM/SOAR](#2-akimika--custom-siemsoar)
  - [Mathematics & Academic Roadmap](#3-mathematics--academic-roadmap)
  - [Learning Retention System](#4-learning-retention--time-management)
- [Learning Philosophy](#-learning-philosophy)
- [14-Month Learning Roadmap](#-14-month-learning-roadmap)
- [Repository Goals](#-repository-goals)
- [License](#-license)

---

## 🎯 Overview

**Personal Knowledge Base (Second Brain)** dirancang sebagai tempat penyimpanan pengetahuan yang terus berkembang.

Fokus pengembangan:

- Membangun fondasi teknis di bidang IT dan Cybersecurity.
- Mendokumentasikan eksperimen dan implementasi teknis.
- Menghubungkan teori akademik dengan praktik industri.
- Mengembangkan proyek open-source dan personal projects.
- Menerapkan sistem retensi ilmu agar pengetahuan tidak mudah terlupakan.

Repository ini bersifat *living documentation*, sehingga isi dan strukturnya dapat berubah mengikuti perkembangan kemampuan dan kebutuhan pembelajaran.

---

## 🗂️ Knowledge Domains

| Domain               | Fokus Pembelajaran                         |
| -------------------- | ------------------------------------------ |
| Git & GitHub         | Version Control, SSH, Multi-Account        |
| Linux & Networking   | System Administration, Network Security    |
| Cybersecurity        | Blue Team, Red Team, Threat Intelligence   |
| SOC & SIEM           | Log Collection, Detection Engineering      |
| SOAR                 | Security Automation, Incident Response     |
| DevSecOps            | Secure Development & Deployment            |
| Mathematics          | Discrete Mathematics, Calculus, Statistics |
| Programming          | Python, Automation, Scripting              |
| Academic Roadmap     | Course Mapping & Project-Based Learning    |
| Knowledge Management | Second Brain, Spaced Repetition            |

---

## ⚙️ Technical Documentation

### 1. Git Multi-Account Management via SSH

**Objective:** Mengelola beberapa akun GitHub dalam satu perangkat tanpa konflik autentikasi.

Permasalahan yang ingin diselesaikan:

- Memisahkan akun GitHub utama dan akun kedua.
- Menggunakan SSH key berbeda untuk setiap akun.
- Menghindari konflik identitas commit.
- Mengelola repository publik maupun privat secara terpisah.

**SSH Configuration Example**

```sshconfig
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

**Generate SSH Key**

```bash
ssh-keygen -t ed25519 \
-C "email_akun_kedua@example.com" \
-f ~/.ssh/id_ed25519_second
```

**Configure Repository Remote**

```bash
git remote add origin \
git@github-second:username_kedua/nama-repo.git
```

**Configure Local Commit Identity**

```bash
git config user.name "Username Akun Kedua"
git config user.email "email_akun_kedua@example.com"
```

**Important Notes:**

- SSH key harus didaftarkan ke akun GitHub yang sesuai.
- Gunakan `ssh -T git@github-second` untuk menguji autentikasi.
- Identitas commit berbeda dari identitas autentikasi SSH.
- Jangan pernah mengunggah private key ke repository.

---

### 2. AKIMIKA — Custom SIEM/SOAR

**Objective:** Mengembangkan sistem monitoring dan automasi keamanan berbasis Python yang dapat berkembang dari log collector menjadi ekosistem pertahanan siber.

**Core Architecture**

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

**Planned Features**

| Component           | Description                                      |
| ------------------- | ------------------------------------------------ |
| Log Collector       | Mengumpulkan log dari berbagai sumber            |
| SIEM Engine         | Memproses dan menganalisis event                 |
| Threat Intelligence | Memperkaya data menggunakan sumber eksternal     |
| Alert Management    | Mengelola notifikasi dan prioritas insiden       |
| SOAR Engine         | Mengotomatisasi respons keamanan                 |
| Database            | Penyimpanan event menggunakan SQLite             |
| Integrity Layer     | Mendeteksi manipulasi data melalui hash chaining |

**Threat Intelligence Integration**

Rencana integrasi layanan:

- VirusTotal — Analisis reputasi IP, domain, dan file hash.
- AbuseIPDB — Pemeriksaan reputasi alamat IP.
- AlienVault OTX — Threat Intelligence berbasis komunitas.

**Interactive SOAR**

Mengembangkan sistem interaksi dua arah melalui webhook dan bot.

Contoh alur:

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

Contoh tindakan:

- Memblokir IP berbahaya.
- Mengelola firewall menggunakan UFW atau iptables.
- Memperbarui Cloudflare security rules.
- Menjalankan playbook respons insiden.

> ⚠️ Setiap tindakan yang mengubah konfigurasi keamanan harus melewati validasi, autentikasi, otorisasi, dan mekanisme persetujuan. Hindari eksekusi perintah arbitrer melalui webhook.

**Anti-Alert Fatigue**

Strategi mengurangi notifikasi berlebihan:

- Event deduplication.
- Rate limiting.
- Alert grouping.
- Time-window correlation (contoh: 5 menit).
- Prioritas berdasarkan tingkat ancaman.

**Log Integrity — Tamper-Evident**

Menggunakan SHA-256 hash chaining untuk mendeteksi perubahan pada catatan insiden.

Konsep sederhana:

```python
current_hash = SHA256(
    previous_hash + current_event
)
```

Hash chaining membantu mendeteksi manipulasi, tetapi tidak menjamin keamanan apabila penyerang dapat mengubah seluruh database beserta rantai hash. Pertimbangkan penyimpanan checkpoint atau salinan audit di lokasi terpisah.

**Testing Environment**

Seluruh eksperimen dilakukan dalam:

- Local Cyber Range.
- Isolated Virtual Machines.
- Docker Containers.
- Simulated Attack Scenarios.
- Controlled Red Team vs Blue Team Exercises.

---

### 3. Mathematics & Academic Roadmap

**Objective:** Menghubungkan materi matematika dan mata kuliah akademik dengan kebutuhan praktis Cybersecurity.

#### Mathematics Mapping

| Mathematical Foundation | Technical Application                |
| ----------------------- | ------------------------------------ |
| Discrete Mathematics    | Cryptography, Boolean Algebra, Logic |
| Number Theory           | Modular Arithmetic, RSA Concepts     |
| Bitwise Operations      | XOR, Binary Operations               |
| Calculus                | Continuous Modeling, Rate of Change  |
| Statistics              | Anomaly Detection, Data Analysis     |
| Probability             | Risk Analysis, Machine Learning      |

#### Academic Course Mapping

**Discrete Mathematics → Applied Cryptography**

Materi yang diprioritaskan:

- Logika matematika.
- Himpunan dan relasi.
- Teori bilangan.
- Aritmetika modulo.
- Boolean algebra.
- Operasi bit.

Praktik:

- Python `hashlib`.
- Python `cryptography`.
- OpenSSL.
- TLS.
- AES dan RSA.

**Calculus → Statistics & Probability → AI for Cybersecurity**

Materi yang diprioritaskan:

- Fungsi dan limit.
- Turunan dan integral.
- Distribusi probabilitas.
- Statistik deskriptif.
- Analisis data.
- Dasar Machine Learning.

Praktik:

- Analisis pola trafik jaringan.
- Deteksi anomali.
- Analisis dataset keamanan.
- Eksperimen model Machine Learning.

#### General Academic Subjects

Mata kuliah umum dan pendukung yang perlu dipersiapkan:

- Pendidikan Pancasila.
- Pendidikan Kewarganegaraan.
- Bahasa Indonesia.
- Bahasa Inggris.
- Pendidikan Agama.
- Fisika Dasar.
- Kewirausahaan.
- Metodologi Penelitian.
- Hukum dan Etika Siber.

*Catatan: Pemetaan ini merupakan roadmap belajar mandiri, bukan pengganti kurikulum resmi atau jaminan urutan mata kuliah.*

---

### 4. Learning Retention & Time Management

**Objective:** Membangun sistem pembelajaran jangka panjang yang menjaga retensi ilmu sekaligus mengakomodasi kegiatan akademik dan Project-Based Learning (PBL).

#### Learning Principles

**80:20 Learning Principle**

Memprioritaskan materi fundamental yang memberikan dampak besar terhadap kemampuan praktik.

**First 20 Hours**

Fokus pada penguasaan dasar sebelum mengejar materi lanjutan.

Target:

- Memahami konsep utama.
- Mencoba implementasi sederhana.
- Menyelesaikan mini project.
- Mengevaluasi pemahaman.

**Spaced Repetition — 1-7-30**

| Interval | Activity                                |
| -------- | --------------------------------------- |
| Day 1    | Mengulang praktik tanpa melihat catatan |
| Day 7    | Mengimplementasikan kembali konsep      |
| Day 30   | Menguji pemahaman secara mandiri        |

Tambahan:

- Minimal satu soal acak setiap akhir pekan.
- Gunakan picoCTF atau OverTheWire.
- Evaluasi kesalahan dan dokumentasikan solusinya.

**Interleaving Learning**

Menggabungkan kemampuan dari fase pembelajaran sebelumnya ke fase baru.

Contoh:

```text
Python Scripting
       |
       v
Log Parsing
       |
       v
Linux Administration
       |
       v
Docker Environment
       |
       v
Security Monitoring
```

Tujuannya adalah memastikan kemampuan lama tetap digunakan dan tidak hanya menjadi pengetahuan pasif.

---

## 🗓️ 14-Month Learning Roadmap

Roadmap ini merupakan estimasi pembelajaran mandiri dengan durasi sekitar 2–3 jam per hari.

| Phase   | Main Focus                 | Expected Outcome                          |
| ------- | -------------------------- | ----------------------------------------- |
| Phase 0 | Fundamental & Programming  | Python, Git, Linux Basics                 |
| Phase 1 | Networking & Cybersecurity | Network Analysis & Security Fundamentals  |
| Phase 2 | Infrastructure & DevSecOps | Docker, Automation, Secure Infrastructure |
| Phase 3 | SOC, SIEM & SOAR           | Monitoring, Detection & Incident Response |

**Execution Strategy**

- Senin–Kamis: Belajar mandiri dan pengembangan proyek.
- Jumat–Sabtu: Sinkronisasi dan pengerjaan PBL.
- Minggu: Review, evaluasi, dan spaced repetition.

**PBL Integration**

Proyek mandiri tidak harus berdiri sendiri.

Jika memungkinkan, fitur yang dikembangkan secara mandiri dapat dijadikan solusi teknis untuk kebutuhan proyek kelompok di kampus.

Contoh:

- Log monitoring untuk proyek infrastruktur.
- Python automation untuk administrasi sistem.
- Security assessment untuk aplikasi kelompok.
- Dashboard monitoring untuk demonstrasi proyek.

---

## 🧭 Learning Philosophy

Repository ini dibangun berdasarkan beberapa prinsip:

1. **Understand, Don't Memorize** — Memahami konsep lebih penting daripada menghafal sintaks.
2. **Learn by Building** — Setiap materi sebisa mungkin memiliki implementasi nyata.
3. **Document Everything** — Kesalahan, eksperimen, dan solusi merupakan bagian dari proses belajar.
4. **Practice Consistently** — Konsistensi lebih penting daripada belajar secara berlebihan dalam waktu singkat.
5. **Connect the Dots** — Menghubungkan matematika, programming, networking, dan cybersecurity.
6. **Build, Break, Fix, Repeat** — Belajar melalui eksperimen dalam lingkungan yang aman.

---

## 🚀 Repository Goals

Target jangka panjang:

- [ ] Membangun Second Brain yang terstruktur.
- [ ] Menguasai Git dan Linux secara praktis.
- [ ] Memperkuat fondasi matematika dan programming.
- [ ] Mengembangkan AKIMIKA sebagai proyek SIEM/SOAR.
- [ ] Membangun Cyber Range pribadi.
- [ ] Menguasai dasar DevSecOps dan Cloud Security.
- [ ] Mengintegrasikan Threat Intelligence.
- [ ] Membangun portofolio proyek Cybersecurity.
- [ ] Menghubungkan pembelajaran akademik dengan proyek nyata.

---

## 📚 Learning Resources

Beberapa platform yang dapat digunakan untuk mendukung pembelajaran:

| Platform                                           | Purpose                         |
| -------------------------------------------------- | ------------------------------- |
| [GitHub](https://github.com/)                      | Version Control & Collaboration |
| [OverTheWire](https://overthewire.org/)            | Linux & Security Challenges     |
| [picoCTF](https://picoctf.org/)                    | Cybersecurity Practice          |
| [OWASP](https://owasp.org/)                        | Application Security            |
| [MIT OpenCourseWare](https://ocw.mit.edu/)         | Academic Foundations            |
| [Python Documentation](https://docs.python.org/3/) | Python Reference                |
| [Docker Documentation](https://docs.docker.com/)   | Containerization                |

---

## 📝 Documentation Status

\<sub>Last updated: December 6, 2026\</sub>

Repository ini akan terus diperbarui seiring bertambahnya pengetahuan, eksperimen, dan pengalaman.

**The goal is not to know everything. The goal is to keep learning, building, and improving.**

---

## 📄 License

Dokumentasi dan catatan personal dalam repository ini dapat menggunakan lisensi yang ditentukan oleh pemilik repository.

Implementasi, kode, dan materi pihak ketiga tetap mengikuti lisensi aslinya.

---

\<p align="center">   \<b>Learn → Build → Experiment → Document → Improve\</b>   \<br>   \<sub>One step at a time. One system at a time.\</sub> \</p>
