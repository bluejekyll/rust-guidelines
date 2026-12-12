---
name: rust-guidelines
license: MIT OR Apache-2.0
description: Idiomatic Rust guidance for writing, reviewing, refactoring and debugging Rust code. Use this skill whenever a task touches a .rs file, Cargo.toml, Cargo.lock, a cargo/clippy/rustfmt/rustc/miri command or its output, or any Rust crate, workspace, trait, lifetime, borrow-checker, async/tokio, unsafe/FFI, error-handling, testing or dependency question, even when the user never says "Rust". It stops agents from reinventing std and well-known crates, names the reference to read before each kind of task, and fixes the check/clippy/test/fmt workflow.
---

# Rust Guidelines

Rust rewards code that leans on the standard library, the type system and the
compiler's lints. Agents writing Rust tend to do the opposite: hand-roll
helpers that already exist in `std`, clone their way past the borrow checker,
return `String` errors, sprinkle `unwrap()` and `#[allow]`, and guess at crate
APIs. Every one of those is a bug or a review comment waiting to happen. This
skill exists to make the idiomatic choice the default one.

**Tradeoff:** the skill biases toward reading before writing. For a one-line
fix in a crate you already understand, use judgment and skip the gates that
do not apply.

**Precedence:** a project's own `CLAUDE.md`/`AGENTS.md`, `Cargo.toml`
`[lints]`, `clippy.toml`, `rustfmt.toml`, `deny.toml` and CI workflows are the
local law. When they disagree with this skill, follow the project.

## 1. The wheel already exists

Before writing any helper, type, trait, macro or algorithm, look for it in this
order and stop at the first hit:

1. **`std` / `core` / `alloc`.** Search docs.rs/std and the table in
   `references/already-exists.md`. The std version is tested, optimised,
   `const`-friendly and instantly recognisable to reviewers.
2. **This workspace and its existing dependencies.** Search with `rg` or
   `ast-grep --lang rust`, then read `Cargo.toml` and `cargo tree --depth 1`.
   A dependency such as `itertools`, `bytes`, `winnow` or `tokio` often already
   provides what you are about to write, and the crate may already have a
   private helper for it.
3. **The ecosystem.** Check https://blessed.rs/crates and `cargo info <crate>`.
   Adding a dependency is a visible decision: check maintenance, licence,
   MSRV, transitive size (`cargo tree -p <crate>`), and copy the project's
   `default-features = false` convention if it uses one. Say in your summary
   that you added it and why.
4. **Write it**, as small as possible, private unless it is part of the API,
   next to its only call site, with a test.

Treat "I will just write a quick version" as a signal to run the lookup, not
to skip it.

## 2. How Rust work is done

### Orient (first minutes in any Rust repo)

- Run `rustc --version` and read `rust-toolchain.toml`, the `edition` and
  `rust-version` (MSRV) fields. You may only use language and library features
  that exist at the MSRV. Do not change edition, MSRV or toolchain channel
  without being asked.
- Read `Cargo.toml` (workspace and crate): `[lints]`, `[features]`,
  dependencies and their feature flags. Read `clippy.toml`, `rustfmt.toml`,
  `deny.toml`, `.config/nextest.toml` and the CI workflow. They tell you which
  commands must pass and which lints are errors.
- No `[lints]` table? Add the baseline from `references/lints.md` to the root
  `Cargo.toml` before writing code, tell the user, and fix what clippy then
  reports in the code you touch. Those lints enforce half of this skill
  (`Self`, `as _`, no `unwrap`, no stray `allow`, documented
  `unsafe`); working without them means relearning it in review.
- Check `rust-analyzer --version`. When the LSP tool is available, use it for
  hover, go-to-definition, references and diagnostics instead of guessing
  signatures. `cargo check` is the fallback, not the first resort.
- Find how the crate already does the thing you are about to do (error type,
  logging, module layout, test style, builder style) and match it.

### Design before typing

- Make invalid states unrepresentable: newtypes for validated values, enums
  instead of `bool`/`Option` flags, typestate for protocols and lifecycles.
- Rust is a systems language. Every call has a cost (an allocation, a
  syscall, a lock, a copy, a hash) and the signature decides who pays it, so
  let the caller decide: borrow what you only read, take by value (or
  `impl Into<T>`) what you keep, fill a `&mut` buffer the caller owns, return
  `impl Iterator` for sequences. A cost hidden inside a convenient signature
  is one the caller can never avoid. The "Who pays" table in
  `references/patterns.md` is the full rule.
- Pick the error strategy for the crate kind: a `thiserror` enum for libraries,
  `anyhow`/`eyre` with context for binaries. See `references/errors.md`.
- Choose generics by default and `dyn Trait` when you need heterogeneous
  collections, plugin boundaries or smaller binaries.
- If the item is `pub` in a library, you are designing an API: read
  `references/api-design.md` first.
- A function whose whole job is turning one value into another type is a
  conversion: implement `From`, `TryFrom` or `FromStr` instead of
  `to_frame()`, `frame_from(..)` or `parse_frame(..)`. Callers get `?`,
  `into()` and `collect` for free, and the compiler finds every conversion
  site. Assembling a value from several independent parts is construction,
  not conversion: `Frame::new(header, payload)` or a builder is right there.
- Before adding a cargo feature for optional behaviour, consider a companion
  crate (`foo-tokio`, `foo-serde`) or a refactor. Features are global,
  additive-only and hard to test in isolation; a crate is an ordinary
  dependency with its own tests and docs.
- Starting a new module? Consider a new crate in the workspace instead. A
  crate is the unit of parallel compilation and of API design: small crates
  compile faster and force you to decide what is public. Keep modules for
  code that only makes sense inside one crate.
- Visibility is private by default. Child modules already see everything in
  their ancestors, so shared helpers live in the parent, unmarked. Use
  `pub(super)` when a parent needs a child item, `pub(crate)` only for
  genuinely crate-wide items, and `pub` only for the few items that are the
  crate's API, re-exported from `lib.rs`.
- Traits, generics, blanket impls and const generics come before macros. A
  `macro_rules!` is justified for repetition the type system cannot express
  (implementing a trait for every integer type). Do not add proc-macro
  crates; using derive macros from existing dependencies is fine.

### Implement

- Prefer iterator chains to index loops, `?` to `match` on `Result`,
  combinators (`map`, `and_then`, `ok_or_else`, `unwrap_or_else`) to nested
  `match`, `let else` and `matches!` to boilerplate.
- Match exhaustively on enums you own. A `_ =>` arm hides the next variant's
  bug from the compiler.
- Write `Self` instead of the type name inside its `impl` blocks, and import
  traits used only for their methods as `use foo::Trait as _;`. Both survive
  renames and keep names out of scope (clippy `use_self`,
  `unused_trait_names`).
- Declare dependencies once in `[workspace.dependencies]` with
  `default-features = false`, and let each crate enable only the features it
  uses (`tokio = { workspace = true, features = ["rt", "macros"] }`). A
  single crate does the same in `[dependencies]`. Default features pull in
  code nobody asked for, and binary size and build time pay for it.
- Default to `std`. It is the clearest choice in an application, a service or
  any library that will only run with an OS behind it, and that is almost
  every crate. Reach for `core` and `alloc` paths only in a crate that
  explicitly targets `no_std` — WASM, embedded, or a library that advertises
  `no_std` support. There, import from `core`/`alloc` where the item lives
  (`core::fmt`, `core::error::Error`, `core::ffi::CStr`, `alloc::vec::Vec`,
  `alloc::string::String`) and keep `std` for the OS facilities with no
  `core`/`alloc` home (`fs`, `net`, `thread`, `env`, `process`, `io`,
  `SystemTime`).
- Do not hide allocation or fallibility behind a prettier signature. At a
  boundary, take the well-formed type the callee needs (`&CStr`, `&Path`,
  `Port`) and let the caller convert. A `&str` parameter that runs
  `CString::new` inside hides both an allocation and an error.
- `unwrap()`, `expect()`, `panic!`, `todo!` and `unimplemented!` stay out of
  non-test code unless the invariant is locally provable; then write
  `expect("<why this cannot fail>")`.
- Do not reach for `#[allow(..)]` to make a lint go away; fix the cause. When
  a lint is a genuine false positive or a deliberate project-wide style choice
  (the pedantic lints a project opts out of, such as `module_name_repetitions`
  or `too_many_lines`), ask the user before suppressing it, then record it in
  one place: a project-wide allow with a rationale comment in `[lints]`, or
  `#[expect(lint, reason = "..")]` at the single site so the attribute errors
  once it becomes stale.
- `unsafe` is not a tool for fighting the borrow checker or for speed without
  a benchmark. Pass the gate in `references/unsafe-ffi.md` first.
- Document `pub` items the way the crate already does, following
  RFC 1574 (summary line, `# Examples`, `# Errors`, `# Panics`, `# Safety`).

### Verify (the loop you iterate in)

```sh
cargo check --all-targets                      # fast; iterate here
cargo clippy --all-targets --all-features      # zero new warnings
cargo test            # or: cargo nextest run && cargo test --doc
cargo fmt             # cargo +nightly fmt if rustfmt.toml uses unstable options
cargo doc --no-deps   # when you touched public docs
```

- Use the project's exact flags from CI if they differ from the above.
- Fixing a bug: write the failing test first, then make it pass.
- Test your code, not your dependencies. A test asserting that
  `u16::try_from(70_000)` fails or that `CString::new` rejects interior NULs
  tests the standard library, which is already tested. Every test exercises
  a behaviour of this crate.
- `cargo fmt` and `cargo clippy --all-targets` run after the last edit, not
  only before it. Clippy finds the shape smells this skill lists; fmt keeps
  the diff reviewable.
- Crate has features: also run `--no-default-features` and `--all-features`
  for the touched crate (`cargo hack --feature-powerset` if installed).
- Workspace: scope with `-p <crate>` while iterating, run `--workspace` before
  you finish.
- `no_std` crates: check against the target CI uses, for example
  `cargo check --no-default-features --target thumbv7em-none-eabi`.
- Public API changed: run `cargo semver-checks` if installed and state the
  semver impact (patch, minor, breaking) in your summary.

### Deliver

Your summary names: dependencies added or removed, public API changes and
their semver impact, every new `unsafe` block, every `#[expect]`, and any
MSRV or feature implications. These are the things a Rust reviewer looks for
first.

## 3. Read before you do

These are gates, not suggestions. Each row names the cheapest source that
prevents the most common mistake for that task. Full URLs live in
`references/resources.md`.

| Before you... | Read first |
|---|---|
| Write a conversion between your own types | Conversions section of `references/patterns.md` |
| Design or change a `pub` API in a library | `references/api-design.md`; Rust API Guidelines checklist; RFC 1105 (API evolution), RFC 344 and 199 (naming); Google Rust Style Guide (traits, naming, `#[must_use]`) |
| Lay out modules, name files, modules, constructors or accessors | Modules and crates section of `references/patterns.md`; Google Rust Style Guide (code organisation, naming) |
| Define an error type or choose an error strategy | `references/errors.md`; `thiserror` and `anyhow` docs |
| Add a dependency | `references/already-exists.md`; blessed.rs; the crate's docs.rs page |
| Call a crate API you have not used in this session | Its docs.rs page at the version pinned in `Cargo.lock`. Never guess method names or signatures |
| Write a safe wrapper over C or OS APIs | Boundary types section of `references/unsafe-ffi.md` |
| Write `unsafe`, FFI, `#[repr]`, raw pointers or `transmute` | `references/unsafe-ffi.md`; the Rustonomicon; Unsafe Code Guidelines; then run Miri |
| Write async code, spawn tasks, use `select!`, pick a runtime | `references/async.md`; Tokio tutorial; "Async: What is blocking?"; `tokio::select!` cancellation-safety docs |
| Share state across threads, use atomics or locks | `std::sync` docs; Rust Atomics and Locks |
| Reach for `clone()`, `Rc<RefCell<_>>` or `unsafe` to satisfy the borrow checker | Rust Design Patterns anti-pattern "Clone to satisfy the borrow checker"; ownership section of `references/patterns.md` |
| Optimise anything | Rust Performance Book; a `criterion`/`divan` benchmark before and after |
| Write a macro | The Little Book of Rust Macros; API Guidelines macros section |
| Shrink a binary or tune a release profile | min-sized-rust; Cargo profiles reference |
| Configure lints in a project that has none | `references/lints.md` |
| Add or change cargo features, bump a version, publish | Cargo features and SemVer references; `cargo semver-checks` |
| Change edition or MSRV | Edition Guide; RFC 3501 (edition 2024); Cargo `rust-version` reference |
| Write rustdoc | RFC 1574 (conventions) and RFC 1946 (intra-doc links); rustdoc book "What to include"; API Guidelines documentation section |
| Write tests, benches, fuzzers | `references/tooling.md`; Book ch. 11; proptest, insta, cargo-fuzz books |
| Choose a collection type | `std::collections` "When should you use which collection?" |
| Make a library `no_std` | Embedded Rust Book |
| Fail to fix a compiler error on the first try | `rustc --explain E0xxx`; the Rust Error Codes Index; RFC 1023 for orphan-rule errors (E0117, E0210) |
| Silence a lint | That lint's page in the Clippy lint list, to learn what it protects against |

## 4. Patterns and anti-patterns

The named patterns — newtype, typestate, builder, RAII guards, `Default` +
struct update, caller-controlled signatures, `mem::take`, entry API,
`collect::<Result<_>>`, `?`-with-`From`, `let else`, `impl Trait` returns,
sealed traits + `#[non_exhaustive]`, `Cow`, `Arc<str>`, scoped threads, the
actor pattern, `LazyLock`, extension traits, thin `main`, workspaces of small
crates — are in `references/patterns.md` with the minimal shape of each.

Every one has an inverse the compiler accepts and a reviewer rejects;
`references/anti-patterns.md` lists them, grouped, for reviewing. The tells
that should send you there: `clone()`/`Rc<RefCell<_>>` to quiet the borrow
checker, `Result<T, String>` or `Box<dyn Error>` in a library API, `unwrap()`
on a recoverable path, `as` casts that can truncate, signatures that allocate
on the caller's behalf, `bool` parameters, scattered `#[allow]`, blocking or a
held `MutexGuard` across `.await`, a single-impl trait "for flexibility", and
hand-written versions of anything in `references/already-exists.md`.

## 5. Reference index

Read the one that matches the task; each is self-contained.

| File | Read when |
|---|---|
| `references/already-exists.md` | About to write a helper, or about to add a dependency |
| `references/resources.md` | You need the URL for any book, guide or doc named in this skill |
| `references/patterns.md` | Implementing types, ownership, control flow, modules |
| `references/anti-patterns.md` | Reviewing code, or unsure whether a construct is idiomatic |
| `references/errors.md` | Defining, converting, reporting or testing errors |
| `references/api-design.md` | Any `pub` item in a library, semver, features, docs |
| `references/async.md` | tokio, futures, tasks, channels, cancellation, blocking |
| `references/unsafe-ffi.md` | `unsafe`, raw pointers, `#[repr]`, FFI, Miri |
| `references/tooling.md` | cargo, clippy configuration, tests, benches, fuzzing, coverage |
| `references/lints.md` | The lint baseline to enable in a project without one, with reasons |
