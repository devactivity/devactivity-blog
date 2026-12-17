---
title: "Rust string slicing: respect UTF-8 character boundaries"
description: "Rust strings are UTF-8, so slice only at character boundaries. Use chars() for character positions and char_indices() when byte-aligned ranges are required."
pubDate: 2026-12-17
tags: ["rust", "strings-&-chars"]
category: "SNIPPET"
no: "37"
lang: "en"
draft: false
---
## TL;DR

Rust strings are UTF-8, so slice only at character boundaries. Use `chars()` for character positions and `char_indices()` when byte-aligned ranges matter.

## The wrong way

Rust string ranges use byte offsets, not character positions. That distinction is easy to miss because the compiler accepts the range and only discovers the problem while running. ASCII characters occupy one byte, while many Unicode characters occupy several, so a numeric index can point into the middle of a character.

```rust
let text = "Rust🦀";
let prefix = &text[..5];
```

Here, `5` looks like "five characters." In UTF-8, `🦀` occupies multiple bytes, so index `5` points inside that character. The slice therefore panics with a "not a char boundary" error. A similar mistake can also return the wrong visible text without panicking when the chosen offset happens to be valid.

Rust checks this boundary before producing the slice, protecting the program from interpreting a partial UTF-8 encoding as text.

Likewise, `&text[0..text.len() - 1]` is not a safe way to drop the final character. Subtracting one removes a byte, and that byte may be part of a multi-byte character.

## The right way

When the position is expressed in characters, iterate with `chars()` and collect only the prefix you need:

```rust
let text = "Rust🦀";
let prefix: String = text.chars().take(5).collect();

assert_eq!(prefix, "Rust🦀");
```

`chars()` yields Unicode scalar values in order, so the five selected values are exactly `R`, `u`, `s`, `t`, and `🦀`. Collecting into `String` creates an owned result and avoids constructing an invalid byte range. The key is that the range is expressed in characters, not bytes.

If the result must remain a borrowed `&str`, use `char_indices()` to discover the byte offset where the desired character begins. That offset is guaranteed to be a valid UTF-8 boundary, so it can safely be used with the range syntax.

Neither approach changes the underlying encoding, it only makes the boundary or position explicit.

## Q&A

### Does `String::len()` count characters?

No. It returns the number of UTF-8 bytes in the string. Use `chars().count()` when you need the number of Unicode scalar values.

### Are Rust characters always what a person sees?

Not always. A Rust `char` is a Unicode scalar value, so a letter plus a combining accent can be two `char` values even when readers perceive one grapheme.

### When should I use `char_indices()`?

Use it when you need both character positions and byte offsets, for example to build a valid borrowed slice or map characters to their byte locations.
