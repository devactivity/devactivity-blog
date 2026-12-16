---
title: "Rust Abstract Machine: Avoid Reference UB"
description: "Rust’s abstract machine lets the compiler assume invalid states cannot occur. Breaking that contract can cause miscompilation, use safe references instead."
pubDate: 2026-12-16
tags: ["rust", "the-abstract-machine"]
category: "SNIPPET"
no: "36"
lang: "en"
draft: false
---

## TL;DR

Rust’s abstract machine treats invalid references as impossible. Violating that contract causes undefined behavior, so represent "no value" explicitly with `Option` instead of manufacturing an invalid reference.

## The wrong way

A function can look plausible while breaking the language’s machine model:

```rust
fn first(items: &[u32]) -> &u32 {
    unsafe { &*std::ptr::null() }
}
```

The `unsafe` block is not merely permission to ignore a safety check. It creates a reference from a null pointer, but Rust references are assumed to point to valid, aligned values. That null reference violates the abstract machine’s rules, so the program has undefined behavior even if the returned reference is never read.

This matters because the abstract machine is a contract between source code and the compiler. The compiler may optimize based on its invariants: a `&u32` is non-null, aligned, and valid for its lifetime. It may therefore remove checks or transform control flow that the source appeared to require. The result is not reliably "return zero", once the contract is broken, there is no meaningful Rust execution to rely on.

`items` also makes the example misleading: it suggests an element can be selected, but the body ignores it entirely. The bug is not a missing bounds check. It is the creation of a value the machine says cannot exist.

## The right way

Model absence in the type and let safe standard-library operations produce the value:

```rust
fn first(items: &[u32]) -> Option<&u32> {
    items.first()
}
```

`Option<&u32>` has two valid machine states: `Some` contains a valid borrowed element, while `None` contains no reference. The borrow checker ties that element to `items`, preventing use after the input has ended. No unsafe code is needed, and every possible result obeys the abstract machine’s invariants.

Callers can handle both states directly:

```rust
match first(&[1, 2, 3]) {
    Some(value) => println!("{value}"),
    None => println!("empty"),
}
```

The key is not to replace one clever pointer trick with another. It is to make the impossible state unrepresentable in the API.

## Q&A

### Does the abstract machine add runtime overhead?

No. It is a conceptual model used to reason about programs and define compiler assumptions, not a separate interpreter or runtime layer. Its value appears in enabling optimizations while preserving observable behavior for valid Rust.

### Is every invalid pointer an immediate panic?

No. Invalid operations may cause undefined behavior rather than a deterministic panic. Depending on the program and compiler, symptoms can range from a crash to silently different behavior.

### Why not use `Option` everywhere?

You do not need to wrap every reference mechanically. Use it where absence is possible or part of the API, such as looking up an element in a collection. Other designs may use a result type, a default value, or a different ownership model.
