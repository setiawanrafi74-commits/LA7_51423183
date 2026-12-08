# LA7_51423183
# Pertemuan 4 – Aplikasi CRUD Data Mahasiswa

Aplikasi desktop berbasis **Java Swing** untuk mengelola data mahasiswa (NPM, nama, dan kelas) dengan fitur **simpan, tampil, ubah, dan hapus**. Proyek ini dibuat sebagai tugas praktikum Pertemuan 4.

## Teknologi

| Komponen | Keterangan |
|----------|------------|
| Java + Maven | Bahasa pemrograman dan manajemen dependensi |
| Swing (NetBeans GUI Builder) | Tampilan antarmuka desktop |
| Hibernate 6.4.4 | ORM untuk akses database |
| Spring Context 6.1.4 | Dependency Injection |
| MySQL / MariaDB (XAMPP) | Database |

## Arsitektur

Proyek menggunakan pola **MVC** yang dilengkapi lapisan **DAO** dan **Service**.

```
src/main/java
├── app/          Main.java                  → titik masuk program
├── model/        ModelMahasiswa.java        → entity tabel tbl_mahasiswa
├── dao/          MahasiswaDAO.java          → akses database via Hibernate
├── service/      MahasiswaService.java      → lapisan bisnis
├── controller/   MahasiswaController.java   → penghubung View dan Service
├── view/         MahasiswaView.java (+ .form) → tampilan GUI
└── config/       HibernateUtil.java         → pengelola SessionFactory

src/main/resources
├── applicationContext.xml   → konfigurasi bean Spring (DAO & Service)
└── hibernate.cfg.xml        → konfigurasi koneksi Hibernate
```

- **Model**: memetakan tabel `tbl_mahasiswa` (kolom `id`, `npm`, `nama`, `kelas`).
- **DAO**: menangani operasi database.
- **Service**: lapisan bisnis yang memanggil DAO. DAO di-inject oleh Spring melalui setter.
- **Controller**: menghubungkan tampilan dengan Service.
- **View**: form GUI yang dibuat di NetBeans.

## Konfigurasi Database

Pengaturan ada di `src/main/resources/hibernate.cfg.xml`:

- Database: `db_akademik`
- URL: `jdbc:mysql://localhost:3306/db_akademik`
- Username: `root`
- Password: *(kosong)*

Tabel dibuat/diperbarui otomatis oleh Hibernate (`hbm2ddl.auto=update`).

## Cara Menjalankan

1. Jalankan **MySQL** melalui XAMPP.
2. Buat database kosong:
   ```sql
   CREATE DATABASE db_akademik;
   ```
3. Sesuaikan username dan password di `hibernate.cfg.xml` bila perlu.
4. Build dan jalankan proyek:
   ```bash
   mvn clean compile
   mvn exec:java
   ```
   Atau buka proyek di NetBeans, lalu jalankan `app.Main`.
