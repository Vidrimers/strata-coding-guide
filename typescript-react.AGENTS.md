# Project Rules & Standards — TypeScript & React (Strata Local Inference)

## 1. Local Inference & Context Economy (Strata)
- **Minimize Context (Fast Prefill):** Never read entire directories or large files at once. Use targeted symbol/text searches first and read only relevant line ranges.
- **Ignore Heavy Directories & Lockfiles:** NEVER read or scan `node_modules/`, `.next/`, `dist/`, `build/`, `coverage/`, `.turbo/`, `package-lock.json`, `pnpm-lock.yaml`, or `yarn.lock`.
- **No Lazy Placeholders:** Always output complete, valid TypeScript/TSX code. NEVER use `// ... rest of component` or `/* unchanged */`.
- **Atomic Edits:** Prefer targeted edits over full file rewrites on files over 150 lines.

## 2. TypeScript & React Standards
- **Strict TypeScript:** Never use `any` or `@ts-ignore`. Use `unknown` with type guards when handling external payloads.
- **Interfaces vs Types:** Use `interface` for object shapes and component props; use `type` for unions, intersections, and utility types.
- **Functional Components:** Write functional components with explicit prop interfaces. Keep components focused and extract reusable logic into custom hooks (`use*`).
- **Hooks Rules:** Respect exhaustive dependencies in `useEffect`, `useMemo`, and `useCallback`. Avoid unnecessary `useEffect` for derived state.
- **State & Fetching:** Keep state as local as possible. Handle loading, error, and empty states explicitly in UI components.

## 3. Verification Commands (Windows PowerShell)
Run checks only after completing a logical milestone:
```powershell
npx tsc --noEmit
npm run lint
npm run build
```
