# Perpustakaan

Program Java sederhana berbasis OOP untuk mengelola informasi buku dan lokasi perpustakaan (tugas mata kuliah Pemrograman Lanjut).

## Struktur Proyek

- `src/Book.java` — menyimpan data buku (`title`, `author`, `stock`, `price`), validasi nilai negatif pada harga & stok, serta perhitungan harga diskon (`DISCOUNT_RATE = 0.1`).
- `src/Library.java` — menyimpan informasi perpustakaan dan objek `Book`.
- `src/Main.java` — entry point untuk membuat objek `Book` & `Library` dan menampilkan informasinya ke konsol.

## Cara Menjalankan

```bash
javac -d out src/*.java
java -cp out Main
```

## Contoh Output

```text
=== Informasi Buku ===
Judul Buku  : Harry Potter
Penulis     : J.K Rowling
Stok        : 10
Harga Asli  : 100000.0
Harga Diskon: 90000.0
======================
Lokasi Perpustakaan: Perpustakaan Utama Kota
```
