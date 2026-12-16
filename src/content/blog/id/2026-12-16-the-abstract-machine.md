---
title: "Rust Abstract Machine: Hindari UB pada Reference"
description: "Rust Abstract Machine memungkinkan compiler mengasumsikan bahwa kondisi yang tidak valid tidak mungkin terjadi. Melanggar asumsi ini dapat menyebabkan compiler menghasilkan kode yang keliru. Maka gunakan reference yang aman."
pubDate: 2026-12-16
tags: ["rust", "the-abstract-machine"]
category: "SNIPPET"
no: "36"
lang: "id"
draft: false
---

## TL;DR

_Rust abstract machine_ menganggap _reference_ yang tidak valid tidak mungkin ada. Melanggar asumsi ini dapat menyebabkan _undefined behavior_. Karena itu, gunakan `Option` untuk merepresentasikan kondisi ketika tidak ada nilai, bukan membuat _invalid reference_.

## Cara yang salah

Sebuah fungsi bisa tampak masuk akal, tetapi sebenarnya melanggar model bahasanya:

```rust
fn first(items: &[u32]) -> &u32 {
    unsafe { &*std::ptr::null() }
}
```

Blok `unsafe` bukan sekadar izin untuk melewati pemeriksaan keamanan. Blok ini membuat _reference_ dari _pointer null_, padahal _reference_ diasumsikan menunjuk ke nilai yang valid dan selaras. _Reference_ yang null itu melanggar aturan _abstract machine_, sehingga program mengalami _undefined behavior_, bahkan jika _reference_ yang dikembalikan tidak pernah dibaca.

Hal ini penting karena _abstract machine_ merupakan kontrak antara kode sumber dan compiler. Compiler dapat melakukan optimasi berdasarkan invariant-nya yang ditetapkan oleh kontrak tersebut, sebuah `&u32` tidak null, harus selaras, dan harus valid selama lifetime-nya. Maka dari itu, compiler dapat menghapus pemeriksaan atau mengubah alur kontrol yang menurut kode sumber seharusnya tetap dijalankan. Jadi, hasilnya tidak bisa untuk dijadikan "_return zero_". Begitu kontrak tersebut dilanggar, tidak ada lagi eksekusi Rust yang perilakunya dapat diandalkan.

Parameter `items` juga membuat contoh ini sedikit menyesatkan, keberadaannya memberi kesan bahwa fungsi akan meilik sebuah elemen, padahal isi fungsi sama sekali tidak menggunakannya. Masalahnya bukan pada _bounds check_ yang hilang, melainkan pembuatan nilai yang menurut aturan _abstract machine_ tidak mungkin ada.

## Cara yang benar

Representasikan secara langsung pada tipe data, lalu biarkan operasi standard library yang jelas aman menghasilkan nilainya:

```rust
fn first(items: &[u32]) -> Option<&u32> {
    items.first()
}
```

`Option<&u32>` memiliki dua kemungkinan keadaan yang valid: `Some` berisi _reference_ ke element yang dipinjam secara valid, sedangkan `None` merepresentasikan _reference_ yang tidak ada. _Borrow checker_ memastikan bahwa elemen tersebut tetap terikat pada lifetime `items`, sehingga _reference_ tidak dapat digunakan setelah lifetime input berakhir. Tidak diperlukan _unsafe code_, dan setiap kemungkinan hasil memenuhi invariant _abstract machine_.

Pemanggil dapat menangani kedua kemungkinan tersebut secara langsung:

```rust
match first(&[1, 2, 3]) {
    Some(value) => println!("{value}"),
    None => println!("empty"),
}
```

Intinya bukan mengganti satu trik pointer yang rumit dengan trik lainnya. Sebaliknya, kita perlu merancang API agar keadaan yang tidak avlid tidak mungkin direpresentasikan.

## Tanya dan Jawab

### Apakah _abstrack machine_ menambah overhead saat runtime?

Tidak. Ini hanyalah model konseptual yang digunakan untuk menganalisis program dan menetapkan asumsi bagi compiler, bukan interpreter atau lapisan runtime tambahan. Manfaatnya terletak pada kemampuannya memungkinkan optimasi tanpa mengubah perilaku yang bisa dilihat pada program yang valid.

### Apakah setiap pointer yang invalid langsung memicu panic?

Tidak. Operasi invalid dapat menyebabkan _undefined behavior_, bukan selalu memicu panic dengan cara yang dapat diperdiksi. Bergantung pada program dan compiler, dampaknya bisa berupa crash hingga _undefined behavior_ yang terjadi tanpa disadari.

### Mengapa tidak menggunakan `Option` untuk semuanya?

Kita tidak perlu membungkus setiap _reference_ dengan `Option`. Gunakan hanya di tempat ketika suatu nilai mungkin tidak ada atau ketika kemungkinan tersebut memang menjadi bagian dari API, misalnya saat mencari elemen dalam sebuah koleksi. Desain lain dapat menggunakan tipe `Result`, nilai default, atau model _ownership_ yang berbeda.
