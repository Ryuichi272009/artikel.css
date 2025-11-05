# Entity Relationship Diagram (ERD)
## Sistem Pemesanan Lapangan Futsal

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    ENTITY RELATIONSHIP DIAGRAM                              │
│                  Sistem Pemesanan Lapangan Futsal                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘


┌──────────────────────┐
│       USERS          │
├──────────────────────┤
│ PK  id               │
│     nama             │
│     email (UNIQUE)   │
│     password         │
│     no_telepon       │
│     role             │
│     created_at       │
│     updated_at       │
└──────────────────────┘
         │
         │ 1
         │
         │ has many
         │
         │ N
         ▼
┌──────────────────────┐         N                1  ┌──────────────────────┐
│     PEMESANAN        │◄──────────────────────────────│     LAPANGAN         │
├──────────────────────┤        books                 ├──────────────────────┤
│ PK  id               │                              │ PK  id               │
│     kode_booking     │                              │     nama_lapangan    │
│ FK  user_id          │                              │     tipe             │
│ FK  lapangan_id      │                              │     ukuran           │
│     tanggal_booking  │                              │     harga_per_jam    │
│     jam_mulai        │                              │     fasilitas        │
│     jam_selesai      │                              │     foto             │
│     durasi_jam       │                              │     status           │
│     total_harga      │                              │     created_at       │
│     status_booking   │                              │     updated_at       │
│     catatan          │                              └──────────────────────┘
│     created_at       │                                       │
│     updated_at       │                                       │ 1
└──────────────────────┘                                       │
         │                                                     │ has many
         │ 1                                                   │
         │                                                     │ N
         │ has one                                             ▼
         │                                              ┌──────────────────────┐
         │ 1                                            │  JADWAL_LAPANGAN     │
         ▼                                              ├──────────────────────┤
┌──────────────────────┐                               │ PK  id               │
│    PEMBAYARAN        │                               │ FK  lapangan_id      │
├──────────────────────┤                               │     tanggal          │
│ PK  id               │                               │     jam_mulai        │
│ FK  pemesanan_id     │                               │     jam_selesai      │
│     metode_pembayaran│                               │     status           │
│     jumlah           │                               │     created_at       │
│     status_pembayaran│                               └──────────────────────┘
│     bukti_pembayaran │
│     tanggal_bayar    │
│     created_at       │
│     updated_at       │
└──────────────────────┘


┌──────────────────────┐
│       USERS          │
└──────────────────────┘
         │
         │ 1
         │
         │ writes
         │
         │ N
         ▼
┌──────────────────────┐         N                1  ┌──────────────────────┐
│       REVIEW         │◄──────────────────────────────│     LAPANGAN         │
├──────────────────────┤        has reviews           └──────────────────────┘
│ PK  id               │
│ FK  pemesanan_id     │
│ FK  user_id          │
│ FK  lapangan_id      │
│     rating           │
│     komentar         │
│     created_at       │
└──────────────────────┘
         ▲
         │ N
         │
         │ has one
         │
         │ 1
┌──────────────────────┐
│     PEMESANAN        │
└──────────────────────┘


═══════════════════════════════════════════════════════════════════════════════

KETERANGAN RELASI:

1. USERS (1) ──→ (N) PEMESANAN
   Satu user dapat membuat banyak pemesanan

2. LAPANGAN (1) ──→ (N) PEMESANAN
   Satu lapangan dapat dipesan berkali-kali

3. LAPANGAN (1) ──→ (N) JADWAL_LAPANGAN
   Satu lapangan memiliki banyak jadwal waktu

4. PEMESANAN (1) ──→ (1) PEMBAYARAN
   Satu pemesanan memiliki satu pembayaran

5. PEMESANAN (1) ──→ (1) REVIEW
   Satu pemesanan dapat memiliki satu review

6. USERS (1) ──→ (N) REVIEW
   Satu user dapat membuat banyak review

7. LAPANGAN (1) ──→ (N) REVIEW
   Satu lapangan dapat memiliki banyak review

═══════════════════════════════════════════════════════════════════════════════

CARDINALITAS:
- 1 : One (Satu)
- N : Many (Banyak)
- PK : Primary Key
- FK : Foreign Key

═══════════════════════════════════════════════════════════════════════════════
```

## Penjelasan Entitas

### 1. USERS
Entitas yang menyimpan data pengguna sistem (customer dan admin)

### 2. LAPANGAN
Entitas yang menyimpan informasi lapangan futsal yang tersedia

### 3. JADWAL_LAPANGAN
Entitas yang menyimpan jadwal ketersediaan lapangan per tanggal dan jam

### 4. PEMESANAN
Entitas utama yang menyimpan transaksi pemesanan lapangan oleh user

### 5. PEMBAYARAN
Entitas yang menyimpan detail pembayaran dari setiap pemesanan

### 6. REVIEW
Entitas yang menyimpan ulasan dan rating dari user terhadap lapangan
