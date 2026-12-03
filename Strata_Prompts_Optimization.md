# Оптимизация системных промптов и режимов (Plan / Act / Code) под Strata

Руководство по настройке инструкций и режимов работы в **Cline** и **Roo Code** для локальных MoE-моделей (RTX 4070 12 ГБ VRAM + 64 ГБ RAM).

---

## Содержание

1. [Зачем оптимизировать промпты под локальный инференс](#1-зачем-оптимизировать-промпты-под-локальный-инференс)
2. [Базовые Custom Instructions для Cline и Roo Code](#2-базовые-custom-instructions-для-cline-и-roo-code)
3. [Настройка режимов в Roo Code (Architect / Code / Debug)](#3-настройка-режимов-в-roo-code-architect--code--debug)
4. [Оптимизация связки Plan / Act в Cline](#4-оптимизация-связки-plan--act-в-cline)
5. [Параметры контекста и сэмплирования в плагинах](#5-параметры-контекста-и-сэмплирования-в-плагинах)

---

## 1. Зачем оптимизировать промпты под локальный инференс

В отличие от облачных API, на домашнем железе (**RTX 4070 12 ГБ + 64 ГБ RAM**) каждые лишние 10 000–20 000 токенов в контексте увеличивают время первичного чтения (**prefill**) на 15–40 секунд, а квантованные модели (например, `IQ3_XXS`) чувствительны к размытым инструкциям:

- **Сжатый контекст** ускоряет первый ответ и удерживает активных экспертов в 12 ГБ VRAM.
- **Жёсткие запреты на сокращения** убирают «ленивые» заглушки вроде `// ... rest of code`.
- **Запрет на непрошеную документацию** экономит токены генерации и не засоряет репозиторий лишними `.md`-файлами.

---

## 2. Базовые Custom Instructions для Cline и Roo Code

Добавьте этот блок в глобальные настройки расширений:
- **Cline:** иконка шестерёнки -> **Custom Instructions**
- **Roo Code:** вкладка **Prompts** -> **Custom Instructions for All Modes**

```markdown
### Local Inference & Coding Rules (Strata)
1. **Context Economy:** Never read entire large files or directories at once unless strictly necessary. Always use targeted search (`search_files`) or read specific line ranges first to keep context small.
2. **No Lazy Placeholders:** When editing or writing files, ALWAYS output complete, working code. NEVER use placeholders like `// ... rest of code`, `# existing implementation`, or `/* unchanged */`.
3. **No Unsolicited Documentation:** NEVER create `README.md`, `*.md`, walkthroughs, summaries, changelogs, or any documentation files unless the user explicitly asks for them.
4. **Strict Tool Formatting:** Execute one logical file operation at a time and wait for tool output before proceeding. Verify file paths before creating or modifying files.
5. **Concise Output:** Keep explanations brief and technical. Do not repeat back the user's prompt or dump huge code blocks in chat if you are already writing them to a file via tools.
```

---

## 3. Настройка режимов в Roo Code (Architect / Code / Debug)

В **Roo Code** (вкладка **Prompts -> Modes**) каждому режиму можно задать индивидуальные инструкции (**Mode-specific Custom Instructions**) и привязать отдельный профиль модели (вкладка **Providers**).

### Режим `Architect` (проектирование и план)
- **Рекомендуемая модель:** `Qwen3.8-Flash-Next` (`IQ3_XXS`) — максимальная глубина логики.
- **Промпт режима:**
```markdown
You are in PLANNING mode. Do NOT modify, create, or delete any files (including documentation).
1. Explore only the relevant entry points and configuration files using targeted searches.
2. Produce a concise, step-by-step implementation plan in chat listing exact file paths, function signatures, and edge cases.
3. Ask for confirmation before suggesting code changes.
```

### Режим `Code` (основная разработка)
- **Рекомендуемая модель:** `Qwen3.8-Flash-Next` (`IQ3_XXS` / `Coder`) для сложной логики или `Qwen3.6-35B-A3B` (`UD-Q4_K_XL`) для быстрых правок.
- **Промпт режима:**
```markdown
Follow the approved plan strictly.
- Prefer small, atomic diffs (`apply_diff`) over full file rewrites (`write_to_file`) on files longer than 150 lines to save generation tokens and prevent syntax truncation.
- Do NOT create markdown/documentation files unless explicitly requested.
- Run build/lint/test commands only after completing a logical milestone, not after every single line edit.
```

### Режим `Debug` (поиск и исправление багов)
- **Промпт режима:**
```markdown
Focus on root-cause analysis before editing:
1. Read only the stack trace and relevant function blocks.
2. State the exact cause of the bug in 2-3 sentences.
3. Apply a minimal fix without refactoring unrelated code or creating extra files.
```

---

## 4. Оптимизация связки Plan / Act в Cline

1. **Раздельные модели для Plan и Act:** в настройках Cline включите опцию *Use different models for Plan and Act modes*:
   - Для **Plan** оставьте **Qwen3.8-Flash-Next (`IQ3_XXS`)** с рассуждениями (Thinking).
   - Для **Act** при потоке однотипных правок можно переключать сервер Strata на быструю **Qwen3.6-35B-A3B (`UD-Q4_K_XL`)**.
2. **Контроль Auto-approve:** включите автоподтверждение только для безопасного чтения файлов и MCP-поиска (`Read project files`, `Use MCP servers`), оставив ручное подтверждение на запись файлов и запуск команд в терминале.
3. **Не создавайте временные `.md`-отчёты без запроса:** в режиме `Plan` просите модель выводить краткий план прямо в чат, а не создавать отдельные файлы `PLAN.md` или `SUMMARY.md`, если вы сами об этом не просили.

---

## 5. Параметры контекста и сэмплирования в плагинах

| Параметр | Рекомендуемое значение | Зачем это нужно на RTX 4070 + 64 ГБ RAM |
| :--- | :--- | :--- |
| **Context Window (`--context`)** | `64k` (до `128k` для больших модулей) | Оптимальный баланс скорости prefill и объёма KV-кэша. |
| **Auto-condense / Сжатие истории** | Включить на **70–75%** (`~45000` токенов при `64k`) | Предотвращает переполнение кэша и долгий повторный пересчёт контекста. |
| **Temperature (температура)** | `0.1–0.2` (или `0.6` с `Top-P 0.95` для Thinking) | Снижает риск синтаксических галлюцинаций в коде. |
| **Правила проекта** | `.clinerules` / `.roorules` в корне | Исключает попадание `node_modules`, `.venv`, `target`, `build` в контекст. |
