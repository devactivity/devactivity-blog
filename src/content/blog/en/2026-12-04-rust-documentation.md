---
title: "Rust doc comments: use `///` and `//!`, skip `/** */`"
description: "Rust doc comments: use /// for items, //! for the file top, and // for internals. Block doc comments work but read poorly, so line comments win in practice."
pubDate: 2026-12-04
tags: ["rust", "documentation"]
category: "SNIPPET"
no: "27"
lang: "en"
draft: false
---

## TL;DR

Rust gives you two doc comment flavors: `///` documents the item below it, `//!` documents the whole file. Use `//` for internals, and skip block-style doc comments.

## The wrong way

```rust
/** Parse a `key: value` header line. */
pub fn parse_header(line: &str) -> Option<(String, String)> {
    let (key, value) = line.split_once(':')?;
    Some((key.trim().into(), value.trim().into()))
}
```

It compiles, and rustdoc even publishes that one sentence, so the failure is invisible. What you lose is everything around it: the cheats.rs Documentation section flags block doc comments as discouraged, because editors treat `/** ... */` as an ordinary comment. Hover text stays empty, "jump to documentation" has nothing to show, and the asterisk soup is pure noise.

## The right way

```rust
//! Header parsing helpers for this crate.

/// Splits a `key: value` line into trimmed key and value.
///
/// Returns `None` when the line has no `:` separator.
///
/// # Examples
///
/// ```
/// use headers::parse_header;
/// assert_eq!(parse_header(" content-type: text/html ").unwrap().0, "content-type");
/// ```
pub fn parse_header(line: &str) -> Option<(String, String)> {
    let (key, value) = line.split_once(':')?;
    Some((key.trim().into(), value.trim().into()))
}
```

`//!` sits at the very top of the file and becomes the crate's documentation, `///` attaches to the function right below it. Both are line comments, so your editor shows the text on hover and can link straight to the generated docs page. The fenced block is a doctest: `cargo test` compiles and runs it (the `use` line assumes a library crate named `headers`), so the example breaks loudly when the function changes.

## Q&A

### `//!` or `///`?

`//!` is an *inner* doc comment and may only appear at the start of a module, where it documents that module or crate. `///` is an *outer* doc comment and documents the item immediately beneath it.

### Is a block doc comment broken?

No, `/** ... */` still reaches rustdoc. It is the editor experience that suffers, so prefer the line-comment form whenever you can.

### Do doc examples run?

Yes, a fenced Rust block in a doc comment is compiled and executed as a doctest by `cargo test`. Give illustrative snippets a non-Rust tag such as `text`, or mark them `ignore`, when they should not run.
