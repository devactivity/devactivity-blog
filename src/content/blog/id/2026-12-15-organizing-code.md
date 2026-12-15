---
title: "Modul Rust: Mengorganisasi Kode dengan API yang Terfokus"
description: "Modul Rust mengorganisasi kode yang saling berkaitan, sementara re-export yang terkurasi menjaga API publik tetap ringkas, stabil, dan mudah dijelajahi tanpa mengekspos fungsi helper internal."
pubDate: 2026-12-15
tags: ["rust", "organizing-code"]
category: "SNIPPET"
no: "35"
lang: "id"
draft: false
---

## TL;DR
Gunakan _private_ modul untuk mengelompokkan detail implementasi yang saling berkaitan, lalu re-export sejumlah kecil tipe yang ada. Dengan begitu, kode pemanggil cukup menggunakan satu jalur impor yang stabil, sementara file internal dapat diubah tanpa merusak _public_ API.

## Cara yang salah
Menempatkan detail implementasi langsung di _root crate_ membuat setiap fungsi pembantu menjadi bagian dari kontrak _public_. Pada contoh beriku, _public_ modul mengekspos operasi tingkat rendah tanpa menjelaskan aturan domain yang direpresentasikannya.

```rust
pub mod discounts {
    pub fn discounted(total: u64) -> u64 {
        total / 2
    }
}
```

Setelah dipublikasikan, jalur `discounts::discounted` menjadi sulit diubah. Konsumen harus mengetahui letak fungsi pembantu dan cara menggabungkannya dengan nilai yang masih mentah. Pernyataan "Jadikan _public_ agar semua orang dapat menggunakannya" dapat secara tidak sengaja mengubah keputusan implementasi menjadi komitmen kompatibilitas yang bersifat permanen.

Masalahnya bukan pada _public_ fungsi yang pada dasarnya salah. Masalah sebenarnya adalah struktur modul dan API yang didukung menjadi satu hal yang sama, sehingga tidak ada batas yang dirancang secara jelas antara kontrak publik dan implementasi internal.

## Cara yang benar
Dengan prinsip _ownership_: tempatkan kode yang berubah karena alasan yang sama dalam satu modul. Tempatkan implementasinya di `pricing.rs`, lalu ekspos hanya istilah yang perlu digunakan oleh bagian lain dalam _crate_.

```rust
mod pricing;

pub use pricing::Price;
```

```rust
pub struct Price(u64);

impl Price {
    pub fn discounted(self) -> Self {
        Self(self.0 / 2)
    }
}
```

`mod pricing` menjaga modul tetap _private_. Sementara itu, `pub use pricing::Price` menyediakan jalur akses _public_ ke tipe yang sama tanpa mengekspos seluruh modul. Dengan begitu, kode pemanggil dapat menulis `use crate::Price;`, terlepas dari file mana yang berisi implementasinya.

Sekarang, API menjelaskan apa yang dapat dilakukan pengguna: membuat `Price` dan meminta versi yang telah didiskon. API tidak mengekspos fungsi pembantu atau modul yang mungkin perlu diganti dikemudian hari. Implementasi dapat dipindahkan ke file lain, dilengkapi dengan fungsi pembantu _private_, atau dipecah menjadi beberapa submodul, sementara jalur impor yang digunakan kode pemanggil tetap stabil.

Inilah prinsip pengorganisasiannya: modul mengatur _ownership_ dan privasi, sedangkan re-export membentuk _public interface_. Modul _private_ saja memberikan struktur internal, tetapi belum menghasilkan API yang nyaman digunakan. Sebaliknya, _public re-export_ saja dapat menyebarkan fungsionalitas yang saling berkaitan ke berbagai nama.

Jangan otomatis menjadikan setiap modul publik. Batas module seharusnya mengikuti tanggung jawab, istilah dalam domain, atau alasan untuk perubahan kode, bukan sekdar mengikuti batas antar file.

## Tanya Jawab
### Apakah `pub use` membuat tipe baru?
Tidak. `pub use` mengekspos tipe `Price` yang sama melalui jalur publik lain. Tipe, metode, dan implementasi trait yang sudah ada tetap sama, hanya jalur yang didukung yang berubah.

### Apakah modul selalu berupa file terpisah?
Tidak. Modul Rust dapat didefinisikan secara _inline_ atau dideklarasikan terpisah. Gunakan file terpisah jika hal tersebut memperjelas struktur _ownership_, privasi, atau navigasi kode. Gunakan modul _inline_ jika menyatukan kelompok kecil kode yang saling berkaitan membuat struktur lebih mudah dipahami.

### Bagaimana seharusnya API publik dikembangkan?
Perlakukan item publik yang telah dipublikasikan dan jalur re-export sebagai komitmen kompatibilitas. Pertahankan alias lama selama masa _deprecation_, atau lakukan perubahan tersebut dalam rilis dengan versi yang jelas, disertai catatan migrasi.
