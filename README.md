# 📘 Modul 2 – Variabel & Tipe Data PHP

**🎯 Tujuan Pembelajaran**
Setelah modul ini, siswa mampu:

- Memahami konsep variabel di PHP
- Menggunakan berbagai tipe data dasar
- Melakukan operasi perhitungan
- Melakukan debugging sederhana dengan `var_dump()`
- Membuat program **perhitungan & biodata**

## 1️⃣ Konsep Variabel di PHP (`$nama`)

**Apa itu variabel?**
Variabel adalah **wadah untuk menyimpan data** yang nilainya bisa berubah.
📌 Di PHP, **SEMUA variabel diawali tanda** `$`

**Contoh Variabel:**

```php
<?php
$nama = "Andi";
$umur = 22;
```

**🔧 Praktik 1 – Variabel Dasar**
Buat file `variabel.php`:

```php
<?php
$pesan = "Belajar PHP itu seru";
echo $pesan;
```

## 2️⃣ Aturan Penamaan Variabel

**Aturan wajib:**

- ✔ Diawali `$`
- ✔ Tidak boleh diawali angka
- ✔ Tidak boleh ada spasi
- ✔ Case-sensitive (`$nama` ≠ `$Nama`)

**Contoh benar:**

```php
$nama;
$umur;
$totalBelanja;
```

**Contoh salah ❌:**

```php
$1nama;
$nama saya;
```

**🔧 Praktik 2 – Penamaan Variabel**

```php
<?php
$namaLengkap = "Budi Santoso";
$umurSekarang = 22;
echo $namaLengkap;
```

## 3️⃣ Assignment (`=`)

**Apa itu assignment?**
Assignment adalah **memberi nilai ke variabel** menggunakan operator `=`.
📌 Dibaca: “diisi dengan”

**Contoh:**

```php
$nilai = 90;
```

**🔧 Praktik 3 – Assignment**

```php
<?php
$angka = 10;
$angka = 20; // nilai berubah
echo $angka;
```

## 4️⃣ Tipe Data Dasar PHP

**🔤 String**
Digunakan untuk **teks**

```php
$nama = "Andi";
```

🔧 **Praktik – String**

```php
<?php
$kalimat = "Saya sedang belajar PHP";
echo $kalimat;
```

**🔢 Integer**
Bilangan bulat

```php
$umur = 22;
```

**🔧 Praktik – Integer**

```php
<?php
$jumlah = 5;
echo $jumlah;
```

**🔢 Float**
Bilangan desimal

```php
$harga = 19.99;
```

**🔧 Praktik – Float**

```php
<?php
$nilai = 87.5;
echo $nilai;
```

**🔘 Boolean**
Nilai **true / false**

```php
$isLogin = true;
```

**🔧 Praktik – Boolean**

```php
<?php
$aktif = true;
var_dump($aktif);
```

## 5️⃣ Operator Aritmatika

| Operator | Fungsi      |
| -------- | ----------- |
| +        | Penjumlahan |
| -        | Pengurangan |
| \*       | Perkalian   |
| /        | Pembagian   |
| %        | Sisa bagi   |

**🔧 Praktik 4 – Aritmatika**

```php
<?php
$a = 10;
$b = 3;

echo $a + $b; // 13
echo "<br>";
echo $a % $b; // 1
```

## 6️⃣ Operator Assignment (`+=`, `-=`)

Digunakan untuk **memperbarui nilai variabel**

**Contoh:**

```php
$total = 100;
$total += 50; // total = total + 50
```

**🔧 Praktik 5 – Assignment Operator**

```php
<?php
$saldo = 1000;
$saldo -= 200;
echo $saldo;
```

## 7️⃣ `var_dump()` untuk Debugging

**Apa itu debugging?**
Proses **melihat isi & tipe data variabel**

`var_dump()`
Menampilkan:

- Tipe data
- Nilai
- Panjang data

**🔧 Praktik 6 – Debugging**

```php
<?php
$nama = "Andi";
$umur = 22;
$ipk = 3.75;

var_dump($nama);
var_dump($umur);
var_dump($ipk);
```

## 🧪 Praktik 1 – Hitung Total Belanja

**🎯 Studi Kasus:**

- Harga buku = 50.000
- Jumlah = 3
- Diskon = 10.000

**Kode:**

```php
<?php
$hargaBuku = 50000;
$jumlah = 3;
$diskon = 10000;

$total = ($hargaBuku * $jumlah) - $diskon;

echo "Total Belanja: Rp " . $total;
```

## 🧪 Praktik 2 – Biodata Sederhana

**🎯 Target Output:**

```txt
Nama: Budi
Umur: 22 tahun
Status Mahasiswa: true
IPK: 3.8
```

**Kode:**

```php
<?php
$nama = "Budi";
$umur = 22;
$statusMahasiswa = true;
$ipk = 3.8;

echo "Nama: $nama <br>";
echo "Umur: $umur tahun <br>";
echo "Status Mahasiswa: ";
var_dump($statusMahasiswa);
echo "<br>";
echo "IPK: $ipk";
```

## 🎯 Tugas Mandiri

1. Buat program:

   - Total belanja + pajak
   - Output

   ```txt
   Harga Barang : Rp 50.000
   Jumlah Barang : 3
   Total Awal : Rp 150.000
   Pajak (10%) : Rp 15.000
   Total Bayar : Rp 165.000

   ```

2. Buat biodata diri sendiri
   Gunakan:

   - 4 tipe data
   - Operator aritmatika
   - var_dump()
   - Output

   ```txt
   string(4) "Andi"
   int(22)
   float(3.75)
   bool(true)

   ```
