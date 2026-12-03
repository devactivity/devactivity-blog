---
title: "Rust bot detection: typed errors with From conversions"
description: "A single Rust error enum plus From conversions for io, serde_json, and Pcre2 failures lets bot detection code use ? and format messages in one place, always."
pubDate: 2026-12-01
tags: ["rust", "my-bot-checker"]
category: "SNIPPET"
no: "26"
lang: "en"
draft: false
---
## TL;DR
Model bot detection failures as one enum with `From` conversions for `io::Error`, `serde_json::Error`, and `Pcre2Error`, then format each message once in `Display` and expose it through `error_message()`.

## The wrong way
Stringly-typed errors leak out of every layer, and callers can only print them.

```rust
fn detect(path: &Path) -> Result<BotInfo, String> {
    let raw = std::fs::read_to_string(path).map_err(|e| e.to_string())?;
    let value: Value = serde_json::from_str(&raw).map_err(|e| e.to_string())?;
    Ok(BotInfo::from(value))
}
```

Why it fails: `map_err(|e| e.to_string())` discards the error kind, so a caller cannot tell a missing file from malformed JSON or an invalid pattern. Every call site repeats the same wrapping, prefixes drift apart between modules, and tests end up asserting on free-text strings instead of variants. Adding one new failure mode means touching every `map_err` in the crate.

## The right way
I made a small _bot-checker_, `src/errors.rs` (lines 23-64) holds a small slice of the design: one error enum, three `From` implementations, one `Display` impl, and a thin `error_message()` helper.

```rust
#[derive(Debug)]
pub enum BotDetectorError {
    Io(io::Error),
    JsonParse(serde_json::Error),
    RegexCompile(Pcre2Error),
}

impl From<io::Error> for BotDetectorError {
    fn from(value: io::Error) -> Self { BotDetectorError::Io(value) }
}
impl From<serde_json::Error> for BotDetectorError {
    fn from(value: serde_json::Error) -> Self { BotDetectorError::JsonParse(value) }
}
impl From<Pcre2Error> for BotDetectorError {
    fn from(value: Pcre2Error) -> Self { BotDetectorError::RegexCompile(value) }
}

impl fmt::Display for BotDetectorError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            BotDetectorError::Io(e) => write!(f, "IO error: {e}"),
            BotDetectorError::JsonParse(e) => write!(f, "JSON Parse error: {e}"),
            BotDetectorError::RegexCompile(e) => write!(f, "Regex compilation error: {e}"),
        }
    }
}

impl BotDetectorError {
    #[must_use]
    pub fn error_message(&self) -> String { format!("{self}") }
}
```

Why it works: `From` lets `?` convert `io::Error`, `serde_json::Error`, and `Pcre2Error` automatically, so the calling code stays free of `map_err` noise and new failure modes only touch the enum. `Display` becomes the single source of truth for wording such as `IO error: ...` and `Regex compilation error: ...`, while `error_message()` is a `#[must_use]` wrapper over `format!("{self}")` for callers that want an owned `String`. The variants still carry the original errors, so matching and downcasting remain possible.

## Q&A
### Why not just use `Box<dyn Error>`?
A boxed trait object hides which failure happened and erases the match arms. An enum keeps each variant inspectable while still integrating with the standard error machinery.

### Is `error_message()` redundant with `to_string()`?
Mostly convenience: it returns `String` directly and is marked `#[must_use]`, so callers cannot accidentally drop the rendered message.

### Why does the regex failure need its own variant?
A bad pattern is neither an IO nor a JSON problem. `RegexCompile(Pcre2Error)` keeps it distinct, so a malformed user agent list is reported as a compilation failure instead of masquerading as a generic read error.
