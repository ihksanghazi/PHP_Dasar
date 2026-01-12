# 📘 Modul 9 – Struktur File PHP

**🎯 Tujuan Pembelajaran**
Setelah modul ini, mahasiswa mampu:

- Menyusun struktur folder PHP yang rapi
- Memisahkan **logic (PHP)** dan **tampilan (HTML)**
- Menggunakan `include`, `require`, dan variannya
- Membuat file yang bisa dipakai ulang (reusable)
- Mengikuti best practice penamaan file
- Membuat **header–footer terpisah** dan **file koneksi**

## 1️⃣ Struktur Folder PHP Sederhana

**Kenapa struktur folder itu penting?**

Tanpa struktur:

- File berantakan
- Sulit dikembangkan
- Sulit dikerjakan tim

Dengan struktur:

- Mudah dipahami
- Mudah dirawat
- Lebih profesional

**Contoh Struktur Sederhana**

- project-php/
  - index.php
  - config/
    - database.php
  - includes/
    - header.php
    - footer.php
  - pages/
    - home.php

**🔧 Praktik 1 – Membuat Folder**
Buat folder:

- `config`
- `includes`
- `pages`

## 2️⃣ Pemisahan Logic & Tampilan

**Konsep**

- Logic → PHP (proses, perhitungan, validasi)
- Tampilan → HTML (layout, teks)

📌 Tujuan:

- HTML tidak “kotor” oleh logic PHP

**❌ Contoh Tidak Rapi**

```php
<?php
echo "<h1>Halo</h1>";
echo "<p>Selamat datang</p>";
```

**✅ Contoh Lebih Rapi**

`logic.php`

```php
<?php
$judul = "Beranda";
```

`home.php`

```php
<h1><?= $judul ?></h1>
<p>Selamat datang</p>
```

**🔧 Praktik 2 – Pisahkan Logic & View**

- Logic → `index.php`
- View → `pages/home.php`

## 3️⃣ include

**Konsep**

`include` digunakan untuk **menyisipkan file PHP lain**.

📌 Jika file tidak ditemukan:

- Program **tetap berjalan**
- Hanya muncul warning

**🔧 Praktik 3 – include**

```php
<?php
include "includes/header.php";
echo "<p>Isi halaman</p>";
include "includes/footer.php";
```

## 4️⃣ require

**Konsep**

Mirip `include`, tapi:

- Jika file tidak ada → **program berhenti (fatal error)**

📌 Cocok untuk file **WAJIB** (koneksi, config)

**🔧 Praktik 4 – require**

```php
<?php
require "config/database.php";
```

## 5️⃣ include_once vs require_once

**Masalah umum:**

File ter-load **lebih dari sekali**

**Solusi:**

- `include_once`
- `require_once`

📌 File hanya dimuat **1 kali saja**

**🔧 Praktik 5 – once**

```php
<?php
require_once "config/database.php";
require_once "config/database.php"; // tidak dijalankan dua kali
```

## 6️⃣ Konsep Reusable File

**Apa itu reusable?**

File yang:

- Ditulis sekali
- Dipakai di banyak halaman

**Contoh reusable:**

- `header.php`
- `footer.php`
- `database.php`

**🔧 Praktik 6 – Reusable**
Gunakan `header.php` di:

- `index.php`
- `pages/home.php`
- `pages/profile.php`

## 7️⃣ Best Practice Penamaan File

**Aturan yang disarankan:**

- ✔ Huruf kecil
- ✔ Gunakan underscore \_
- ✔ Nama deskriptif

**Contoh Baik:**

```txt
header.php
footer.php
database.php
user_profile.php
```

**Contoh Buruk ❌:**

```txt
HeaderPHP.php
file1.php
test123.php
```

## 🧪 Praktik

### ✅ 1 – Header & Footer Terpisah

📁 `includes/header.php`

```php
<!DOCTYPE html>
<html>
<head>
    <title>Website PHP</title>
</head>
<body>
<h1>My Website</h1>
<hr>
```

📁 `includes/footer.php`

```php
<hr>
<p>&copy; 2026 - Belajar PHP</p>
</body>
</html>
```

📁 `index.php`

```php
<?php
include "includes/header.php";
?>

<p>Ini adalah halaman utama</p>

<?php
include "includes/footer.php";
?>
```

**📌 Output di Browser:**

```txt
My Website
-----------------
Ini adalah halaman utama
-----------------
© 2026 - Belajar PHP
```

### ✅ 2 – File Koneksi Sederhana

📁 `config/database.php`

```php
<?php
$host = "localhost";
$user = "root";
$pass = "";
$db   = "db_latihan";

$conn = mysqli_connect($host, $user, $pass, $db);

if (!$conn) {
    die("Koneksi database gagal");
}
```

📁 `cek_koneksi.php`

```php
<?php
require_once "config/database.php";
echo "Koneksi berhasil";
```

**📌 Output:**

```txt
Koneksi berhasil
```

## 🎯 Tugas Mandiri

- Buat struktur folder project PHP sendiri

  Mahasiswa membuat struktur folder PHP sederhana.

  **🔎 Contoh Struktur Folder (yang dinilai)**

  - project-php/
  - index.php
  - about.php
  - config/
    - config.php
  - includes/
    - header.php
    - footer.php

  📌 Catatan:

  - Nama folder/file **boleh berbeda**
  - Yang penting **terstruktur & rapi**

- Gunakan header & footer di minimal 2 halaman
  Header dan footer digunakan ulang di beberapa halaman.

  **🔎 Contoh Output** `index.php`

  ```txt
  My Website
  -------------------------
  Ini adalah halaman Home
  -------------------------
  © 2026 - Website PHP
  ```

  **🔎 Contoh Output** `about.php`

  ```txt
  My Website
  -------------------------
  Ini adalah halaman About
  Website ini dibuat dengan PHP
  -------------------------
  © 2026 - Website PHP
  ```

  📌 Catatan:

  - Header & footer **harus sama**
  - Isi halaman **boleh berbeda**

- Buat file config sederhana (bebas isinya)

  Mahasiswa membuat file config yang di-require.

  **🔎 Contoh Output Berhasil**

  ```txt
  Config berhasil dimuat
  ```

  atau:

  ```txt
  Koneksi database berhasil
  ```

  **🔎 Contoh Output Jika File Tidak Ditemukan (require)**

  ```txt
  Fatal error: require(): Failed opening required 'config/config.php'
  ```

  📌 Ini **normal & justru menunjukkan require bekerja**
