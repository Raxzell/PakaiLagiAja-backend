# PakaiLagiAja — Backend API

REST API backend for **PakaiLagiAja**, a community-based platform for lending and giving away reusable everyday items (*Reuse Today, Save Tomorrow*). Built with **Node.js**, **Express 5**, **MySQL**, and **Cloudinary**.

- **Companion Frontend Repo:** [Raxzell/PakaiLagiAja-frontend](https://github.com/Raxzell/PakaiLagiAja-frontend)
- **Hosting:** Render (`https://pakailagiaja-api.onrender.com`)

---

## Tech Stack

| Component | Package / Service |
| --- | --- |
| Runtime & Framework | Node.js, Express (`^5.2.1`) |
| Database | MySQL (`mysql2` `^3.22.4` with SSL) |
| Image Storage | Cloudinary (`cloudinary` `^1.41.3`, `multer` `^2.1.1`, `multer-storage-cloudinary` `^4.0.0`) |
| Password Hashing | `bcrypt` (`^6.0.0`, 10 salt rounds) |
| Middleware & Config | `cors` (`^2.8.6`), `dotenv` (`^17.4.2`) |
| Deployment | Render |

---

## Project Structure

```text
PakaiLagiAja-backend/
├── controllers/
│   ├── authController.js       # Register, login, total users count
│   ├── barangController.js     # Item CRUD, Cloudinary upload, lifecycle, free-claim
│   └── transaksiController.js  # Borrow requests, approve/reject, return + rating, owner notifications
├── routes/
│   ├── auth.js                 # /api/auth/*
│   ├── barang.js               # /api/barang/*
│   └── transaksi.js            # /api/transaksi/*
├── database.js                 # MySQL connection setup via environment variables
├── server.js                   # Express app, CORS, static /uploads fallback, route mounting
├── package.json
└── package-lock.json
```

---

## Borrowing Lifecycle & State Machine

```text
[Tersedia]
   │  POST /api/transaksi (Borrower submits request + dates + note)
   ▼
[Menunggu]
   ├── PUT /api/transaksi/setujui (Owner approves) ──▶ [Dipinjam]
   │                                                      │  PUT /api/transaksi/kembalikan (Return + rating 1..5)
   │                                                      ▼
   │                                                  [Tersedia]
   └── PUT /api/transaksi/tolak (Owner rejects) ─────▶ [Tersedia]
```

- Items listed with `jenis = 'Gratis'` can be claimed via `POST /api/barang/gratis`, which removes related transaction records and deletes the item listing.
- Image uploads are stored in Cloudinary under the `pakailagiaja` folder (`jpg`, `png`, `jpeg`), while `/uploads` remains statically served for legacy local files.

---

## Database Schema (MySQL)

Database tables are provisioned directly in MySQL (e.g., via DBeaver) rather than migration scripts in this repository. Based on the SQL queries in `controllers/`, the backend expects the following 3 tables (`1-to-Many` from `users` → `barang` → `transaksi`):

```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nama VARCHAR(255) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  nomor_telepon VARCHAR(30) NULL
);

CREATE TABLE barang (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nama VARCHAR(255) NOT NULL,
  kategori VARCHAR(50) NOT NULL,
  jenis VARCHAR(20) NOT NULL,       -- 'Pinjam' | 'Gratis'
  kondisi VARCHAR(50) NOT NULL,
  deskripsi TEXT,
  foto VARCHAR(500) NULL,
  status VARCHAR(20) NOT NULL DEFAULT 'Tersedia', -- 'Tersedia' | 'Menunggu' | 'Dipinjam'
  user_id INT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE transaksi (
  id INT AUTO_INCREMENT PRIMARY KEY,
  barang_id INT NOT NULL,
  peminjam_id INT NOT NULL,
  status VARCHAR(20) NOT NULL,      -- 'Menunggu' | 'Disetujui' | 'Ditolak' | 'Dikembalikan'
  tanggal_pinjam DATETIME NULL,
  tanggal_kembali DATETIME NULL,
  rating INT NULL,
  catatan_peminjam TEXT NULL,
  tanggal_ambil DATE NULL,
  tanggal_kembali_rencana DATE NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (barang_id) REFERENCES barang(id),
  FOREIGN KEY (peminjam_id) REFERENCES users(id)
);
```

---

## API Endpoints

### Auth (`/api/auth`)

| Method | Endpoint | Body / Params | Description |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | `{ nama, email, password, nomor_telepon }` | Register a new user (hashes password with `bcrypt`) |
| `POST` | `/api/auth/login` | `{ email, password }` | Verify credentials and return user object |
| `GET` | `/api/auth/total-users` | — | Return `{ total }` registered users |

### Items (`/api/barang`)

| Method | Endpoint | Body / Params | Description |
| --- | --- | --- | --- |
| `GET` | `/api/barang` | — | List all items joined with `nama_pemilik` (newest first) |
| `GET` | `/api/barang/user/:user_id` | `user_id` param | List items owned by a user |
| `GET` | `/api/barang/lifecycle/:barang_id` | `barang_id` param | Return creation date and approved/returned borrow history (`LEFT JOIN`) |
| `POST` | `/api/barang` | `multipart/form-data`: `nama, kategori, jenis, kondisi, deskripsi, user_id`, optional `foto` | Create a new item (`status = 'Tersedia'`); uploads `foto` to Cloudinary |
| `POST` | `/api/barang/gratis` | `{ barang_id, user_id }` | Claim a `Gratis` item (non-owner only); deletes related transactions & item |
| `DELETE` | `/api/barang/hapus` | `{ barang_id, user_id }` | Delete an owned item (blocked if `status === 'Dipinjam'`) |

### Transactions (`/api/transaksi`)

| Method | Endpoint | Body / Params | Description |
| --- | --- | --- | --- |
| `POST` | `/api/transaksi` | `{ barang_id, peminjam_id, catatan_peminjam, tanggal_ambil, tanggal_kembali_rencana }` | Submit borrow request (`Menunggu`) and mark item `Menunggu` |
| `GET` | `/api/transaksi/:user_id` | `user_id` param | List borrow transactions made by `user_id` (with owner info) |
| `GET` | `/api/transaksi/notifikasi/:user_id` | `user_id` param | List incoming requests and history for items owned by `user_id` |
| `PUT` | `/api/transaksi/setujui` | `{ transaksi_id, barang_id }` | Approve request (`Disetujui`) and set item status to `Dipinjam` |
| `PUT` | `/api/transaksi/tolak` | `{ transaksi_id, barang_id }` | Reject request (`Ditolak`) and reset item status to `Tersedia` |
| `PUT` | `/api/transaksi/kembalikan` | `{ transaksi_id, barang_id, rating }` | Mark item returned (`Dikembalikan`), save rating, reset item to `Tersedia` |

---

## Environment Variables

Create a `.env` file in the root directory (for local runs) and configure the same keys in Render:

| Variable | Required | Description |
| --- | --- | --- |
| `PORT` | Optional | Server port (defaults to `3000`; injected automatically by Render) |
| `DB_HOST` | Yes | MySQL host |
| `DB_PORT` | Yes | MySQL port |
| `DB_USER` | Yes | MySQL username |
| `DB_PASSWORD` | Yes | MySQL password |
| `DB_NAME` | Yes | MySQL database name |
| `CLOUDINARY_CLOUD_NAME` | Yes | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Yes | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Yes | Cloudinary API secret |

Example `.env`:

```env
PORT=3000
DB_HOST=your-mysql-host
DB_PORT=3306
DB_USER=your-db-user
DB_PASSWORD=your-db-password
DB_NAME=pakailagiaja
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret
```

---

## Run Locally

```bash
npm install
node server.js
```

> **Note:** `package.json` does not currently define a `start` script, so run `node server.js` directly instead of `npm start`.

The server starts on `http://localhost:3000` (or the configured `PORT`) and logs MySQL connection status on startup.

---

## Deploy to Render

1. Push this repository to GitHub (`Raxzell/PakaiLagiAja-backend`).
2. In the [Render Dashboard](https://render.com/), create a new **Web Service** and connect `PakaiLagiAja-backend`.
3. Configure the service settings:
   - **Environment / Runtime:** `Node`
   - **Build Command:** `npm install`
   - **Start Command:** `node server.js`
4. Under **Environment → Environment Variables**, add `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET`.
5. Deploy the service. Note that `database.js` connects with `ssl: { rejectUnauthorized: false }` for managed cloud MySQL compatibility.

### CORS Configuration

In [`server.js`](server.js), CORS allows `GET`, `POST`, `PUT`, and `DELETE` requests with `Content-Type` and `Authorization` headers. `origin` is currently set to `'*'` for MVP flexibility; for stricter production security, replace `'*'` with your deployed Vercel frontend URL.
