---
title: "API closure di Rust: Fn, FnMut, dan FnOnce"
description: "closure bound API Rust harus sesuai dengan penggunaan sebenarnya: gunakan FnOnce untuk pemanggilan satu kali, FnMut untuk pemanggilan berulang dengan mutable, dan Fn untuk pemanggilan berulang tanpa mutable."
pubDate: 2026-12-14
tags: ["rust", "closures-in-apis"]
category: "SNIPPET"
no: "34"
lang: "id"
draft: false
---

## TL;DR

Pilih _closure bound_ yang sesuai dengan cara API memanggilnya: `FnOnce` untuk pemanggilan satu kali, `FnMut` untuk panggilan berulang yang mungkin mengubah _state_ yang diambil, dan `Fn` untuk pemanggilan berulang yang hanya membaca _state_ tersebut. _Bound_ yang terlalu ketat di sisi pemanggil dapat menolak _closure_ yang sebenarnya valid.

## Cara yang salah

API yang memanggil _closure_ dua kali tetapi mendeklarasikan `Fn` menetapkan _bound_ yang lebih ketat daripada yang disebenarnya diperlukan. _Closure_ yang memperbarui state yang diambil mengimplementasikan `FnMut`, bukan `Fn`, sehingga pemanggilannya gagal:

```rust
fn run_twice(task: impl Fn() -> i32) -> i32 {
    task() + task()
}

fn main() {
    let mut count = 0;
    run_twice(|| {
        count += 1;
        count
    });
}
```

_Closure_ tersebut meminjam `count` secara _mutable_, sedangkan `Fn` hanya mengizinkan pemanggilan bersama yang tidak mengubah _state_. Compiler menolak _closure_ tersebut meskipun implementasinya hanya memanggil _callback_. Ini merupakan kesalahan desain API, bukan masalah pada logika _callback_.

Pembedaan ini berkaitan dengan apa yang dapat dilakukan oleh _callback_, bukan apakah isi _closure_ terlihat seperti sebuah fungsi. Dengan `&mut count` membuat _closure_ tersebut mengimplementasikan `FnMut`, dan hierarki _trait_ Rust merepresentasikan kemampuan itu dalam tipe parameter API.

## Cara yang benar

Gunakan `FnMut` ketika implementasi API mungkin memanggil _closure_ secara berulang dan harus mengizinkan perubahan _state_. Tandai parameter sebagai _mutable_ sehingga setiap pemanggilan dapat meminjam _closure_ secara _mutable_:

```rust
fn run_twice(mut task: impl FnMut() -> i32) -> i32 {
    task() + task()
}

fn main() {
    let mut count = 0;
    let total = run_twice(|| {
        count += 1;
        count
    });
    println!("{total}");
}
```

`FnMut` menerima _closure_ yang mengimplementasikan `FnMut` maupun `Fn`, karena `Fn` merupakan sub-trait dari `FnMut`. Namun, `FnMut` tetap tidak menerima _closure_ yang hanya dapat dipanggil satu kali. Inilah batasan (_bound_) yang memang dibutuhkan oleh API ini. _Bound_ tersebut kini mencerminkan jumlah pemanggilan sekaligus mutasi yang diizinkan.

Jika API hanya membutuhkan satu kali pemanggilan, sebaiknya gunakan `FnOnce`, karena _trait_ ini menerima jenis _closure_ dengan kemampuan pemanggilan paling luas. Gunakan `Fn` hanya jika memang membutuhkan pemanggilan berulang yang tidak mengubah _state_.

## Tanya & Jawab

### Kapan API sebaiknya menggunakan `FnOnce`?

Gunakan `FnOnce` ketika implementasi API mengonsumsi _closure_ dan hanya memanggilnya satu kali atau tidak sama sekali. Ini merupakan batasan yang paling longgar, sehingga dapat menerima _closure_ yang mengimplementasikan `Fn`, `FnMut`, maupun `FnOnce`.

### Apakah `Fn` selalu merupakan batas API yang paling fleksibel?

Tidak. `Fn` merupakan batasan yang paling ketat bagi pemanggil karena hanya mengizinkan _closure_ yang menggunakan _share state_ dan tidak mengubahnya. Gunakan `Fn` untuk pemanggilan berulang yang tidak memerlukan perubahan pada _state_ yang diambil.

### Apakah `FnMut` berarti closure harus melakukan mutasi?

Tidak. `FnMut` mengizinkan mutasi, tetapi tidak mewajibkannya. Karena setiap _closure_ yang mengimplementasikan `Fn` juga mengimplementasikan `FnMut`, parameter bertipe `FnMut` dapat menerima kedua jenis _closure_ tersebut.
