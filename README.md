# 1️⃣ Pengertian Method POST

**Apa itu POST?**
**POST** adalah method HTTP untuk **mengirim data melalui body request**, bukan lewat URL.

📌 Ciri utama POST:

- Data tidak terlihat di URL
- Lebih aman daripada GET
- Cocok untuk:
  - Login
  - Registrasi
  - Input data

**🔧 Analogi**

- GET → kirim data lewat alamat (URL)
- POST → kirim data lewat amplop tertutup

## 2️⃣ Perbedaan GET vs POST

| GET              | POST             |
| ---------------- | ---------------- |
| Data di URL      | Data tersembunyi |
| Bisa di-bookmark | Tidak bisa       |
| Kurang aman      | Lebih aman       |
| Data terbatas    | Data lebih besar |

**🔧 Perbandingan**
Perhatikan URL:

- GET → `login.php?user=andi`
- POST → login.php (tanpa data di URL)

## 3️⃣ Struktur $\_POST

**Apa itu** `$_POST`?
`$_POST` adalah **array associative bawaan PHP** yang menyimpan data dari form POST.

**Struktur:**

```php
$_POST["name_input"]
```

**🔧 Praktik 3 – Melihat Isi $\_POST**
File: `cek_post.php`

```php
<?php
var_dump($_POST);
```

📌 Saat form belum disubmit:

```txt
array(0) { }
```

📌 Setelah submit:

```txt
array(2) {
  ["username"]=> string(4) "andi"
  ["password"]=> string(6) "rahasia"
}
```

## 4️⃣ Form POST

**Struktur dasar form POST**

```php
<form method="POST" action="proses.php">
    <input type="text" name="nama">
    <button type="submit">Kirim</button>
</form>
```

📌 `method="POST"` → wajib
📌 `action` → file tujuan

**🔧 Praktik 4 – Form POST Dasar**
File: `form_post.php`

```php
<form method="POST" action="hasil.php">
    Nama: <input type="text" name="nama"><br><br>
    <button type="submit">Kirim</button>
</form>
```

## 5️⃣ name Attribute pada Input

**Kenapa** `name` **penting**?

PHP **mengambil data berdasarkan** `name`, bukan `id`.

❌ Tanpa `name` → data tidak terkirim

**🔧 Praktik 5 – name Attribute**

```php
<input type="text" name="email">
```

Ambil di PHP:

```php
$email = $_POST["email"];
```

## 6️⃣ Submit Form

**Apa itu submit?**

Submit adalah proses **mengirim data form ke server**.

📌 Bisa menggunakan:

```php
<button type="submit">Submit</button>
```

**🔧 Praktik 6 – Proses Submit**
File: `hasil.php`

```php
<?php
echo "Nama: " . $_POST["nama"];
```

## 🧪 Praktik

### ✅ 1 – Form Login Sederhana

📁 File: `login.php`

```php
<form method="POST" action="login_proses.php">
    Username: <input type="text" name="username"><br><br>
    Password: <input type="password" name="password"><br><br>
    <button type="submit">Login</button>
</form>
```

📁 File: `login_proses.php`

```php
<?php
$username = $_POST["username"];
$password = $_POST["password"];

if ($username == "admin" && $password == "123") {
    echo "Login berhasil";
} else {
    echo "Login gagal";
}
```

📌 Output:

```txt
Login berhasil
```

### ✅ 2 – Form Input Biodata

📁 File: `biodata.php`

```php
<form method="POST" action="biodata_proses.php">
    Nama: <input type="text" name="nama"><br><br>
    Umur: <input type="number" name="umur"><br><br>
    Jurusan: <input type="text" name="jurusan"><br><br>
    <button type="submit">Simpan</button>
</form>
```

📁 File: `biodata_proses.php`

```php
<?php
echo "Biodata Mahasiswa<br>";
echo "Nama: " . $_POST["nama"] . "<br>";
echo "Umur: " . $_POST["umur"] . "<br>";
echo "Jurusan: " . $_POST["jurusan"];
```

📌 Output:

```txt
Biodata Mahasiswa
Nama: Andi
Umur: 22
Jurusan: Teknik Informatika
```

## 🎯 Tugas

1. Form login dengan validasi sederhana
   Mahasiswa membuat form login menggunakan POST dan validasi sederhana.

   **🔎 Contoh Output di Browser**
   **Jika username & password benar:**

   ```txt
   Login berhasil
   Selamat datang, admin
   ```

   **Jika username atau password salah:**

   ```txt
   Login gagal
   Username atau password salah
   ```

   **Jika form dikirim kosong:**

   ```txt
   Username dan password wajib diisi
   ```

2. Form pendaftaran mahasiswa
   Mahasiswa membuat form POST untuk pendaftaran mahasiswa.

   **🔎 Contoh Output di Browser**
   Pendaftaran Berhasil

   ***

   Nama : Andi Saputra
   NIM : 202201001
   Jurusan : Teknik Informatika
   Email : andi@email.com

   📌 Catatan:

   - Urutan tampilan boleh berbeda
   - Data boleh disesuaikan

3. Cek data kosong dengan isset() atau empty()
   Program mengecek apakah semua input telah diisi.

   **🔎 Contoh Output di Browser**
   **Jika semua data diisi:**

   ```txt
   Data berhasil disimpan
   ```

   **Jika ada data kosong:**

   ```txt
   Form belum lengkap, silakan lengkapi semua data
   ```
