# Praktikum 12: Integrasi API dan Web Dinamis

NAMA : TIYO ENDRIYANA


KELAS: I251B

\
MATKUL: PEMROGRAMAN WEB

Lanjutan project Praktikum 10 (PHP OOP modular) dan Praktikum 11 (login dan sesi). Ditambahkan REST API artikel berformat JSON dan halaman yang memakai Fetch API.

## Kebutuhan
XAMPP (Apache dengan mod_rewrite, PHP, MySQL/MariaDB) dan browser.

## Cara menjalankan
1. Salin project ke `C:\xampp\htdocs\lab10_php_oop`.
2. Nyalakan Apache dan MySQL.
3. Di phpMyAdmin, impor `database.sql`, lalu `database_p11.sql`.
4. Sesuaikan koneksi di `config.php` bila perlu.
5. Buka `http://localhost/lab10_php_oop/auth/register`, daftar, lalu login.
6. Buka menu **Demo API**.

## File Praktikum 12
| File | Fungsi |
|---|---|
| `api/artikel.php` | Endpoint REST, mengirim JSON |
| `assets/js/artikel-api.js` | Fetch: tampil, tambah, ubah judul, hapus |
| `module/artikel/api-demo.php` | Halaman demo (route `artikel/api-demo`) |

## Endpoint
URL dasar: `/lab10_php_oop/api/artikel.php`

| Method | URL | Body JSON | Login | Sukses |
|---|---|---|---|---|
| GET | `artikel.php` | tidak ada | Tidak | 200 |
| POST | `artikel.php` | `judul`, `isi` | Ya | 201 |
| PUT | `artikel.php?id=5` | `judul`, `isi` | Ya | 200 |
| PATCH | `artikel.php?id=5` | `judul` dan/atau `isi` | Ya | 200 |
| DELETE | `artikel.php?id=5` | tidak ada | Ya | 200 |

Contoh request POST:

```json
{ "judul": "Belajar API", "isi": "Isi artikel" }
```

Contoh response:

```json
{ "success": true, "message": "Artikel berhasil ditambahkan" }
```

Contoh response GET:

```json
{ "success": true, "data": [ { "id": 5, "judul": "Orang Kuat", "tanggal": "2026-12-14", "kategori": "Umum", "status": "draft", "tag": "", "isi": "Sekuat Beton" } ] }
```

## Autentikasi dan keamanan
- Method selain GET memerlukan session login dan header `X-CSRF-Token`.
- Input divalidasi di server dan query memakai prepared statement.
- Data ditampilkan dengan `textContent`, sehingga HTML tidak dieksekusi.
- Detail error database tidak dikirim ke client.

## Kode status
| Status | Arti |
|---|---|
| 400 | ID, JSON, atau judul/isi tidak valid |
| 401 | Belum login |
| 403 | Token CSRF tidak valid |
| 404 | Artikel tidak ditemukan |
| 405 | Method tidak didukung |
| 500 | Kesalahan server atau database |

## Kendala dan solusi
1. Tabel `artikel` memiliki kolom wajib `tanggal`, `kategori`, dan `status`, sedangkan API hanya mengirim `judul` dan `isi`. Solusi: endpoint POST mengisi nilai awal untuk ketiga kolom.
2. Endpoint tulis membutuhkan login dari Praktikum 11. Solusi: API memakai session dan class `Auth` yang sama dengan aplikasi.

Langkah debugging: periksa status, payload, dan response di DevTools tab Network, periksa error di Console, lalu cocokkan data di phpMyAdmin.

## Jawaban Pertanyaan Pemahaman
1. **API dan REST API.** API adalah antarmuka komunikasi antar perangkat lunak. REST API adalah API yang dirancang berbasis resource dan memakai aturan HTTP.
2. **Fungsi endpoint.** Alamat resource yang menerima request, misalnya `/api/artikel.php`.
3. **HTTP method.** GET membaca, POST membuat, PUT mengganti seluruh data, PATCH mengubah sebagian, dan DELETE menghapus.
4. **Mengapa JSON.** Ringan, mudah dibaca, dan didukung hampir semua bahasa pemrograman.
5. **JSON dan form-urlencoded.** JSON berbentuk objek dan bisa bertingkat, dibaca PHP lewat `php://input`. Form-urlencoded berbentuk `judul=A&isi=B` dan dibaca lewat `$_POST`.
6. **Mengapa memeriksa `response.ok`.** Fetch tidak menganggap status 4xx atau 5xx sebagai error, sehingga harus diperiksa sendiri.
7. **`JSON.stringify()` dan `response.json()`.** Yang pertama mengubah objek JavaScript menjadi teks JSON. Yang kedua membaca body response JSON menjadi objek.
8. **Validasi di server.** Validasi browser bisa dilewati, misalnya dengan mengirim request langsung.
9. **CSRF.** Browser mengirim cookie session otomatis, sehingga situs lain dapat mencoba mengirim request atas nama pengguna. Token CSRF mencegahnya.
10. **Status.** 401 belum login, 403 akses ditolak, 404 data tidak ditemukan, dan 500 kesalahan di server.
