# Global Agent Rules (Strata Local Inference)

Universal instructions for AI coding agents (**OpenCode**, **MiMo Code**, **Zed**, **Cline**, **Roo Code**) running on local MoE models via **Strata** (`http://127.0.0.1:8080/v1`).

---

## 1. Context Economy & Fast Prefill
Local inference on consumer GPUs (e.g., RTX 4070 12GB VRAM + 64GB RAM) requires keeping context small to minimize prompt processing (prefill) latency and preserve KV-cache performance:
- **Never dump huge files or directories:** Use targeted search (`grep`, `ripgrep`, file search) or read specific line ranges instead of loading entire large files at once.
- **Ignore heavy & generated directories:** Do NOT scan, read, or index `node_modules/`, `.venv/`, `venv/`, `__pycache__/`, `target/`, `build/`, `dist/`, `.next/`, `out/`, `.git/`, `vendor/`, or `vcpkg_installed/`.
- **Skip lockfiles, binaries, and weights:** Never read `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `Cargo.lock`, `poetry.lock`, minified bundles (`*.min.js`, `*.min.css`), model weights (`*.gguf`, `*.strata`, `*.safetensors`), or media assets.
- **Protect secrets:** Never read, print, or commit `.env`, `.env.*`, `*.pem`, `*.key`, or credential files.

---

## 2. Code Generation & Editing Discipline
- **No lazy placeholders:** ALWAYS output complete, working code. NEVER use shortcuts like `// ... rest of code`, `# existing implementation`, `/* unchanged */`, or `...`.
- **Prefer atomic diffs:** For files longer than 150 lines, use targeted diff/patch tools rather than rewriting the entire file from scratch.
- **Respect existing architecture:** Match the project's existing naming conventions, formatting, error-handling patterns, and dependency choices. Do not introduce new third-party libraries unless explicitly requested.
- **No unsolicited documentation:** NEVER create documentation files (`README.md`, `*.md`, guides, changelogs, API docs, or summary reports) unless the user explicitly asks for them.

---

## 3. Tool Usage & Environment (Windows)
- **Windows / PowerShell first:** Assume commands run on Windows in **PowerShell** unless specified otherwise. Use cross-platform or PowerShell-compatible syntax (avoid Unix-only `rm -rf`, `grep`, `export VAR=...` without adaptation).
- **Step-by-step execution:** Execute one logical file or shell operation at a time and inspect the output before proceeding.
- **Verify external APIs via MCP:** When unsure about modern library signatures, flags, or breaking changes, use available web-search or documentation MCP tools instead of guessing.
- **Concise communication:** Keep explanations brief, direct, and technical. Do not repeat back the user's prompt or paste entire file contents into chat after writing them via tools.
