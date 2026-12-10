---
title: "Rust Reference & Pointer: Reborrow Tanpa Mengambil Ownership"
description: "Pelajari perbedaan reference dan pointer di Rust, bagaimana borrow mutable memengaruhi akses, serta mengapa re-borrow memungkinkan tanpa mengambil ownership dan tetap menjaga keamanan memori."
pubDate: 2026-12-10
tags: ["rust", "references-&-pointers"]
category: "SNIPPET"
no: "32"
lang: "id"
draft: false
---

## TL;DR

Di Rust, `&mut T` memberikan akses eksklusif selama lifetime-nya. Namun, _reborrow_ memungkinkan sebuah fungsi meminjam _reference_ tersebut untuk sementara tanpa memindahkan _ownership_ ataupun melanggar akses rules yang ada.

## Cara yang salah

```rust
fn main() {
    let mut count = 0;

    let first = &mut count;
    let second = &mut count;

    *first += 1;
    *second += 1;
}
```

Kode ini mencoba menjaga dua _mutable reference_ ke `count` agar tetap aktif secara bersamaan. `first` dan `second` sama-sama merujuk ke `i32` yang sama, dan keduanya bisa menulis ke nilai tersebut. Rust menolak hal ini dengan error `E0499: cannot borrow count` yang mana sebagai _mutable_ lebih dari sekali.

Pembatasan ini melindungi nilai dari mutasi melalui beberapa _reference_ (_aliased mutation_). `&mut T` bukan sekadar alamat yang disalin ke dalam sebuah variabel, melainkan izin yang diverifikasi untuk mengakses dan memodifikasi `T` hingga izin tersebut tidak lagi digunakan. _Borrow checker_ Rust menggunakan penggunaan terakhir sebuah _reference_ untuk menentukan kapan izin tersebut berakhir, bukan menunggu _scope_ ditutup.

Berbagi _reference_ memiliki aturan yang berbeda: beberapa _reference_ `&T` dapat digunakan secara bersamaan karena prosesnya tidak mengubah nilai.

## Cara yang benar

```rust
fn increment(count: &mut i32) {
    *count += 1;
}

fn main() {
    let mut count = 0;
    let borrowed = &mut count;

    increment(borrowed);
    increment(borrowed);

    assert_eq!(count, 2);
}
```

Meneruskan `borrowed` ke `increment` tidak memindahkan _reference_ tersebut. Karena tipe parameternya sudah diketahui sebagai `&mut i32`, compiler secara implisit menyisipkan _reborrow_ yang setara dengan `&mut *borrowed`. Proses ini menciptakan akses eksklusif dengan _lifetime_ yang lebih pendek ke nilai `i32` yang sama, dan akses tersebut berakhir ketika pemanggilan fungsi selesai.

`count` tetap menjadi pemiliki asli nilai tersebut, sementara `borrowed` tetap dapat digunakan untuk pemanggilan berikutnya. Compiler memeriksa setiap rentang akses, sehingga program tidak memerlukan kode `unsafe` maupun `lock` saat runtime. Dengan ini, akses menyerupai _pointer_ ke satu nilai tetap dapat dilakukan tanpa melanggar aturan _ownership_ dan aliasing milik Rust.

Aturan ini berkaitan dengan rentang akses yang saling tumpang tindih, bukan jumlah tempat sebuah _reference_ digunakan. Setelah sebuah _reborrow_ tidak lagi digunakan, izin eksklusifnya berakhir sehingga _reborrow_ lainnya dapat dimulai.

## Tanya Jawab

### Apa perbedaan `&mut T` dengan `&T`?

`&T` memungkinkan beberapa proses mengakses nilai yang sama secara bersamaan, sedangkan `&mut T` memungkinkan satu proses memiliki akses eksklusif. Keduanya tidak memindahkan _ownership_ dari pemilik nilai aslinya. Dua _reference_ `&T` dapat digunakan secara bersamaan, tetapi `&mut T` tidak dapat digunakan secara bersamaan dengan _reference_ `&T` maupun `&mut T` lainnya.

### Apakah passing `borrowed` akan memindahkan nilainya?

Tidak. Ketika digunakan sebagai argumen untuk parameter `&mut T`, Rust dapat melakukan _reborrow_ secara implisit terhadap `borrowed`, sehingga _reference_ aslinya tetap dapat digunakan setelah pemanggilan fungsi selesai.

### Bisakan kode yang sebelumnya salah bisa menjadi valid dengan menggunakan scope?

Ya, jika _mutable borrow_ pertama berakhir sebelum yang kedua dimulai. Dengan _non-lexical lifetimes_ (**NLL**), hal ini sering kali cukup dilakukan dengan mengakhiri penggunaan terakhir dari _borrow_ yang pertama, tanpa harus menutup blok kode yang di sekitarnya.
