# Lint baseline

There is no official "lints every Rust project must enable". Clippy ships
groups (`clippy::all` is on by default; `pedantic`, `nursery`,
`restriction` and `cargo` are opt-in) and rustc has its own allow-by-default
lints. Everything beyond `clippy::all` is project policy. This file is the
policy this skill expects, because the lints below mechanically enforce
half of its rules: `Self`, `as _` trait imports, no
`unwrap` outside tests, no stray `allow`, documented `unsafe`, no `mod.rs`.

Names and groups were checked against clippy 0.1.99 (Rust 1.99) and the
block below was compiled with it. A lint
that does not exist on the project's toolchain produces an
`unknown_lints` warning, not an error; remove it or raise the toolchain.

## When to apply

- At Orient, if the workspace (or single crate) has no `[lints]` table:
  add this baseline to the root `Cargo.toml`, add `[lints] workspace = true`
  to every member, add the `clippy.toml`, run clippy, and fix what it
  reports in the code you touch. Say in your summary that you did this.
  Pre-existing warnings elsewhere are the user's call; list the counts.
- If a `[lints]` table exists, it wins. Propose missing entries from this
  list in your summary instead of editing the table.
- `-D warnings` stays on the CI command line, never in source.

## Baseline `Cargo.toml`

```toml
[workspace.lints.rust]
unsafe_code = "warn"                 # "forbid" in crates that need none
unsafe_op_in_unsafe_fn = "warn"      # already warn in edition 2024
missing_docs = "warn"
missing_debug_implementations = "warn"  # except secret-holding types; see note below
unreachable_pub = "warn"             # pub items not reachable from the crate root
unused_qualifications = "warn"
trivial_casts = "warn"
trivial_numeric_casts = "warn"
unused_import_braces = "warn"
unused_lifetimes = "warn"
unused_macro_rules = "warn"
single_use_lifetimes = "warn"
elided_lifetimes_in_paths = "warn"
explicit_outlives_requirements = "warn"
meta_variable_misuse = "warn"
unnameable_types = "warn"
redundant_lifetimes = "warn"
let_underscore_drop = "warn"
non_ascii_idents = "warn"

[workspace.lints.clippy]
all = { level = "warn", priority = -1 }
pedantic = { level = "warn", priority = -1 }
cargo = { level = "warn", priority = -1 }
multiple_crate_versions = "allow"    # rarely fixable from one crate; cargo deny handles it
# cargo_common_metadata skips crates with `publish = false`; set that on internal crates

# conventions
use_self = "warn"                    # nursery: Self inside impl blocks
unused_trait_names = "warn"          # use Trait as _ when only methods are used
redundant_pub_crate = "warn"         # nursery: pub(crate) where private would do
pub_without_shorthand = "warn"
mod_module_files = "warn"            # foo.rs + foo/, not foo/mod.rs
unnecessary_self_imports = "warn"
rest_pat_in_fully_bound_structs = "warn"
unneeded_field_pattern = "warn"
str_to_string = "warn"
rc_buffer = "warn"
clone_on_ref_ptr = "warn"            # Arc::clone(&x), not x.clone()
wildcard_enum_match_arm = "warn"     # name the variants; see note below

# no panics or stray output in library code
unwrap_used = "warn"
expect_used = "warn"
panic = "warn"
todo = "warn"
unimplemented = "warn"
dbg_macro = "warn"
print_stdout = "warn"
print_stderr = "warn"
exit = "warn"
mem_forget = "warn"

# casts
as_conversions = "warn"              # From/TryFrom/checked_* instead

# unsafe hygiene
undocumented_unsafe_blocks = "warn"  # every unsafe block needs // SAFETY:
multiple_unsafe_ops_per_block = "warn"
unnecessary_safety_doc = "warn"

# lint hygiene
allow_attributes = "warn"            # prefer #[expect(..)] at a site; project-wide opt-outs go in [lints]
allow_attributes_without_reason = "warn"
```

`pedantic` is on, and some of its lints are style calls a project may
legitimately decline across the board (`module_name_repetitions`,
`too_many_lines`, `similar_names`, `must_use_candidate`,
`missing_errors_doc`). Opting one out is normal; do it in one place, with a
rationale, in the `[lints]` table (not a scattered source `#[allow]`), and
confirm the decision with the user before adding it.

Every member crate:

```toml
[lints]
workspace = true
```

## Baseline `clippy.toml`

```toml
msrv = "1.81"                       # match rust-version so clippy never suggests newer APIs
allow-unwrap-in-tests = true
allow-expect-in-tests = true
allow-panic-in-tests = true
allow-dbg-in-tests = true
allow-print-in-tests = true
```

## Per-crate overrides

Binaries legitimately print and exit:

```toml
[lints]
workspace = true

[lints.clippy]
print_stdout = "allow"
print_stderr = "allow"
exit = "allow"
```

A crate that targets `no_std` (WASM, embedded, or a library advertising it)
adds the `core`/`alloc` lints that the baseline deliberately leaves out,
because reaching for `std` there is a real portability bug, not a style call:

```toml
[lints]
workspace = true

[lints.clippy]
std_instead_of_core = "warn"
std_instead_of_alloc = "warn"
alloc_instead_of_core = "warn"
```

In an ordinary `std` crate these stay off: `std` is the clearer path and
the lints only add noise.

A project that opts out of a pedantic style lint records it once, with a
reason, after checking with the user:

```toml
[lints.clippy]
module_name_repetitions = "allow"   # types live in a same-named module by convention
too_many_lines = "allow"            # layout/setup fns are inherently long
```

Keep overrides in `Cargo.toml`, one place, never as scattered source
attributes.

## Notes on the stricter entries

- `wildcard_enum_match_arm` also fires on foreign enums where a wildcard is
  the only option; use `#[expect(clippy::wildcard_enum_match_arm, reason =
  "..")]` on that one match. For your own enums, name the variants.
- `as_conversions` fires on every `as`, including `u8 as char` and pointer
  casts. Prefer `From`/`TryFrom`/`char::from`; `expect` the rest with a
  reason.
- `redundant_pub_crate` and `use_self` are nursery lints: occasional false
  positives, no false negatives. Fix or `expect` with a reason.
- `missing_docs` makes every `pub` item need a doc comment. That is the
  point: an item that is not worth documenting is not worth exporting.
- `missing_debug_implementations` has one standing carve-out: a type that
  holds a secret (a token, key or password) must *not* derive `Debug`,
  because the derive would print the secret in logs and panics. Wrap it in
  `secrecy::Secret<T>` (which has a redacting `Debug` and zeroizes on drop)
  or hand-write a `Debug` that prints `"<redacted>"`, and
  `#[expect(missing_debug_implementations, reason = "holds a secret")]` the
  rare type that can do neither. The same reasoning bars `Display` and
  `Serialize` on secret types.
- `unused_crate_dependencies` is deliberately absent: it misfires on
  dev-dependencies used only by some targets. `string_to_string` is absent
  because clippy removed it in favour of `implicit_clone` (in `pedantic`).
- `cargo_common_metadata` wants `description`, `license`, `repository`,
  `readme`, `keywords` and `categories`. It skips crates marked
  `publish = false`, the right marker for internal workspace members anyway.
- `indexing_slicing` and `string_slice` are good candidates for parsers
  and codecs; add them per crate.

## Reading a lint before touching it

Each lint's page explains what it catches and why, with examples:
https://rust-lang.github.io/rust-clippy/master/index.html (search the
name). `cargo clippy -- -W help` lists every lint with its default level on
the installed toolchain. A community baseline worth comparing against is
Embark Studios' `lints.rs` (see `resources.md`).
