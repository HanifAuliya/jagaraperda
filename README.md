<div align="center">

<img src="public/favicon/web-app-manifest-192x192.png" alt="Logo JAGA RAPERDA" width="96">

# JAGA RAPERDA Kalimantan Selatan

**Portal Aspirasi & Partisipasi Publik untuk Rancangan Peraturan Daerah**

Masyarakat dapat membaca Raperda, menyampaikan masukan, dan melacak tindak lanjutnya secara terbuka.

![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?logo=laravel&logoColor=white)
![Livewire](https://img.shields.io/badge/Livewire-3-FB70A9?logo=livewire&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)

</div>

![Beranda JAGA RAPERDA](docs/screenshots/01-beranda.png)

---

## Daftar Isi

- [Tentang](#tentang)
- [Fitur Utama](#fitur-utama)
- [Tangkapan Layar](#tangkapan-layar)
- [Teknologi](#teknologi)
- [Instalasi](#instalasi)
- [Alur Status Aspirasi](#alur-status-aspirasi)
- [Struktur Proyek](#struktur-proyek)

## Tentang

**JAGA RAPERDA** adalah wadah partisipasi publik dalam penyusunan Rancangan Peraturan Daerah (Raperda) di Provinsi Kalimantan Selatan. Warga bisa menyampaikan aspirasi tanpa perlu membuat akun. Setiap aspirasi mendapat **nomor laporan unik** (`JRP-YYYY-MM-NNNNNN`) untuk melacak statusnya. Petugas mengelola, menanggapi, dan menindaklanjuti aspirasi melalui panel admin.

## Fitur Utama

### Untuk Masyarakat

| Fitur | Keterangan |
| --- | --- |
| 📜 **Publikasi Raperda** | Daftar Raperda dengan pencarian, filter tahun dan status, serta berkas yang dapat diunduh |
| 📝 **Form Aspirasi** | Kirim masukan beserta lampiran (PDF/JPG/PNG), boleh anonim, dilindungi reCAPTCHA |
| 🔎 **Lacak Aspirasi** | Cek status dan tanggapan memakai nomor laporan |
| ✅ **Aspirasi Tersampaikan** | Etalase aspirasi yang sudah selesai ditindaklanjuti |
| 📰 **Berita & Galeri** | Publikasi kegiatan dan dokumentasi foto |
| 📱 **Responsif** | Nyaman diakses dari ponsel maupun desktop |

### Untuk Admin / Petugas

| Fitur | Keterangan |
| --- | --- |
| 📊 **Dashboard** | Statistik aspirasi, tren 12 bulan, distribusi status, indeks kepuasan (NSI), dan Top 5 Raperda |
| 📥 **Antrian Aspirasi** | Verifikasi, tanggapi, tolak, atau selesaikan aspirasi, dengan tenggat tindak lanjut |
| 🗂️ **CRUD Raperda, Berita, Galeri** | Manajemen konten lengkap berbasis Livewire |
| ⏰ **Auto-Expire** | Scheduler mingguan menandai aspirasi yang melewati tenggat sebagai *kadaluwarsa* |
| 🔐 **Keamanan** | Middleware admin, throttle unduhan berkas, dan pencegahan *path traversal* |
| 🗺️ **SEO** | `sitemap.xml` dinamis dan meta tag |

## Tangkapan Layar

### Halaman Publik

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/02-raperda.png" alt="Daftar Raperda"><p align="center"><b>Publikasi Raperda</b></p></td>
    <td width="50%"><img src="docs/screenshots/04-ajukan-aspirasi.png" alt="Form Aspirasi"><p align="center"><b>Form Aspirasi</b></p></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/05-tracking.png" alt="Lacak Status"><p align="center"><b>Lacak Status Laporan</b></p></td>
    <td><img src="docs/screenshots/06-aspirasi-sukses.png" alt="Aspirasi Tersampaikan"><p align="center"><b>Aspirasi Tersampaikan</b></p></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/07-publikasi.png" alt="Berita"><p align="center"><b>Berita / Publikasi</b></p></td>
    <td><img src="docs/screenshots/09-kontak.png" alt="Kontak"><p align="center"><b>Kontak</b></p></td>
  </tr>
</table>

### Panel Admin

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/11-admin-dashboard.png" alt="Dashboard Admin"><p align="center"><b>Dashboard</b></p></td>
    <td width="50%"><img src="docs/screenshots/12-admin-antrian-aspirasi.png" alt="Antrian Aspirasi"><p align="center"><b>Antrian Aspirasi</b></p></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/13-admin-raperda.png" alt="Manajemen Raperda"><p align="center"><b>Manajemen Raperda</b></p></td>
    <td><img src="docs/screenshots/14-admin-berita.png" alt="Manajemen Berita"><p align="center"><b>Manajemen Berita</b></p></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/screenshots/10-login.png" alt="Login Pegawai"><p align="center"><b>Login Khusus Pegawai</b></p></td>
  </tr>
</table>

### Tampilan Mobile

<p align="center">
  <img src="docs/screenshots/m1-beranda-mobile.png" alt="Beranda Mobile" width="260">
  &nbsp;&nbsp;
  <img src="docs/screenshots/m2-ajukan-mobile.png" alt="Form Aspirasi Mobile" width="260">
</p>

## Teknologi

- **Backend:** Laravel 12, Livewire 3, Laravel Breeze (autentikasi)
- **Frontend:** Bootstrap 5.3, Bootstrap Icons, SCSS, Alpine.js, SweetAlert2, Choices.js, Chart.js
- **Build tool:** Vite 7
- **Database:** MySQL 8
- **Lainnya:** Google reCAPTCHA (`anhskohbo/no-captcha`), Laravel Scheduler

## Instalasi

**Prasyarat:** PHP 8.2+, Composer, Node.js 20+, dan MySQL.

```bash
# 1. Clone repositori
git clone https://github.com/HanifAuliya/jagaraperda.git
cd jagaraperda

# 2. Pasang dependensi
composer install
npm install

# 3. Siapkan environment
cp .env.example .env
php artisan key:generate
```

Atur koneksi database dan kunci reCAPTCHA di `.env`:

```env
DB_DATABASE=jagaraperda
DB_USERNAME=root
DB_PASSWORD=

NOCAPTCHA_SITEKEY=your-site-key
NOCAPTCHA_SECRET=your-secret-key

# Password akun admin yang dibuat oleh seeder
SEED_ADMIN_PASSWORD=ganti-dengan-password-kuat
```

```bash
# 4. Migrasi dan data contoh
php artisan migrate --seed
php artisan storage:link

# 5. Jalankan aplikasi
npm run dev
php artisan serve
```

Buka `http://127.0.0.1:8000`. Login admin dengan email `admin@jagaraperda.org` dan password dari `SEED_ADMIN_PASSWORD`. Jika variabel itu kosong, password bawaannya `password`, jadi **selalu isi `SEED_ADMIN_PASSWORD` sebelum deploy ke production.**

Untuk menjalankan tugas terjadwal (auto-expire aspirasi), tambahkan cron di server:

```bash
* * * * * cd /path/to/project && php artisan schedule:run >> /dev/null 2>&1
```

## Alur Status Aspirasi

| Status | Arti |
| --- | --- |
| 🆕 **Baru Diajukan** | Aspirasi baru masuk dan menunggu verifikasi petugas |
| 🔍 **Terverifikasi** | Lolos verifikasi, menunggu tindak lanjut |
| 💬 **Ditanggapi** | Petugas sudah memberi tanggapan |
| ↩️ **Balasan Pelapor** | Pelapor membalas tanggapan petugas |
| ✅ **Selesai** | Aspirasi selesai ditindaklanjuti dan tampil di *Aspirasi Tersampaikan* |
| ⛔ **Ditolak** | Aspirasi tidak dapat diproses |
| ⌛ **Kadaluwarsa** | Melewati tenggat, ditandai otomatis oleh scheduler |

## Struktur Proyek

```
app/
├── Console/Commands/AspirasiAutoExpire.php   # Scheduler kadaluwarsa
├── Http/Controllers/                         # Raperda, Publikasi, Sitemap
├── Livewire/
│   ├── Admin/    # Dashboard, AspirasiQueue, RaperdaCrud, NewsCrud, GalleryCrud
│   └── Public/   # AspirasiForm, AspirasiTracking, AspirasiSuksesList, NewsIndex, GalleryGrid
└── Models/       # Aspirasi, Raperda, News, GalleryPhoto, TanggapanAspirasi, ...
resources/views/  # Blade & komponen Livewire
routes/web.php    # Rute publik & admin
docs/screenshots/ # Gambar untuk README
```

---

<div align="center">

Dikembangkan oleh **[Hanif Auliya](https://github.com/HanifAuliya)** · © 2026 JAGA RAPERDA Kalimantan Selatan

</div>
