# Project Rules & Standards — Python (Strata Local Inference)

## 1. Local Inference & Context Economy (Strata)
- **Minimize Context (Fast Prefill):** Never read entire directories or large files at once. Always use targeted search (`grep` / `search_files`) or read specific line ranges first.
- **Ignore Heavy Directories:** NEVER read, scan, or index `.venv/`, `venv/`, `__pycache__/`, `.pytest_cache/`, `.mypy_cache/`, `.ruff_cache/`, `dist/`, `build/`, `*.egg-info/`, or `.git/`.
- **No Lazy Placeholders:** When creating or modifying files, ALWAYS write complete, runnable code. NEVER use `// ... rest of code`, `# existing code`, or `pass  # TODO`.
- **Atomic Edits:** Prefer targeted line edits over rewriting entire files longer than 150 lines.

## 2. Python Coding Standards
- **Target Version:** Python 3.11+.
- **Type Hints:** Use strict type annotations for all function signatures, class attributes, and return types (`list[str]`, `dict[str, Any]`, `X | None`).
- **Data Modeling:** Prefer `pydantic` (v2) for external/API validation and `@dataclass(slots=True)` for internal data structures.
- **Paths & I/O:** Always use `pathlib.Path` instead of `os.path`. Use context managers (`with`) for all file and network resources.
- **Error Handling:** Catch specific exceptions rather than bare `except Exception:`. Log errors meaningfully before re-raising.
- **Async:** Do not mix blocking I/O (`requests`, `time.sleep`) inside `async def` functions; use `httpx` or `asyncio.sleep`.

## 3. Verification Commands (Windows PowerShell)
Run checks only after completing a logical milestone:
```powershell
ruff check .
ruff format --check .
mypy .
pytest -q
```
