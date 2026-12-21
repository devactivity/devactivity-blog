---
title: "Memahami Pin dan Stabilitas Future"
description: "Pin memastikan future tetap berada pada alamat memori yang tetap, sehingag mencegah perpindahan yang tak terduga selama eksekusi. Pelajari mengapa mutable state dapat bertentangan dengan async trait."
pubDate: 2026-12-19
tags: ["rust", "async-await-101"]
category: "SNIPPET"
no: "38"
lang: "id"
draft: false
---


## TL;DR

`Pin` menjamin bahwa `Future` tetap berada pada alamat memori yang tetap, yang sangat penting ketika struktur data berpindah selama proses iterasi, mutasi, atau deserialisasi.

## The wrong way

```rust
async fn flaky() -> u64 {
    let mut vec = vec![1, 2, 3];
    vec.iter_mut().sum()
}
```

Kode ini dapat di compile dengan aman, tetapi dapat menimbulkan masalah ketika dipanggil dari konteks _async_. Jika eksekutor mengatur ulang urutan atau memodifikasi stack di antara `await`, posisi vector dapat bergeser sehingga menyebabkan _undefined behavior_.

## Cara yang benar

```rust
fn fixed() -> impl Future<Output = u64> {
    let mut vec = vec![1, 2, 3];
    async move { vec.iter().sum() }
}
```

`async move` mengambil _ownership_ dengan aman, sementara `Pin` menangani sisanya. Ketika membutuhkan mutasi pada _state_ internal (_interior mutation_), _wrap state_ tersebut menggunakan `Box::pin` sebelum mengambil _ownership_.

## Q&A

### Apakah Pin merupakan pattern yang harus dipakai?
Utamakan penggunaan `async fn` atau `async move` terlebih dahulu. `Pin` biasanya muncul secara implisit bila menyusun _future_ dengan tingkat kompleksitas yang tinggi, terutama saat menggunakan `.await?` ataupun proses yang berkaitan dengan _asynchronous_.

### Bagaimana cara mengetahui bahwa Pin digunakan dengan benar?
Jika rangkaian _async_ bisa di compile menggunakan Rust versi stabil tanpa blok `unsafe` atau panggilan _pinning_ secara manual, berarti compiler sudah menangani proses pinning.

### Apa yang terjadi jika aturan Pin dilanggar?
Pelanggaran tersebud dapat menyebabkan _data race_ atau _segmentation fault_. _Future_ yang menggunakan _interior mutability_ seperti `RefCell` tetap harus mematuhi aturan `Pin`. Jika tidak, hal ini dapat mengakibatkan _memory corruption_.
