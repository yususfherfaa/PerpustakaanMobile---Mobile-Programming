# 📚 Perpustakaan Mobile (Standalone Flutter App)

Aplikasi Perpustakaan versi Mobile yang berjalan **100% mandiri tanpa backend CodeIgniter 4** dan **database disimpan langsung di dalam file Dart**.

---

## 🚀 Fitur Utama

1. **Standalone & Offline-First (Tanpa CI4 / Server)**
   - Tidak memerlukan web server XAMPP, PHP, Apache, atau koneksi API eksternal.
   - Database disimpan dan dimodelkan langsung di dalam file Dart (`lib/database/initial_data.dart` & `lib/database/local_database.dart`).
   - Data otomatis dipersistensikan secara lokal dengan `SharedPreferences` dalam format JSON, sehingga perubahan data tetap tersimpan saat aplikasi ditutup dan dibuka kembali.

2. **Database Langsung File Dart (`lib/database/`)**
   - `initial_data.dart`: Menyimpan data awal (seeding) untuk tabel Admin, Kategori, Rak, Buku, Anggota, Peminjaman, dan Pengembalian.
   - `local_database.dart`: Engine basis data lengkap dengan operasi CRUD, pencarian, validasi stok buku, perhitungan denda otomatis (Rp 1.000/hari terlambat), hingga reset data kembali ke seed file Dart dengan 1 ketukan.

3. **Desain Mobile UI / UX Modern**
   - **Material 3 Dark Glassmorphism Theme**: Warna kontras tinggi yang nyaman di mata dengan aksen gradient ungu/cyan.
   - **Bottom Navigation Bar Mobile**: Navigasi responsif khas aplikasi mobile (Beranda, Katalog Buku, Transaksi Sirkulasi, dan Kelola/Master).
   - **Dashboard Stat Cards**: Ringkasan data KPI (Total Buku, Eksemplar, Anggota, Pinjaman Berjalan, Denda Kas) dan Aksi Cepat.
   - **Katalog Buku & Filter**: Pencarian instan berdasarkan judul/penulis/kode dan filter kategori horizontal.
   - **Manajemen Anggota**: Informasi lengkap profil peminjam dengan avatar gender, nomor kontak, dan alamat domisili.
   - **Sirkulasi Peminjaman & Pengembalian**: Peminjaman multi-buku dengan validasi stok real-time, serta kalkulasi denda otomatis saat buku dikembalikan.
   - **Master Kategori & Lokasi Rak**: Pengelolaan klasifikasi buku dan penempatan rak fisik.

---

## 📂 Struktur Direktori Proyek

```
perpustakaan_mobile/
├── pubspec.yaml
└── lib/
    ├── main.dart                          # Entrypoint aplikasi Flutter
    ├── theme/
    │   └── app_theme.dart                 # Konfigurasi Tema Mobile & Warna
    ├── models/
    │   ├── admin_model.dart               # Model Admin
    │   ├── anggota_model.dart             # Model Anggota Perpustakaan
    │   ├── buku_model.dart                # Model Buku
    │   ├── kategori_model.dart            # Model Kategori
    │   ├── rak_model.dart                 # Model Lokasi Rak
    │   ├── peminjaman_model.dart          # Model Header & Detail Peminjaman
    │   └── pengembalian_model.dart        # Model Pengembalian & Denda
    ├── database/
    │   ├── initial_data.dart              # Data awal tabel langsung file Dart
    │   └── local_database.dart            # Engine Database Dart (CRUD + Transaksi)
    └── screens/
        ├── splash_screen.dart             # Splash screen animasi & cek sesi
        ├── login_screen.dart              # Halaman login dengan tombol Quick Demo
        ├── main_navigation_screen.dart    # Mobile Bottom Navigation
        ├── dashboard_screen.dart          # Dashboard KPI & shortcut aksi
        ├── buku/
        │   ├── buku_list_screen.dart      # Daftar buku + search + filter
        │   ├── buku_form_screen.dart      # Form tambah / edit buku
        │   └── buku_detail_screen.dart    # Detail informasi buku
        ├── anggota/
        │   ├── anggota_list_screen.dart   # Daftar anggota peminjam
        │   └── anggota_form_screen.dart   # Form tambah / edit anggota
        ├── peminjaman/
        │   └── peminjaman_create_screen.dart # Form transaksi peminjaman baru
        ├── transaksi/
        │   └── transaksi_screen.dart      # Tab sirkulasi pinjam & kembali
        ├── master/
        │   ├── kategori_screen.dart       # Kelola kategori buku
        │   └── rak_screen.dart            # Kelola rak buku
        └── kelola/
            └── kelola_screen.dart         # Hub pengaturan & reset database
```

---

## 🔑 Akun Demo Siap Pakai

Tersedia tombol satu-klik pada layar login untuk mengisi akun secara otomatis:

| Level | Username | Password |
|---|---|---|
| **Administrator** | `admin` | `admin123` |
| **Petugas Sirkulasi** | `petugas` | `petugas123` |

---

## 📱 Cara Menjalankan Aplikasi

Buka terminal pada folder `perpustakaan_mobile`:

```bash
cd perpustakaan_mobile

# Mengambil dependencies
flutter pub get

# Menjalankan aplikasi pada perangkat / emulator / Chrome
flutter run
```

