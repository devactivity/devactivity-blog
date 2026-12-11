---
title: "Atomics dan Cache: Menghindari False Sharing di Rust"
description: "Gunakan atomik yang disejajarkan dengan baris cache di Rust untuk mencegah independent counter untuk berbagi cache, sambil tetap menggunakan Relaxed ordering ketika sinkronisasi tidak diperlukan."
pubDate: 2026-12-11
tags: ["rust", "atomics-&-cache"]
category: "ARTICLES"
no: "33"
lang: "id"
draft: false
---

## TL;DR

_Cache-line_ harus sejalan dengan _independent atomic counter_ untuk menghindari _false sharing_. _Relaxed ordering_ tetap tepat selama tidak ada _thread_ yang mengamati _counter_ lain untuk keperluan _ordering_ maupun _publication_.

## Cara yang salah

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

static HITS: AtomicUsize = AtomicUsize::new(0);
static MISSES: AtomicUsize = AtomicUsize::new(0);

fn bump(counter: &AtomicUsize) {
    for _ in 0..1_000_000 {
        counter.fetch_add(1, Ordering::Relaxed);
    }
}

fn main() {
    std::thread::scope(|scope| {
        scope.spawn(|| bump(&HITS));
        scope.spawn(|| bump(&MISSES));
    });
}
```

Di sini, _counter_-nya _independent_, tetapi compiler bebas menempatkannya berdekatan. Pada mesin _multicore_ dengan _cache line_ `64 byte`, penulisan satu _counter_ dapat membatalkan validitas _cache line_ yang juga memuat _counter_ lainnya. Akibatnya, kedua _thread_ terus menerus memindahkan _ownership cache line_ yang sama antar-core, meskipun keduanya memperbarui nilai yang berbeda. Inilah yang disebut _false sharing_. Kondisi ini tidak merusak _atomicity_ atau menyebabkan _data race_, tetapi membuat pekerjaan yang tidak saling berkaitan sulit meningkat seiring bertambahnya jumlah core.

Operasi dengan _relaxed ordering_ bukanlah masalah dalam contoh ini. _Ordering_ tersebut sudah memadai untuk _independent counter_ karena tidak ada _thread_ yang menggunakan suatu penghitung untuk mempublikasikan atau membaca state bersama lainnya.

## Cara yang benar

Pindahkan setiap _counter_ yang mengalami kontensi secara _independent_ ke dalam _wrapper_ tersendiri dengan penyelarasan memori khusus:

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

#[repr(align(64))]
struct Counter(AtomicUsize);

static HITS: Counter = Counter(AtomicUsize::new(0));
static MISSES: Counter = Counter(AtomicUsize::new(0));

fn bump(counter: &AtomicUsize) {
    for _ in 0..1_000_000 {
        counter.fetch_add(1, Ordering::Relaxed);
    }
}

fn main() {
    std::thread::scope(|scope| {
        scope.spawn(|| bump(&HITS.0));
        scope.spawn(|| bump(&MISSES.0));
    });
}
```

Bagian pentingnya adalah atribut `repr(align(64))`: atribut ini menetapkan penyelarasan sebesar `64 byte` dan membulatkan ukuran wrapper ke kelipatan `64 byte`, sehingga kedua _static variable_ berada di wilayah memori `64 byte` yang terpisah.

Kode untuk memberbarui _counter_ tetap dapat menggunakan _relaxed ordering_. Penyelarasan hanya mengubah tata letak memori, bukan semantik memori. _Counter_ tetap bersifat atomik, tetapi penulisan ke `HITS` tidak lagi membatalkan _cache line_ yang memuat `MISSES` dengan asumsi ukuran _cache line_ yang digunakan adalah `64 byte`.

Tata letak ini didasarkan pada asumsi performa, bukan jaminan. Sesuaikan penyelarasan dengan ukuran _cache line_ pada platform target. _Cache line_ yang lebih besar mungkin memerlukan penyelarasan yang lebih besar. Jika beberapa _counter_ berada dalam satu objek, tambahkan _padding_ pada setiap _slot_ yang diperbarui secara _independent_. _Padding_ tidak menghilangkan kontensi ketika beberapa _thread_ memperbarui _counter_ yang sama. Selain itu, _padding_ tidak perlu ditambahkan pada _field_ yang jarang diperbarui tanpa alasan yang jelas.

## Tanya & Jawab

### Apakah `Relaxed` membuat counter menjadi tidak akurat?

Tidak. `Relaxed` tetap menjamin atomisitas dan mencegah _data race_. _Ordering_ ini hanya tidak memberikan jaminan _ordering_ pada memori. Oleh karena itu, gunakan `Acquire`, `Release`, atau `SeqCst` ketika _counter_ juga digunakan untuk mempublikasikan atau membaca _state_ bersama lainnya.

### Apakah padding cukup untuk semua beban kerja atomik?

Tidak. _Padding_ mengatasi _false sharing_ antara _counter_ yang diperbarui secara _independent_, bukan kontensi yang terjadi pada satu _counter_. _Padding_ juga tidak menentukan _ordering_ memori yang tepat. Ukur beban kerja terlebih dahulu, dan hindari _padding_ jika _counter_ jarang diperbarui atau sudah terisolasi.

### Apakah `repr(align(64))` berfungsi pada semua prosesor?

Tergantung. Penyelarasan merupakan sasaran optimasi, bukan jaminan pada tingkat bahasa yang berlaku untuk semua prosesor. Gunakan ukuran _cache line_ sesuai platform target, lalu lakukan _benchmark_ pada jalur yang mengalami kontensi sebelum menambahkan _padding_ lebih lanjut.
