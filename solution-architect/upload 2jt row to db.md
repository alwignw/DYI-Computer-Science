Untuk 2 juta row, kuncinya: **jangan insert per baris**. Gunakan jalur bulk load bawaan database, lalu kurangi overhead di sisi database selama proses load.

## 1. Pakai bulk load native, bukan INSERT biasa

| Database | Cara tercepat |
|---|---|
| PostgreSQL | `COPY ... FROM STDIN` (atau `\copy` dari psql) |
| MySQL/MariaDB | `LOAD DATA INFILE` / `LOAD DATA LOCAL INFILE` |
| SQL Server | `BULK INSERT`, `bcp`, atau `SqlBulkCopy` (.NET) |
| Oracle | SQL*Loader atau `INSERT /*+ APPEND */` |

Ini biasanya 10-100x lebih cepat daripada INSERT per baris. 2 juta row umumnya selesai dalam hitungan detik sampai beberapa menit.

## 2. Kalau terpaksa lewat aplikasi (Python/Java/dll.)

- **Batch insert**: 5.000-50.000 row per batch, bukan 1 row per query. Gunakan multi-row `VALUES` atau `executemany`.
- **Satu transaksi per batch**, bukan commit per baris.
- Di Python/Postgres: `psycopg` `copy()` atau `execute_values`. Di MySQL: `LOAD DATA`. Hindari ORM untuk load massal.
- **Jangan load seluruh file ke memori**. Baca streaming/chunk (misal `pandas.read_csv(chunksize=...)`).
- Paralelkan dengan beberapa worker kalau tabel tidak punya kontensi lock, tapi biasanya 4-8 koneksi sudah cukup.

## 3. Kurangi overhead di database

- **Drop atau disable index** (kecuali primary key) sebelum load, lalu **create ulang setelahnya**. Membangun index sekali di akhir jauh lebih cepat daripada memperbarui index tiap insert.
- **Disable trigger** dan foreign key check sementara kalau datanya sudah divalidasi (MySQL: `SET foreign_key_checks=0`; Postgres: `ALTER TABLE ... DISABLE TRIGGER`).
- **Load ke staging table dulu** (tanpa constraint/index, di Postgres bisa `UNLOGGED`), lalu `INSERT INTO ... SELECT` ke tabel final. Validasi dan transformasi dilakukan di sini.
- Postgres: naikkan `maintenance_work_mem` dan `max_wal_size` sementara, lalu jalankan `ANALYZE` setelah load.
- SQL Server: pakai recovery model `BULK_LOGGED` atau `SIMPLE` sementara, dan `TABLOCK` hint untuk minimal logging.

## 4. Praktik pendukung

- **Format file**: CSV sudah cukup. Kompres (gzip) kalau file ditransfer lewat jaringan.
- **Jalankan dekat database** (satu region/jaringan yang sama). Latensi jaringan sering jadi bottleneck lebih besar daripada database-nya.
- **Idempotent**: kalau gagal di tengah, harus bisa diulang. Pakai staging table + `INSERT ... ON CONFLICT` / `MERGE`, atau tabel log batch.
- **Validasi sesudah load**: cocokkan `COUNT(*)` dan checksum/total kolom kunci dengan file sumber.
- Untuk tabel yang sangat besar, pertimbangkan **partisi** supaya load dan maintenance lebih ringan.

## Pola yang biasanya paling aman dan cepat

1. Upload file CSV ke server/dekat DB
2. `COPY` / `LOAD DATA` ke **staging table** tanpa index
3. Validasi dan bersihkan di staging dengan SQL
4. `INSERT ... SELECT` / `MERGE` ke tabel final (dengan index dimatikan kalau tabelnya kosong/baru)
5. Rebuild index, `ANALYZE`, verifikasi jumlah row

Kalau kamu kasih tahu **database yang dipakai** (Postgres/MySQL/SQL Server/Oracle), **sumber datanya** (CSV, Excel, API, DB lain), dan **bahasa/tool** yang dipakai, saya bisa kasih contoh kode atau perintah yang spesifik, termasuk estimasi waktu realistisnya.