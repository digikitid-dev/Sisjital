# Sijital 1 – Sistem Ujian Digital

Sistem ujian online berbasis PHP Native + MySQL.  
Ringan, tanpa framework, support CSV, PDF, TinyMCE, dan self-update via GitHub.

## 🎯 Fitur Utama
- 3 Role: Admin, Guru, Siswa
- Upload soal & data via CSV
- Ujian online dengan timer & randomisasi
- Cetak Kartu Ujian, Daftar Hadir, Berita Acara (TCPDF)
- Pengumuman dengan editor TinyMCE
- Chatbox internal
- Statistik hasil + export (CSV/PDF)
- Self-update dari GitHub
- Backup & log aktivitas

## ⚙️ Instalasi
1. Buat database `sijital`
2. Import `database.sql`
3. Letakkan folder di web server (misal: `htdocs/sijital`)
4. Sesuaikan koneksi di `config/config.php`
5. Buka di browser: `http://localhost/sijital/public/`

> Default admin:  
> Email: `admin@sijital.local`  
> Password: `password123`

## 🛠️ Teknologi
- PHP 8+ (Native)
- MySQL
- TCPDF (untuk PDF)
- TinyMCE (editor WYSIWYG)
- Alpine.js + TailwindCSS (opsional untuk UI)

---

Dibuat dengan ❤️ untuk sekolah digital.