---
title: "Pattern Matching with Option in Rust"
description: "Match on Option and Result efficiently that split success from failure paths."
pubDate: 2026-12-20
tags: ["rust", "pattern-matching"]
category: "SNIPPET"
no: "39"
lang: "en"
draft: false
---

## TL;DR

Use match for Option and Result. The pattern cleanly handles Some/Ok and None/Err without unwrap.

## The wrong way

```rust
let val = Some(42);
if val.is_some() {
    let v = val.unwrap();
}
```

Checking is_some() and unwrapping creates boilerplate. unwrap() on None panics.

## The right way

```rust
let val = Some(42);
match val {
    Some(v) => println!("{}", v),
    None => println!("not found"),
}
```

match exhaustively splits Option. No unwrap, no panics, handles both paths.

## Q&A

### Why unwrap() on None?
It panics. match allows processing None explicitly.

### Can match to Result?
Yes, pattern match Ok(v) and Err(e) separately.

### What's const match?
Works in compile-time macros. Handles Option at compile time.

