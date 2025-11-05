# API Endpoints - Sistem Pemesanan Lapangan Futsal

## Base URL
```
http://localhost:3000/api
```

---

## 1. Authentication & User Management

### 1.1 Register User
**Endpoint:** `POST /auth/register`

**Request Body:**
```json
{
  "nama": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "no_telepon": "081234567890"
}
```

**Response Success (201):**
```json
{
  "success": true,
  "message": "Registrasi berhasil",
  "data": {
    "id": 1,
    "nama": "John Doe",
    "email": "john@example.com",
    "role": "customer"
  }
}
```

### 1.2 Login
**Endpoint:** `POST /auth/login`

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

**Response Success (200):**
```json
{
  "success": true,
  "message": "Login berhasil",
  "data": {
    "user": {
      "id": 1,
      "nama": "John Doe",
      "email": "john@example.com",
      "role": "customer"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

### 1.3 Get User Profile
**Endpoint:** `GET /auth/profile`

**Headers:**
```
Authorization: Bearer {token}
```

**Response Success (200):**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "nama": "John Doe",
    "email": "john@example.com",
    "no_telepon": "081234567890",
    "role": "customer"
  }
}
```

### 1.4 Update Profile
**Endpoint:** `PUT /auth/profile`

**Headers:**
```
Authorization: Bearer {token}
```

**Request Body:**
```json
{
  "nama": "John Doe Updated",
  "no_telepon": "081234567899"
}
```

---

## 2. Lapangan Management

### 2.1 Get All Lapangan
**Endpoint:** `GET /lapangan`

**Query Parameters:**
- `tipe` (optional): indoor | outdoor
- `status` (optional): aktif | nonaktif

**Response Success (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "nama_lapangan": "Lapangan A",
      "tipe": "indoor",
      "ukuran": "20x40m",
      "harga_per_jam": 150000,
      "fasilitas": "AC, Toilet, Kantin",
      "foto": "/uploads/lapangan-a.jpg",
      "status": "aktif",
      "rating_avg": 4.5
    }
  ]
}
```

### 2.2 Get Lapangan by ID
**Endpoint:** `GET /lapangan/:id`

**Response Success (200):**
```json
{
  "success": true,
  "data": {
    "id": 1,
    "nama_lapangan": "Lapangan A",
    "tipe": "indoor",
    "ukuran": "20x40m",
    "harga_per_jam": 150000,
    "fasilitas": "AC, Toilet, Kantin",
    "foto": "/uploads/lapangan-a.jpg",
    "status": "aktif",
    "reviews": [
      {
        "id": 1,
        "user_nama": "John Doe",
        "rating": 5,
        "komentar": "Lapangan bagus dan bersih",
        "created_at": "2025-11-01T10:00:00Z"
      }
    ]
  }
}
```

### 2.3 Create Lapangan (Admin Only)
**Endpoint:** `POST /lapangan`

**Headers:**
```
Authorization: Bearer {admin_token}
Content-Type: multipart/form-data
```

**Request Body:**
```json
{
  "nama_lapangan": "Lapangan B",
  "tipe": "outdoor",
  "ukuran": "25x45m",
  "harga_per_jam": 120000,
  "fasilitas": "Toilet, Parkir Luas",
  "foto": "file"
}
```

### 2.4 Update Lapangan (Admin Only)
**Endpoint:** `PUT /lapangan/:id`

**Headers:**
```
Authorization: Bearer {admin_token}
```

### 2.5 Delete Lapangan (Admin Only)
**Endpoint:** `DELETE /lapangan/:id`

**Headers:**
```
Authorization: Bearer {admin_token}
```

---

## 3. Jadwal Lapangan

### 3.1 Get Jadwal by Lapangan & Tanggal
**Endpoint:** `GET /jadwal`

**Query Parameters:**
- `lapangan_id` (required): ID lapangan
- `tanggal` (required): YYYY-MM-DD

**Response Success (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "lapangan_id": 1,
      "tanggal": "2025-11-10",
      "jam_mulai": "08:00:00",
      "jam_selesai": "09:00:00",
      "status": "tersedia"
    },
    {
      "id": 2,
      "lapangan_id": 1,
      "tanggal": "2025-11-10",
      "jam_mulai": "09:00:00",
      "jam_selesai": "10:00:00",
      "status": "dipesan"
    }
  ]
}
```

### 3.2 Create Jadwal (Admin Only)
**Endpoint:** `POST /jadwal`

**Headers:**
```
Authorization: Bearer {admin_token}
```

**Request Body:**
```json
{
  "lapangan_id": 1,
  "tanggal": "2025-11-10",
  "jam_mulai": "08:00:00",
  "jam_selesai": "09:00:00"
}
```

---

## 4. Pemesanan (Booking)

### 4.1 Create Pemesanan
**Endpoint:** `POST /pemesanan`

**Headers:**
```
Authorization: Bearer {token}
```

**Request Body:**
```json
{
  "lapangan_id": 1,
  "tanggal_booking": "2025-11-10",
  "jam_mulai": "08:00:00",
  "jam_selesai": "10:00:00",
  "durasi_jam": 2,
  "catatan": "Untuk acara kantor"
}
```

**Response Success (201):**
```json
{
  "success": true,
  "message": "Pemesanan berhasil dibuat",
  "data": {
    "id": 1,
    "kode_booking": "BK-20251110-001",
    "lapangan_id": 1,
    "tanggal_booking": "2025-11-10",
    "jam_mulai": "08:00:00",
    "jam_selesai": "10:00:00",
    "durasi_jam": 2,
    "total_harga": 300000,
    "status_booking": "pending"
  }
}
```

### 4.2 Get All Pemesanan (User)
**Endpoint:** `GET /pemesanan`

**Headers:**
```
Authorization: Bearer {token}
```

**Query Parameters:**
- `status` (optional): pending | confirmed | cancelled | completed

**Response Success (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "kode_booking": "BK-20251110-001",
      "lapangan": {
        "id": 1,
        "nama_lapangan": "Lapangan A"
      },
      "tanggal_booking": "2025-11-10",
      "jam_mulai": "08:00:00",
      "jam_selesai": "10:00:00",
      "total_harga": 300000,
      "status_booking": "confirmed",
      "status_pembayaran": "success"
    }
  ]
}
```

### 4.3 Get Pemesanan by ID
**Endpoint:** `GET /pemesanan/:id`

**Headers:**
```
Authorization: Bearer {token}
```

### 4.4 Get All Pemesanan (Admin)
**Endpoint:** `GET /admin/pemesanan`

**Headers:**
```
Authorization: Bearer {admin_token}
```

**Query Parameters:**
- `status` (optional): pending | confirmed | cancelled | completed
- `tanggal` (optional): YYYY-MM-DD

### 4.5 Confirm Pemesanan (Admin)
**Endpoint:** `PUT /admin/pemesanan/:id/confirm`

**Headers:**
```
Authorization: Bearer {admin_token}
```

**Response Success (200):**
```json
{
  "success": true,
  "message": "Pemesanan berhasil dikonfirmasi",
  "data": {
    "id": 1,
    "status_booking": "confirmed"
  }
}
```

### 4.6 Cancel Pemesanan
**Endpoint:** `PUT /pemesanan/:id/cancel`

**Headers:**
```
Authorization: Bearer {token}
```

**Response Success (200):**
```json
{
  "success": true,
  "message": "Pemesanan berhasil dibatalkan"
}
```

### 4.7 Complete Pemesanan (Admin)
**Endpoint:** `PUT /admin/pemesanan/:id/complete`

**Headers:**
```
Authorization: Bearer {admin_token}
```

---

## 5. Pembayaran

### 5.1 Create Pembayaran
**Endpoint:** `POST /pembayaran`

**Headers:**
```
Authorization: Bearer {token}
Content-Type: multipart/form-data
```

**Request Body:**
```json
{
  "pemesanan_id": 1,
  "metode_pembayaran": "transfer",
  "bukti_pembayaran": "file"
}
```

**Response Success (201):**
```json
{
  "success": true,
  "message": "Pembayaran berhasil diupload",
  "data": {
    "id": 1,
    "pemesanan_id": 1,
    "metode_pembayaran": "transfer",
    "jumlah": 300000,
    "status_pembayaran": "pending"
  }
}
```

### 5.2 Verify Pembayaran (Admin)
**Endpoint:** `PUT /admin/pembayaran/:id/verify`

**Headers:**
```
Authorization: Bearer {admin_token}
```

**Request Body:**
```json
{
  "status": "success"
}
```

---

## 6. Review

### 6.1 Create Review
**Endpoint:** `POST /review`

**Headers:**
```
Authorization: Bearer {token}
```

**Request Body:**
```json
{
  "pemesanan_id": 1,
  "lapangan_id": 1,
  "rating": 5,
  "komentar": "Lapangan sangat bagus dan bersih!"
}
```

**Response Success (201):**
```json
{
  "success": true,
  "message": "Review berhasil ditambahkan",
  "data": {
    "id": 1,
    "rating": 5,
    "komentar": "Lapangan sangat bagus dan bersih!"
  }
}
```

### 6.2 Get Reviews by Lapangan
**Endpoint:** `GET /review/lapangan/:lapangan_id`

**Response Success (200):**
```json
{
  "success": true,
  "data": {
    "rating_avg": 4.5,
    "total_reviews": 10,
    "reviews": [
      {
        "id": 1,
        "user_nama": "John Doe",
        "rating": 5,
        "komentar": "Lapangan sangat bagus dan bersih!",
        "created_at": "2025-11-05T10:00:00Z"
      }
    ]
  }
}
```

---

## Error Responses

### 400 Bad Request
```json
{
  "success": false,
  "message": "Data tidak valid",
  "errors": {
    "email": "Email sudah terdaftar"
  }
}
```

### 401 Unauthorized
```json
{
  "success": false,
  "message": "Token tidak valid atau sudah expired"
}
```

### 403 Forbidden
```json
{
  "success": false,
  "message": "Anda tidak memiliki akses"
}
```

### 404 Not Found
```json
{
  "success": false,
  "message": "Data tidak ditemukan"
}
```

### 500 Internal Server Error
```json
{
  "success": false,
  "message": "Terjadi kesalahan pada server"
}
```

---

## Authentication

Semua endpoint yang memerlukan autentikasi harus menyertakan token JWT di header:

```
Authorization: Bearer {token}
```

Token didapatkan setelah login berhasil dan berlaku selama 24 jam.

---

## Rate Limiting

- Maximum 100 requests per 15 minutes per IP
- Maximum 1000 requests per day per user

---

## Pagination

Untuk endpoint yang mengembalikan list data, gunakan query parameters:

- `page`: Nomor halaman (default: 1)
- `limit`: Jumlah data per halaman (default: 10, max: 100)

**Example:**
```
GET /lapangan?page=2&limit=20
```

**Response:**
```json
{
  "success": true,
  "data": [...],
  "pagination": {
    "current_page": 2,
    "total_pages": 5,
    "total_items": 50,
    "per_page": 20
  }
}
```
