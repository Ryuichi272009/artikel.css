# Alur Sistem Pemesanan Lapangan Futsal

## 1. Alur Registrasi & Login

```
┌─────────────┐
│   START     │
└──────┬──────┘
       │
       ▼
┌─────────────────────┐
│ User Buka Aplikasi  │
└──────┬──────────────┘
       │
       ▼
    ┌──────┐
    │Punya │
    │Akun? │
    └┬────┬┘
     │NO  │YES
     │    │
     ▼    ▼
┌─────────┐  ┌──────────┐
│Register │  │  Login   │
│- Nama   │  │- Email   │
│- Email  │  │- Password│
│- Pass   │  └────┬─────┘
│- Telp   │       │
└────┬────┘       │
     │            │
     └────┬───────┘
          │
          ▼
    ┌──────────┐
    │Validasi  │
    │Data      │
    └────┬─────┘
         │
    ┌────┴────┐
    │Valid?   │
    └┬───────┬┘
  NO │       │ YES
     │       │
     ▼       ▼
┌─────────┐ ┌──────────────┐
│Tampilkan│ │Masuk ke      │
│Error    │ │Dashboard     │
└─────────┘ └──────────────┘
```

## 2. Alur Pemesanan Lapangan (Customer)

```
┌──────────────────┐
│   Dashboard      │
│   Customer       │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Lihat Daftar     │
│ Lapangan         │
│ - Indoor/Outdoor │
│ - Harga          │
│ - Fasilitas      │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Pilih Lapangan   │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Pilih Tanggal    │
│ & Jam            │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Cek Ketersediaan │
│ Jadwal           │
└────────┬─────────┘
         │
    ┌────┴────┐
    │Tersedia?│
    └┬───────┬┘
  NO │       │ YES
     │       │
     ▼       ▼
┌─────────┐ ┌──────────────────┐
│Pilih    │ │ Konfirmasi       │
│Jadwal   │ │ Pemesanan        │
│Lain     │ │ - Lapangan       │
└─────────┘ │ - Tanggal        │
            │ - Jam            │
            │ - Durasi         │
            │ - Total Harga    │
            └────────┬─────────┘
                     │
                     ▼
            ┌──────────────────┐
            │ Generate Kode    │
            │ Booking          │
            │ Status: PENDING  │
            └────────┬─────────┘
                     │
                     ▼
            ┌──────────────────┐
            │ Pilih Metode     │
            │ Pembayaran       │
            │ - Transfer Bank  │
            │ - E-Wallet       │
            │ - Cash           │
            └────────┬─────────┘
                     │
                     ▼
            ┌──────────────────┐
            │ Upload Bukti     │
            │ Pembayaran       │
            │ (jika transfer)  │
            └────────┬─────────┘
                     │
                     ▼
            ┌──────────────────┐
            │ Notifikasi       │
            │ Pemesanan Sukses │
            │ (Email/WhatsApp) │
            └────────┬─────────┘
                     │
                     ▼
            ┌──────────────────┐
            │ Tunggu Konfirmasi│
            │ Admin            │
            └──────────────────┘
```

## 3. Alur Konfirmasi Pemesanan (Admin)

```
┌──────────────────┐
│   Dashboard      │
│   Admin          │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Lihat Daftar     │
│ Pemesanan Baru   │
│ Status: PENDING  │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Pilih Pemesanan  │
│ untuk Dicek      │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Verifikasi       │
│ - Data Customer  │
│ - Jadwal         │
│ - Pembayaran     │
└────────┬─────────┘
         │
    ┌────┴────┐
    │Valid?   │
    └┬───────┬┘
  NO │       │ YES
     │       │
     ▼       ▼
┌─────────┐ ┌──────────────────┐
│Tolak    │ │ Konfirmasi       │
│Pemesanan│ │ Pemesanan        │
│Status:  │ │ Status:          │
│CANCELLED│ │ CONFIRMED        │
└────┬────┘ └────────┬─────────┘
     │               │
     │               ▼
     │      ┌──────────────────┐
     │      │ Update Jadwal    │
     │      │ Lapangan         │
     │      │ Status: DIPESAN  │
     │      └────────┬─────────┘
     │               │
     └───────┬───────┘
             │
             ▼
    ┌──────────────────┐
    │ Kirim Notifikasi │
    │ ke Customer      │
    │ (Email/WhatsApp) │
    └──────────────────┘
```

## 4. Alur Penggunaan Lapangan

```
┌──────────────────┐
│ Hari H Pemesanan │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Customer Datang  │
│ ke Lokasi        │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Tunjukkan Kode   │
│ Booking ke Admin │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Admin Verifikasi │
│ Kode Booking     │
└────────┬─────────┘
         │
    ┌────┴────┐
    │Valid?   │
    └┬───────┬┘
  NO │       │ YES
     │       │
     ▼       ▼
┌─────────┐ ┌──────────────────┐
│Tolak    │ │ Izinkan Masuk    │
│Akses    │ │ ke Lapangan      │
└─────────┘ └────────┬─────────┘
                     │
                     ▼
            ┌──────────────────┐
            │ Customer Main    │
            │ Sesuai Durasi    │
            └────────┬─────────┘
                     │
                     ▼
            ┌──────────────────┐
            │ Waktu Selesai    │
            └────────┬─────────┘
                     │
                     ▼
            ┌──────────────────┐
            │ Update Status    │
            │ Booking:         │
            │ COMPLETED        │
            └────────┬─────────┘
                     │
                     ▼
            ┌──────────────────┐
            │ Update Jadwal    │
            │ Lapangan:        │
            │ SELESAI          │
            └──────────────────┘
```

## 5. Alur Review & Rating

```
┌──────────────────┐
│ Pemesanan        │
│ Status:          │
│ COMPLETED        │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Notifikasi       │
│ Request Review   │
│ ke Customer      │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Customer Buka    │
│ Form Review      │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Isi Review       │
│ - Rating (1-5)   │
│ - Komentar       │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Submit Review    │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Simpan ke        │
│ Database         │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Tampilkan Review │
│ di Halaman       │
│ Lapangan         │
└──────────────────┘
```

## 6. Alur Pembatalan Pemesanan

```
┌──────────────────┐
│ Customer Lihat   │
│ Riwayat Booking  │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Pilih Booking    │
│ yang Ingin       │
│ Dibatalkan       │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Cek Waktu        │
│ Pembatalan       │
└────────┬─────────┘
         │
    ┌────┴────────┐
    │< 24 jam     │
    │sebelum main?│
    └┬───────────┬┘
 YES │           │ NO
     │           │
     ▼           ▼
┌─────────┐ ┌──────────────────┐
│Tidak    │ │ Konfirmasi       │
│Bisa     │ │ Pembatalan       │
│Batal    │ └────────┬─────────┘
└─────────┘          │
                     ▼
            ┌──────────────────┐
            │ Update Status    │
            │ Booking:         │
            │ CANCELLED        │
            └────────┬─────────┘
                     │
                     ▼
            ┌──────────────────┐
            │ Update Jadwal    │
            │ Lapangan:        │
            │ TERSEDIA         │
            └────────┬─────────┘
                     │
                     ▼
            ┌──────────────────┐
            │ Proses Refund    │
            │ (jika ada)       │
            └────────┬─────────┘
                     │
                     ▼
            ┌──────────────────┐
            │ Kirim Notifikasi │
            │ Pembatalan       │
            └──────────────────┘
```

## Status Pemesanan

| Status | Deskripsi |
|--------|-----------|
| PENDING | Menunggu konfirmasi admin |
| CONFIRMED | Sudah dikonfirmasi, siap digunakan |
| CANCELLED | Dibatalkan oleh customer atau admin |
| COMPLETED | Sudah selesai digunakan |

## Status Pembayaran

| Status | Deskripsi |
|--------|-----------|
| PENDING | Menunggu pembayaran |
| SUCCESS | Pembayaran berhasil |
| FAILED | Pembayaran gagal |

## Status Jadwal Lapangan

| Status | Deskripsi |
|--------|-----------|
| TERSEDIA | Jadwal masih tersedia untuk dipesan |
| DIPESAN | Sudah dipesan oleh customer |
| SELESAI | Waktu pemesanan sudah selesai |
