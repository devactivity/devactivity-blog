---
title: "Rust Type Aliases and Casts: Why Aliases Aren't Types"
description: "A type alias in Rust is only another name for the same type, so `as` casts between aliased floats compile but silently lose their meaning. Use newtypes instead."
pubDate: 2026-12-09
tags: ["rust", "type-aliases-and-casts"]
category: "SNIPPET"
no: "31"
lang: "en"
draft: false
---
## TL;DR

Type aliases in Rust are pure synonyms: `type Feet = f64` and `type Meters = f64` are the same type, so casting between them compiles and silently means nothing. Wrap units in newtype structs instead.

## The wrong way

Here's the tempting shortcut. Define one alias per unit and rely on the name to carry the meaning:

```rust
type Meters = f64;
type Feet = f64;

fn feet_from_meters(m: Meters) -> Feet {
    m * 3.28084 // "Feet" is just a name; no conversion happened
}
```

Why it fails: `type` doesn't create a new type, it only binds another name to an existing one. The compiler resolves both aliases to `f64`, so `let f: Feet = 100.0;` and `let m: Meters = f;` are both perfectly legal. The names look like the type system is checking your units, but it isn't, you get a program that compiles cleanly and multiplies feet by feet.

The companion trick is `as`:

```rust
let x: u8 = 300 as u8;    // 44, silently
let n: i32 = -1.0 as i32;  // -1
```

`as` is a bit-level reinterpretation for primitives, not a checked conversion. It wraps, truncates toward zero, and an out-of-range float-to-integer cast is undefined behavior. Neither cast can report failure.

## The right way

Make the unit a genuinely distinct type so the compiler does the checking:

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

Now `let f: Feet = 100.0;` is a type error, `m as Feet` doesn't compile, and the only way to produce a `Feet` value is to say how. Why it works: a newtype struct is a real new type, so the compiler rejects mixed units and the conversion lives in one reviewable place.

Two follow-ups. Use `TryFrom`/`TryInto` when conversion can fail, parsing `"12m"` into `Meters` should return a `Result`. Reach for `std::mem::transmute` only when you're deliberately moving bits between same-sized types and can justify the `unsafe`.

## Q&A

### Does a type alias create a new type?

No. An alias is resolved at compile time to the type it names, so `Meters` and `Feet` above are the same type as far as the compiler is concerned. Only `struct Meters(f64)` creates a distinct one.

### So when is a type alias still useful?

For shortening verbose generic types you write often, such as `type Result<T> = std::result::Result<T, MyError>;`. Aliases improve readability, newtypes improve safety, they solve different problems.

### When is `as` the right tool?

When you deliberately want truncation or wrapping between primitives, like `f64 as u8` for a pixel value. Use `From`/`TryFrom` whenever the conversion has a meaningful result or can fail.
