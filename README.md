# Sistem Pemesanan Lapangan Futsal

Dokumentasi lengkap skema dan alur sistem pemesanan lapangan futsal.

## 📋 Daftar Isi

1. [Skema Database](#skema-database)
2. [Entity Relationship Diagram](#entity-relationship-diagram)
3. [Alur Sistem](#alur-sistem)
4. [API Endpoints](#api-endpoints)

## 📊 Skema Database

Sistem ini menggunakan 6 tabel utama:

1. **Users** - Menyimpan data pengguna (customer & admin)
2. **Lapangan** - Menyimpan informasi lapangan futsal
3. **Jadwal_Lapangan** - Menyimpan jadwal ketersediaan lapangan
4. **Pemesanan** - Menyimpan transaksi pemesanan
5. **Pembayaran** - Menyimpan data pembayaran
6. **Review** - Menyimpan ulasan dan rating

Lihat detail lengkap di: [SKEMA_DATABASE.md](./SKEMA_DATABASE.md)

## 🔗 Entity Relationship Diagram

ERD menunjukkan relasi antar tabel:

- Users (1) → (N) Pemesanan
- Lapangan (1) → (N) Pemesanan
- Lapangan (1) → (N) Jadwal_Lapangan
- Pemesanan (1) → (1) Pembayaran
- Pemesanan (1) → (1) Review
- Users (1) → (N) Review
- Lapangan (1) → (N) Review

Lihat diagram lengkap di: [ERD_DIAGRAM.md](./ERD_DIAGRAM.md)

## 🔄 Alur Sistem

Sistem memiliki beberapa alur utama:

### 1. Alur Registrasi & Login
User mendaftar → Validasi → Login → Dashboard

### 2. Alur Pemesanan Lapangan
Pilih Lapangan → Pilih Jadwal → Konfirmasi → Pembayaran → Tunggu Konfirmasi Admin

### 3. Alur Konfirmasi (Admin)
Lihat Pemesanan Baru → Verifikasi → Konfirmasi/Tolak → Notifikasi Customer

### 4. Alur Penggunaan Lapangan
Customer Datang → Verifikasi Kode Booking → Main → Selesai

### 5. Alur Review & Rating
Pemesanan Selesai → Request Review → Customer Isi Review → Submit

### 6. Alur Pembatalan
Pilih Booking → Cek Waktu → Konfirmasi Batal → Refund (jika ada)

Lihat detail lengkap di: [ALUR_SISTEM.md](./ALUR_SISTEM.md)

## 🔌 API Endpoints

API menggunakan RESTful architecture dengan base URL:
```
http://localhost:3000/api
```

### Kategori Endpoint:

1. **Authentication & User Management**
   - POST `/auth/register` - Registrasi user baru
   - POST `/auth/login` - Login user
   - GET `/auth/profile` - Get profile user
   - PUT `/auth/profile` - Update profile

2. **Lapangan Management**
   - GET `/lapangan` - Get semua lapangan
   - GET `/lapangan/:id` - Get detail lapangan
   - POST `/lapangan` - Create lapangan (Admin)
   - PUT `/lapangan/:id` - Update lapangan (Admin)
   - DELETE `/lapangan/:id` - Delete lapangan (Admin)

3. **Jadwal Lapangan**
   - GET `/jadwal` - Get jadwal by lapangan & tanggal
   - POST `/jadwal` - Create jadwal (Admin)

4. **Pemesanan (Booking)**
   - POST `/pemesanan` - Create pemesanan
   - GET `/pemesanan` - Get pemesanan user
   - GET `/pemesanan/:id` - Get detail pemesanan
   - GET `/admin/pemesanan` - Get semua pemesanan (Admin)
   - PUT `/admin/pemesanan/:id/confirm` - Konfirmasi pemesanan (Admin)
   - PUT `/pemesanan/:id/cancel` - Cancel pemesanan
   - PUT `/admin/pemesanan/:id/complete` - Complete pemesanan (Admin)

5. **Pembayaran**
   - POST `/pembayaran` - Upload bukti pembayaran
   - PUT `/admin/pembayaran/:id/verify` - Verifikasi pembayaran (Admin)

6. **Review**
   - POST `/review` - Create review
   - GET `/review/lapangan/:lapangan_id` - Get reviews by lapangan

Lihat detail lengkap di: [API_ENDPOINTS.md](./API_ENDPOINTS.md)

## 🔐 Authentication

Sistem menggunakan JWT (JSON Web Token) untuk autentikasi:
- Token didapat setelah login berhasil
- Token berlaku selama 24 jam
- Sertakan token di header: `Authorization: Bearer {token}`

## 📱 Fitur Utama

### Untuk Customer:
- ✅ Registrasi dan login
- ✅ Lihat daftar lapangan
- ✅ Cek ketersediaan jadwal
- ✅ Booking lapangan
- ✅ Upload bukti pembayaran
- ✅ Lihat riwayat booking
- ✅ Batalkan booking
- ✅ Beri review dan rating

### Untuk Admin:
- ✅ Kelola data lapangan
- ✅ Kelola jadwal lapangan
- ✅ Konfirmasi pemesanan
- ✅ Verifikasi pembayaran
- ✅ Lihat semua transaksi
- ✅ Kelola user

## 🛠️ Teknologi yang Disarankan

### Backend:
- **Node.js** dengan Express.js atau **Python** dengan FastAPI
- **Database**: MySQL / PostgreSQL
- **Authentication**: JWT (jsonwebtoken)
- **File Upload**: Multer (Node.js) / FastAPI File Upload
- **Validation**: Joi / Yup / Pydantic

### Frontend:
- **React.js** atau **Vue.js**
- **State Management**: Redux / Vuex / Context API
- **UI Framework**: Tailwind CSS / Material-UI
- **HTTP Client**: Axios

### Additional:
- **Email Service**: Nodemailer / SendGrid
- **WhatsApp API**: Twilio / WA Business API
- **Payment Gateway**: Midtrans / Xendit (optional)

## 📝 Status & Enum Values

### Status Booking:
- `pending` - Menunggu konfirmasi
- `confirmed` - Sudah dikonfirmasi
- `cancelled` - Dibatalkan
- `completed` - Selesai

### Status Pembayaran:
- `pending` - Menunggu pembayaran
- `success` - Pembayaran berhasil
- `failed` - Pembayaran gagal

### Status Jadwal:
- `tersedia` - Tersedia untuk booking
- `dipesan` - Sudah dipesan
- `selesai` - Waktu sudah lewat

### Role User:
- `admin` - Administrator
- `customer` - Pelanggan

## 🚀 Cara Implementasi

1. **Setup Database**
   - Buat database baru
   - Jalankan script SQL dari SKEMA_DATABASE.md
   - Setup koneksi database

2. **Setup Backend**
   - Install dependencies
   - Setup environment variables
   - Implementasi API endpoints
   - Setup authentication & authorization

3. **Setup Frontend**
   - Install dependencies
   - Setup routing
   - Implementasi UI components
   - Integrasi dengan API

4. **Testing**
   - Unit testing
   - Integration testing
   - User acceptance testing

5. **Deployment**
   - Setup production environment
   - Deploy backend & frontend
   - Setup domain & SSL

## 📞 Notifikasi

Sistem mengirim notifikasi melalui:
- **Email** - Konfirmasi booking, pembayaran, dll
- **WhatsApp** (optional) - Reminder booking

## 🔒 Keamanan

- Password di-hash menggunakan bcrypt
- JWT untuk autentikasi
- Input validation untuk mencegah SQL injection
- Rate limiting untuk mencegah abuse
- HTTPS untuk production

## 📈 Fitur Tambahan (Optional)

- Dashboard analytics untuk admin
- Export laporan ke PDF/Excel
- Sistem membership/loyalty
- Promo dan diskon
- Multi-language support
- Push notification
- Integration dengan payment gateway

---

## 📄 Lisensi

Dokumentasi ini dibuat untuk keperluan pengembangan sistem pemesanan lapangan futsal.

## 👨‍💻 Kontributor

Dibuat dengan ❤️ untuk memudahkan pengembangan sistem booking lapangan futsal.

---

**Catatan:** Dokumentasi ini adalah panduan umum. Sesuaikan dengan kebutuhan spesifik proyek Anda.
