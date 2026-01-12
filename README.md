# 📘 Modul 8 – Validasi Input PHP

**🎯 Tujuan Pembelajaran**
Setelah modul ini, mahasiswa mampu:

- Menjelaskan pentingnya validasi input
- Melakukan validasi sisi server (PHP)
- Mengecek input kosong & format data
- Menampilkan pesan error dengan rapi
- Mencegah kesalahan input dasar

## 1️⃣ Kenapa Validasi Input Itu Penting?

**Masalah tanpa validasi:**

- ❌ Data kosong
- ❌ Format salah (email bukan email)
- ❌ Data tidak logis (umur negatif)
- ❌ Potensi celah keamanan

**📌 Validasi = gerbang keamanan & kualitas data**

**🔧 Contoh Masalah**
Form dikirim tanpa nama:

```txt
Nama:
Email:
Umur:
```

➡️ Data tidak berguna ❌

## 2️⃣ Validasi Sisi Server

**Kenapa server-side?**

- Validasi client (HTML) **bisa dilewati**
- PHP **wajib mengecek ulang**

**📌 Aturan emas:**

- Jangan pernah percaya data dari user

**🔧 Validasi di PHP**

```php
<?php
$nama = $_POST["nama"];

if ($nama == "") {
    echo "Nama wajib diisi";
}
```

## 3️⃣ Cek Input Kosong

### Cara 1: `isset()`

Cek apakah data **ada / dikirim**

```php
isset($_POST["nama"])
```

### Cara 2: empty()

Cek apakah data **kosong**

```php
empty($_POST["nama"])
```

### 🔧 isset() & empty()

```php
<?php
if (!isset($_POST["nama"]) || empty($_POST["nama"])) {
    echo "Nama tidak boleh kosong";
}
```

## 4️⃣ Validasi Email

**Gunakan** `filter_var()`

```php
filter_var($email, FILTER_VALIDATE_EMAIL)
```

**🔧 Praktik 4 – Validasi Email**

```php
<?php
$email = $_POST["email"];

if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
    echo "Format email tidak valid";
}
```

## 5️⃣ Validasi Angka

**Cek angka dengan:**

- `is_numeric()`
- Perbandingan nilai

**🔧 Praktik 5 – Validasi Angka**

```php
<?php
$umur = $_POST["umur"];

if (!is_numeric($umur) || $umur <= 0) {
    echo "Umur harus berupa angka dan lebih dari 0";
}
```

## 6️⃣ Validasi Panjang String

**Gunakan** `strlen()`

```php
strlen($password)
```

**🔧 Praktik 6 – Panjang String**

```php
<?php
$password = $_POST["password"];

if (strlen($password) < 6) {
    echo "Password minimal 6 karakter";
}
```

## 7️⃣ Menampilkan Pesan Error

**Strategi:**

- Kumpulkan error ke array
- Tampilkan satu per satu

**🔧 Praktik 7 – Pesan Error**

```php
<?php
$errors = [];

if (empty($_POST["nama"])) {
    $errors[] = "Nama wajib diisi";
}

if (!filter_var($_POST["email"], FILTER_VALIDATE_EMAIL)) {
    $errors[] = "Email tidak valid";
}

if (!empty($errors)) {
    foreach ($errors as $error) {
        echo $error . "<br>";
    }
}
```

## 🧪 Praktik

### ✅ 1 – Validasi Form Pendaftaran

📁 `form.html`

```php
<form method="POST" action="proses.php">
    Nama: <input type="text" name="nama"><br><br>
    Email: <input type="text" name="email"><br><br>
    Umur: <input type="number" name="umur"><br><br>
    Password: <input type="password" name="password"><br><br>
    <button type="submit">Daftar</button>
</form>
```

📁 `proses.php`

```php
<?php
$errors = [];

if (empty($_POST["nama"])) {
    $errors[] = "Nama tidak boleh kosong";
}

if (!filter_var($_POST["email"], FILTER_VALIDATE_EMAIL)) {
    $errors[] = "Email tidak valid";
}

if (!is_numeric($_POST["umur"]) || $_POST["umur"] <= 0) {
    $errors[] = "Umur tidak valid";
}

if (strlen($_POST["password"]) < 6) {
    $errors[] = "Password minimal 6 karakter";
}

if (empty($errors)) {
    echo "Pendaftaran berhasil";
} else {
    foreach ($errors as $error) {
        echo $error . "<br>";
    }
}
```

## 🎯 Tugas Mandiri

- Validasi form login (username & password)
  Form login dengan validasi username & password.

  **🔎 Contoh Output di Browser**

  **Jika data benar:**

  ```txt
  Login berhasil
  Selamat datang, andi
  ```

  **Jika username kosong:**

  ```txt
  Username tidak boleh kosong
  ```

  **Jika password kurang dari 6 karakter:**

  ```txt
  Password minimal 6 karakter
  ```

  **Jika username & password kosong:**

  ```txt
  Username tidak boleh kosong
  Password tidak boleh kosong
  ```

- Validasi form pendaftaran lengkap

  Validasi nama, email, umur, dan password.

  **🔎 Contoh Output di Browser**

  **Jika semua data valid:**

  ```txt
  Pendaftaran berhasil
  Akun berhasil dibuat
  ```

  **Jika email & umur tidak valid:**

  ```txt
  Email tidak valid
  Umur harus berupa angka dan lebih dari 0
  ```

  **Jika banyak error sekaligus:**

  ```txt
  Nama tidak boleh kosong
  Email tidak valid
  Password minimal 6 karakter
  ```

- Buat pesan error lebih rapi (list)

  Menampilkan error dalam bentuk daftar.

  **🔎 Contoh Output di Browser**

  ```txt
  Terjadi kesalahan:
  - Nama tidak boleh kosong
  - Email tidak valid
  - Password minimal 6 karakter
  ```

  📌 Versi HTML:

  ```html
  <ul>
    <li>Nama tidak boleh kosong</li>
    <li>Email tidak valid</li>
    <li>Password minimal 6 karakter</li>
  </ul>
  ```
