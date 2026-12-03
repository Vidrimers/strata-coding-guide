# Project Rules & Standards — Node.js Backend (Strata Local Inference)

## 1. Local Inference & Context Economy (Strata)
- **Minimize Context (Fast Prefill):** Never read entire directories or large files at once. Search for route/service symbols first and read targeted line ranges.
- **Ignore Heavy Directories & Secrets:** NEVER read or scan `node_modules/`, `dist/`, `build/`, `coverage/`, `.env`, `.env.*`, `package-lock.json`, `pnpm-lock.yaml`, or `yarn.lock`.
- **No Lazy Placeholders:** Always output complete, runnable JavaScript/TypeScript code. NEVER use `// ... rest of handler`.
- **Atomic Edits:** Prefer targeted edits over rewriting entire files over 150 lines.

## 2. Node.js Coding Standards
- **Architecture Separation:** Keep HTTP/transport handlers (controllers/routes) thin; place business logic in services and database queries in repositories.
- **Non-Blocking Event Loop:** Never use synchronous filesystem or crypto calls (`fs.readFileSync`, `crypto.pbkdf2Sync`) in request paths; always use `node:fs/promises` and async APIs.
- **Input Validation:** Validate all external inputs (request body, query, params, env vars) at the boundary using schemas (e.g., `zod`) before passing to services.
- **Error Handling & Shutdown:** Always handle Promise rejections, pass errors to centralized error middleware, and support graceful shutdown (`SIGINT`/`SIGTERM`).
- **Module Imports:** Use explicit `node:` protocol for built-in modules (`import fs from 'node:fs/promises'`).

## 3. Verification Commands (Windows PowerShell)
Run checks only after completing a logical milestone:
```powershell
npm run lint
npm test
```
