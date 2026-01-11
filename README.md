# 📘 Modul 1 – Sintaks PHP

**🎯 Tujuan Pembelajaran**
Setelah modul ini, siswa mampu:

- Memahami apa itu PHP dan kegunaannya
- Menjalankan PHP di komputer sendiri
- Menulis sintaks PHP dasar tanpa error
- Membuat **file** `index.php` **pertama**

## 1️⃣ Pengertian PHP & Kegunaannya

**Apa itu PHP?**
**PHP (Hypertext Preprocessor)** adalah bahasa pemrograman **server-side** yang digunakan untuk:

- Mengolah data
- Membuat website dinamis
- Menghubungkan website dengan database

📌 **Server-side** artinya:
Kode PHP **diproses di server**, bukan di browser.

**Contoh website yang memakai PHP:**

- Website login & register
- Sistem informasi kampus
- Dashboard admin
- Website dengan form & database

**Perbedaan HTML vs PHP**
| HTML | PHP |
| ---------------------- | ---------------- |
| Static | Dynamic |
| Tidak bisa proses data | Bisa proses data |
| Langsung tampil | Diproses dulu |

🔧 Analogi

HTML = tampilan
PHP = otak yang berpikir di belakang layar

## 2️⃣ Cara Menjalankan PHP (XAMPP / Laragon)

PHP **tidak bisa dijalankan langsung** seperti HTML.
Butuh **web server + PHP interpreter**.

**Opsi 1: XAMPP**

Isi di dalamnya:

- Apache (server)
- PHP
- MySQL

📁 Folder kerja:

```txt
C:\xampp\htdocs\
```

**Opsi 2: Laragon (disarankan)**

Lebih ringan & modern.

📁 Folder kerja:

```txt
C:\laragon\www\
```

**Cara Menjalankan:**

1. Install XAMPP / Laragon
2. Jalankan **Apache**
3. Simpan file PHP di folder htdocs / www

Buka browser:

```txt
http://localhost/nama_folder
```

**🔧 Praktik 2 – Cek Server**

Buat file:

```txt
test.php
```

Isi:

```php
<?php
phpinfo();
?>
```

Jika muncul halaman info PHP → **server berhasil**

## 3️⃣ Struktur Dasar File PHP

**Tag PHP**

Semua kode PHP **WAJIB** berada di dalam:

```php
<?php
// kode PHP di sini
?>
```

📌 Jika PHP berada di awal file, `?>` **boleh tidak ditulis**.

**Contoh struktur file:**

```php
<?php
echo "Hello PHP";
```

**🔧 Praktik 3 – File PHP Pertama**
Buat file:

```txt
index.php
```

Isi:

```php
<?php
echo "Halo, ini PHP pertama saya!";
```

Buka di browser:

```txt
http://localhost/index.php
```

## 4️⃣ Statement & Tanda Titik Koma ;

**Apa itu statement?**

Statement adalah **satu perintah PHP**.

📌 **SETIAP statement WAJIB diakhiri** `;`

**Contoh benar:**

```php
echo "Halo";
echo "PHP";
```

Contoh salah ❌:

```php
echo "Halo"
```

➡️ Akan muncul **error**

## 5️⃣ Output Dasar: `echo` & `print`

`echo`

- Paling sering dipakai
- Lebih cepat
- Bisa menampilkan banyak teks

```php
echo "Halo Dunia";
```

`print`

- Mirip `echo`
- Jarang dipakai

```php
print "Halo Dunia";
```

📌 Perbedaan:
| echo | print |
| ------------------- | -------------------- |
| Cepat | Sedikit lebih lambat |
| Bisa banyak argumen | Satu argumen |

**🔧 Praktik 5 – Output**

```php
<?php
echo "Nama saya Andi <br>";
print "Saya belajar PHP";
```

## 6️⃣ Komentar dalam PHP

Komentar = catatan, **tidak dieksekusi PHP**

**Komentar satu baris**

```php
// Ini komentar
```

**Komentar banyak baris**

```php
/*
Ini komentar
lebih dari satu baris
*/
```

**🔧 Praktik 6 – Komentar**

```php
<?php
// Ini adalah komentar satu baris
echo "Halo";

/*
Komentar ini
tidak akan muncul
*/
```

## 7️⃣ Error Umum pada Sintaks PHP

**❌ Error 1: Lupa titik koma**

```php
echo "Halo"
```

**❌ Error 2: Tag PHP tidak lengkap**

```php
<?
echo "Halo";
```

**❌ Error 3: Salah tanda kutip**

```php
echo "Halo';
```

📌 Tips menghindari error:

- Gunakan **VS Code**
- Perhatikan warna syntax
- Baca pesan error di browser

**🔧 Praktik 7 – Mencari Error**
Coba buat error, lalu:

- Baca pesan error
- Perbaiki sendiri

## Praktik

Buat file `index.php` yang:

- Menampilkan:
  - Nama
  - Umur
  - Status belajar PHP
- Gunakan:
  - echo
  - Komentar
  - `<br>`

**Contoh Output:**

```txt
Nama: Budi
Umur: 22 tahun
Status: Belajar PHP Dasar
```
