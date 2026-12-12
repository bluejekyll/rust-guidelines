# Anti-patterns

Each line: the smell → the fix (why, when it is not obvious). Clippy catches a
share of these with `--all-targets`; the rest need this list. Read it while
reviewing. Every item is the inverse of a rule in `patterns.md`.

## Types and ownership

- **Clone/`Rc<RefCell<T>>` to quiet the borrow checker** → restructure
  ownership: pass the field not `&mut self`, `mem::take`/`Option::take`, split
  borrows, return indices or keys. The clone hides two-owner or
  outlives-source bugs; `RefCell` turns a compile error into a runtime panic.
  Clone deliberately when the data is small or outside a loop, and say so.
- **`&String`, `&Vec<T>`, `&Box<T>`, `&PathBuf` params** → `&str`, `&[T]`,
  `&Path`, `impl AsRef<Path>`. Take ownership only when storing. Clippy:
  `ptr_arg`, `needless_pass_by_value`.
- **Signatures that pay for the caller** — `String` only read; `&str` that
  starts `let mut s = s.to_owned()`; `Vec<String>` built from an iterator the
  caller only loops over; `-> String` rebuilt per call in a loop; `println!`
  in a library → borrow to read, take by value to keep/extend, `&mut`
  buffer/`impl Write` to fill, return `impl Iterator`, let the caller pick the
  sink. See "Who pays" in `patterns.md`.
- **`impl Into<String>` on a read-only param** (forces an allocation `&str`
  avoids) **or on every internal fn** (inference noise) → keep it for owned
  inputs at API boundaries.
- **`bool`/`Option<bool>` params**, `render(t, true, false)` → small enums
  (`Wrap::Yes`) or a config struct (C-CUSTOM-TYPE).
- **`impl Deref` to "inherit" methods** → composition with explicit
  delegation, or a shared trait (C-DEREF).
- **Hidden allocation/fallibility** — `fn new(name: &str)` that runs
  `CString::new`/builds a `PathBuf` inside → take the boundary type (`&CStr`,
  `&Path`, a validated newtype); the caller converts once and sees the error.
  Offer a `&str` convenience only as a separately named method.

## Errors and panics

- **Stringly-typed errors** — `Result<T, String>`, `Box<dyn Error>` in a
  library API, `map_err(|e| e.to_string())` → `thiserror` enum (library),
  `anyhow` + `.context()` (application). Preserves `source()` and
  matchability. See `errors.md`.
- **`unwrap()`/`expect("failed")`/`panic!`/`process::exit` on recoverable
  conditions in a library** → return `Result`; `get(i)` for outside indices.
  Reserve panics for violated invariants, with `expect("<why impossible>")`.

## Casts and conversions

- **`as` casts** (`len as u32`, `f as i64`) → `u32::try_from(len)?`,
  `usize::from`, `checked_*`/`saturating_*`, `to_le_bytes`. `as` stays fine for
  `u8 as char`, `#[repr]` discriminants, and commented intentional truncation.
- **Ad-hoc `header_of`/`from_bytes`/`parse_frame`/`to_dto`** as the only way to
  convert → `impl From`/`TryFrom`/`FromStr`; callers gain `?`, `.into()`,
  `.parse()`, `collect::<Result<_,_>>()`. Assembling from independent parts is
  a constructor (`Frame::new`), not `TryFrom` on a tuple.

## Reinvention and obsolete crates

- **Hand-rolled std** — key/value splitters, `static mut` caches, manual dedup,
  retry loops, arg parsers, JSON emitters → `split_once`, `LazyLock`,
  `sort_unstable`+`dedup`, `clap`, `serde_json`. Run the lookup in SKILL.md §1.
  See `already-exists.md`.

| Obsolete | std replacement (version) |
|---|---|
| `lazy_static`, `once_cell::sync::Lazy` | `std::sync::LazyLock` (1.80) |
| `once_cell::sync::OnceCell` | `std::sync::OnceLock` (1.70) |
| `async-trait` (non-`dyn`) | native `async fn` in traits (1.75) |
| `num_cpus` | `std::thread::available_parallelism` |
| `atty` | `std::io::IsTerminal` (1.70) |
| `matches` | `matches!` |
| manual hex loops | `format!("{:02x}")` / `u8::from_str_radix` |

Keep the crate when the MSRV predates the std version.

## Async (full treatment in `async.md`)

- Blocking in a task (`std::fs`/`std::net`/`thread::sleep`/`reqwest::blocking`/
  CPU loops) → async equivalents or `spawn_blocking`/`rayon`.
- `std::sync::MutexGuard` across `.await` → drop the guard first.
- `Arc<Mutex<Vec<_>>>` polled as a queue → a channel.
- Independent operations awaited sequentially → `join!`/`JoinSet`/
  `buffer_unordered`.
- `select!` on a non-cancellation-safe future; `#[async_trait]` where native
  `async fn` compiles.

## Shape smells

- `for i in 0..v.len()` → iterators (`needless_range_loop`);
  `.map(|x| x.clone())` → `.cloned()`; `.len() == 0` → `.is_empty()`.
- `collect::<Vec<_>>()` then `.iter()` → keep it lazy; `match`-or-return →
  `let else`; `Option<Option<T>>`/`Result<Option<T>,E>` by hand → `flatten`/
  `transpose`.
- `_ =>` on an enum you own → name the variants; `#[inline]` everywhere → only
  after a benchmark; `.to_owned()` in a hot loop on borrowable data.
- Spelling the type name inside its `impl` → `Self` (`use_self`); `use
  std::io::Write;` for methods only → `use .. as _;` (`unused_trait_names`);
  `use crate::types::*;` outside tests/preludes.

## Unsafe

- **`static mut`, `transmute`, `unsafe` without `// SAFETY:`** → `AtomicX`/
  `Mutex`/`OnceLock`/`LazyLock`; `from_ne_bytes`/`bytemuck`/`zerocopy`; the
  gate in `unsafe-ffi.md`.

## Modules, crates, features

- **`#![deny(warnings)]` in source** (breaks on new toolchains) → `-D warnings`
  on CI; per-lint levels in `[lints]`.
- **Scattered `#[allow(..)]`** → fix the code; for a real false positive or a
  project-wide style opt-out (`module_name_repetitions`, `too_many_lines`),
  ask the user, then one rationale'd entry in `[lints]` or `#[expect(.., reason
  = "..")]` at the site.
- **Premature abstraction** — a one-impl trait, an uninstantiated generic, a
  `Box<dyn Strategy>` for a fixed decision, a `utils` module of one-liners →
  concrete types and free functions until the second real use. (Splitting into
  small crates is the opposite, and correct.)
- **Default features left on**; the same dep declared in several crates →
  declare once in `[workspace.dependencies]` with `default-features = false`,
  members add `workspace = true` + the features they use.
- **A feature switching a whole integration** (`["tokio"]`, `["postgres"]`) →
  a companion crate (`foo-tokio`) with its own tests/docs/semver. Keep
  features for small optional impls like `serde`.
- **Feature misuse** — non-additive or negative features (`no-std`,
  `no-logging`); forgetting `--all-features` and `--no-default-features` must
  both compile.
- **An 800-line module where a crate would do**; `pub(crate)` on helpers only
  the parent and siblings use → new capability, new crate under `crates/`;
  private by default, `pub(super)` for a child export, `pub` only for the
  re-exported API.
- **`std::` paths in a `no_std` crate** → `core::`/`alloc::` with `extern crate
  alloc;`; `std` only for OS facilities. In an ordinary `std` crate plain `std`
  is correct — do not rewrite it.
- **Macro abuse** — a proc-macro crate for one derive, `macro_rules!`
  generating what a trait/generic/const generic expresses → traits with
  blanket impls, generics, `impl Trait`. A private "impl this trait for each
  type" `macro_rules!` is the accepted exception; consuming derives is fine.

## Tests

- **Tests of the standard library or a dependency** —
  `assert!(u16::try_from(70_000).is_err())`, a `HashMap` round-trip, a
  derive-only serde round-trip → test what this crate adds: the typed error on
  a C failure, the parser rejecting trailing bytes. If you cannot name what of
  yours it exercises, delete it.
