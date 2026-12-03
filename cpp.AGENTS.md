# Project Rules & Standards — Modern C++ (Strata Local Inference)

## 1. Local Inference & Context Economy (Strata)
- **Minimize Context (Fast Prefill):** Never read large translation units or third-party headers in full. Search for declarations/definitions first and read specific line ranges.
- **Ignore Build Artifacts:** NEVER read or scan `build/`, `out/`, `cmake-build-*/`, `vcpkg_installed/`, `.vs/`, `.cache/`, or compiled binaries.
- **No Lazy Placeholders:** Always output complete, compilable C++ code. NEVER use `// ... existing methods`.
- **Header/Source Sync:** Whenever changing a function signature in `.hpp`/`.h`, immediately update its definition in `.cpp` and all call sites.

## 2. Modern C++ Standards (C++17 / C++20)
- **Memory & RAII:** Follow strict RAII. Never use raw `new`/`delete`; use `std::unique_ptr`, `std::shared_ptr`, and standard containers (`std::vector`, `std::array`, `std::string_view`).
- **Const-Correctness:** Mark variables, pointers/references, and member functions `const` wherever mutation is not required. Use `constexpr` for compile-time constants.
- **Type Safety:** Prefer `enum class` over unscoped enums, `nullptr` over `NULL`, and `static_cast` over C-style casts.
- **Pass-by-Value/Reference:** Pass cheap primitives by value, read-only strings as `std::string_view`, and complex objects as `const T&`.
- **Error Handling:** Use exceptions or `std::optional`/`std::expected` consistently with the existing project architecture; never ignore return error codes.

## 3. Verification Commands (Windows PowerShell)
Run checks only after completing a logical milestone:
```powershell
cmake --build build --config Release
ctest --test-dir build --output-on-failure
```
