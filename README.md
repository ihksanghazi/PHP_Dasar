# 📘 Modul 6 – PHP $\_GET

**🎯 Tujuan Pembelajaran**
Setelah modul ini, mahasiswa mampu:

- Memahami apa itu method GET
- Menjelaskan cara kerja query string
- Mengambil dan menampilkan data dari URL
- Membuat form GET sederhana
- Memahami kelebihan, kekurangan, dan keamanan dasar GET

## 1️⃣ Pengertian Method GET

**Apa itu GET?**
**GET** adalah method HTTP yang digunakan untuk **mengirim data melalui URL**.

📌 Ciri utama GET:

- Data **terlihat di URL**
- Biasanya dipakai untuk:
  - Pencarian
  - Filter
  - Navigasi data

**Contoh URL dengan GET:**

```txt
http://localhost/proses.php?nama=Andi&umur=22
```

📌 `nama` dan `umur` adalah **data yang dikirim**

**🔧 Praktik 1 – Mengenali GET**
Buka browser dan ketik:

```txt
http://localhost/test.php?pesan=HaloPHP
```

## 2️⃣ Cara Kerja Query String

**Apa itu Query String?**
Bagian URL yang berisi data, dimulai dengan tanda `?`
**Struktur:**

```txt
?key=value&key2=value2
```

Contoh:

```txt
?nama=Andi&umur=22
```

📌 Penjelasan:

- `?` → awal query string
- `&` → pemisah data
- `=` → pasangan key & value

**🔧 Praktik 2 – Membaca Query String**
URL:

```txt
http://localhost/data.php?produk=Laptop&harga=8000000
```

## 3️⃣ Struktur `$\_GET`

**Apa itu** `$\_GET`?
`$\_GET` adalah **array associative bawaan PHP**
Digunakan untuk mengambil data dari URL (GET).

**Bentuk:**

```php
$_GET["key"]
```

**🔧 Praktik 3 – Struktur $\_GET**
File: `get.php`

```php
<?php
var_dump($_GET);
```

Buka:

```txt
http://localhost/get.php?nama=Andi&umur=22
```

📌 Output:

```php
array(2) {
  ["nama"]=> string(4) "Andi"
  ["umur"]=> string(2) "22"
}
```

## 4️⃣ Mengambil Data dari URL

Cara mengambil satu data:

```php
$nama = $_GET["nama"];
```

**🔧 Praktik 4 – Ambil Data**
File: `proses.php`

```php
<?php
$nama = $_GET["nama"];
$umur = $_GET["umur"];

echo "Nama: $nama <br>";
echo "Umur: $umur tahun";
```

Buka URL:

```txt
http://localhost/proses.php?nama=Budi&umur=22
```

📌 Output:

```txt
Nama: Budi
Umur: 22 tahun
```

## 5️⃣ Kelebihan & Kekurangan GET

**✅ Kelebihan GET**

- Mudah digunakan
- Bisa di-bookmark
- Cocok untuk pencarian

**❌ Kekurangan GET**

- Data terlihat di URL
- Tidak cocok untuk data sensitif
- Panjang data terbatas

Contoh data **tidak boleh** pakai GET:

- Password
- PIN
- Data pribadi sensitif

## 6️⃣ Keamanan Dasar GET

**Masalah umum:**

- Data bisa diubah manual dari URL
- Error jika key tidak ada

**Solusi dasar:**
Gunakan `isset()` untuk cek data

**🔧 Praktik 6 – Keamanan Dasar**

```php
<?php
if (isset($_GET["nama"])) {
    echo "Halo, " . $_GET["nama"];
} else {
    echo "Data nama tidak ditemukan";
}
```

## 🧪 Praktik

### ✅ 1 – Form GET Sederhana

File: `form_get.php`

```php
<form method="GET" action="hasil.php">
    Nama: <input type="text" name="nama"><br><br>
    Umur: <input type="number" name="umur"><br><br>
    <button type="submit">Kirim</button>
</form>
```

File: `hasil.php`

```php
<?php
echo "Nama: " . $_GET["nama"] . "<br>";
echo "Umur: " . $_GET["umur"] . " tahun";
```

📌 Output:

```txt
Nama: Andi
Umur: 22 tahun
```

📌 Perhatikan URL:

```txt
hasil.php?nama=Andi&umur=22
```

### ✅ 2 – Menampilkan Data dari URL

File: `profil.php`

```php
<?php
if (isset($_GET["user"])) {
    echo "Profil User: " . $_GET["user"];
} else {
    echo "User tidak ditemukan";
}
```

Buka:

```txt
http://localhost/profil.php?user=admin
```

📌 Output:

```txt
Profil User: admin
```

## 🎯 Tugas Mandiri

1. Form GET pencarian mahasiswa (nama & jurusan)
   Mahasiswa membuat form GET untuk mencari data mahasiswa berdasarkan **nama & jurusan**.

   🔎 Contoh Output di Browser

   ```txt
   Hasil Pencarian Mahasiswa
   Nama : Andi
   Jurusan : Teknik Informatika
   ```

   📌 Contoh URL:

   ```txt
   hasil.php?nama=Andi&jurusan=Teknik+Informatika
   ```

   📌 Catatan:

   - Tampilan boleh menggunakan `<br>` atau HTML lain
   - Data boleh berbeda

2. Menampilkan pesan sambutan dari URL
   Program menampilkan pesan berdasarkan parameter di URL.

   🔎 Contoh Output di Browser

   ```txt
   Selamat datang, Andi!
   ```

   📌 Contoh URL:

   ```txt
   sambutan.php?nama=Andi
   ```

   📌 Contoh jika parameter tidak ada:

   ```txt
   Halo, Pengunjung!
   ```

3. Cek data kosong dengan `isset()`
   Program mengecek apakah data dikirim atau tidak.

   🔎 Contoh Output di Browser

   **Jika data lengkap:**

   ```txt
   Data diterima:
   Nama : Budi
   Umur : 22
   ```

   **Jika salah satu data tidak ada**:

   ```txt
   Data belum lengkap
   ```
