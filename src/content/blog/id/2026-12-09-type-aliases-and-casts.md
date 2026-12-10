---
title: "Type Alias dan Cast di Rust: Mengapa Alias Bukan Tipe"
description: "Type alias di Rust hanyalah nama lain untuk tipe yang sama. Karena itu, penggunaan cast `as` antara float yang menggunakan alias tetap bisa di compile, namun hal ini menghilangkan makna semantiknya. Gunakan newtype sebagai gantinya."
pubDate: 2026-12-09
tags: ["rust", "type-aliases-and-casts"]
category: "SNIPPET"
no: "31"
lang: "id"
draft: false
---

## TL;DR

Type alias di Rust hanyalah sinonim: `type Feet = f64` dan `type Meters = f64` merupakan tipe yang sama. Karena itu, _cast_ di antara keduanya tetap bisa di compile, meskipun sebenarnya tidak memberikan perubahan makna apapun. Sebagai gantinya, bungkus setiap unit dalam struct newtype.

## Cara yang salah

Berikut cara yang terlihat mudah dipahami. Definisikan satu alias untuk setiap unit dan gunakan untuk merepresentasikan tipe itu sendiri:

```rust
type Meters = f64;
type Feet = f64;

fn feet_from_meters(m: Meters) -> Feet {
    m * 3.28084 // "Feet" is just a name, no conversion happened
}
```

Mengapa ini gagal: `type` tidak membuat tipe baru, melainkan hanya memberikan nama lain untuk tipe yang sudah ada. Compiler menyelesaikan kedua alias ini menjadi `f64`, sehingga `let f: Feet = 100.0;` dan `let m: Meters = f;` sama-sama valid tanpa masalah. Nama-nama ini terlihat seperti _type system_ sedang memeriksa unit yang digunakan, padahal sebenarnya tidak, cara lain bisa saja digunakan untuk mengalikan nilai dalam tipe `Feet` dengan nilai dalam tipe `Feet` itu sendiri tanpa disadari.

Trik serupa juga berlaku pada `as`:

```rust
let x: u8 = 300 as u8;    // 44, silently
let n: i32 = -1.0 as i32;  // -1
```

`as` melakukan konversi nilai primitif dengan aturan tertentu, bukan konversi yang memeriksa validitas nilai. Konversi ini dapat menghasilkan nilai _wrap_, potong bagian desimal nol (_truncation toward zero_), atau menghasilkan nilai _cast_ ketika _float_ berada diluar batas tipe _integer_ yang diinginkan. _Cast_ semacam ini tidak menyediakan mekanisme untuk menghasilkan error.

## Cara yang benar

Jadikan unit sebagai tipe yang benar-benar berbeda agar compiler dapat melakukan pemeriksaan tipe:

```rust
#[derive(Clone, Copy)]
struct Meters(f64);
#[derive(Clone, Copy)]
struct Feet(f64);

impl From<Meters> for Feet {
    fn from(m: Meters) -> Self {
        Feet(m.0 * 3.28084)
    }
}
```

Sekarang `let f: Feet = 100.0;` adalah _type erro_, `m as Feet` tidak bisa di compile, dan satu-satunya cara untuk menghasilkan nilai bertipe `Feet` adalah dengan mendefinisikan secara eksplisit bagaimana nilai tersebut diperoleh. Mengapa ini berhasil: _struct newtype_ merupakan tipe baru yang sesungguhnya. Dengan demikian, compiler dapat menolak penggunaan unit yang tercampur, sementara logika konversinya berada di satu tempat yang bisa ditinjau.

Ada dua hal tambahan yang perlu diperhatikan. Gunakan `TryFrom`/`TryInto` ketika konversi berpotensi gagal. Misalnya, parsing _string_ `\"12m\"` menjadi `Meters` seharusnya mengembalikan `Result`. Gunakan `std::mem::transmute` hanya jika memang sengaja memindahkan representasi _bit_ antara tipe-tipe yang berukuran sama dan dapat memberikan alasan yang kuat untuk `unsafe`.

## Q&A

### Apakah type alias membuat tipe baru?

Tidak. Alias diselesaikan pada waktu compile menjadi tipe yang dirujuknya. Dengan demikian, `Meters` dan `Feet` pada contoh di atas dianggap sebagai tipe yang sama oleh compiler. Hanya `struct Meters(f64)` yang benar-benar menghasilkan tipe baru.

### Kapan type alias masih berguna?

Type alias berguna Untuk memperpendek tipe penulisan tipe generik yang panjang (_verbose_) dan sering digunakan dalam program, seperti `type Result<T> = std::result::Result<T, MyError>;`. Alias memudahkan kode yang dibuat untuk dibaca, sedangkan _newtype_ meningkatkan keamanan tipe. Keduanya memiliki tujuan yang berbeda.

### Kapan `as` cocok digunakan?

Ketika memang menginginkan _truncation_ ataupun _wrapping_ sebuah _value_ saat mengonversi antar tipe primitif, seperti `f64 as u8`. Gunakan `From`/`TryFrom` setiap kali konversi memiliki potensi gagal.
