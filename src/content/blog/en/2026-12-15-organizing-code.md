---
title: "Rust Modules: Organize Code with a Focused API"
description: "Rust modules organize related code while a curated re-export keeps the public API small, stable, and easy to navigate without leaking internal helpers."
pubDate: 2026-12-15
tags: ["rust", "organizing-code"]
category: "SNIPPET"
no: "35"
lang: "en"
draft: false
---
## TL;DR
Use private Rust modules to group related implementation details, then re-export a small set of types. Callers get one stable import path, while internal files can change without breaking the public API.

## The wrong way
Putting implementation details directly in the crate root makes every helper part of the contract. In this example, the public module exposes a low-level operation without expressing the domain rule it represents.

```rust
pub mod discounts {
    pub fn discounted(total: u64) -> u64 {
        total / 2
    }
}
```

Once published, the `discounts::discounted` path is awkward to change. Consumers must know where the helper lives and how to combine it with raw amounts. "Make it public so everyone can use it" can accidentally turn an implementation choice into a permanent compatibility commitment.

The issue is not that a public function is inherently wrong. It is that module structure and the supported API have become identical, leaving no deliberate boundary between public contract and implementation.

## The right way
Start with ownership: put code that changes for the same reason in one module. Put the implementation in `pricing.rs`, then expose only the vocabulary the rest of the crate should consume.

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

`mod pricing` keeps the module private. `pub use pricing::Price` creates a supported path to the same type without publishing the entire module. A caller can write `use crate::Price;`, regardless of which file contains the implementation.

The API now says what users can do: create a `Price` and request a discounted one. It does not advertise helpers or modules that may need replacement. The implementation can move files, gain private helpers, or split into submodules while the caller’s import stays stable.

This is the organizing principle: modules control ownership and privacy, re-exports shape the public surface. A private module alone gives internal structure but leaves the API awkward. Public re-exports alone can scatter related functionality across many names.

Do not make every module public automatically. Boundaries should follow responsibilities, vocabulary, or reasons to change not arbitrary file boundaries.

## Q&A
### Does `pub use` create another type?
No. It exposes the same `Price` type under another public path. Existing types, methods, and trait implementations remain identical, only the supported import surface changes.

### Is a module always a separate file?
No. Rust modules can be inline or declared in separate files. Use separate files when they clarify ownership, privacy, or navigation, use inline modules when keeping a small, tightly related group together is clearer.

### How should the public API evolve?
Treat published public items and re-export paths as compatibility commitments. Keep old aliases during a deprecation window, or make the change in a clearly versioned release with migration notes.
