# Patterns

What each pattern buys you and its minimal shape. Sources: Rust Guidelines,
Rust Design Patterns, Rust API Guidelines.

## Types

### Newtype [C-NEWTYPE]

A wrapper tells `Port` apart from every other `u16` and gives invariants one
home. Keep the field private; add `Display`/`FromStr` when parsed or printed;
do not `impl Deref` — add the two or three methods you need.

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord)]
pub struct Port(u16);

impl Port {
    pub fn new(raw: u16) -> Result<Self, InvalidPort> {
        if raw == 0 { return Err(InvalidPort(raw)); }
        Ok(Self(raw))
    }
    pub fn get(self) -> u16 { self.0 }
}

impl TryFrom<u16> for Port {
    type Error = InvalidPort;
    fn try_from(raw: u16) -> Result<Self, Self::Error> { Self::new(raw) }
}
```

### Enums over flags [C-CUSTOM-TYPE]

Replace `bool`/`Option<bool>` params and fields with a named enum:
`open(path, Mode::Append)` reads without a trip to the signature.

### Typestate

Lifecycle states as type parameters, so the compiler rejects calls valid only
in another state (handshakes, builders with required fields, open/closed
resources).

```rust
pub struct Connection<S> { inner: Inner, _state: PhantomData<S> }
pub struct Disconnected; pub struct Connected;

impl Connection<Disconnected> {
    pub fn connect(self) -> Result<Connection<Connected>, ConnectError> { .. }
}
impl Connection<Connected> {
    pub fn send(&mut self, msg: &Message) -> Result<(), SendError> { .. }
}
```

### Builder [C-BUILDER]

For more than ~three optional values, or mixed required/optional. Consuming
(`self`) chains; borrowed (`&mut self`) suits loops. Use `bon`/`typed-builder`
if the project already depends on one.

```rust
#[derive(Debug, Default)]
pub struct ClientBuilder { timeout: Option<Duration>, retries: u8 }

impl ClientBuilder {
    pub fn timeout(mut self, t: Duration) -> Self { self.timeout = Some(t); self }
    pub fn build(self) -> Client { .. }
}
```

### Derives and `Default` [C-COMMON-TRAITS]

Public types derive `Debug`, `Clone`, `PartialEq`, `Eq`, `Hash`,
`PartialOrd`, `Ord`, `Default` where they make sense, `Copy` for small plain
data — missing derives are a breaking change to add later. `#[derive(Default)]`
plus `Config { port: 8080, ..Default::default() }` beats a full constructor;
hand-write `Default` only when the derived value would be wrong.

### Conversions through the standard traits [C-CONV-TRAITS]

`From`/`Into` (infallible), `TryFrom`/`TryInto` (fallible), `AsRef`/`AsMut`
(cheap reference), `FromStr` with a matching `Display`. Never `as` between
numeric types unless provably lossless or an intended `wrapping_*`.

`fn header_of(f: &Frame) -> Header`, `fn parse_frame(..) -> Result<Frame, E>`,
`Frame::from_bytes` are all conversions — one input, one output type, a body
that moves fields. Express them as the trait so callers get `?`, `.into()`,
`.parse()`, `collect::<Result<Vec<_>, _>>()`, and the compiler finds every
site. Assembling from independent parts is construction (`Frame::new(header,
payload)`), not `TryFrom` on a tuple.

```rust
impl From<&Frame> for Header {
    fn from(f: &Frame) -> Self { Self { version: f.version, flags: f.flags } }
}
impl TryFrom<&[u8]> for Frame { type Error = FrameError; /* parse */ }
```

When a `From` is the main way a type is built, pair it with a named
constructor (`Frame::from_bytes`) that calls the trait: the trait serves `?`
and generic code, the name serves readers (Google Rust Style Guide).

### Sealed traits and `#[non_exhaustive]` [C-SEALED, C-STRUCT-PRIVATE]

```rust
mod private { pub trait Sealed {} }
pub trait Codec: private::Sealed { .. }
impl private::Sealed for Json {}
```

Sealing lets you add required methods later; `#[non_exhaustive]` lets enums
and structs grow without a breaking change. Use both on anything a library
exposes and expects to grow.

## Ownership and borrowing

### Who pays: let the caller decide

Every call has a cost and the signature decides who pays it. Design so the
caller makes the resource decision.

| You will... | Take or return | Because |
|---|---|---|
| Only read | `&str`, `&[T]`, `&Path`, `&T` | Every owned type derefs to these |
| Keep it | `String`, `Vec<T>`, `T` by value | Moves in; no second allocation |
| Keep it, caller holds either form | `impl Into<String>` | Existing `String` moves free; `&str` opts into the allocation at the call site |
| Extend and return | `mut s: String` in, out | Reuses the caller's allocation and spare capacity |
| Fill a buffer | `&mut Vec<u8>`, `&mut String`, `impl Write` | Caller reuses buffers, picks the sink |
| Produce a sequence | `impl Iterator<Item = ..>` | Caller collects, counts or stops early |
| Usually borrow, sometimes own | `Cow<'_, str>` | Allocates only on the rare path |

```rust
fn log(s: &str) { .. }                                     // reads: borrow
fn with_suffix(mut s: String) -> String { s += "-end"; s } // builds on it: take it
fn render(&self, out: &mut String) { .. }                  // caller owns the buffer
fn matching(&self, p: &str) -> impl Iterator<Item = &Item> + '_ { .. }
```

`clippy::needless_pass_by_value` catches `String`-only-read; nothing catches
the `&str` that does `let mut s = s.to_owned()` on line one, throwing away an
allocation the caller already had. A hidden cost (allocation, syscall, lock,
hash, dynamic dispatch) is wrong only when the signature hides it, not when
the caller chose it — this is not premature optimisation.

### `impl Into<T>` / `impl AsRef<T>`

`impl Into<T>` keeps the zero-cost path (a `String` moves in, `.into()` is
identity) and adds an opt-in allocation visible at the call site.

```rust
pub fn name(mut self, name: impl Into<String>) -> Self { self.name = name.into(); self }
```

Only on inputs you keep; only for infallible cheap conversions (not
`impl TryInto<CString>` — take `&CStr`); only at API boundaries/builders, not
every internal fn (each instantiation is a monomorphised copy). `impl
AsRef<Path>` is the borrowed twin for reads: `fn open(path: impl AsRef<Path>)`
accepts `&str`/`String`/`&Path`/`PathBuf`; plain `&Path` when callers hold one
form.

### Move out, split, lifetimes

```rust
let items = std::mem::take(&mut self.items);        // leaves Vec::new()
let old = std::mem::replace(&mut self.state, State::Closed);
if let Some(conn) = self.conn.take() { conn.close(); }
```

These answer "cannot move a field out of `&mut self`". For two fields at once:
borrow disjointly (`let (a, b) = (&mut self.a, &mut self.b)`), `split_at_mut`,
`get_disjoint_mut`, `iter_mut`. Name a lifetime only to tie two references
together; elision handles the rest. `Arc<str>`/`Arc<[T]>`/`Box<str>`/`Box<[T]>`
for immutable shared data (smaller than growable; clone the `Arc` outside the
loop). `Cow<'_, str>` for mostly-borrow-sometimes-own returns.

## Control flow

```rust
let totals: BTreeMap<_, u64> = orders.iter()
    .filter(|o| o.status == Status::Paid)
    .fold(BTreeMap::new(), |mut m, o| { *m.entry(o.customer).or_default() += o.total; m });

let ports: Vec<Port> = raw.iter().map(|r| Port::new(*r)).collect::<Result<_, _>>()?;

let Some(header) = lines.next() else { return Err(ParseError::Empty) };
if let Some(x) = a && x > 3 { .. }   // let chains, edition 2024
```

Iterators are lazy and bounds-checked once; reach for `for` only when the body
has side effects or awkward early returns. `?` with `impl From<io::Error>` (or
`#[from]`) makes error plumbing one character; add context at the layer that
knows it. Return `impl Iterator`/`impl Future` to hide adapter types; `Box<dyn
..>` only when branches differ or an object-safe trait method needs it.

## Traits and generics

- **Generic by default, `dyn` on purpose.** Generics monomorphise (fast,
  inlinable); trait objects give one code path, heterogeneous collections,
  smaller binaries. `Vec<Box<dyn Shape>>` yes; `fn area(s: &dyn Shape)` called
  with one type, no.
- **Closed set you own → `enum` + `match`**, not trait objects: simpler,
  faster, exhaustive. A trait is for downstream crates adding impls.
- **Default methods minimise required ones** (as `Iterator`/`Read` do).
- **Extension traits** add methods to foreign types without a wrapper; name
  them `XxxExt`, keep them out of generic bounds (that is a real trait's job).

```rust
pub trait StrExt { fn is_blank(&self) -> bool; }
impl StrExt for str { fn is_blank(&self) -> bool { self.trim().is_empty() } }

pub trait Key: Eq + Hash + Clone + Send + Sync + 'static {}   // name a bound set
impl<T: Eq + Hash + Clone + Send + Sync + 'static> Key for T {}
```

## Resources, lifecycle, concurrency

- **RAII guards:** anything that must be undone (lock, temp file, transaction)
  is released in `Drop`. `Drop` never panics and never blocks; offer `close()
  -> Result` when failure matters.
- **Lazy globals:** `static RE: LazyLock<Regex> = LazyLock::new(|| ..);`
  `OnceLock` when init needs a runtime value. Both `Sync`, no crate.
- **Scoped threads:** `thread::scope(|s| s.spawn(|| work(&data)))` borrows
  locals, no `Arc`/`'static`.
- **Message passing over locks:** give state to one task, talk over channels
  (`mpsc`, `tokio::sync::mpsc`); locks for short non-blocking sections. Actor
  shape in `async.md`.
- **Atomics:** `Relaxed` for counters, `Acquire`/`Release` to publish,
  `SeqCst` only with a reason (Rust Atomics and Locks).

## Modules and crates

A workspace of small crates compiles in parallel, recompiles only what
changed, and forces an API at each boundary. A cohesive capability (codec,
client, parser, domain model) is a crate under `crates/`; modules are for code
that only makes sense inside one crate.

```toml
[workspace]
members = ["crates/*"]
resolver = "2"
[workspace.package]
edition = "2021"
rust-version = "1.81"
[workspace.dependencies]
telemetry-codec = { path = "crates/telemetry-codec" }
```

Privacy is lexical — a child sees its ancestors — so shared helpers live in
the parent, unmarked:

| Modifier | Use when |
|---|---|
| (none) | Default; used here or by children |
| `pub(super)` | A child exposes one item to its parent |
| `pub(crate)` | Genuinely cross-module; a smell when frequent |
| `pub` | Crate API, re-exported from `lib.rs` |

Consumers see a handful of types at the root (`mod codec;` + `pub use
codec::Encode;`); the tree stays private. Non-leaf modules hold `mod`
declarations and re-exports; implementations live in leaf modules named after
their primary item (`frame.rs` for `Frame`).

**`core`/`alloc` only in `no_std` crates** (WASM, embedded, a library that
advertises it). Default to `std` everywhere else — it is clearer and expected.
In a `no_std` crate, import `core::{fmt, error::Error, str::FromStr, num,
ffi, cell, mem, ops, iter}` and `alloc::{vec, string, boxed, sync, collections,
ffi, borrow}` (with `extern crate alloc;`), keeping `std` for `fs`, `net`,
`thread`, `env`, `process`, `io`, `SystemTime`, `HashMap`, `Mutex`, which have
no `core`/`alloc` home.

### Code conventions (Google Rust Style Guide)

- `Self` inside `impl` blocks, return types, constructors, patterns
  (`clippy::use_self`).
- Method-only trait imports as `use std::io::Write as _;`
  (`clippy::unused_trait_names`).
- `foo.rs` + `foo/`, not `mod.rs`; `Arc::clone(&x)`, not `x.clone()`.
- Constructors: `new`, `with_foo`/`new_with_foo` for a variant, `try_new`
  when fallible, `from_foo` for a value from another value (`From` usually fits
  too).
- Accessors: `foo()` reference, `foo_mut()` mutable, `set_foo()` replaces,
  `take_foo()` moves out leaving a default, `replace_foo()` swaps and returns,
  `with_foo(|f| ..)` lends to a closure.
- Pair expected sets: `is_empty` with `len`, `Default` with zero-arg `new`,
  `Hash` with `Eq` (`clippy::len_without_is_empty`, `new_without_default`).
- Pattern-match, don't check-then-unwrap: `let Some(x) = o else { .. }`.
- No code before `main` (no `ctor`); lazy state in `LazyLock`/`OnceLock`.
- Spell terms out; abbreviate only `len`, `ctx`, `cfg`, `idx`.

## Macros

Macros defeat the LSP, hide control flow and slow compilation — they come
after traits, generics, blanket impls and const generics. The one earned case
is repetition the type system cannot express:

```rust
macro_rules! impl_encode_int {
    ($($int:ty),* $(,)?) => {$(
        impl Encode for $int {
            fn encode(&self, out: &mut Vec<u8>) { out.extend_from_slice(&self.to_be_bytes()); }
        }
    )*};
}
impl_encode_int!(u8, u16, u32, u64, i8, i16, i32, i64);
```

Keep it private, keep the body a plain `impl`, expand with `cargo expand`.
Never add a proc-macro crate; consuming derives from `serde`/`thiserror`/`clap`
is fine.

## Testing

Shapes and commands are in `tooling.md`. The one rule that belongs here: every
test's subject is this crate — not `std`, not a dependency.
