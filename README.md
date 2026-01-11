# 📘 Modul 4 – Function PHP

**🎯 Tujuan Pembelajaran**
Setelah modul ini, siswa mampu:

- Memahami konsep function
- Membuat dan menggunakan function
- Mengirim data lewat parameter
- Mengembalikan nilai dengan `return`
- Memahami scope variabel
- Menggunakan function untuk studi kasus nyata

## 1️⃣ Pengertian Function

**Apa itu function?**

**Function** adalah kumpulan kode yang:

- Memiliki tugas tertentu
- Bisa dipanggil berulang kali
- Membuat kode lebih rapi & terstruktur

📌 Analogi:
Function = **mesin**
Parameter = **bahan**
Return = **hasil**

**🔧 Praktik 1 – Tanpa Function (Kurang Efisien)**

```php
<?php
$panjang = 10;
$lebar = 5;
$luas = $panjang * $lebar;
echo $luas;
```

Jika dipakai berkali-kali → **kode berulang**

## 2️⃣ Membuat Function

**Struktur dasar function**

```php
function namaFunction() {
    // kode
}
```

**🔧 Praktik 2 – Function Sederhana**

```php
<?php
function sapa() {
    echo "Halo, selamat belajar PHP";
}

sapa();
```

📌 Output:

```txt
Halo, selamat belajar PHP
```

## 3️⃣ Parameter & Argument

**Konsep:**

- **Parameter** → variabel di function
- **Argument** → nilai yang dikirim saat dipanggil

```php
function sapa($nama) {
    echo "Halo $nama";
}

sapa("Andi");

```

**🔧 Praktik 3 – Parameter**

```php
<?php
function perkenalan($nama, $umur) {
    echo "Nama: $nama <br>";
    echo "Umur: $umur tahun";
}

perkenalan("Budi", 22);
```

📌 Output:

```txt
Nama: Budi
Umur: 22 tahun
```

## 4️⃣ Return Value

**Konsep:**
`return` digunakan untuk **mengembalikan nilai** dari function.
📌 Setelah `return`, kode **tidak dijalankan lagi**.

**🔧 Praktik 4 – Return**

```php
<?php
function tambah($a, $b) {
    return $a + $b;
}

$hasil = tambah(5, 3);
echo $hasil;
```

📌 Output:

```txt
8
```

## 5️⃣ Function Tanpa Parameter

**Konsep:**

Function dijalankan **tanpa input dari luar**.

**🔧 Praktik 5 – Tanpa Parameter**

```php
<?php
function infoAplikasi() {
    return "Aplikasi Sistem Akademik";
}

echo infoAplikasi();
```

📌 Output:

```txt
Aplikasi Sistem Akademik
```

## 6️⃣ Function dengan Default Parameter

**Konsep:**

Jika argument **tidak dikirim**, maka nilai default dipakai.

**🔧 Praktik 6 – Default Parameter**

```php
<?php
function hitungDiskon($harga, $diskon = 10) {
    return $harga - ($harga * $diskon / 100);
}

echo hitungDiskon(100000);
```

📌 Output:

```txt
90000
```

📌 Dengan argument:

```php
echo hitungDiskon(100000, 20);
```

Output:

```txt
80000
```

## 7️⃣ Scope Variabel (Local vs Global)

**Local Scope**
Variabel hanya bisa diakses **di dalam function**

**Global Scope**
Variabel di luar function
Perlu keyword `global` untuk dipakai di function

**🔧 Praktik 7 – Scope**

```php
<?php
$nama = "Andi";

function tampilNama() {
    global $nama;
    echo $nama;
}

tampilNama();
```

📌 Output:

```txt
Andi
```

## Praktik

### ✅ 1 – Function Hitung Luas Persegi Panjang

```php
<?php
function hitungLuas($panjang, $lebar) {
    return $panjang * $lebar;
}

echo "Luas: " . hitungLuas(10, 5);
```

📌 Output:

```txt
Luas: 50
```

### ✅ 2 – Function Cek Ganjil / Genap

```php
<?php
function cekGanjilGenap($angka) {
    if ($angka % 2 == 0) {
        return "Genap";
    } else {
        return "Ganjil";
    }
}

echo cekGanjilGenap(7);
```

📌 Output:

```txt
Ganjil
```

## 🎯 Tugas Mandiri

1. Function hitung keliling persegi panjang
   Output :

   ```txt
   Panjang : 10
   Lebar   : 5
   Keliling Persegi Panjang : 30
   ```

   📌 Catatan:

   - Rumus: `2 × (panjang + lebar)`
   - Format tampilan boleh berbeda

2. Function konversi nilai ke grade
   Output

   ```txt
   Nilai : 92
   Grade : A
   ```

   📌 Catatan:

   - Rentang grade boleh berbeda
   - Wajib menggunakan `if / elseif`

3. Function sapa dengan nama default
   Output Tanpa Argument

   ```txt
   Halo, Selamat datang!
   ```

   Output Dengan Argument

   ```txt
   Halo, Andi! Selamat datang!
   ```

   📌 Catatan:

   - Gunakan default parameter
   - Kalimat sapaan boleh dikreasikan
