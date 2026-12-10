---
title: "Rust References & Pointers: Reborrow Without Ownership"
description: "Learn how Rust references and pointers differ, how mutable borrows change access, and why reborrowing keeps ownership and memory safety intact in Rust code."
pubDate: 2026-12-10
tags: ["rust", "references-&-pointers"]
category: "SNIPPET"
no: "32"
lang: "en"
draft: false
---

## TL;DR

In Rust, `&mut T` gives exclusive access for its lifetime, but an implicit reborrow lets a function borrow from it temporarily without moving ownership or violating exclusivity.

## The wrong way

```rust
fn main() {
    let mut count = 0;

    let first = &mut count;
    let second = &mut count;

    *first += 1;
    *second += 1;
}
```

The code tries to keep two mutable references to `count` alive at once. Both `first` and `second` point at the same `i32`, and either could write to it. Rust rejects this with error E0499: cannot borrow `count` as mutable more than once at a time.

That restriction protects the value from aliased mutation. A `&mut T` is not merely an address copied into a variable, it is a checked permission to access and modify `T` until that permission is no longer used. Rust's borrow checker uses the last use of a reference to decide when the permission ends, rather than waiting for a scope to close.

Sharing is different: several `&T` references may coexist because readers do not change the value.

## The right way

```rust
fn increment(count: &mut i32) {
    *count += 1;
}

fn main() {
    let mut count = 0;
    let borrowed = &mut count;

    increment(borrowed);
    increment(borrowed);

    assert_eq!(count, 2);
}
```

Passing `borrowed` to `increment` does not move the reference out. Because the parameter type is known to be `&mut i32`, the compiler inserts an implicit reborrow, equivalent to `&mut *borrowed`. That creates a shorter-lived exclusive access to the same `i32`, and it ends when the call returns.

The original `count` still owns the value, and `borrowed` remains available for another call. The compiler checks each access window, so the program needs neither unsafe code nor a runtime lock. This keeps pointer-like access to one value while retaining Rust's ownership and aliasing rules.

The rule concerns overlapping access windows, not the number of places a reference appears. Once a reborrow is no longer used, its exclusive permission is finished and another can begin.

## Q&A

### How is `&mut T` different from `&T`?

`&T` allows multiple shared readers, while `&mut T` allows one exclusive writer. Neither transfers ownership away from the value's owner. Two `&T` references can coexist, but an `&mut T` cannot overlap them or another `&mut T`.

### Does passing `borrowed` move it?

No. At a `&mut T` parameter, Rust can implicitly reborrow `borrowed`, leaving the original reference usable after the call.

### Could the wrong-way code work with scopes?

Yes, if the first mutable borrow ends before the second begins. With non-lexical lifetimes, that often means ending the first borrow's last use, not necessarily closing a surrounding block.
