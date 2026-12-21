---
title: "Pattern Matching dengan Option di Rust"
description: "Gunakan pattern matching pada Option dan Result secara efisien untuk memisahkan hasil sukses dan gagal."
pubDate: 2026-12-20
tags: ["rust", "pattern-matching"]
category: "SNIPPET"
no: "39"
lang: "id"
draft: false
---

## TL;DR

Gunakan match untuk Option dan Result. _Pattern_ ini menangani `Some/Ok` dan `None/Err` dengan jelas tanpa perlu menggunakan _unwrap_.

## Cara yang salah

```rust
let val = Some(42);
if val.is_some() {
    let v = val.unwrap();
}
```

Pengecekan `is_some()` yangdiikuti dengan pemanggilan `unwrap()` menghasilkan _boilerplate_ yang tidak diperlukan. Jika dipanggil pada `None`,`unwrap()` akan menyebabkan program _panic_.

## Cara yang benar

```rust
let val = Some(42);
match val {
    Some(v) => println!("{}", v),
    None => println!("not found"),
}
```

`match` memisahkan setiap kemungkinan nilai `Option` secara menyeluruh. . Tidak perlu menggunakan _unwrap_, sehingga tidak ada risiko _panic_ akibat pemanggilan _unwrap_ pada `None`. Kedua kemungkinan kondisi ditangani dengan baik.

## Tanya Jawab

### Mengapa unwrap() pada None menyebabkan panic?
Karena pemanggilan `unwrap()` pada `None` akan menyebabkan program mengalami _panic_. Dengan `match`, nilai `None` dapat ditangai secara eksplisit.

### Apakah match bisa digunakan pada Result?
Ya, gunakan _pattern matching_ untuk menangani `Ok(v)` dan `Err(e)` secara terpisah.

### Apa yang dimaksud dengan const match?
`const match` dapat digunakan dalam evaluasi saat compile, termasuk dalam m_macro_. Fitur ini memungkinkan penanganan `Option` pada saat compile.
