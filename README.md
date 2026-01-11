# 📘 Modul 3 – Percabangan & Loop PHP

**🎯 Tujuan Pembelajaran**
Setelah modul ini, siswa mampu:

- Mengambil keputusan menggunakan percabangan
- Menggunakan operator perbandingan & logika
- Mengulang proses dengan berbagai jenis loop
- Mengolah data array menggunakan perulangan

## 1️⃣ Percabangan (Conditional Statement)

Percabangan digunakan saat program **harus memilih satu kondisi**.

### 🔹 `if`

**Konsep**
Kode dijalankan **jika kondisi bernilai true**.

```php
if (kondisi) {
    // kode dijalankan jika true
}
```

**🔧 Praktik 1 – if**

```php
<?php
$nilai = 80;

if ($nilai >= 75) {
    echo "Anda lulus";
}
```

### 🔹 `if else`

**Konsep**
Jika kondisi `if` salah, maka `else` dijalankan.

```php
if (kondisi) {
    // true
} else {
    // false
}
```

**🔧 Praktik 2 – if else**

```php
<?php
$nilai = 60;

if ($nilai >= 75) {
    echo "Anda lulus";
} else {
    echo "Anda tidak lulus";
}
```

### 🔹 `elseif`

Konsep
Digunakan jika **banyak kondisi**.

```php
if (kondisi1) {
    aksi 1
} elseif (kondisi2) {
    aksi 2
} else {
    aksi 3
}
```

**🔧 Praktik 3 – elseif**

```php
<?php
$nilai = 85;

if ($nilai >= 85) {
    echo "Nilai A";
} elseif ($nilai >= 75) {
    echo "Nilai B";
} else {
    echo "Nilai C";
}
```

### 🔹 `switch`

**Konsep**
Digunakan jika **pilihan berdasarkan nilai tertentu**.

```php
switch ($variabel) {
    case nilai1:
        break;
    case nilai2:
        break;
    default:
}
```

**🔧 Praktik 4 – switch**

```php
<?php
$hari = "Senin";

switch ($hari) {
    case "Senin":
        echo "Hari kerja";
        break;
    case "Minggu":
        echo "Hari libur";
        break;
    default:
        echo "Hari tidak dikenal";
}
```

## 2️⃣ Operator Perbandingan

| Operator | Fungsi           |
| -------- | ---------------- |
| ==       | Sama dengan      |
| !=       | Tidak sama       |
| >        | Lebih besar      |
| <        | Lebih kecil      |
| >=       | Lebih besar sama |
| <=       | Lebih kecil sama |

**🔧 Praktik 5 – Perbandingan**

```php
<?php
$a = 10;
$b = 5;

var_dump($a > $b);
```

## 3️⃣ Operator Logika

Digunakan untuk **menggabungkan beberapa kondisi**.
| Operator | Arti | | |
| -------- | ------ | - | ---- |
| && | Dan | | |
| | | | Atau |
| ! | Negasi | | |

**🔧 Praktik 6 – Logika**

```php
<?php
$nilai = 80;
$absen = 90;

if ($nilai >= 75 && $absen >= 80) {
    echo "Lulus";
} else {
    echo "Tidak lulus";
}
```

## 4️⃣ Perulangan (Loop)

Loop digunakan untuk **mengulang proses tanpa menulis kode berulang**.

### 🔹 `for`

**Konsep**
Digunakan saat jumlah perulangan **sudah diketahui**.

```php
for (awal; kondisi; perubahan) {
}
```

**🔧 Praktik 7 – for**

```php
<?php
for ($i = 1; $i <= 10; $i++) {
    echo $i . "<br>";
}
```

### 🔹 `while`

**Konsep**
Loop berjalan **selama kondisi bernilai true**.

**🔧 Praktik 8 – while**

```php
<?php
$i = 1;

while ($i <= 5) {
    echo $i . "<br>";
    $i++;
}
```

### 🔹 do while

**Konsep**
Loop dijalankan **minimal satu kali**.

**🔧 Praktik 9 – do while**

```php
<?php
$i = 1;

do {
    echo $i . "<br>";
    $i++;
} while ($i <= 3);
```

### 🔹 `foreach`

**Konsep**
Loop khusus untuk **array**.

**🔧 Praktik 10 – foreach**

```php
<?php
$buah = ["Apel", "Jeruk", "Mangga"];

foreach ($buah as $item) {
    echo $item . "<br>";
}
```

## Praktik

### ✅ 1 – Menentukan Lulus / Tidak

```php
<?php
$nilai = 78;

if ($nilai >= 75) {
    echo "Status: Lulus";
} else {
    echo "Status: Tidak Lulus";
}
```

**📌 Output:**

```txt
Status: Lulus
```

### ✅ 2 – Menampilkan Angka 1–10

```php
<?php
for ($i = 1; $i <= 10; $i++) {
    echo $i . " ";
}
```

**📌 Output:**

```txt
1 2 3 4 5 6 7 8 9 10
```

### ✅ 3 – Loop Data Array

```php
<?php
$mahasiswa = ["Andi", "Budi", "Citra"];

foreach ($mahasiswa as $nama) {
    echo "Nama Mahasiswa: $nama <br>";
}
```

**📌 Output:**

```txt
Nama Mahasiswa: Andi
Nama Mahasiswa: Budi
Nama Mahasiswa: Citra
```

## 🎯 Tugas Mandiri

1. Tentukan grade nilai (A, B, C, D)
   Output

   ```txt
   Nilai: 88
   Grade: A
   ```

   Catatan:
   Rentang nilai **boleh berbeda**, yang penting **logika percabangan benar**.

2. Tampilkan bilangan genap 1–20
   Output

   ```txt
   Bilangan genap 1–20:
   2 4 6 8 10 12 14 16 18 20

   ```

   📌 Catatan:

   - Bisa dipisah spasi atau `<br>`
   - Boleh pakai `for` atau `while`

3. Loop data nilai siswa dalam array
   Output

   ```txt
   Nama: Andi | Nilai: 85 | Status: Lulus
   Nama: Budi | Nilai: 70 | Status: Tidak Lulus
   Nama: Citra | Nilai: 90 | Status: Lulus
   ```

   📌 Catatan:

   - Status boleh ditentukan dengan `if`
   - Data array boleh berbeda
