# Praktikum Pengembangan Web Service – Pertemuan 12
## Service Hashing Password, JWT & Upload File pada REST API Komik
 
Dokumen ini adalah bukti praktikum pembuatan **service hashing (bcrypt)**, **service JWT (jsonwebtoken)**, dan **upload file (multer)** pada REST API berbasis **Express.js + Sequelize + PostgreSQL**, beserta hasil pengujian endpoint menggunakan **Postman**.
 
---
 
## 1. Tujuan
 
1. Membuat service untuk **hashing password** agar password penulis tidak tersimpan sebagai teks biasa di database.
2. Membuat service untuk **JWT (JSON Web Token)** agar hanya pengguna yang sudah login yang dapat mengakses endpoint komik dan genre.
3. Membuat fitur **upload file gambar** (cover komik) menggunakan **multer**.
4. Menguji endpoint **register, login, CRUD komik, dan get by id** menggunakan Postman.
---
 
## 2. Teknologi yang Digunakan
 
| Teknologi | Fungsi |
|---|---|
| Node.js & Express.js | Framework REST API |
| PostgreSQL | Database |
| Sequelize & Sequelize CLI | ORM untuk koneksi dan query database |
| bcrypt | Hashing password |
| jsonwebtoken | Membuat dan memverifikasi JWT |
| multer | Upload file gambar komik |
| dotenv | Menyimpan konfigurasi rahasia di `.env` |
| nodemon | Menjalankan server dengan auto-restart |
| Postman | Pengujian endpoint |
 
---
 

## 3. Hasil Pengujian Postman
 
> Semua endpoint komik dan genre membutuhkan header:
> `Authorization: Bearer <token hasil login>`
 
### 4.1 Register
 
- **Method:** `POST`
- **URL:** `http://localhost:3000/api/register`
- **Body (raw JSON):**
```json
{
    "nama": "Febian",
    "email": "ac@gmail.com",
    "password": "12345"
}
```
 
<!-- Ganti baris di bawah dengan screenshot Postman (drag & drop gambar ke editor README di GitHub) -->
<img width="3000" height="1780" alt="image" src="https://github.com/user-attachments/assets/96ea9dae-8580-4f81-adf6-dc2f0c1794f7" />

**Keterangan:** Penulis berhasil didaftarkan. Password di database tersimpan dalam bentuk hash bcrypt, bukan teks asli.
 
### 4.2 Login
 
- **Method:** `POST`
- **URL:** `http://localhost:3000/api/login`
- **Body (raw JSON):**
```json
{
    "email": "ac@gmail.com",
    "password": "12345"
}
```

<img width="3000" height="1792" alt="image" src="https://github.com/user-attachments/assets/fe748cfc-7a95-4f0b-a48b-86e1d9e68d97" />

**Keterangan:** Server mengembalikan token JWT. Token ini dipasang di tab **Authorization → Bearer Token** pada request berikutnya.
 
### 4.3 Create Komik + Upload Gambar (POST)
 
- **Method:** `POST`
- **URL:** `http://localhost:3000/api/komik`
- **Header:** `Authorization: Bearer <token>`
- **Body (form-data):**
| Key | Type | Value |
|---|---|---|
| judul | Text | Naruto |
| sinopsis | Text | Cerita seorang ninja yang bercita-cita menjadi Hokage. |
| tahun_terbit | Text | 1999 |
| penulis_id | Text | 1 |
| gambar | File | naruto.jpg |
 
<img width="2996" height="1786" alt="image" src="https://github.com/user-attachments/assets/1f7091bb-e48a-4b73-bda3-475df897313c" />

**Keterangan:** Data komik baru berhasil ditambahkan dan file gambar tersimpan di folder `uploads/`. Nama file tercatat pada kolom `gambar`.
 
### 4.4 Get All Komik (GET)
 
- **Method:** `GET`
- **URL:** `http://localhost:3000/api/komik`
- **Header:** `Authorization: Bearer <token>`
  
<img width="3000" height="1788" alt="image" src="https://github.com/user-attachments/assets/cc2c2351-f14f-4118-821d-205faaee2b6b" />
**Keterangan:** Seluruh data komik berhasil ditampilkan beserta data penulis dan genre.
 
### 4.5 Get Komik by ID (GET)
 
- **Method:** `GET`
- **URL:** `http://localhost:3000/api/komik/1`
- **Header:** `Authorization: Bearer <token>`
  
<img width="3000" height="1780" alt="image" src="https://github.com/user-attachments/assets/0c59e182-b0c0-45a6-9690-02d9ac98a7e6" />

**Keterangan:** Data komik dengan `id` yang diminta berhasil ditampilkan.
 
### 4.6 Update Komik (PUT)
 
- **Method:** `PUT`
- **URL:** `http://localhost:3000/api/komik/1`
- **Header:** `Authorization: Bearer <token>`
- **Body (raw JSON):**
```json
{
    "sinopsis": "Cerita seorang ninja yang bercita-cita menjadi Hokage, dan pada akhirnya ia mampu mencapainya",
}
```
 
<img width="3000" height="1788" alt="image" src="https://github.com/user-attachments/assets/fabbb201-4240-4f3b-abe1-635de0e83dc4" />

**Keterangan:** Data komik berhasil diperbarui.
 
### 4.7 Delete Komik (DELETE)
 
- **Method:** `DELETE`
- **URL:** `http://localhost:3000/api/komik/1`
- **Header:** `Authorization: Bearer <token>`
  
<img width="3000" height="1774" alt="image" src="https://github.com/user-attachments/assets/d4d72fca-544f-45db-aaa3-916a5b75c257" />

**Keterangan:** Data komik berhasil dihapus.
 
 
## 9. Kesimpulan
 
1. Password penulis disimpan dalam bentuk **hash bcrypt**, sehingga tetap aman walaupun database bocor.
2. **JWT** membuat endpoint komik dan genre hanya bisa diakses oleh pengguna yang sudah login.
3. **Multer** memungkinkan upload gambar cover komik dengan validasi tipe file (jpg, jpeg, png) dan ukuran maksimal 2 MB.
4. Seluruh endpoint (register, login, CRUD komik, dan get by id) berhasil diuji menggunakan Postman.
