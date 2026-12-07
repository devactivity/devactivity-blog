---
title: "Rust to_string() fails on PathBuf: Display vs Debug"
description: "Rust's to_string() only works for Display types, so PathBuf fails to compile. Use format!(\"{:?}\") or to_string_lossy() to turn a path into a String value."
pubDate: 2026-12-07
tags: ["rust", "string-output"]
category: "SNIPPET"
no: "29"
lang: "en"
draft: false
---

## TL;DR

`to_string()` exists for every `Display` type, `PathBuf` is `Debug`-only, so `format!("{:?}")`, or `to_string_lossy()` when you want plain text, is how you get a `String`.

## The wrong way

```rust
use std::path::PathBuf;

fn report(path: &PathBuf) -> String {
    path.to_string()
}
```

`ToString` is a blanket implementation for all `Display` types, and `PathBuf` implements only `Debug`. A path may hold bytes that are not valid UTF-8, so there is no single honest text rendering to promise. The compiler rejects the call with a `PathBuf: Display` trait-bound error, and `format!("{}", path)` fails the same way.

## The right way

```rust
use std::path::PathBuf;

fn report(path: &PathBuf) -> String {
    format!("{:?}", path)
}
```

`{:?}` picks the `Debug` implementation, which nearly every type has, and `format!` returns an owned `String` just like `to_string()` would have. The caveat is that `Debug` prints paths quoted (`"logs/app.log"`), which is handy in logs but noisy in a user-facing label. For raw text, borrow rather than format:

```rust
fn report(path: &PathBuf) -> String {
    path.to_string_lossy().into_owned()
}
```

`to_string_lossy` returns a `Cow<str>`: it borrows the original text when the path is valid UTF-8, and only allocates a replacement when it is not. If you already own a buffer, `write!(buf, "{:?}", path)` appends in place instead of allocating a second string.

## Q&A

### Why not implement `Display` for `PathBuf`?

Because a path has no single correct text form: distinct byte sequences can name the same file, and a lossy conversion would silently print replacement characters. `Debug` keeps the bytes visible and honest.

### Is `to_string()` just `format!("{}", x)` in disguise?

Almost, `ToString` is blanket-implemented over `Display`, and for a `Display` type both produce the same text. The difference shows on `Debug`-only types, where `to_string()` does not compile, `path.display().to_string()` works too, since `Path::display()` returns a `Display` wrapper that does the lossy conversion for you.

### When should I reach for `write!` instead of `format!`?

`format!` allocates a fresh `String` on every call, `write!` appends into a buffer you already own, which matters when output is assembled in pieces. `String` implements `std::fmt::Write`, while files and stdout need `std::io::Write`.
