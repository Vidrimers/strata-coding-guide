# Оптимизация системных промптов и режимов (Plan / Act / Code) для Strata

## Содержание
- [1. Зачем оптимизировать промпты под локальный инференс](#1-зачем-оптимизировать-промпты-под-локальный-инференс)
- [2. Базовые Custom Instructions (для Cline и Roo Code)](#2-базовые-custom-instructions-для-cline-и-roo-code)
- [3. Настройка режимов в Roo Code (`Architect` / `Code` / `Debug`)](#3-настройка-режимов-в-roo-code-architect--code--debug)
  - [Режим `Architect` (Планирование)](#режим-architect-планирование)
  - [Режим `Code` (Разработка)](#режим-code-разработка)
  - [Режим `Debug` (Отладка)](#режим-debug-отладка)
- [4. Оптимизация режимов `Plan` / `Act` в Cline](#4-оптимизация-режимов-plan--act-в-cline)
- [5. Настройки контекста и параметров в плагинах](#5-настройки-контекста-и-параметров-в-плагинах)
- [6. Использование шаблона правил проекта (`.clinerules` / `.roorules`)](#6-использование-шаблона-правил-проекта-clinerules--roorules)

---

## 1. Зачем оптимизировать промпты под локальный инференс

При работе локально на связке **NVIDIA RTX 4070 (12 ГБ VRAM) + 64 ГБ RAM** в движке **Strata** поведение агента отличается от облачных API по двум причинам:

1. **Длительность фазы Prefill (чтение контекста):** каждый лишний десяток тысяч токенов, прочитанных агентом из больших файлов или директорий, увеличивает задержку до первого токена (TTFT) на 15–45 секунд.
2. **Особенности квантованных весов (например, `IQ3_XXS` у Qwen3.8-Flash-Next):** без строгих ограничений в системном промпте квантованные модели чаще сокращают фрагменты кода комментариями вроде `// ... rest of code` или пытаются переписать весь файл целиком вместо точечного патча.

---

## 2. Базовые Custom Instructions (для Cline и Roo Code)

Скопируйте этот блок в глобальные **Custom Instructions**:
* **В Cline:** иконка шестерёнки (Settings) -> *Custom Instructions*.
* **В Roo Code:** вкладка *Prompts* (иконка блокнота) -> *Custom Instructions for All Modes*.

```markdown
### Local Inference & Coding Rules (Strata)
1. **Context Economy:** Never read entire large files or scan whole directories at once unless strictly necessary. Always use targeted search (`search_files`) or read specific line ranges first to keep the context window compact.
2. **No Lazy Placeholders:** When editing or writing files, ALWAYS output complete, working code. NEVER use placeholders like `// ... rest of code`, `# existing implementation`, or `/* unchanged */`.
3. **Atomic Tool Calls:** Execute one logical file operation at a time and wait for tool output before proceeding. Always verify file paths before creating or modifying files.
4. **Targeted Diffs:** Prefer `apply_diff` (search/replace) over `write_to_file` for existing files longer than 150 lines to save generation tokens and avoid syntax truncation.
5. **Concise Output:** Keep explanations brief and technical. Do not repeat back the user's prompt or print large code blocks in chat if you are already writing them to a file via tools.
```

---

## 3. Настройка режимов в Roo Code (`Architect` / `Code` / `Debug`)

В **Roo Code** откройте вкладку **Prompts**, выберите нужный режим из выпадающего списка и вставьте соответствующий блок в поле **Mode-specific Custom Instructions**.

### Режим `Architect` (Планирование)
* **Рекомендуемая модель в Strata:** `Qwen3.8-Flash-Next` (`IQ3_XXS`) — максимальная глубина логики для проектирования архитектуры.

```markdown
You are in PLANNING mode. Do NOT modify, create, or delete any files.
1. Explore only the relevant entry points, interfaces, and configuration files using targeted searches.
2. Produce a concise, step-by-step implementation plan listing exact file paths, function signatures, data structures, and edge cases.
3. Keep the plan compact so it can be cleanly handed off to Code mode without bloating context.
4. Ask for explicit confirmation before switching to implementation.
```

### Режим `Code` (Разработка)
* **Рекомендуемая модель в Strata:** `Qwen3.8-Flash-Next` (`IQ3_XXS` / `Coder`) для сложной логики или `Qwen3.6-35B-A3B` (`UD-Q4_K_XL`) для быстрых итераций.

```markdown
Follow the approved plan strictly without scope creep.
- Prefer small, atomic diffs (`apply_diff`) over full file rewrites (`write_to_file`) on files longer than 150 lines.
- Check imports, types, and edge cases before finalizing each edit.
- Run build, lint, or test commands only after completing a logical milestone, not after every minor line edit.
```

### Режим `Debug` (Отладка)
* **Рекомендуемая модель в Strata:** `Qwen3.8-Flash-Next` (`IQ3_XXS`).

```markdown
Focus on root-cause analysis before making any file changes:
1. Read only the error stack trace and the specific function blocks involved.
2. State the exact root cause of the bug in 2–3 sentences.
3. Apply a minimal, targeted fix without refactoring unrelated code.
4. Verify the fix with a minimal reproduction or test command.
```

---

## 4. Оптимизация режимов `Plan` / `Act` в Cline

В **Cline** переключатель **Plan / Act** расположен в нижней части панели чата. Для локальной работы через Strata настройте его следующим образом:

1. **Раздельные профили моделей:** в настройках Cline включите опцию **Use different models for Plan and Act modes**.
   * Для **Plan** назначьте **Qwen3.8-Flash-Next (`IQ3_XXS`)** с включённым режимом рассуждений (Thinking).
   * Для **Act** можно оставить ту же модель либо переключать сервер Strata на **Qwen3.6-35B-A3B (`UD-Q4_K_XL`)**, если предстоит серия быстрых правок по готовому плану.
2. **Сохранение плана в файл (`PLAN.md`):** при крупных задачах в режиме `Plan` просите модель записать итоговый чек-лист шагов в `PLAN.md`, затем начинайте новую сессию в режиме `Act` со ссылкой на этот файл — это полностью обнулит накопленный контекст разведки и ускорит генерацию.
3. **Настройка Auto-approve:** разрешите автоматическое выполнение только для безопасных операций чтения (`Read project files`, `Use MCP servers`), но оставьте ручное подтверждение для записи файлов и выполнения команд в терминале (`Execute safe commands`), чтобы прервать цикл при случайной ошибке синтаксиса.

---

## 5. Настройки контекста и параметров в плагинах

Чтобы избежать переполнения KV-кэша и долгих пауз при пересчёте длинной истории, выставите в настройках **Cline** и **Roo Code** следующие значения:

| Параметр | Рекомендуемое значение | Зачем это нужно на RTX 4070 + 64 ГБ RAM |
| :--- | :--- | :--- |
| **Context Window Size** | `65536` (при запуске Strata с `--context 64k`) | Синхронизирует лимит плагина с выделенным KV-кэшем движка. |
| **Auto-condense / Context Management** | Включено, порог **70–75%** (`~45000` токенов) | Автоматически сжимает старую историю диалога до того, как prefill начнёт тормозить. |
| **Max Output Tokens** | `8192` – `16384` | Даёт запас для блока рассуждений `<think>...</think>` без обрыва самого кода. |
| **Temperature** | `0.2` (обычный режим) / `0.6` (thinking-модели Qwen3) | Снижает риск синтаксических галлюцинаций в коде. |
| **File Read Line Limit** | `300` – `500` строк за один вызов | Не даёт агенту случайно загрузить файл на 5000 строк за один шаг. |

---

## 6. Использование шаблона правил проекта (`.clinerules` / `.roorules`)

В комплекте с этим руководством идёт готовый шаблон **`project.clinerules`** (его также можно скопировать как `.roorules` или положить в папку `.roo/rules/` в корне вашего проекта):

1. Скопируйте файл **`project.clinerules`** в корень нужного репозитория и переименуйте его в **`.clinerules`** (для Cline) или **`.roorules`** (для Roo Code).
2. В секции **Project Stack & Commands** впишите ваш язык, фреймворк и команды сборки/тестов, чтобы агент не тратил токены на поиск `package.json`, `pyproject.toml` или `Cargo.toml` при каждом запуске.
