---
title: "Deteksi bot Rust: typed errors dengan konversi From"
description: "Satu enum error dengan konversi From untuk menangani error dari io, serde_json, dan Pcre2 memungkinkan kode deteksi bot menggunakan operator ? serta memformat pesan error secara terpusat."
pubDate: 2026-12-01
tags: ["rust", "my-bot-checker"]
category: "SNIPPET"
no: "26"
lang: "id"
draft: false
---

## TL;DR
Modelkan deteksi bot utk proses _failure_ menggunakan satu _enum_ dengan konversi `From` untuk `io::Error`, `serde_json::Error`, dan `Pcre2Error`. Selanjutnya, format setiap pesan satu kali di dalam implementasi `Display` dan sediakan akses ke pesan tersebut melalui `error_message()`.

## Cara yang salah
Error yang hanya direpresentasikan sebagai _string_ menyebar ke setiap lapisan, sehingga pemanggil hanya bisa mencetaknya.

```rust
fn detect(path: &Path) -> Result<BotInfo, String> {
    let raw = std::fs::read_to_string(path).map_err(|e| e.to_string())?;
    let value: Value = serde_json::from_str(&raw).map_err(|e| e.to_string())?;
    Ok(BotInfo::from(value))
}
```

Kenapa pendekatan ini gagal: `map_err(|e| e.to_string())` membuang jenis error aslinya, sehingga pemanggil tidak dapat membedakan berkas yang tidak ditemukan, JSON yang formatnya tidak valid, atau pola yang tidak valid. Setiap titik pemanggilan harus mengulangi proses _wrapping_ yang sama. Awalan pesan error pun menjadi tidak konsisten antar modul, sementara pengujian akhirnya memeriksa _string_ teks biasa daripada variant _enum_. Menambahkan satu jenis _failure_ baru berarti mengubah setiap `map_err` di dalam crate.

## Cara yang benar
Di my-bot-checker, `src/errors.rs` (baris 23-64) memuat sebagian kecil dari desain ini: satu enum error, tiga implementasi `From`, satu implementasi `Display`, dan pembantu tipis `error_message()`.

```rust
#[derive(Debug)]
pub enum BotDetectorError {
    Io(io::Error),
    JsonParse(serde_json::Error),
    RegexCompile(Pcre2Error),
}

impl From<io::Error> for BotDetectorError {
    fn from(value: io::Error) -> Self { BotDetectorError::Io(value) }
}
impl From<serde_json::Error> for BotDetectorError {
    fn from(value: serde_json::Error) -> Self { BotDetectorError::JsonParse(value) }
}
impl From<Pcre2Error> for BotDetectorError {
    fn from(value: Pcre2Error) -> Self { BotDetectorError::RegexCompile(value) }
}

impl fmt::Display for BotDetectorError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            BotDetectorError::Io(e) => write!(f, "IO error: {e}"),
            BotDetectorError::JsonParse(e) => write!(f, "JSON Parse error: {e}"),
            BotDetectorError::RegexCompile(e) => write!(f, "Regex compilation error: {e}"),
        }
    }
}

impl BotDetectorError {
    #[must_use]
    pub fn error_message(&self) -> String { format!("{self}") }
}
```

Kenapa pendekatan ini berhasil: `From` memungkinkan operator`?` mengonversi `io::Error`, `serde_json::Error`, dan `Pcre2Error` secara otomatis. Dengan demikian, kode pemanggil tidak perlu dipenuhi pemanggilan dari `map_err` yang berulang, dan penambahan jenis _failure_ baru cukup dilakukan pada _enum_. `Display` menjadi satu-satunya sumber _source of truth_ untuk menentukan pesan, seperti `IO error: ...` dan `Regex compilation error: ...`, sementara itu, `error_message()` merupakan _wrapper_ dengan atribut `#[must_use]` yang menggunakan `format!("{self}")` untuk menghasilkan _owned_ `String`. Setiap variant tetap menyimpan error aslinya, sehingga  _pattern matching_ dan proses _downcasting_ tetap dapat dilakukan.

## Q&A
### Mengapa tidak menggunakan `Box<dyn Error>` saja?
Objek trait yang dibungkus dengan `Box` menyembunyikan _failure_ yang terjadi dan menghilangkan kemampuan untuk _matching_ setiap variant secara langsung. _Enum_ mempertahankan setiap variant agar tetap dapat diperiksa, sekaligus memungkinkan integrasi dengan mekanisme penanganan error standard dari Rust.

### Apakah `error_message()` redundan dengan `to_string()`?
FUngsinya lebih kepada kemudahan penggunaan: metode ini langsung mengembalikan `String` dan diberi atribut `#[must_use]`, sehingga pemanggil tidak dapat secara tidak sengaja mengabaikan pesan yang sudah diformat.

### Mengapa regex failure memerlukan variant tersendiri?
Pola yang tidak buruk bukan masalah `IO` maupun `JSON`. `RegexCompile(Pcre2Error)` mempertahankan jenis _failure_ ini agar tetap terpisah, sehingga daftar _user agent_ dengan pola yang tidak valid dilaporkan sebagai _compile failure_, bukan keliru dianggap sebagai error umum.
