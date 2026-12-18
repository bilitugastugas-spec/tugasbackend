# StockPilot Backend API

REST API backend untuk sistem pencatatan dan monitoring stok barang **StockPilot**, dibangun menggunakan **Node.js + Express.js + MySQL 8+ (`mysql2/promise` tanpa ORM)**.

## Struktur Folder

```text
backend/
├── database/
│   └── demoData.sql         # Skema MySQL 8+ & data seed awal
├── src/
│   ├── config/              # Environment loader & mysql2/promise pool
│   ├── middleware/          # Auth JWT, RBAC, 404, centralized error handler
│   ├── repositories/        # Query SQL parameterized murni (?)
│   ├── services/            # Logika bisnis & koordinasi transaksi
│   ├── controllers/         # Handler HTTP request/response
│   ├── routes/              # Definisi route /api/v1/*
│   ├── utils/               # AppError, envelope response, ID generator, CSV
│   ├── seeds/               # Script inisialisasi DB & seed password bcryptjs
│   ├── app.js               # Konfigurasi aplikasi Express
│   └── server.js            # HTTP server & graceful shutdown
└── tests/
    └── e2e.test.js          # Suite uji regresi end-to-end (node:test)
```

## Setup & Menjalankan

1. Masuk ke folder `backend/` dan pasang dependensi:
   ```bash
   npm install
   ```
2. Salin `.env.example` menjadi `.env` lalu sesuaikan kredensial MySQL & `JWT_SECRET`.
3. Inisialisasi database MySQL dan isi hash password akun demo (`demo123`):
   ```bash
   npm run db:init
   npm run seed:users
   ```
4. Jalankan server development atau production:
   ```bash
   npm run dev
   # atau
   npm start
   ```
5. Jalankan seluruh uji regresi end-to-end:
   ```bash
   npm test
   ```

## Integrasi Frontend

- **Base URL:** `http://localhost:5000/api/v1`
- **CORS:** Atur `CORS_ORIGIN=http://localhost:5173` (atau daftar origin dipisahkan koma) pada `backend/.env`.
- **Autentikasi:** Kirim header `Authorization: Bearer <token>` dari `POST /api/v1/auth/login`.
- **Akun Demo (`password: demo123`):**
  - `admin@stockpilot.id` (`Admin`)
  - `petugas@stockpilot.id` (`Petugas Gudang`)
  - `nadia@stockpilot.id` (`Petugas Gudang`)
