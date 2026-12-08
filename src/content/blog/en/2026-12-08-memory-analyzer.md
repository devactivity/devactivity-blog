---
title: "Rust cfg feature flags for memory analyzer modes"
description: "Gate a Rust memory analyzer and its optional game-engine path behind Cargo features, so the compiler drops the code you did not ask for and each build stays small."
pubDate: 2026-12-08
tags: ["rust", "memory-analyzer"]
category: "SNIPPET"
no: "30"
lang: "en"
draft: false
---

## TL;DR
Use Cargo features plus `#[cfg]` to decide, at compile time, which memory-analysis path your Rust program contains. Enabled features keep their code, disabled ones are never compiled, giving you smaller binaries and reproducible builds.

## The wrong way
Calling every path unconditionally looks simple, but it defeats the purpose of a focused tool:

```rust
fn main() {
    analyzer::main();
    game_engine::main();
}
```

Both modules are compiled and linked into a single binary, so memory instrumentation you only want for experiments is baked into the build you ship elsewhere. You also lose the ability to ship a build without the instrumentation at all. Switching a path off then means editing source, and a forgotten condition turns into a runtime surprise rather than a compile error.

Runtime dispatch has the same flaw:

```rust
if std::env::var("MODE").unwrap_or_default() == "analyzer" {
    analyzer::main();
}
```

Both paths are still compiled in, the branch is chosen at runtime, and a typo in `MODE` silently does nothing.

## The right way
Move the decision into Cargo features and let the compiler remove what you did not ask for:

```rust
fn main() {
    #[cfg(feature = "analyzer")]
    run_memory_analyzer();

    #[cfg(feature = "game_engine")]
    run_game_engine();
}
```

```toml
[features]
analyzer = []
game_engine = []
```

`#[cfg]` is evaluated during compilation, not during execution, so a disabled feature deletes the call and the module behind it from the build. In the excerpt, `run_game_engine` also carries its own `#[cfg(feature = "game_engine")]`, so the helper vanishes with the feature, while `run_memory_analyzer` is defined unconditionally and only its call site is conditional. Gating both keeps the compiler from warning about a helper nobody calls. Features also compose: enabling both compiles both paths, which is handy when the analyzer should observe the engine's own allocations. The practical result is that memory analysis becomes an opt-in build mode: `cargo run --features analyzer` and `cargo run --features game_engine` produce different binaries from the same source.

## Q&A
### Should the function definition carry `#[cfg]` too?
Yes, when the feature is off the helper is dead code and the compiler will flag it. In the excerpt `run_game_engine` is gated at the definition, `run_memory_analyzer` is not.

### Does a disabled feature still cost compile time?
No. Modules behind a disabled feature are not compiled, so skipping one is nearly free, you pay only for what you enable.

### Where should the default set live?
In Cargo's `default` feature list, so a plain `cargo build` produces the intended configuration while experiments opt in explicitly. Keep that list short and let each workflow add only what it needs.
