---
title: "Rust closure APIs: Fn, FnMut, and FnOnce"
description: "Rust closure API bounds should match actual use: use FnOnce for one call, FnMut for repeated calls with mutation, and Fn for repeated non-mutating calls."
pubDate: 2026-12-14
tags: ["rust", "closures-in-apis"]
category: "SNIPPET"
no: "34"
lang: "en"
draft: false
---

## TL;DR

Choose the closure bound that matches how the API calls it: `FnOnce` for one call, `FnMut` for repeated calls that may mutate captured state, and `Fn` for repeated calls that only read it. A narrower caller-side bound rejects valid closures.

## The wrong way

An API that calls a closure twice but declares `Fn` asks for more than it needs. A closure that updates captured state implements `FnMut`, not `Fn`, so the call fails:

```rust
fn run_twice(task: impl Fn() -> i32) -> i32 {
    task() + task()
}

fn main() {
    let mut count = 0;
    run_twice(|| {
        count += 1;
        count
    });
}
```

The closure mutably borrows `count`, while `Fn` permits only shared, non-mutating calls. The compiler rejects the closure even though the implementation merely invokes a callback. This is an API design mistake, not a problem with the callback’s logic.

The distinction concerns what the callback can do, not whether its body looks like a function. Capturing `&mut count` makes the closure an `FnMut`, and Rust’s trait hierarchy encodes that capability in the API’s parameter type.

## The right way

Declare `FnMut` when the implementation may call the closure repeatedly and should permit state changes. Mark the parameter mutable so each call can borrow the closure mutably:

```rust
fn run_twice(mut task: impl FnMut() -> i32) -> i32 {
    task() + task()
}

fn main() {
    let mut count = 0;
    let total = run_twice(|| {
        count += 1;
        count
    });
    println!("{total}");
}
```

`FnMut` accepts closures implementing `FnMut` and `Fn`, because `Fn` is a subtrait of `FnMut`. It still rejects a closure that can only run once, which is exactly the capability this API needs. The bound now describes both the number of calls and the mutation allowed.

If the API only needs one invocation, prefer `FnOnce`: it accepts the broadest range of caller-supplied closures. Reach for `Fn` only when repeated, read-only calls are essential.

## Q&A

### When should an API use `FnOnce`?

Use it when the implementation consumes the closure and calls it at most once. This is the least restrictive bound, so it accepts closures implementing `Fn`, `FnMut`, or `FnOnce`.

### Is `Fn` always the most flexible API bound?

No. `Fn` is the most restrictive bound for callers because it permits only shared, non-mutating captures. Use it for repeated calls that do not need to mutate captured state.

### Does `FnMut` mean the closure must mutate?

No. `FnMut` allows mutation but does not require it. Since every `Fn` closure also implements `FnMut`, an `FnMut` parameter accepts both kinds.
