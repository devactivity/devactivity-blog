---
title: "Atomics and Cache: Avoid False Sharing in Rust"
description: "Use cache-line-aligned atomics in Rust to stop independent counters from sharing cache lines, while keeping relaxed ordering when no synchronization is needed."
pubDate: 2026-12-11
tags: ["rust", "atomics-&-cache"]
category: "ARTICLES"
no: "33"
lang: "en"
draft: false
---

## TL;DR

Cache-line-align independent atomic counters to avoid false sharing. Relaxed ordering remains correct when no thread observes another counter for ordering or publication.

## The wrong way

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

static HITS: AtomicUsize = AtomicUsize::new(0);
static MISSES: AtomicUsize = AtomicUsize::new(0);

fn bump(counter: &AtomicUsize) {
    for _ in 0..1_000_000 {
        counter.fetch_add(1, Ordering::Relaxed);
    }
}

fn main() {
    std::thread::scope(|scope| {
        scope.spawn(|| bump(&HITS));
        scope.spawn(|| bump(&MISSES));
    });
}
```

Here, the counters are independent, but the compiler is free to place them next to each other. On a multicore machine with 64-byte cache lines, one counter's write can invalidate the line containing the other counter. Two threads therefore repeatedly bounce the same cache line between cores, even though they update different values. This is false sharing. It does not break atomicity or produce a data race, it makes unrelated work scale poorly.

Relaxed operations are not the problem in this example. They are enough for independent counters because no thread uses a counter to publish or consume another piece of shared state.

## The right way

Move each independently contended counter into its own aligned wrapper:

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

#[repr(align(64))]
struct Counter(AtomicUsize);

static HITS: Counter = Counter(AtomicUsize::new(0));
static MISSES: Counter = Counter(AtomicUsize::new(0));

fn bump(counter: &AtomicUsize) {
    for _ in 0..1_000_000 {
        counter.fetch_add(1, Ordering::Relaxed);
    }
}

fn main() {
    std::thread::scope(|scope| {
        scope.spawn(|| bump(&HITS.0));
        scope.spawn(|| bump(&MISSES.0));
    });
}
```

The important part is the `repr(align(64))` attribute: it requires 64-byte alignment and rounds the wrapper's size to a multiple of 64, keeping the two statics in separate 64-byte regions.

The same update code can remain relaxed. Alignment changes layout, not memory semantics. The counter is still atomic, but a write to `HITS` no longer invalidates the line containing `MISSES` on the assumed cache-line size.

This layout is a performance assumption, not a correctness guarantee. Match the alignment to the target platform's cache-line size, a larger line may require a larger alignment. If several counters share one object, pad each independently updated slot. Padding does not remove contention when multiple threads update the same counter, and it should not be added to rarely updated fields without a reason.

## Q&A

### Does `Relaxed` make the counter incorrect?

No. `Relaxed` still provides atomicity and prevents data races. It only omits ordering guarantees, so use `Acquire`, `Release`, or `SeqCst` when a counter also publishes or consumes other shared state.

### Is padding enough for every atomic workload?

No. Padding fixes false sharing between independently updated counters, not contention on one counter. It also does not choose the right memory ordering. Measure the workload, and avoid padding when counters are rarely updated or already isolated.

### Does `repr(align(64))` work on every processor?

It depends. The alignment is an optimization target, not a language-level guarantee about every processor. Use the platform's cache-line size, and benchmark the contended path before adding more padding.
