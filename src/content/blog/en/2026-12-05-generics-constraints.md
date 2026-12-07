---
title: "Rust Generics: Compound Trait Bounds vs Comma Bounds"
description: "A comma in a where clause is not a separator between traits: use `T: HasId + HasLabel` to require one generic type to implement both traits at compile time."
pubDate: 2026-12-05
tags: ["rust", "generics-&-constraints"]
category: "VIDEO"
no: "28"
lang: "en"
draft: false
youtubeId: "9kyDFw1YAzo"
---

## TL;DR

In a `where` clause, `T: A, B` is a syntax error, `T: A + B` is the compound bound that tells the compiler one type must implement both traits.

## The wrong way

Splitting the bounds with a comma looks like ordinary list syntax, so it feels harmless:

```rust
trait HasId { fn id(&self) -> u64; }
trait HasLabel { fn label(&self) -> &str; }

fn describe<T>(item: &T) -> String
where
    T: HasId,
    HasLabel,
{
    format!("{}#{}", item.label(), item.id())
}
```

It does not compile. Every entry in a `where` clause must be a complete predicate: a type first, its bounds after the colon. `HasLabel` is a bare trait name with no type attached, so the compiler stops there and asks which type it should constrain. The comma means "and here comes another predicate", not "and this trait too". The mistake is easy to make because bounds resemble attributes, and several other languages do separate requirements with commas.

## The right way

```rust
fn describe<T>(item: &T) -> String
where
    T: HasId + HasLabel,
{
    format!("{}#{}", item.label(), item.id())
}
```

Now every constraint names its subject. `T: HasId + HasLabel` is one predicate on `T` that expands to two: `T: HasId` and `T: HasLabel`. Read it as one requirement, "T implements both traits", rather than two requirements about unrelated types. The compiler checks both at the call site, where the concrete type is visible, so a type implementing only one trait is rejected while a type implementing both is accepted. The inline form `fn describe<T: HasId + HasLabel>(item: &T)` means exactly the same thing, `where` only becomes easier to read once the bounds grow. The cheats.rs "Generics & Constraints" section lists this pair precisely as `where T: R, S` (compile error) versus `where T: R + S` (compound bound).

## Q&A

### Is `where T: 'static` the same as "the value lives forever"?

No. It says the type parameter *could* be `'static`, it constrains the type, not the particular value handed in, so a short-lived borrow still compiles.

### When is `dyn Trait` a better fit than a generic parameter?

A generic parameter is monomorphized into one copy per concrete type (static dispatch), while `dyn Trait` dispatches through a vtable at runtime and keeps one copy of the code for every implementor.

### Do I need the `where` clause at all?

No, `fn describe<T: HasId + HasLabel>(item: &T)` is equivalent. `where` earns its keep when bounds get long or when you constrain associated types.
