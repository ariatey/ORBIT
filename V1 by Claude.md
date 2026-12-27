# Gudang Alat: Dokumen Proyek

Acuan diskusi untuk versi **PHP + MySQL** (`index.php`). Kalau ada perubahan, perbarui dokumen ini juga.

## 1. Arsitektur

```mermaid
flowchart LR
  U[Browser] -->|GET / POST| P["index.php<br>(PHP, PDO)"]
  P -->|query| D[("MySQL<br>gudang_alat")]
  P -->|HTML + CSS| U
```

## 2. Database

```mermaid
erDiagram
  alat ||--o{ pinjam : "dipinjam lewat"
  alat {
    int id PK
    varchar nama
    varchar kategori
    int jumlah
    varchar lokasi
    varchar kondisi
  }
  pinjam {
    int id PK
    int alat_id FK
    varchar peminjam
    date tanggal
    date kembali "NULL = belum kembali"
  }
```

## 3. Tampilan

```
+----------+----------------------------------+
| Gudang   | Judul kategori                   |
| Alat     | [Cari] [Cari] [Tambah alat]      |
|----------| [Form tambah / detail]           |
| Semua    |                                  |
| Perkakas | +-------+ +-------+ +-------+    |
| Listrik  | | Kartu | | Kartu | | Kartu |    |
| ...      | +-------+ +-------+ +-------+    |
| Dipinjam |----------------------------------|
|          | [Nama peminjam]     [Pinjamkan]  |
+----------+----------------------------------+
```

## 4. Alur peminjaman

```mermaid
flowchart TD
  A[Centang alat] --> B[Isi nama peminjam]
  B --> C[Tekan Pinjamkan]
  C --> E{Stok tersedia?}
  E -->|Ya| F[Catat di tabel pinjam]
  E -->|Tidak| G[Alat dilewati]
  F --> H[Buka Detail alat]
  H --> I[Tekan Kembalikan]
  I --> J[Isi tanggal kembali]
```

## 5. Alur kelola alat

```mermaid
flowchart TD
  A{Aksi} -->|Tambah alat| B[Isi form] --> S[Simpan]
  A -->|Detail| C[Ubah data] --> S
  A -->|Detail| D[Hapus] --> K[Konfirmasi] --> X[Alat dan riwayat pinjam terhapus]
```

## 6. Aturan

- Tersedia = `jumlah` dikurangi pinjaman yang belum kembali.
- Sekali pinjam, 1 unit per alat.
- Jumlah tidak boleh lebih kecil dari unit yang sedang dipinjam.
- Nama alat wajib diisi. Kategori kosong menjadi "Lainnya".
- Kondisi: Baik, Perlu servis, Rusak. Alat rusak masih bisa dipinjam.

## 7. Menjalankan (PHP dan MySQL manual)

1. Cek PHP: `php -v`, lalu `php -m` dan pastikan ada `pdo_mysql`.
2. Kalau `pdo_mysql` belum ada di Windows: jalankan `php --ini`. Jika belum ada `php.ini`, salin `php.ini-development` menjadi `php.ini`. Aktifkan `extension_dir = "ext"` dan `extension=pdo_mysql` (hapus `;` di depannya).
3. Di Ubuntu/Debian: `sudo apt install php-mysql`.
4. Pastikan service MySQL berjalan.
5. Sesuaikan `$host`, `$user`, `$pass` di bagian atas `index.php`.
6. Di folder `index.php`, jalankan `php -S localhost:8000`.
7. Buka `http://localhost:8000`.

Server `php -S` hanya untuk pemakaian lokal atau pengembangan.

## 8. Belum ada (kandidat revisi)

- [ ] Login dan hak akses
- [ ] Halaman riwayat peminjaman
- [ ] Pinjam lebih dari 1 unit
- [ ] Foto alat
- [ ] Tanggal jatuh tempo
- [ ] Ekspor laporan

## 9. Catatan revisi

| No | Tanggal | Perubahan | Status |
|----|---------|-----------|--------|
| 1 | 27-12-2026 | Versi awal PHP + MySQL | Selesai dibuat, belum diuji |
