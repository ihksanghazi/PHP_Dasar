# 📘 Modul 5 – Array & Associative Array PHP

**🎯 Tujuan Pembelajaran**
Setelah modul ini, mahasiswa mampu:

- Memahami konsep array sebagai kumpulan data
- Menggunakan array indexed & associative
- Mengakses, mengubah, dan menghitung isi array
- Melakukan perulangan data dengan `foreach`
- Mengenal array multidimensi untuk data kompleks

## 1️⃣ Pengertian Array

**Apa itu array?**
**Array** adalah variabel yang dapat menyimpan **banyak nilai sekaligus** dalam satu nama variabel.
📌 Tanpa array:

```php
$nama1 = "Andi";
$nama2 = "Budi";
$nama3 = "Citra";
```

📌 Dengan array:

```php
$nama = ["Andi", "Budi", "Citra"];
```

**🔧 Praktik 1 – Array Sederhana**

```php
<?php
$buah = ["Apel", "Jeruk", "Mangga"];
echo $buah[0];
```

📌 Output:

```txt
Apel
```

## 2️⃣ Array Indexed

**Konsep**

- Index dimulai dari **0**
- Urutan data sangat penting

**Contoh:**

```php
$hobi = ["Membaca", "Coding", "Olahraga"];
```

**🔧 Praktik 2 – Array Indexed**

```php
<?php
$hobi = ["Membaca", "Coding", "Olahraga"];

echo $hobi[1];
```

📌 Output:

```txt
Coding
```

## 3️⃣ Array Associative

**Konsep**

- Index diganti **key (nama sendiri)**
- Lebih mudah untuk data berpasangan

**Contoh:**

```php
$mahasiswa = [
    "nama" => "Andi",
    "umur" => 22,
    "ipk" => 3.8
];
```

**🔧 Praktik 3 – Array Associative**

```php
<?php
$mahasiswa = [
    "nama" => "Andi",
    "umur" => 22,
    "jurusan" => "Informatika"
];

echo $mahasiswa["nama"];
```

📌 Output:

```php
Andi
```

## 4️⃣ Akses & Manipulasi Array

**Akses data:**

```php
echo $buah[0];
```

**Mengubah data:**

```php
$buah[1] = "Pisang";
```

**Menambah data:**

```php
$buah[] = "Anggur";
```

**🔧 Praktik 4 – Manipulasi Array**

```php
<?php
$buah = ["Apel", "Jeruk"];

$buah[] = "Mangga";
$buah[0] = "Pisang";

print_r($buah);
```

📌 Output:

```txt
Array ( [0] => Pisang [1] => Jeruk [2] => Mangga )
```

## 5️⃣ `count()` – Menghitung Jumlah Data

**Konsep**
`count()` digunakan untuk mengetahui **jumlah elemen array**.

**🔧 Praktik 5 – count()**

```php
<?php
$buah = ["Apel", "Jeruk", "Mangga"];

echo count($buah);
```

📌 Output:

```txt
3
```

## 6️⃣ Loop Array dengan `foreach`

**Konsep**
`foreach` digunakan untuk **mengakses semua isi array** tanpa index manual.

**🔧 Praktik 6 – foreach**

```php
<?php
$buah = ["Apel", "Jeruk", "Mangga"];

foreach ($buah as $item) {
    echo $item . "<br>";
}
```

📌 Output:

```txt
Apel
Jeruk
Mangga
```

**🔧 Praktik 7 – foreach (Associative)**

```php
<?php
$mahasiswa = [
    "nama" => "Andi",
    "umur" => 22,
    "jurusan" => "Informatika"
];

foreach ($mahasiswa as $key => $value) {
    echo "$key : $value <br>";
}
```

📌 Output:

```txt
nama : Andi
umur : 22
jurusan : Informatika
```

## 7️⃣ Array Multidimensi (Pengenalan)

**Konsep**
Array di dalam array
Digunakan untuk **data tabel / daftar kompleks**

**Contoh:**

```php
$siswa = [
    ["Andi", 80],
    ["Budi", 75],
    ["Citra", 90]
];
```

**🔧 Praktik 8 – Multidimensi**

```php
<?php
$siswa = [
    ["nama" => "Andi", "nilai" => 80],
    ["nama" => "Budi", "nilai" => 75],
    ["nama" => "Citra", "nilai" => 90]
];

foreach ($siswa as $data) {
    echo "Nama: {$data['nama']} - Nilai: {$data['nilai']} <br>";
}
```

📌 Output:

```txt
Nama: Andi - Nilai: 80
Nama: Budi - Nilai: 75
Nama: Citra - Nilai: 90
```

## 🧪 Praktik

### ✅ 1 – Daftar Siswa

```php
<?php
$siswa = ["Andi", "Budi", "Citra", "Dina"];

foreach ($siswa as $nama) {
    echo "Nama Siswa: $nama <br>";
}
```

📌 Output:

```txt
Nama Siswa: Andi
Nama Siswa: Budi
Nama Siswa: Citra
Nama Siswa: Dina
```

### ✅ 2 – Data Produk (Nama & Harga)

```php
<?php
$produk = [
    ["nama" => "Laptop", "harga" => 8000000],
    ["nama" => "Mouse", "harga" => 150000],
    ["nama" => "Keyboard", "harga" => 300000]
];

foreach ($produk as $item) {
    echo "Produk: {$item['nama']} - Harga: Rp {$item['harga']} <br>";
}
```

📌 Output:

```txt
Produk: Laptop - Harga: Rp 8000000
Produk: Mouse - Harga: Rp 150000
Produk: Keyboard - Harga: Rp 300000
```

## 🎯 Tugas

1. Tampilkan daftar mata kuliah
   Output

   ```txt
   Daftar Mata Kuliah:

   - Algoritma dan Pemrograman
   - Basis Data
   - Pemrograman Web
   - Sistem Operasi
   ```

   📌 Catatan:

   - Bisa menggunakan `<br>` atau list HTML
   - Isi mata kuliah boleh berbeda

2. Data mahasiswa (nama, NIM, jurusan)
   Output

   ```txt
   Data Mahasiswa
   Nama    : Andi Saputra
   NIM     : 202201001
   Jurusan : Teknik Informatika

   ```

3. Hitung jumlah produk menggunakan count()
   Output

   ```txt
   Daftar Produk:
   Laptop
   Mouse
   Keyboard

   Jumlah Produk: 3

   ```

   📌 Catatan:

   - Output boleh digabung atau dipisah
   - Yang penting `count()` digunakan
