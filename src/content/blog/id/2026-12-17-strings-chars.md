---
title: "Rust string slicing: respect batasan karakter UTF-8"
description: "String di Rust menggunakan UTF-8, jadi slice hanya boleh dilakukan character boundaries. Gunakan `chars()` untuk menentukan posisi karakter dan `char_indices()` jika memerlukan range yang selaras dengan byte."
pubDate: 2026-12-17
tags: ["rust", "strings-&-chars"]
category: "SNIPPET"
no: "37"
lang: "id"
draft: false
---

## TL;DR

`String` di Rust menggunakan UTF-8, jadi _slice_ hanya boleh dilakukan pada _character boundaries_. Gunakan `chars()` untuk menentukan posisi karakter dan `char_indices()` ketika membutuhkan _range_ yang selaras dengan byte.

## Cara yang salah

_Range_ di _string_ menggunakan _offset byte_, bukan posisi karakter. Perbedaan ini mudah terlewat karena compiler menerima _range_ tersebut dan masalahnya baru terdeteksi saat program dijalankan. Karakter ASCII menempati satu _byte_, sedangkan banyak karakter _Unicode_ menempati beberapa _byte_. Akibatnya, indeks numerik dapat mengarah ke bagian tengah sebuah karakter.

```rust
let text = "Rust🦀";
let prefix = &text[..5];
```

Di sini, `5` sekilas terlihat seperti "lima karakter". Namun, dalam UTF-8, `🦀` menempati beberapa _byte_, sehingga indeks `5` justru mengarah ke bagian tengah dalam karakter tersebut. Karena itu, proses _slicing_ ini akan akan memicu _panic_ dengan pesan erro "no a char boundary". Error serupa juga dapat menghasilkan teks yang keliru tanpa memicu _panic_ jika _offset_ yang dipilih kebetulan merupakan karakter yang valid.

Rust memeriksa hal ini sebelum menghasilkan _slicing_ yang diinginkan. Pemeriksaan tersebut melindungi program agar tidak memperlakukan sebagian _encoding UTF-8_ sebagai teks yang utuh.

Demikian pula, `&text[0..text.len() - 1]` yang jelas bukan cara yang aman untuk menghapus karakter terakhir. Mengurangi indeks sebesar satu berarti menghapus satu _byte_, padahal _byte_ tersebut mungkin merupakan bagian dari karakter _multibyte_.

## Cara yang benar

Jika posisi dinyatakan dalam karakter, gunakan `chars()` untuk melakukan iterasi dan kumpulkan hanya bagian awal yang diperlukan:

```rust
let text = "Rust🦀";
let prefix: String = text.chars().take(5).collect();

assert_eq!(prefix, "Rust🦀");
```

`chars()` menghasilkan nilai skalar _Unicode_ secara berurutan, sehingga kelima nilai yang dipilih adalah `R`, `u`, `s`, `t`, dan `🦀`. Mengumpulkan hasilnya ke dalam `String` akan menghasilkan _owned string_ dan menghindari pembuatan _range byte_ yang tidak valid. Intinya, _range_ tersebut dinyatakan dalam karakter, bukan _byte_.

Jika hasilnya harus tetap berupa _borrowed_ `&str`, gunakan `char_indices()` untuk menemukan _offset byte_ tempat karakter yang diinginkan dimulai. _Offset_ tersebut dijamin berada pada _UTF-8 boundary_ yang valid, sehingga aman digunakan dengan sintaks _range_.

Kedua pendekatan tersebut tidak mengubah _encoding_ yang mendasarinya, tetapi hanya memperjelas _boundary_ atau posisi yang digunakan.

## Tanya jawab

### Apakah `String::len()` menghitung jumlah karakter?

Tidak. Method ini mengembalikan jumlah _byte UTF-8_ dalam _string_. Gunakan `chars().count()` jika membutuhkan jumlah nilai skalar _Unicode_.

### Apakah karakter dalam Rust selalu sesuai dengan yang dilihat pembaca?

Tidak selalu. `char` dalam Rust merepresentasikan satu nilai skalar _Unicode_. Karena itu, satu huruf yang diikuti tanda aksen kombinasi dapat terdiri dari dua nilai `char`, meskipun secara visual pembaca melihatnya sebagai satu grafem.

### Kapan sebaiknya menggunakan `char_indices()`?

Gunakan method ini ketika membutuhkan posisi karakter sekaligus _offset byte_, misalnya untuk membuat _borrowed slice_ yang valid atau memetakan karakter ke posisi _byte_-nya.
