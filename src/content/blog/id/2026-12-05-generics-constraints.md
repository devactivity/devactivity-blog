---
title: "Rust Generik: Compound Trait Bounds vs Comma Bounds"
description: "Comma dalam klausa `where` bukanlah pemisah antar-trait: gunakan `T: HasId + HasLabel` untuk mewajibkan satu tipe generik mengimplementasikan kedua trait tersebut pada waktu compile."
pubDate: 2026-12-05
tags: ["rust", "generics-&-constraints"]
category: "VIDEO"
no: "28"
lang: "id"
draft: false
youtubeId: "9kyDFw1YAzo"
---

## TL;DR

Dalam klausa `where`, `T: A, B` merupakan kesalahan pada sintaks, sedangkan `T: A + B` merupakan _compound bound_ yang memberi tahu compiler bahwa satu tipe harus mengimplementasikan kedua trait tersebut.

## Cara yang salah

Memisahkan _bound_ dengan _comma_ sekilas tampak seperti sintaks biasa, sehingga terlihat tidak bermasalah:

```rust
trait HasId { fn id(&self) -> u64; }
trait HasLabel { fn label(&self) -> &str; }

fn describe<T>(item: &T) -> String
where
    T: HasId,
    HasLabel,
{
    format!("{}#{}", item.label(), item.id())
}
```

Kode ini tidak bisa di compile. Setiap entri dalam klausa `where` harus merupakan predikat yang lengkap, dimulai dengan sebuah tipe, kemudian diikuti _bound_-nya setelah tanda titik dua. `HasLabel` hanyalah nama _trait_ tanpa tipe yang terkait dengannya, sehingga compiler berhenti pada bagian tersebut dan meminta kejelasan tentang tipe mana yang harus diberi batasan. _Comma_ dapat diartikan "berikutnya adalah predikat lain", bukan "tambahkan _trait_ ini juga". Kesalahan ini mudah terjadi karena sintaks _bound_ mirip dengan sintaks atribut, sementara beberapa bahasa lain memang menggunakan _comma_ untuk pendekatan yang sama.

## Cara yang benar

```rust
fn describe<T>(item: &T) -> String
where
    T: HasId + HasLabel,
{
    format!("{}#{}", item.label(), item.id())
}
```

Sekarang ada tipe yang menjadi subjeknya. `T: HasId + HasLabel` merupakan satu predikat pada `T` yang mencakup menjadi dua: `T: HasId` dan `T: HasLabel`. Pahami sintaks ini sebagai satu kesatuan, "T mengimplementasikan kedua _trait_", bukan terpisah untuk masing-masing tipe yang tidak saling berkaitan. Compiler memeriksa keduanya saat pemanggilan, ketika tipe konkretnya sudah diketahui. Dengan demikian, tipe yang hanya mengimplementasikan salah satu trait akan ditolak, sedangkan tipe yang mengimplementasikan keduanya akan dijalankan. Bentuk _inline_ `fn describe<T: HasId + HasLabel>(item: &T)` memiliki arti yang sama persis. Penggunaan `where` menjadi lebih mudah dibaca ketika jumlah _bound_-nya semakin banyak. Bagian "Generics & Constraints" dalam cheats.rs secara spesifik mencantumkan perbandingan berikut: `where T: R, S` (gagal compile) dan `where T: R + S` (_compound bound_).

## Q&A

### Apakah `where T: 'static` sama dengan "nilainya valid selama durasi program berjalan"?

Tidak. Ini berarti parameter tipe yang digunakan untuk parameter `T` memenuhi persyaratan `'static` saja, yang berlaku pada tipenya, bukan pada nilai tertentu yang diberikan, sehingga _borrow_ dengan durasi pendek tetap dapat di compile.

### Kapan `dyn Trait` lebih cocok digunakan daripada parameter generik?

Parameter generik di _monomorphized_ menjadi satu salinan kode untuk setiap tipe konkret (_static dispatch_), sedangkan `dyn Trait` melakukan _dispatch_ melalui _vtable_ saat runtime (_dynamic dispatch_) dan memungkinkan satu salinan kode digunakan oleh semua tipe yang mengimplementasikan _trait_ tersebut.

### Apakah klausa `where` benar-benar diperlukan?

Tidak, `fn describe<T: HasId + HasLabel>(item: &T)` memiliki arti yang sama. Klausa `where` lebih berguna ketika _bound_-nya ada banyak atau ketika perlu memberikan batasan pada _associated types_.
