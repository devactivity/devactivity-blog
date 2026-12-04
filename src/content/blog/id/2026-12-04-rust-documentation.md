---
title: "Doc comment Rust: gunakan `///` dan `//!`, abaikan `/** */"
description: "Doc comment Rust: gunakan /// untuk item, //! untuk bagian awal file, dan // untuk komentarl internal. Block doc comment juga dapat digunakan, tetapi kurang nyaman dibaca, line comment lebih umum digunakan."
pubDate: 2026-12-04
tags: ["rust", "documentation"]
category: "SNIPPET"
no: "27"
lang: "id"
draft: false
---

## TL;DR

Rust menyediakan dua jenis doc comment: `///` untuk mendokumentasikan item di bawahnya dan `//!` untuk mendokumentasikan seluruh file. Gunakan `//` untuk komentar internal, dan hindari _doc comment_ berbentuk blok.

## Cara yang salah

```rust
/** Parse a `key: value` header line. */
pub fn parse_header(line: &str) -> Option<(String, String)> {
    let (key, value) = line.split_once(':')?;
    Some((key.trim().into(), value.trim().into()))
}
```

Kode ini tetap bisa di compile, bahkan _rustdoc_ tetap menghasilkan satu kalimat dokumentasi tesrebut. Akibatnya, kesalahan ini tidak terlihat secara langsung. Namun, ada banyak hal yang hilang dalam prosesnya. _cheats.rs_ secara tegas menyatakan untuk tidak menggunakan komentar dokumentasi berbentuk blok, karena editor memperlakukan `/** ... */` sebagai komentar biasa. Akibatnya, teks dokumentasi tidak muncul saat kursor diarahkan ke item (`hover`), fitur _"jump to documentation"_ tidak memiliki dokumentasi untuk ditampilkan, dan deretan tanda bintang yang memenuhi komentar hanya menjadi gangguan visual.

## Cara yang benar

```rust
//! Header parsing helpers for this crate.

/// Splits a `key: value` line into trimmed key and value.
///
/// Returns `None` when the line has no `:` separator.
///
/// # Examples
///
/// ```
/// use headers::parse_header;
/// assert_eq!(parse_header(" content-type: text/html ").unwrap().0, "content-type");
/// ```
pub fn parse_header(line: &str) -> Option<(String, String)> {
    let (key, value) = line.split_once(':')?;
    Some((key.trim().into(), value.trim().into()))
}
```

`//!` ditempatkan di bagian paling atas file dan berfungsi sebagai dokumentasi _crate_, sedangkan `///` menempel pada fungsi yang berada tepat di bawahnya. Keduanya menggunakan _line comment_, sehingga editor dapat menampilkan dokumentasi saat kursor diarahkan ke fungsi (`hover`) dan menyediakan tautan langsung ke halaman dokumentasi yang dihasilkan. Blok kode yang diapit tanda pagar tiga (_fenced code block_) merupakan _doctest_: `cargo test` akan mengompilasi sekaligus menjalankan kode tersebut. (baris `use` mengasumsikan sebuah library crate bernama `headers`) Dengan demikian, jika fungsi mengalami perubahan yang menyebabkan contoh tidak lagi valid, _test_ akan langsung mendeteksi kegagalan tersebut.

## Q&A

### `//!` atau `///`?

`//!` merupakan _*inner* doc comment_ dan hanya boleh ditempatkan di awal modul. Komentar ini mendokumentasikan module atau _crate_ tempatnya berada. Sementara itu, `///` merupakan komentar _*outer* doc comment_ yang mendokumentasikan item tepat di bawahnya.

### Apakah dengan block doc comment bisa bermasalah?

Tidak, `/** ... */` tetap diproses oleh _rustdoc_. Namun, pengalaman penggunaannya di editor menjadi kurang optimal. Karena itu, sebisa mungkin gunakan format _line comment_.

### Apakah contoh doc ikut dijalankan?

Ya, blok kode Rust yang diapit tanda pagar tiga (_fenced code block `///`_) di dalam komentar dokumentasi akan di compile dan dijalankan sebagai _doctest_ oleh `cargo test`. Jika potongan kode hanya dimaksudkan sebagai ilustrasi dan tidak perlu dijalankan, gunakan _tag non-Rust_ seperti `text`, atau tandai dengan `ignore`, jika snippet tersebut tidak ingin dijalankan.
