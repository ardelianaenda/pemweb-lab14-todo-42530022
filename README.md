# TaskFlow - Full-Stack Todo List

Praktikum Pemrograman Web Pertemuan 14

## Identitas
- Nama: Ardelia Naenda Ahmadi
- NIM: 4253022

## Deskripsi
Aplikasi pengelola tugas kuliah menggunakan RESTful
JSON API, Fetch API, Express.js, dan MySQL.

## Fitur
- CRUD tugas tanpa reload halaman
- Statistik tugas
- Live Search dan Filter
- Lima UI State
- Custom Modal dan Toast Notification
- Event Delegation
- Prepared Statements dan Anti-XSS
- Lab Challenge: Overdue Highlight

## Teknologi
- Node.js
- Express.js
- MySQL
- HTML, CSS, JavaScript ES6+

## Cara Instalasi
1. Clone repository.
2. Jalankan `npm install`.
3. Import `database.sql` ke MySQL.
4. Salin `.env.example` menjadi `.env`.
5. Sesuaikan konfigurasi database.
6. Jalankan `npm run dev`.
7. Buka http://localhost:3000.

## RESTful API

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | /api/tasks | Menampilkan daftar tugas |
| GET | /api/tasks/:id | Menampilkan detail tugas |
| POST | /api/tasks | Menambahkan tugas |
| PUT | /api/tasks/:id | Memperbarui tugas |
| DELETE | /api/tasks/:id | Menghapus tugas |

## Lab Challenge
Overdue Highlight memberikan badge Terlambat dan
sorotan merah pada tugas yang belum selesai dan
telah melewati tenggat waktu.