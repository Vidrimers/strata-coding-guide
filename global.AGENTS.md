# Global Agent Rules (Strata Local Inference)

Universal rules for AI coding assistants (OpenCode, MiMo Code, Zed, Cline, Roo Code) running on local models via Strata.

## 1. Context Economy & Fast Prefill
- **Never read large files blindly:** Always search (`search_files` / grep) or read specific line ranges first instead of dumping entire files into context.
- **Ignore heavy & generated directories:** NEVER read, list, or scan `node_modules/`, `.venv/`, `venv/`, `__pycache__/`, `target/`, `build/`, `dist/`, `.next/`, `.git/`, or vendor asset folders.
- **Skip non-informative files:** Do not read lock-files (`package-lock.json`, `Cargo.lock`, `poetry.lock`, `pnpm-lock.yaml`), binary weights (`*.gguf`, `*.strata`, `*.bin`, `*.safetensors`), or environment secrets (`.env`, `.env.*`).
- **Keep responses concise:** Avoid repeating the user's prompt or pasting large code blocks in chat when already writing them to files via tools.

## 2. Code Generation & Editing Standards
- **No lazy placeholders:** ALWAYS output complete, working code. NEVER use shortcuts like `// ... rest of code`, `# existing implementation`, or `/* unchanged */`.
- **Prefer atomic diffs:** On files longer than 150 lines, use targeted diff/patch edits instead of rewriting the entire file to save tokens and prevent truncation.
- **No unsolicited documentation:** NEVER create `README.md`, `*.md`, guides, summaries, walkthroughs, or any documentation files unless the user explicitly asks for them.
- **Preserve project style:** Match the existing formatting, naming conventions, and architecture of the repository.

## 3. Environment & Tool Execution (Windows)
- **Shell environment:** Assume Windows PowerShell syntax for local terminal commands (`;`, `Get-ChildItem`, `Select-String`, `Remove-Item`).
- **One logical step at a time:** Execute file or shell operations sequentially and verify tool outputs before proceeding to the next step.
- **Verify external APIs:** Use available web search or documentation MCP tools (e.g., Context7, Exa, DuckDuckGo) when unsure about library versions or signatures instead of guessing.

## 4. Remote Server & SSH Access (Customize Locally)
> **Note:** Replace `<your-ssh-alias>` with your actual host alias from `~/.ssh/config` after copying this file to your local profile. Do not commit real hostnames, IP addresses, or credentials to public repositories.

- **SSH Alias:** `<your-ssh-alias>` (configured in local `~/.ssh/config` with key-based auth; connects without password or username prompts).
- **Command format:** Always run remote commands in non-interactive mode via PowerShell:
  `ssh <your-ssh-alias> "<command>"`
- **Safety rules:**
  - NEVER ask for passwords, private keys, or IP addresses.
  - NEVER run interactive terminal programs over SSH (`nano`, `vim`, `htop`, `less` without flags, or bare `ssh <your-ssh-alias>` without a command).
  - Always ask for explicit user confirmation before restarting services, altering firewall/network settings, or deleting files on the remote server.
