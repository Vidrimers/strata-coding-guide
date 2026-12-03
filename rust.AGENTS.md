# Project Rules & Standards — Rust (Strata Local Inference)

## 1. Local Inference & Context Economy (Strata)
- **Minimize Context (Fast Prefill):** Never read entire crates or large modules at once. Locate structs, traits, and functions via targeted search first.
- **Ignore Heavy Directories:** NEVER read or scan `target/`, `Cargo.lock`, `.cargo/`, or `.git/`.
- **No Lazy Placeholders:** Always output complete, compiling Rust code. NEVER omit match arms or module blocks with `// ...`.
- **Atomic Edits:** Apply localized edits instead of rewriting entire large `.rs` files.

## 2. Rust Coding Standards
- **Error Handling:** Avoid `.unwrap()` and `.expect()` in production paths (acceptable only in unit tests). Propagate errors cleanly with `?`, `thiserror` (for libraries), or `anyhow` (for binaries).
- **Ownership & Borrowing:** Prefer borrowing (`&T`, `&mut T`, `&str`, `&[T]`) over `.clone()` unless ownership transfer is strictly required.
- **Idiomatic Rust:** Leverage iterators, pattern matching, `Option`/`Result` combinators, and newtype wrappers for domain safety.
- **Concurrency & Async:** When using `tokio`, never hold a `std::sync::Mutex` across an `.await` point; use `tokio::sync` primitives or scoped blocks.
- **Documentation & Visibility:** Keep items private by default (`pub(crate)` when shared internally) and add doc comments (`///`) to public APIs.

## 3. Verification Commands (Windows PowerShell)
Run checks only after completing a logical milestone:
```powershell
cargo check --all-targets
cargo clippy --all-targets -- -D warnings
cargo test
```
