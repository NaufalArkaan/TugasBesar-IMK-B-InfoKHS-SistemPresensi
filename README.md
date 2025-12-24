# 📚 InfoKHS UMM – Academic Information System (Frontend)

InfoKHS UMM adalah aplikasi **web frontend statis** yang mensimulasikan sistem informasi akademik mahasiswa Universitas Muhammadiyah Malang.  
Aplikasi ini dikembangkan untuk kebutuhan **Project Mata Kuliah Interaksi Manusia Komputer**, dengan fokus pada **UI/UX, alur sistem, dan interaksi pengguna**.

---

### Anggota Kelompok 8 (IMK B)
| Nama | Nim |
|------------|------|
| Syahrial Nur Faturrahman | 202410370110009 |
| Ismail Dwi Muh. Anugerah | 202410370110013 |
| Farid Al Farizi | 202410370110017 |
| Naufal Arkaan | 202410370110020 |

---

## 🎯 Tujuan Proyek
- Mensimulasikan sistem informasi akademik mahasiswa  
- Menampilkan dashboard jadwal, presensi, profile, dan menu akademik  
- Menerapkan alur **login → dashboard → fitur**  
- Menjadi **demo UI/UX** yang siap dipresentasikan dan dideploy  

---

## 🧩 Teknologi yang Digunakan
- **HTML5** – struktur halaman  
- **Tailwind CSS (CDN)** – styling UI  
- **JavaScript (Vanilla)** – interaksi & logic  
- **LocalStorage** – simulasi autentikasi login  
- **Vercel** – deployment (static hosting)  

> ⚠️ Proyek ini **tidak menggunakan backend** dan **tidak menggunakan database**.  
> Semua data bersifat simulasi untuk kebutuhan frontend.

---

## 📂 Struktur Folder
project-root/
├─ index.html # Dashboard (protected)
├─ login.html # Login page
├─ menu.html # Main Menu (Menu / Search / Tools – SPA style)
├─ profile.html # Profile & identity page
├─ schedule.html # Day and Course (Monday–Friday)
├─ schedule-day.html # Jadwal per hari (dinamis via query param)
├─ attendance.html # Halaman presensi kelas
├─ README.md # Dokumentasi proyek
└─ images/ # (opsional) icon / image


---


> ⚠️ Autentikasi ini **bersifat simulasi**, bukan sistem keamanan real.

---

## 🏠 Dashboard
Fitur utama:
- Greeting + foto profil user  
- Current Class (klik → presensi)  
- Today Class (validasi status kelas)  
- Schedule navigation  
- Main Menu & Logout  

### Status Kelas
| Mata Kuliah | Aksi |
|------------|------|
| Cloud Computing | Alert **Class is Over** |
| Cryptography & Network System | Masuk ke Presensi |
| Software Engineer | Alert **Class hasn’t started yet** |

---

## 📝 Presensi (Attendance)
- Klik **Submit** → presensi berhasil  
- Muncul alert **Successful Attendance**  
- Tombol submit berubah **hijau permanen**  
- Status presensi disimpan di `localStorage`  
- Presensi tidak bisa dilakukan dua kali  

---

## 📅 Schedule

### Day and Course
- Menampilkan hari **Monday – Friday**  
- Klik hari → detail jadwal hari tersebut  

### Course Schedule
- Jadwal berbeda tiap hari  


---

## 📋 Main Menu (Single Page Mode)
Halaman `menu.html` menggunakan **SPA-style ringan** dengan 3 mode panel kanan:

| Mode | Fungsi |
|------|-------|
| Menu | Navigasi akademik |
| Search | Pencarian & most searches |
| Tools | Tools akademik (Notes, CGPA, Results, dll) |

Perpindahan mode dilakukan **tanpa reload halaman** menggunakan JavaScript.

---

## 👤 Profile
Menampilkan:
- Foto & identitas mahasiswa  
- Informasi akademik  
- Kontak  
- Current / Ongoing Courses  
- Additional sections:  
  - Projects  
  - Certifications  
  - Patents  
  - Extra Curricular Activities  

---

## 🚀 Deployment (Vercel)

### Cara Deploy
1. Push project ke GitHub  
2. Login ke https://vercel.com  
3. Klik **New Project**  
4. Pilih repository project  
5. Framework Preset: **Other**  
6. Build Command: *(kosong)*  
7. Output Directory: *(kosong)*  
8. Klik **Deploy**  

### Catatan
- `index.html` adalah root dashboard  
- `login.html` tetap dapat diakses melalui `/login.html`  
- Semua navigasi menggunakan **relative path**  

---

## ⚠️ Keterbatasan Sistem
- Tidak ada backend  
- Tidak ada database  
- Login tidak aman (hanya simulasi)  
- Data hilang jika `localStorage` dihapus  

---

## 🧠 Catatan Akademik
Proyek ini dibuat untuk:
- Demonstrasi UI/UX  
- Simulasi alur sistem akademik  
- Penilaian struktur, konsistensi, dan interaksi frontend  

> Backend dan database dapat ditambahkan pada tahap pengembangan selanjutnya.

---

## ✅ Status Proyek
✔ Selesai  
✔ Siap dipresentasikan  
✔ Siap dideploy ke Vercel  
✔ Siap dinilai  

---

✨ Terima kasih telah menggunakan **InfoKHS UMM**




