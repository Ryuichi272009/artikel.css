# Skema Database Sistem Pemesanan Lapangan Futsal

## 1. Tabel Users (Pengguna)
Menyimpan informasi pengguna sistem

| Field | Type | Description | Constraint |
|-------|------|-------------|------------|
| id | INT | ID unik pengguna | PRIMARY KEY, AUTO_INCREMENT |
| nama | VARCHAR(100) | Nama lengkap pengguna | NOT NULL |
| email | VARCHAR(100) | Email pengguna | UNIQUE, NOT NULL |
| password | VARCHAR(255) | Password terenkripsi | NOT NULL |
| no_telepon | VARCHAR(20) | Nomor telepon | NOT NULL |
| role | ENUM | Role pengguna (admin, customer) | DEFAULT 'customer' |
| created_at | TIMESTAMP | Waktu pendaftaran | DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | Waktu update terakhir | ON UPDATE CURRENT_TIMESTAMP |

## 2. Tabel Lapangan
Menyimpan informasi lapangan futsal

| Field | Type | Description | Constraint |
|-------|------|-------------|------------|
| id | INT | ID unik lapangan | PRIMARY KEY, AUTO_INCREMENT |
| nama_lapangan | VARCHAR(100) | Nama lapangan | NOT NULL |
| tipe | ENUM | Tipe lapangan (indoor, outdoor) | NOT NULL |
| ukuran | VARCHAR(50) | Ukuran lapangan (misal: 20x40m) | NOT NULL |
| harga_per_jam | DECIMAL(10,2) | Harga sewa per jam | NOT NULL |
| fasilitas | TEXT | Deskripsi fasilitas | NULL |
| foto | VARCHAR(255) | Path foto lapangan | NULL |
| status | ENUM | Status lapangan (aktif, nonaktif) | DEFAULT 'aktif' |
| created_at | TIMESTAMP | Waktu dibuat | DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | Waktu update terakhir | ON UPDATE CURRENT_TIMESTAMP |

## 3. Tabel Jadwal_Lapangan
Menyimpan jadwal ketersediaan lapangan

| Field | Type | Description | Constraint |
|-------|------|-------------|------------|
| id | INT | ID unik jadwal | PRIMARY KEY, AUTO_INCREMENT |
| lapangan_id | INT | ID lapangan | FOREIGN KEY → Lapangan(id) |
| tanggal | DATE | Tanggal | NOT NULL |
| jam_mulai | TIME | Jam mulai | NOT NULL |
| jam_selesai | TIME | Jam selesai | NOT NULL |
| status | ENUM | Status (tersedia, dipesan, selesai) | DEFAULT 'tersedia' |
| created_at | TIMESTAMP | Waktu dibuat | DEFAULT CURRENT_TIMESTAMP |

## 4. Tabel Pemesanan (Booking)
Menyimpan data pemesanan lapangan

| Field | Type | Description | Constraint |
|-------|------|-------------|------------|
| id | INT | ID unik pemesanan | PRIMARY KEY, AUTO_INCREMENT |
| kode_booking | VARCHAR(20) | Kode booking unik | UNIQUE, NOT NULL |
| user_id | INT | ID pengguna pemesan | FOREIGN KEY → Users(id) |
| lapangan_id | INT | ID lapangan | FOREIGN KEY → Lapangan(id) |
| tanggal_booking | DATE | Tanggal pemesanan | NOT NULL |
| jam_mulai | TIME | Jam mulai main | NOT NULL |
| jam_selesai | TIME | Jam selesai main | NOT NULL |
| durasi_jam | INT | Durasi dalam jam | NOT NULL |
| total_harga | DECIMAL(10,2) | Total biaya | NOT NULL |
| status_booking | ENUM | Status (pending, confirmed, cancelled, completed) | DEFAULT 'pending' |
| catatan | TEXT | Catatan tambahan | NULL |
| created_at | TIMESTAMP | Waktu pemesanan dibuat | DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | Waktu update terakhir | ON UPDATE CURRENT_TIMESTAMP |

## 5. Tabel Pembayaran
Menyimpan data pembayaran

| Field | Type | Description | Constraint |
|-------|------|-------------|------------|
| id | INT | ID unik pembayaran | PRIMARY KEY, AUTO_INCREMENT |
| pemesanan_id | INT | ID pemesanan | FOREIGN KEY → Pemesanan(id) |
| metode_pembayaran | ENUM | Metode (transfer, cash, e-wallet) | NOT NULL |
| jumlah | DECIMAL(10,2) | Jumlah pembayaran | NOT NULL |
| status_pembayaran | ENUM | Status (pending, success, failed) | DEFAULT 'pending' |
| bukti_pembayaran | VARCHAR(255) | Path bukti transfer | NULL |
| tanggal_bayar | TIMESTAMP | Waktu pembayaran | NULL |
| created_at | TIMESTAMP | Waktu dibuat | DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | Waktu update terakhir | ON UPDATE CURRENT_TIMESTAMP |

## 6. Tabel Review
Menyimpan ulasan pengguna

| Field | Type | Description | Constraint |
|-------|------|-------------|------------|
| id | INT | ID unik review | PRIMARY KEY, AUTO_INCREMENT |
| pemesanan_id | INT | ID pemesanan | FOREIGN KEY → Pemesanan(id) |
| user_id | INT | ID pengguna | FOREIGN KEY → Users(id) |
| lapangan_id | INT | ID lapangan | FOREIGN KEY → Lapangan(id) |
| rating | INT | Rating 1-5 | CHECK (rating BETWEEN 1 AND 5) |
| komentar | TEXT | Komentar review | NULL |
| created_at | TIMESTAMP | Waktu review dibuat | DEFAULT CURRENT_TIMESTAMP |

## Relasi Antar Tabel

1. **Users → Pemesanan**: One-to-Many (Satu user bisa punya banyak pemesanan)
2. **Lapangan → Pemesanan**: One-to-Many (Satu lapangan bisa punya banyak pemesanan)
3. **Lapangan → Jadwal_Lapangan**: One-to-Many (Satu lapangan punya banyak jadwal)
4. **Pemesanan → Pembayaran**: One-to-One (Satu pemesanan punya satu pembayaran)
5. **Pemesanan → Review**: One-to-One (Satu pemesanan bisa punya satu review)
6. **Users → Review**: One-to-Many (Satu user bisa buat banyak review)
7. **Lapangan → Review**: One-to-Many (Satu lapangan bisa punya banyak review)

## Index untuk Optimasi

```sql
-- Index untuk pencarian cepat
CREATE INDEX idx_user_email ON Users(email);
CREATE INDEX idx_booking_kode ON Pemesanan(kode_booking);
CREATE INDEX idx_booking_tanggal ON Pemesanan(tanggal_booking);
CREATE INDEX idx_jadwal_tanggal ON Jadwal_Lapangan(tanggal);
CREATE INDEX idx_lapangan_status ON Lapangan(status);
```
