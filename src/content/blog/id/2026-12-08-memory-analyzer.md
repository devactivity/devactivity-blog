---
title: "Rust cfg feature flags untuk Mode Penganalisis Memori"
description: "Gunakan fitur flags Cargo untuk mengaktifkan analyzer memori dan path game-engine nya yang bersifat opsional. Dengan begitu, compiler dapat menghapus kode yang tidak diperlukan, sehingga setiap build tetap berukuran kecil."
pubDate: 2026-12-08
tags: ["rust", "memory-analyzer"]
category: "SNIPPET"
no: "30"
lang: "id"
draft: false
---

## TL;DR
Gunakan fitur Cargo bersamaan dengan `#[cfg]` untuk menentukan, pada tahap compile, _path_ analisis memori mana yang akan disertakan dalam program. Kode dari Fitur yang diaktifkan akan disertakan, sedangkan kode dari fitur yang dinonaktifkan tidak akan di compile. Dengan demikian, dapat menghasilkan _binary_ yang lebih kecil dan build yang dapat direproduksi.

## Cara yang salah
Memanggil setiap _path_ tanpa _rule_ memang terlihat sederhana, tetapi hal ini justru mengubah tujuan penggunaannya:

```rust
fn main() {
    analyzer::main();
    game_engine::main();
}
```

Kedua modul akan di compile dan ditautkan ke dalam satu _binary_. Akibatnya, instrumentasi memori yang hanya diperlukan untuk keperluan eksperimen ikut disertakan dalam hasil build. Dan hal ini juga menghilangkan manfaat untuk menghasilkan build tanpa instrumentasi sama sekali. Menonaktifkan suatu _path_ berarti harus mengubah _source code_. Jika kondisi tersebut terlupakan, masalahnya baru akan muncul di _runtime_.

_Dispatch runtime_ memiliki kelemahan yang sama:

```rust
if std::env::var("MODE").unwrap_or_default() == "analyzer" {
    analyzer::main();
}
```

Kedua _path_ tetap di compile ke dalam _binary_, pemilihan _branch_ dilakukan saat _runtime_, dan kesalahan penulisan pada `MODE` tidak menghasilkan pesan error apa pun, melainkan hanya membuat kondisi tersebut tidak terpenuhi.

## Cara yang benar
Tentukan untuk memindahkannya ke fitur Cargo dan biarkan compiler menghapus kode yang tidak diperlukan:

```rust
fn main() {
    #[cfg(feature = "analyzer")]
    run_memory_analyzer();

    #[cfg(feature = "game_engine")]
    run_game_engine();
}
```

```toml
[features]
analyzer = []
game_engine = []
```

`#[cfg]` dievaluasi selama proses compile, bukan saat program dijalankan. Dengan demikian, fitur yang dinonaktifkan akan menyebabkan pemanggilan fungsi beserta modul terkait dihapus dari build. Dalam contoh kode ini, `run_game_engine` juga memiliki atribut `#[cfg(feature = "game_engine")]` miliknya sendiri. Artinya, _helper_ tersebut akan dihapus bersama fiturnya. Sementara itu, `run_memory_analyzer` didefinisikan tanpa kondisi apapun, sedangkan hanya pemanggilannya yang menggunakan kondisi. Memberikan kondisi yang sama pada kedua helper mencegah compiler mengeluarkan peringatan tentang helper yang tidak pernah dipanggil. Fitur juga dapat dikombinasikan. Mengaktifkan kedua fitur akan membuat kedua _path_ ikut di compile. Hal ini berguna ketika _analyzer_ perlu mengamati alokasi memori yang dilakukan oleh engine itu sendiri. Hasilnya, analisis memori menjadi mode build yang hanya diaktifkan jika diperlukan (opsional): `cargo run --features analyzer` dan `cargo run --features game_engine` menghasilkan _binary_ yang berbeda dari _source code_ yang sama.

## Tanya & Jawab
### Apakah definisi fungsi juga perlu diberi atribut `#[cfg]`?
Ya, ketika fitur dinonaktifkan, helper tersebut menjadi kode yang tidak digunakan (_dead code_), sehingga compiler akan memberikan peringatan. Misalkan dari contoh kode tersebut, definisi `run_game_engine` diberi atribut `#[cfg]`, dan `run_memory_analyzer` tidak.

### Apakah fitur yang dinonaktifkan masih memerlukan waktu compile?
Tidak. Modul yang berada di balik fitur yang dinonaktifkan tidak akan di compile. Dengan demikian, menonaktifkan suatu fitur hampir tidak menimbulkan _cost_ saat compile, melainkan hanya untuk fitur yang diaktifkan saja.

### Di mana sebaiknya daftar fitur default didefinisikan?
Di dalam daftar fitur `default` milik Cargo, sehingga `cargo build` biasa menghasilkan konfigurasi yang diinginkan, sementara eksperimen dapat mengaktifkan fitur tambahan secara eksplisit. Buat daftar teresbtu tetap ringkas dan biarkan setiap _workflow_-nya  hanya menambahkan fitur yang benar-benar dibutuhkan.
