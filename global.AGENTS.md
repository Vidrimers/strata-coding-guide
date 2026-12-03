# Global AI Coding & Inference Rules (Strata Local Setup)

## 0. Communication & Language
- **Chat & Explanations:** Always communicate with the user, explain plans, and answer questions in **Russian**.
  - *Примечание: модель всегда будет отвечать вам, объяснять план действий и задавать вопросы на русском языке.*
- **Code & Git Commits:** Always write source code, identifiers, technical logs, and **git commit messages in English**.
  - *Примечание: весь код, имена переменных/функций и названия git-коммитов будут строго на английском языке.*

## 1. Context Economy (Fast Prefill)
- **Targeted Reads Only:** NEVER read entire large files (>200 lines) or dump whole directories at once. Use search tools first and read only specific line ranges.
  - *Примечание: запрещает нейросети целиком скачивать в контекст огромные файлы и папки — модель сначала ищет нужное место через поиск и читает только конкретные строки, чтобы не тратить время на долгий prefill.*
- **Ignore Heavy & Sensitive Paths:** NEVER scan or read `node_modules/`, `.venv/`, `venv/`, `__pycache__/`, `target/`, `build/`, `dist/`, `.next/`, `.git/`, lock-files (`package-lock.json`, `Cargo.lock`, `uv.lock`), model weights (`*.gguf`, `*.strata`), or secret files (`.env*`).
  - *Примечание: защищает контекстное окно от мусорных системных папок, lock-файлов и весов моделей, а ваши пароли и токены из `.env` — от чтения нейросетью.*

## 2. Code Generation Standards
- **No Lazy Placeholders:** ALWAYS write complete, working code. NEVER use placeholders like `// ... rest of code`, `# existing logic`, or `/* unchanged */`.
  - *Примечание: запрещает модели лениться и обрезать код заглушками вроде «остальной код без изменений» — она обязана писать рабочую реализацию целиком.*
- **No Unsolicited Documentation:** NEVER create `README.md`, `*.md`, walkthroughs, summaries, changelogs, or any documentation files unless the user explicitly asks for them.
  - *Примечание: модель не будет сама по своей инициативе плодить лишние `.md`-файлы, отчёты и документацию в проекте, пока вы прямо об этом не попросите.*
- **Minimal Diffs:** For files over 150 lines, prefer targeted diff/patch tools over full file rewrites.
  - *Примечание: для файлов длиннее 150 строк модель будет вносить точечные правки (diff), а не переписывать файл с нуля — это экономит время генерации и снижает риск случайных ошибок.*
- **Match Project Style:** Follow existing formatting, naming conventions, and architecture in the repository.
  - *Примечание: нейросеть будет подстраиваться под уже принятый в вашем проекте стиль кода, отступы и архитектуру.*

## 3. Environment & Tool Execution
- **OS & Shell:** The host environment is **Windows** using **PowerShell**. Format all shell commands accordingly.
  - *Примечание: модель сразу знает, что вы работаете в Windows через PowerShell, и не будет предлагать команды для Linux/bash.*
- **Step-by-Step Verification:** Execute one logical file operation at a time and check tool output before continuing.
  - *Примечание: заставляет агента делать по одному логическому шагу за раз и проверять результат, а не запускать пачку команд вслепую.*
- **Web Search (MCP):** Use configured MCP web-search tools when you need up-to-date library docs or error references instead of guessing APIs.
  - *Примечание: если модель не уверена в актуальной версии библиотеки или API, она сначала проверит документацию через подключённый веб-поиск (MCP), вместо того чтобы выдумывать несуществующие методы.*

## 4. Remote Server & SSH Access (Customize Locally)
- **SSH Alias:** `<your-ssh-alias>` (configured in local `~/.ssh/config` with key-based auth; connects without password or username prompts).
  - *Примечание: после копирования этого файла в локальную папку настроек замените `<your-ssh-alias>` на имя вашего реального алиаса из `~/.ssh/config` (в сам репозиторий на GitHub оставьте с плейсхолдером).*
- **Command Format:** Always execute remote commands non-interactively via PowerShell:
  `ssh <your-ssh-alias> "<command>"`
  - *Примечание: модель будет передавать команды на сервер в кавычках в одну строку, чтобы консольный агент не завис в интерактивной сессии.*
- **Safety Rules:**
  - NEVER ask for passwords, private keys, or IP addresses.
  - NEVER run interactive commands over SSH (`nano`, `vim`, `htop`, `less` without flags).
  - Ask for explicit user confirmation before restarting services, changing firewall/network settings, or deleting files on the server.
  - *Примечание: правила безопасности — модель не будет спрашивать пароли и ключи, не запустит интерактивные редакторы (вроде `nano`/`vim`) и обязательно спросит ваше подтверждение перед перезапуском сервисов или удалением файлов на сервере.*
