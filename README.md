# Gudang Alat: Dokumen Serah Terima

Status per 27-12-2026. Baca dokumen ini dulu sebelum mengubah kode.

## 1. Ringkasan
Aplikasi web untuk mengelola alat pribadi: daftar alat, peminjaman, master peminjam, wishlist, dan dashboard. Tampilan bergaya kios makanan cepat saji (menu kategori di kiri). Berorientasi tamu: siapa pun bisa melihat, hanya admin yang bisa mengubah.

**Stack:** PHP (PDO, tanpa framework), MySQL, CSS dan JavaScript biasa. Tanpa plugin atau CDN.

## 2. Preferensi pemilik
- Berdiskusi dalam bahasa Indonesia santai, sering lewat screenshot.
- PHP dan MySQL dipasang manual (bukan XAMPP), Windows, VS Code, DBeaver.
- Folder proyek lokal: `ORBIT`. Server: `localhost:8000`.
- Ingin file terpisah dan rapi, tampilan profesional.
- Detail, tambah, dan edit berupa **halaman**, bukan popup.
- Jatuh tempo, tombol WhatsApp, dan cek kondisi saat kembali sudah ditawarkan, **ditolak untuk sekarang**.

## 3. Menjalankan
1. Pastikan MySQL jalan dan ekstensi `pdo_mysql` aktif.
2. Instalasi baru: jalankan `schema.sql` (DBeaver: Alt+X), lalu sesuaikan `config.php`.
3. `php -d upload_max_filesize=5M -d post_max_size=8M -S localhost:8000`

`config.php` milik pemilik berisi password MySQL-nya. Jangan ditimpa.

## 4. File

| File | Isi |
|------|-----|
| `index.php` | Sesi, CSRF, semua aksi POST, routing, menu, daftar kartu, login, CSS utama, JS (drag and drop, tema) |
| `config.php` | Koneksi PDO (`$db`) |
| `auth.php` | Akun admin |
| `dashboard.php` | Statistik, grafik CSS, daftar peminjaman aktif |
| `detail.php` | Foto (zoom hover 2,5x), info, deskripsi, pinjamkan (cari peminjam), riwayat |
| `form.php` | Tambah dan edit alat (foto kiri, isian kanan) |
| `transaksi.php` | Riwayat semua pinjaman (admin) |
| `peminjam.php` | Master peminjam (admin) |
| `wishlist.php` | Alat yang ingin dibeli |
| `schema.sql` | Skema lengkap terbaru |
| `upgrade_*.sql` | Migrasi database lama, urutan: foto, peminjam, deskripsi, wishlist. Tidak perlu untuk instalasi baru |
| `uploads/` | Foto, dibuat otomatis |

File selain `index.php` di-`require` dari `index.php`. `gudang-alat.html` adalah versi web awal yang terpisah, bukan bagian versi PHP.

## 5. Routing dan aksi
GET: `?kat=Dashboard|Semua|<kategori>|Wishlist|Transaksi|Peminjam`, ditambah `detail=ID`, `edit=ID` (0 = baru), `ubah=ID`, `cari=`, `login`.

POST `aksi`: `login`, `logout`, `simpan`, `hapus`, `pinjam`, `kembali`, `simpan_peminjam`, `hapus_peminjam`, `simpan_wish`, `hapus_wish`, `beli_wish`. Semua wajib `token`. Selain `login` wajib admin. Sesudahnya redirect dengan `kat` dan `detail`, pesan lewat `$_SESSION['msg']`.

## 6. Database

```mermaid
erDiagram
  alat ||--o{ pinjam : "dipinjam"
  peminjam ||--o{ pinjam : "meminjam"
  alat {
    int id PK
    varchar nama
    varchar kategori
    int jumlah
    varchar lokasi
    varchar kondisi
    varchar foto
    text deskripsi
  }
  peminjam {
    int id PK
    varchar nama "unik"
    varchar telepon
  }
  pinjam {
    int id PK
    int alat_id FK
    int peminjam_id FK
    date tanggal
    date kembali "NULL = belum"
  }
  wishlist {
    int id PK
    varchar nama
    bigint harga
    tinyint prioritas "1 tinggi, 2 sedang, 3 rendah"
    varchar link
    varchar catatan
  }
```

## 7. Alur

```mermaid
flowchart TD
  M[Tambah peminjam] --> D[Detail alat]
  D --> P[Pilih peminjam, Pinjamkan] --> T[(Transaksi)]
  T --> K[Kembalikan dari Detail atau Transaksi]
  W[Wishlist] -->|Sudah dibeli| A[Alat baru, kategori Lainnya]
```

## 8. Aturan
- Tersedia = `jumlah` dikurangi pinjaman yang belum kembali. Sekali pinjam 1 unit.
- Jumlah tidak boleh di bawah unit yang sedang dipinjam.
- Menu kategori = daftar bawaan ditambah kategori baru dari data.
- Foto JPG, PNG, WebP, maks. 5 MB, nama acak. Foto lama dihapus saat diganti.
- Peminjam yang punya riwayat tidak bisa dihapus.
- Tamu tidak melihat nama peminjam, menu Transaksi, dan menu Peminjam.

## 9. Tampilan
- Menu kiri 210px, ikon di samping tulisan.
- Warna: merah `#c4161c`, kuning `#ffc72c`, gelap `#191615` / `#262220`.
- Mode gelap lewat `data-theme` pada `<html>`, disimpan di `localStorage`. Setiap halaman wajib punya tombol `id="tema"`.
- Form memakai kelas `.form`, tombol utama `.y`.

## 10. Status pengujian
Belum ada pengujian otomatis, dan kode belum dijalankan di lingkungan pembuatnya. Dari screenshot pemilik, yang tampil normal: daftar berfoto, mode gelap, login, halaman detail, form, halaman wishlist. `form.php` (perubahan terakhir) belum dikonfirmasi.

## 11. Kelemahan yang diketahui
- Password admin masih teks biasa (default `admin123`).
- `php -S` membuat `.sql` dan `.md` bisa diunduh. Jangan dipakai untuk akses publik.
- Menghapus alat ikut menghapus riwayatnya, termasuk saat masih dipinjam.
- Alat berkondisi Rusak masih bisa dipinjam.
- Kategori bernama Dashboard, Wishlist, Transaksi, atau Peminjam akan bentrok dengan menu.
- "Sudah dibeli" hanya membawa nama, harga dan catatan hilang.
- `kondisi` belum divalidasi di server.
- Ada sisa CSS tak terpakai di `index.php` (`.lapis`, `.besar`, `footer`).

## 12. Kandidat pengembangan
- [ ] Tanggal jatuh tempo dan tanda telat
- [ ] Pengingat WhatsApp
- [ ] Cek kondisi saat pengembalian
- [ ] Arsip alat, bukan hapus
- [ ] Hash password dan backup
- [ ] Pinjam lebih dari 1 unit
- [ ] Label QR
- [ ] Ekspor ke Excel
