---
title: "Rust to_string() gagal pada PathBuf: Display vs Debug"
description: "Metode to_string() di Rust hanya dapat digunakan pada tipe yang mengimplementasikan Display. Karena itu, penggunaannya pada PathBuf akan menyebabkan compile error. Gunakan format!(\"{:?}\") atau to_string_lossy() untuk mengubah path menjadi nilai String."
pubDate: 2026-12-07
tags: ["rust", "string-output"]
category: "SNIPPET"
no: "29"
lang: "id"
draft: false
---

## TL;DR

`to_string()` tersedia untuk setiap tipe `Display`, sedangkan `PathBuf` hanya mengimplementasikan `Debug`. Oleh karena itu, gunakan `format!("{:?}")`, atau `to_string_lossy()` jika ingin mendapatkan teks biasa dalam bentuk `String`.

## Cara yang salah

```rust
use std::path::PathBuf;

fn report(path: &PathBuf) -> String {
    path.to_string()
}
```

`ToString` merupakan implementasi blanket untuk semua tipe yang mengimplement `Display`, sedangkan `PathBuf` hanya mengimplementasikan `Debug`. Sebuah _path_ dapat menyimpan byte yang bukan `UTF-8` valid, sehingga tidak ada representasi teks yang dapat dijamin. Compiler akan menolak panggilan tersebut dengan _error trait bound_ `PathBuf: Display`. Hal yang sama juga terjadi jika menggunakan `format!("{}", path)`.

## Cara yang benar

```rust
use std::path::PathBuf;

fn report(path: &PathBuf) -> String {
    format!("{:?}", path)
}
```

`{:?}` menggunakan implementasi `Debug`, yang tersedia pada hampir semua tipe, dan `format!` mengembalikan _owned_ `String`, sama seperti hasil dari `to_string()`. Namun, perlu diperhatikan bahwa `Debug` mencetak _path_ dengan tanda kutip (`"logs/app.log"`). hal ini berguna untuk keperluan logging, teteapi dapat menggangu tampilan label yang ditampilkan kepada pengguna. Jika ingin teks aslinya, gunakan _borrow_ seperti:

```rust
fn report(path: &PathBuf) -> String {
    path.to_string_lossy().into_owned()
}
```

`to_string_lossy` mengembalikan `Cow<str>`, metode ini meminjam teks asli jika _path_ berisikan `UTF-8` yang valid dan hanya mengalokasikan _string_ pengganti jika tidak. Dan jika sudah memiliki buffer, `write!(buf, "{:?}", path)` akan menambahkan hasil pemformatan langsung ke buffer (_in-place_), tanpa perlu mengalokasikan _string_ kedua.

## Tanya Jawab

### Mengapa `Display` tidak diimplementasikan untuk `PathBuf`?

Karena sebuah _path_ tidak memiliki satu representasi teks yang benar-benar tepat. Urutan _byte_ yang berbeda dapat menunjuk file yang sama, sedangkan konversi _lossy_ dapat secara diam-diam menghasilkan karakter pengganti. `Debug` mempertahankan representasi _byte_ agar tetap terlihat tanpa menyembunyikan informasi.

### Apakah `to_string()` sebenarnya sama dengan `format!("{}", x)`?

Hampir, `ToString` diimplementasikan secara blanket (otomatis untuk semua tipe dengan `Display`). Pada tipe `Display`, keduanya menghasilkan teks yang sama. Perbedaannya terlihat pada tipe yang hanya mengimplementasikan `Debug`, karena pemanggilan `to_string()` pada tipe tersebut tidak dapat di compile. Sebagai alternatif, gunakan `path.display().to_string()`. Metode `Path::display()` mengembalikan _wrapper_ `Display` yang menangani konversi _lossy_ secara otomatis.

### Kapan sebaiknya menggunakan `write!` daripada `format!`?

`format!` mengalokasikan `String` baru setiap kali dipanggil, sedangkan `write!` menambahkan hasil pemformatan ke _buffer_ yang sudah dimiliki. Hal ini berguna ketika output disusun secara bertahap dari beberapa bagian. `String` mengimplementasikan `std::fmt::Write`, sedangkan _file_ dan _stdout_ memerlukan `std::io::Write`.
